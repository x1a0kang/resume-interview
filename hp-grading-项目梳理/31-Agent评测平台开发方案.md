# 31｜慧批 Agent 评测平台开发方案

这个模块解决三个问题：运营在后台维护用例；开发选一批用例异步回归；跑完能看到整体结果，也能点进失败用例，查到是工具调用、最终回答，还是评测基础设施的问题。

已确认的基础是约 180 条最初用 JSONL 整理的用例、有 Mock 和真实接口两种跑法、做过豆包 Judge，以及后台按用例、任务、结果三类数据建表。下文是可供开发采用的设计：表名、接口、调度、状态和门禁不代表现网已经按照这里实现。如果三张表已有字段，先做字段映射和增量迁移。项目内部已有的纯规则回归可以继续用 `RULE_ONLY`，需要评价开放式回答的用例再用 `RULE_AND_JUDGE`，两类报告按配置区分。

## 1. 总体架构

先在现有 Java 管理后端加一个评测模块，复用现有 MySQL；Python 保留原来的评测 runner，包一个仅测试环境可访问的执行入口。Java 管批次、并发、结果入库和页面，Python 管一条用例怎么执行和怎么检查。第一版由 Java 定时领取数据库里的待执行记录，后台页面轮询进度。这样服务重启后待跑任务还在，暂时不用为约 180 条用例新增消息队列或部署第二套 Agent。

```mermaid
flowchart LR
    U["运营 / 开发人员"] --> UI["慧批管理后台：用例、任务、结果、对比"]
    UI --> API["Java 评测模块：权限、创建批次、查询结果"]
    API --> DB[("MySQL：eval_case / eval_run / eval_result")]
    WORKER["Java 评测 Worker：领取、限并发、超时收尾"] --> DB
    WORKER --> RUNNER["Python 内部 runner：跑一条用例、采集、判定"]
    RUNNER --> AGENT["现有 Agent 流程：每条用例执行一次"]
    AGENT --> MODEL["真实 Agent 模型"]
    AGENT --> TOOL["工具 HTTP 客户端：按本次上下文选路由"]
    TOOL -->|"MOCK"| FIX["内存索引：查固定 fixture"]
    TOOL -->|"REAL_TEST"| TEST["测试环境业务接口"]
    AGENT --> TRACE["Langfuse：记录 Trace"]
    TRACE --> RUNNER
    RUNNER -->|"需要语义评分"| JUDGE["豆包 Judge"]
```

这里“跑一次”是调用现有 Agent，一条用例有独立的会话和执行上下文，整个批次复用相同的 Agent 代码和版本。线上用户的调用不经过评测调度器，线上入口不接收评测用的 Mock 参数。效果评测可以直接调用 Python 的共用 Agent；真实业务接口模式只能说明工具集成得到验证，验证 Java、RabbitMQ、SSE、故障恢复仍用现有的[完整链路测试](20-Agent消息链路与故障恢复架构.md#167-完整链路及故障测试集)。

## 2. 数据库：用例、任务、结果

```mermaid
erDiagram
    EVAL_CASE ||--o{ EVAL_RESULT : "一个版本可被多次执行"
    EVAL_RUN ||--|{ EVAL_RESULT : "一个批次包含多条结果"
    EVAL_CASE {
        bigint id PK
        string case_key
        int case_version
        json input_json
        json fixture_json
        json expected_json
    }
    EVAL_RUN {
        bigint id PK
        string status
        string mode
        json config_json
        json summary_json
    }
    EVAL_RESULT {
        bigint id PK
        bigint run_id FK
        bigint case_id FK
        int attempt_no
        string status
        json evidence_json
    }
```

| 表 | 一行代表什么 | 关键设计 |
| --- | --- | --- |
| `eval_case` | 一条用例的一个版本，例如 `HOMEWORK_SCORE_001@1` | 输入、Fixture 和预期分开。发布后内容不可改，改题目或预期就发布新版本；旧版本仍能查询和复跑。 |
| `eval_run` | 管理后台点击一次「开始评测」 | 记录发起人、时间、运行模式、Agent/Prompt/规则/Judge 版本、基线批次及最终汇总。 |
| `eval_result` | 一批里某个版本用例的一次执行 | 创建批次时就插入待执行行。跑完记录工具检查、最终回答、Judge 判定、Trace 证据和失败原因。 |

示例：`eval_case.id=101` 是 `HOMEWORK_SCORE_001@1`，`eval_run.id=8001` 是一批 Mock 回归，`eval_result.id=9101` 是本批对用例 `101` 的第一次执行。改用例会产生另一条 `eval_case` 记录；历史批次 `8001` 仍指向 `101`。不同批次对比时，必须匹配到相同的用例版本。

### 建表草案

以下按 MySQL/InnoDB 写；开发时对照项目的 ID 生成、迁移和权限规范。时间入库统一 UTC，管理端按用户时区展示。`project_key` 用于管理后台权限和数据范围过滤，创建任务时校验所选用例和基线属于同一项目。

```sql
CREATE TABLE eval_case (
    id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    project_key     VARCHAR(64) NOT NULL,
    case_key        VARCHAR(80) NOT NULL,
    case_version    INT UNSIGNED NOT NULL,
    title           VARCHAR(200) NOT NULL,
    status          VARCHAR(16) NOT NULL,
    must_pass       TINYINT NOT NULL DEFAULT 0,
    tags_json       JSON NULL,
    input_json      JSON NOT NULL,
    fixture_json    JSON NULL,
    expected_json   JSON NOT NULL,
    created_by      VARCHAR(64) NOT NULL,
    created_at      DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    PRIMARY KEY (id),
    UNIQUE KEY uk_eval_case_version (project_key, case_key, case_version),
    KEY idx_eval_case_list (project_key, status, id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE eval_run (
    id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    project_key     VARCHAR(64) NOT NULL,
    request_key     VARCHAR(64) NOT NULL,
    request_hash    CHAR(64) NOT NULL,
    name            VARCHAR(200) NOT NULL,
    mode            VARCHAR(16) NOT NULL,
    status          VARCHAR(16) NOT NULL,
    quality_verdict VARCHAR(16) NOT NULL DEFAULT 'PENDING',
    baseline_run_id BIGINT UNSIGNED NULL,
    planned_count   INT UNSIGNED NOT NULL,
    config_json     JSON NOT NULL,
    summary_json    JSON NULL,
    created_by      VARCHAR(64) NOT NULL,
    created_at      DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    started_at      DATETIME(3) NULL,
    finished_at     DATETIME(3) NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uk_eval_run_request (project_key, request_key),
    KEY idx_eval_run_list (project_key, created_at, id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE eval_result (
    id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    run_id          BIGINT UNSIGNED NOT NULL,
    case_id         BIGINT UNSIGNED NOT NULL,
    attempt_no      SMALLINT UNSIGNED NOT NULL DEFAULT 1,
    status          VARCHAR(16) NOT NULL,
    phase           VARCHAR(24) NULL,
    worker_token    CHAR(36) NULL,
    deadline_at     DATETIME(3) NULL,
    agent_ms        INT UNSIGNED NULL,
    trace_ids_json  JSON NULL,
    answer_text     MEDIUMTEXT NULL,
    evidence_json   JSON NULL,
    rule_json       JSON NULL,
    judge_json      JSON NULL,
    review_json     JSON NULL,
    error_code      VARCHAR(64) NULL,
    error_detail    VARCHAR(500) NULL,
    started_at      DATETIME(3) NULL,
    finished_at     DATETIME(3) NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uk_eval_result_attempt (run_id, case_id, attempt_no),
    KEY idx_eval_result_queue (status, id),
    KEY idx_eval_result_deadline (status, deadline_at),
    KEY idx_eval_result_detail (run_id, status, id),
    CONSTRAINT fk_eval_result_run FOREIGN KEY (run_id) REFERENCES eval_run(id),
    CONSTRAINT fk_eval_result_case FOREIGN KEY (case_id) REFERENCES eval_case(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

字段约定：

- `input_json` 存问题、测试用户/角色、测试时间和可选会话输入；`fixture_json` 存给工具用的模拟数据；`expected_json` 存给判定器用的断言和参考答案。预期答案不传给被测 Agent。
- `config_json` 在创建批次时冻结：Agent 构建标识、模型配置、Prompt 版本、工具路由版本、断言与 Rubric 版本、Judge 模型、超时和门槛。runner 校验实际版本，不匹配就报 `VERSION_MISMATCH`，避免同一批次跨滚动发布悄悄混入两个版本。
- `evidence_json` 保存脱敏后的标准化工具轨迹和必要的输入输出；`trace_ids_json` 保存可供排查的 Trace ID。批次列表和结果列表用字段投影，不加载大 JSON；第一版存足以判定的证据，大体积附件有需要再转存对象存储。
- 用例状态：`DRAFT`、`PUBLISHED`、`ARCHIVED`。新批次一般选已发布版本；历史复跑可显式选旧版本。JSONL 用于批量导入导出，导入先校验，发布后以数据库版本为准。
- 首版每个用例每批只跑一次，`attempt_no=1`。重跑失败用例新建批次，避免覆盖原结果和形成“只看最好一次”的统计偏差。

## 3. 从点击开始到看到结果

```mermaid
flowchart TD
    A["选择用例版本、模式和基线"] --> B["校验权限、配置、Fixture 或测试数据"]
    B --> C["同一事务：创建批次 + 插入 N 条待执行结果"]
    C --> D["立即返回 runId，页面查询进度"]
    C --> E["Worker 原子领取一条记录"]
    E --> F["加载固定用例版本，调用 Python runner"]
    F --> G["跑一次现有 Agent，获得回答和 Trace"]
    G --> H{"证据完整？"}
    H -->|"否 / 执行超时"| I["记录 ERROR 及出错阶段"]
    H -->|"是"| J["规则断言，按配置运行 Judge"]
    J --> K["保存单条判定、证据和耗时"]
    I --> L["按结果表计算进度"]
    K --> L
    L --> M{"所有用例都结束？"}
    M -->|"否"| E
    M -->|"是"| N["写批次最终汇总和质量结论"]
    D --> O["查看批次详情、筛失败和对比历史"]
    N --> O
```

1. **创建批次。** 前端提供 `requestKey` 防重复提交。后端校验并规范化请求，用 `request_hash` 区分同键同请求和同键不同请求；前者返回已有 `runId`，后者返回冲突。在一个事务中写任务及所有 `QUEUED` 结果行，拒绝空批次和重复用例。提交后立刻返回 `202 + runId`。
2. **领取任务。** Worker 只在有空闲槽位时领取。领取成功写入 `RUNNING`、`worker_token` 和 `deadline_at`，首次领取时把批次置为 `RUNNING` 并写 `started_at`。模型、工具、Trace 拉取和 Judge 全在事务外执行。单 Worker 首版从小并发运行；多实例可并发争抢同一待跑记录，由条件更新保证只有一个领取成功。MySQL 8 的 `SKIP LOCKED` 可以作为后续提高领取效率的方式。[MySQL 锁定读取文档](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking-reads.html)
3. **结束写入。** 成功或失败都使用 `id + worker_token + status='RUNNING' + deadline_at` 条件写结果，逾期或重复返回不覆盖已落库结果。定时扫描把过期的 `RUNNING` 记录置为 `ERROR/TIMEOUT`，第一版不自动重新调用 Agent。可单独重试 Trace 拉取，但不需要为了补取 Trace 重跑 Agent。HTTP 超时不代表下游没执行，所以本版真实模式只允许测试环境的只读工具；涉及改作业或重批的行为用 Mock 测。
4. **批次收尾。** 页面运行中直接从结果表算进度。定时收尾任务按 `run_id` 重新聚合，终态记录数等于计划数后，在一个事务里写最终汇总、质量结论和 `finished_at`，同一批次只收尾一次。服务在更新结果后重启，也能由定时任务补上收尾。批次状态和质量结论分开：180 条都跑完但有答错，仍是 `COMPLETED`；质量结论可以是 `FAIL`。

领取的核心 SQL 可以从下面开始。先用队列索引选候选，更新影响行数为 1 才执行；结果领取和批次开始状态在同一个短事务提交。Worker 超时预算覆盖 Python 执行、采集和判定；所有子调用各自有截止时间。

```sql
UPDATE eval_result
SET status = 'RUNNING', worker_token = :claimToken,
    started_at = UTC_TIMESTAMP(3), deadline_at = :deadlineUtc, phase = 'AGENT'
WHERE id = :resultId AND status = 'QUEUED';
```

结果表状态：`QUEUED → RUNNING → PASS / FAIL / ERROR / REVIEW`。`FAIL` 表示现有证据能确定没达到要求；`ERROR` 表示执行、采集或评分器故障让本次无法有效判断；`REVIEW` 表示有证据但机器无法可靠定结论。首版批次状态为 `QUEUED`、`RUNNING`、`COMPLETED`。未实现取消时，界面不提供取消按钮。

## 4. Python runner 怎么跑一条用例

Java 通过内部 HTTP 把 `runId`、`resultId`、用例版本、`mode`、执行截止时间、冻结的执行配置和固定用例内容交给 Python。这样只有 Java 后台读评测库，Python 不必再接一份数据库权限。Python 内部把 `input` 传给 Agent、`fixture` 交给工具层、`expected` 留给判定器；每次执行生成独立的会话和 Trace 关联。真实模式使用测试账号和明确的只读工具白名单，不使用生产账号。接口仅允许评测 Worker 的服务身份访问，关闭客户端对执行请求的自动重放。

```mermaid
sequenceDiagram
    participant W as Java Worker
    participant R as Python runner
    participant A as 现有 Agent
    participant T as 工具客户端
    participant L as Langfuse
    participant J as Judge
    W->>R: 执行一条用例：resultId、mode、用例快照
    R->>A: 调用一次，传入独立的会话与工具上下文
    loop 模型提出工具调用
        A->>T: 工具名与业务参数
        alt MOCK
            T-->>A: 匹配 fixture，返回固定结果
        else REAL_TEST
            T-->>A: 请求测试环境，返回实际结果
        end
        A-->>L: 上报本次调用与结果
    end
    A-->>R: 最终回答与 Trace ID
    R->>L: 限时读取并检查证据是否完整
    opt 规则通过，且用例要求语义评分
        R->>J: 问题、实际工具证据、参考回答、Rubric
        J-->>R: 结构化判定与依据
    end
    R-->>W: 状态、失败阶段、Trace、回答与判定明细
```

**Mock 位置：** 复用现有 Python 工具 HTTP 客户端的 `MockTransport`，工具函数仍执行入参校验、构造请求和解析响应。用例上可以写业务语言，runner 用每个工具的共用适配器把规则转换为 `HTTP 方法 + 路径 + 规范化业务参数` 的键，再建立内存 Map。比如模型先查 `A2` 再查 `A1`，照样各自命中；只有明确测试“第一次超时，第二次成功”才配置同一个键的按次响应。没有匹配项时记录实际请求和 `FIXTURE_MISS`，不回退真实接口：如果断言已经能证明实际传参错误，判 `FAIL`；仅能证明缺少 Mock 覆盖时，判 `ERROR`。真实工具调用的 Trace 和 Mock Trace 都在同一个工具执行边界记录。

同一条用例的数据例子：

```json
{
  "caseKey": "HOMEWORK_SCORE_001",
  "caseVersion": 1,
  "input": {"question": "我的 A2 作业得了多少分？", "studentId": "S1"},
  "fixture": {
    "mockCalls": [
      {"tool": "get_homework_detail", "args": {"homeworkId": "A2"}, "response": {"score": 86}}
    ]
  },
  "expected": {
    "requiredCalls": [{"tool": "get_homework_detail", "argsMatch": {"homeworkId": "A2"}}],
    "requiredFacts": {"score": 86},
    "referenceAnswer": "A2 作业得了 86 分。",
    "grader": "RULE_AND_JUDGE"
  }
}
```

这个例子是 Mock 用例。要对真实接口检查“86 分”，测试账号的 A2 必须预先布置成对应数据并在运行中保持稳定。如果测试数据会变化，真实联调只核对权限、结构和“回答是否忠实于本次实际工具结果”，不能硬断言历史分数。

**Trace 的用途：** 沿用现有埋点和部署版本的 Langfuse 接口，按执行标识收齐记录，区分模型提出的调用与实际发生的调用。处理异步上报、分页和多 Trace，统一转成 `toolName / args / output / source / outcome`。没有完整证据就标 `TRACE_INCOMPLETE`，不能当成模型漏调工具。标准化细节见[Trace 转换示例](29-Agent评测两表设计与Trace转换示例.md)。

**返回约定：** runner 能产出结构化结果时用 HTTP `200` 返回，即使用例判为 `FAIL`，Java 仍照常落库。没有成功取到协议结果（连接超时、非成功响应、无效字段或 `resultId` 不一致），由 Java 记为 `ERROR`。例如 A2 查对了、模型答错的返回可以是：

```json
{
  "resultId": 9101,
  "status": "FAIL",
  "phase": "JUDGE",
  "agentMs": 1510,
  "traceIds": ["example-trace-id"],
  "answer": "A2 作业得了 96 分。",
  "evidence": {
    "toolCalls": [
      {"toolName": "get_homework_detail", "args": {"homeworkId": "A2"}, "output": {"score": 86}, "source": "MOCK", "outcome": "OK"}
    ]
  },
  "rule": {"status": "PASS", "checks": ["required_call", "tool_output"]},
  "judge": {"status": "FAIL", "reason": "回答是 96，工具实际返回 86。"}
}
```

这个示例的规则只核对工具轨迹和出参，回答是否忠于工具由 Judge 检查。如果用例还配置了对最终回答的确定性规则，规则已经能确认答错时，直接记录 `FAIL`，跳过 Judge。普通业务错误也要和评测执行失败分开：如果用例特意模拟工具超时来检查 Agent 的提示，按预期提示可以判 `PASS`；整个评测请求超时才作为执行 `ERROR`。

## 5. 判定、统计和历史对比

| 层 | 检查什么 | 结果示例 |
| --- | --- | --- |
| 规则 | 必调和禁调工具、关键参数、必要先后、业务结果和确定性事实 | 必须查 A2，实际查了 A1 → `FAIL`。允许的等价调用显式配置，不要求完整调用列表一字不差。 |
| Judge | 开放式回答是否切题、结论是否有工具证据、是否遗漏关键内容 | 工具给 86，回答给 96 → `FAIL`。Judge 返回逐项结论和依据，闸门阈值先通过人工标注样本校准。 |
| 复核 | 核对新失败、边界样本，抽查机器判通过的样本 | 把复核人、结论、理由和时间写入 `review_json`，保留原机器结果。需要重评时创建可对照的新批次。 |

首版用 **`通过数 / 计划用例数`** 做整批通过率，状态未结束时只展示进度和当前分布。比如 180 条完成，171 通过、5 失败、3 执行错误、1 待复核，批次通过率是 95%；错误和待复核都单独展示，不从分母里去掉。这个例子是统计口径演示，与项目真实成绩无关。批次总耗时是 `finished_at - started_at`；单条 Agent 耗时和等 Trace、跑 Judge 的耗时分开看。

建议首版质量结论顺序：已确认必过项失败时 `FAIL`；其余情况只要有 `ERROR/REVIEW` 或缺结果，输出 `NEEDS_REVIEW`；结果有效后再检查有无受保护用例退步、是否满足事先配置的最低通过率。未配置门槛的探索批次记 `REPORT_ONLY`。出报告不等于自动发布。人工复核先用于定位和修正规则，首版不改写已结束批次的自动结论。

对比页按**同一个 `case_id`** 对齐，展示 `PASS → FAIL`、`FAIL → PASS` 及 `ERROR/REVIEW` 的变化；新增、删除、升级版本的用例单列。只有用例版本、运行模式、规则与 Judge 配置以及测试数据条件一致，才把差异当成回归信号；要比较的模型、Prompt 或代码版本本来就可以不同。

## 6. 页面、接口和开发顺序

| 后台页面 | 需要支持的操作 | 接口示例 |
| --- | --- | --- |
| 用例列表及详情 | 按标签筛选、看版本、导入 JSONL、发布新版本 | `GET /admin/eval/cases`、`POST /admin/eval/cases/import`、`POST /admin/eval/cases/{id}/publish` |
| 任务列表及详情 | 发起、看进度、开始结束时间、看配置和通过分布 | `POST /admin/eval/runs`、`GET /admin/eval/runs`、`GET /admin/eval/runs/{runId}` |
| 结果列表及详情 | 按状态或错误筛选、看实际与预期、看 Trace、记录复核 | `GET /admin/eval/runs/{runId}/results`、`GET /admin/eval/results/{id}`、`PUT /admin/eval/results/{id}/review` |
| 批次对比 | 选择基线，查看回归、修复、用例变化 | `GET /admin/eval/runs/{runId}/compare?baselineRunId=8000` |
| Python 内部执行 | 执行单次评测；管理端浏览器不直接调用 | `POST /internal/eval/execute` |

建议分三次交付，第一步就能验证完整链路：

1. **跑通最小闭环。** 三张表、后台导入 JSONL、创建批次、Java 定时领取、Python 跑一条 Mock 用例、结果详情。验收：A2 得 86 分的用例能看到问题、工具名、参数、结果以及最终回答；重复点击只创建一个批次。
2. **补齐判定和异常。** 接真实测试环境的只读工具、规则和豆包 Judge、Trace 归一化、超时补偿、批次汇总。验收：错查 A1、答成 96、Fixture 缺失、Langfuse 超时、Judge 回传非法格式都能定位到不同原因；Worker 重启后已完成结果不被覆盖，超时项会收尾，等待项仍可以继续被领取。
3. **用于日常回归。** 增加基线对比、人工复核、规则和 Rubric 版本管理。验收：一周后，即使外部 Trace 链接无法打开，仍可在后台基于保留的标准化证据比较两个批次；改过用例、混跑模式或 Judge 版本变化，页面明确标出比较口径不同。
