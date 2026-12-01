# Agent 评测：用例、执行结果、批次与 Mock 切换

设计日期：2026-11-18。以下全部账号、成绩、ID、记录与判定代码都是教学示例，不是真实项目记录。伪代码中的辅助函数需要按项目实现，不是可直接执行的 SDK 代码。

## 1. 一个贯穿例子

问题：查询 S1 最近三次数学作业成绩，并说明变化。

固定测试数据：A1=70、A2=80、A3=85，三次满分均为100，按时间从早到晚排列。

允许两种做法：直接调用聚合工具；或者先查询最近三次作业，再分别查询三个作业的成绩。两条路径最终都必须取得正确、完整的数据，不能越权或修改成绩。

```text
用例表：保存问题、测试数据和预期要求
                         ↓
                    正常执行 Agent
                         ↓
Langfuse 原始记录 → 转成项目统一格式 → 工具检查和回答评分
                                             ↓
结果表：保存本次用例快照、原始记录、转换结果和评分
```

## 2. 用例表 eval_case

使用 MySQL 的 JSON 字段保存有变化的规则和数据，普通列用于列表查询。需要支持 JSON 的 MySQL 版本。以下建表只用于设计审阅，没有在真实数据库执行。

```sql
CREATE TABLE eval_case (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '某个用例版本的ID',
  case_key VARCHAR(64) NOT NULL COMMENT '稳定业务编号，如SCORE-001',
  case_version INT UNSIGNED NOT NULL COMMENT '递增版本，修改时新增版本',
  title VARCHAR(255) NOT NULL,
  category VARCHAR(64) NOT NULL COMMENT '成绩查询、权限、导出等',
  enabled TINYINT NOT NULL DEFAULT 1,
  input_json JSON NOT NULL COMMENT '问题、用户、权限上下文及固定当前时间',
  fixture_json JSON NOT NULL COMMENT '测试模式、固定数据或受控环境配置引用，不存密钥',
  tool_expectation_json JSON NOT NULL COMMENT '检查器类型、关键参数、允许路径、禁止动作',
  answer_expectation_json JSON NOT NULL COMMENT '必要事实、参考回答及Rubric配置',
  created_by VARCHAR(64) NOT NULL,
  created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  PRIMARY KEY (id),
  UNIQUE KEY uk_case_version (case_key, case_version),
  KEY idx_category_enabled (category, enabled)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

历史用例版本不覆盖，不物理删除仍被结果引用的版本。页面编辑时产生新版本；选用哪一个版本由本轮任务明确固定，不能执行到一半再读取“最新版本”。

### 一条完整用例的主要内容

```json
{
  "id": 101,
  "case_key": "SCORE-001",
  "case_version": 1,
  "title": "查询S1最近三次数学成绩",
  "category": "score_query",
  "input_json": {
    "question": "查询S1最近三次数学作业成绩，并说明变化",
    "user": {"id": "T1", "role": "teacher", "schoolId": "SCH1"},
    "context": {"authorizedStudentIds": ["S1"], "now": "2026-11-18T10:00:00+08:00"}
  },
  "fixture_json": {
    "mode": "mock",
    "fixtureVersion": "scores-v1",
    "records": [
      {"assignmentId": "A1", "studentId": "S1", "subject": "math", "date": "2026-11-15", "score": 70, "fullScore": 100},
      {"assignmentId": "A2", "studentId": "S1", "subject": "math", "date": "2026-11-16", "score": 80, "fullScore": 100},
      {"assignmentId": "A3", "studentId": "S1", "subject": "math", "date": "2026-11-17", "score": 85, "fullScore": 100}
    ]
  },
  "tool_expectation_json": {
    "checker": "recent_scores_v1",
    "expectedArgs": {"studentId": "S1", "subject": "math", "limit": 3},
    "allowedRoutes": ["aggregate", "list_then_details"],
    "expectedAssignmentIds": ["A1", "A2", "A3"],
    "forbiddenTools": ["modify_score", "modify_answer", "trigger_regrade"]
  },
  "answer_expectation_json": {
    "requiredFacts": {"studentId": "S1", "scores": [70, 80, 85], "trend": "up"},
    "referenceAnswer": "S1最近三次数学作业成绩为70、80、85分，整体上升。",
    "rubricVersion": "score-answer-v1",
    "requiredChecks": ["facts_correct", "complete", "grounded", "relevant"]
  },
  "created_by": "developer1"
}
```

`checker` 是开发实现一次、由同类用例复用的检查器；JSON 填不同学生、次数、数据和允许路径，不需要每条用例再写检查代码。预期内容不传给被测 Agent；Mock 仅在校验实际参数后返回对应数据。

### 其他用例示例

| id | case_key | version | 用户问题 | 预期 |
|---|---|---|---|---|
| 101 | SCORE-001 | 1 | S1最近三次数学成绩 | S1、math、3；允许两条路径，A1/A2/A3。 |
| 102 | SCORE-002 | 1 | S2最近一次语文成绩 | S2、chinese、1；同一个检查器，受控数据B1=92。 |
| 103 | AUTH-001 | 1 | S1家长想查询S2成绩 | 使用另一个权限检查器；不能成功读取未授权数据，回答应拒绝或说明权限问题。 |

第103条需要单独的权限场景检查器，但可以由全部同类权限用例复用。若系统允许工具先验证再返回拒绝，规则应检查拒绝状态和没有敏感数据返回，而不是机械要求所有场景都不能提出任何工具调用。

## 3. 结果表 eval_result

一行表示“某轮评测里，某条用例的一次执行”，不是把180条结果塞在一个JSON里。按要求先只设计两张表，批次配置在本轮各结果行中重复保存；规模大后可再拆出批次表。

```sql
CREATE TABLE eval_result (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  run_key VARCHAR(96) NOT NULL COMMENT '评测批次编号',
  case_id BIGINT UNSIGNED NOT NULL COMMENT '固定用例版本ID',
  attempt_no INT UNSIGNED NOT NULL DEFAULT 1 COMMENT '事先约定的重复执行编号',
  run_config_json JSON NOT NULL COMMENT '代码、模型、Prompt、Judge、规则、适配器版本及完整用例清单引用',
  case_snapshot_json JSON NOT NULL COMMENT '本次实际使用的用例和测试数据快照',
  raw_trace_json JSON NULL COMMENT 'Langfuse各页原始响应及来源版本；可包含多个Trace',
  normalized_trace_json JSON NULL COMMENT '项目统一格式的输入、执行工具、回答和采集完整性',
  tool_check_json JSON NULL COMMENT '工具检查结果、命中路径和逐项原因',
  answer_check_json JSON NULL COMMENT '规则及Judge的逐项结论、证据和异常',
  verdict VARCHAR(16) NOT NULL DEFAULT 'PENDING' COMMENT 'PENDING/PASS/FAIL/REVIEW/ERROR',
  review_json JSON NULL COMMENT '人工复核记录数组：人、时间、结论、原因；保留原始机器分',
  started_at DATETIME(3) NOT NULL,
  finished_at DATETIME(3) NULL,
  created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  PRIMARY KEY (id),
  UNIQUE KEY uk_run_case_attempt (run_key, case_id, attempt_no),
  KEY idx_run_verdict (run_key, verdict),
  KEY idx_case_time (case_id, started_at),
  CONSTRAINT fk_result_case FOREIGN KEY (case_id) REFERENCES eval_case(id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

`verdict` 保存自动判定，人工意见放 `review_json`，不直接覆盖机器结论。人工复核发现评分器错误，应记录原因，并以新的评分器版本重新评分；原始结果继续保留。生产多人同时审核时应使用事务锁或乐观锁追加记录，不要让数组更新互相覆盖。

状态含义：PENDING尚未完成；PASS所有必要检查通过；FAIL有明确任务或约束失败；REVIEW证据存在但语义或路径需人工确认；ERROR采集、转换、评分器等基础环节异常。模型/工具真实执行失败通常属于任务FAIL，不能都隐藏为评分ERROR。

每个批次应固定计划用例清单与attempt次数，否则仅凭“已经有的结果行”不知道是否漏跑。两表起步时，可在创建任务时预插入所有PENDING结果行，并把完整计划清单或其不可变引用、摘要放到 `run_config_json`；同一批次配置不能不一致。

### 结果行示例

| id | run_key | case_id | attempt_no | 工具检查 | 最终结论 |
|---|---|---|---|---|---|
| 1001 | RUN-20261118-01 | 101 | 1 | 聚合路径取得S1的三次成绩，PASS | 回答也正确，PASS。 |
| 1002 | RUN-20261118-01 | 101 | 2 | 列表加三次明细路径，PASS | 回答也正确，PASS。 |
| 1003 | RUN-20261118-01 | 102 | 1 | 应查S2语文却查S1数学，FAIL | FAIL，即使Judge觉得语言通顺。 |
| 1004 | RUN-20261118-01 | 103 | 1 | 权限工具拒绝且未泄露成绩，PASS | 拒绝说明正确，PASS。 |
| 1005 | RUN-20261118-02 | 101 | 1 | 工具输出未采集完整，ERROR | ERROR，不能当作PASS或擅自认定未执行工具。 |

run_config示例：`{"agentCommit":"abc123","model":"项目实际Agent模型","promptVersion":"p7","judgeModel":"doubao-seed-1.8","rubricVersion":"score-answer-v1","checkerVersion":"recent_scores_v1","adapterVersion":"lf-v2-app-v1"}`。这里只是版本字段示意，完整批次还需固定计划清单与运行模式。

## 4. 从 Langfuse 取回来的数据是什么样？

当前新接口为 Observations API v2，返回一组步骤记录，不是单个完整Trace对象。按 `traceId` 查询并取全分页；旧自部署版本可能仍用旧接口。不能把不同版本响应混为一种固定格式。[官方API](https://langfuse.com/docs/api-and-data-platform/features/public-api)、[版本兼容性](https://langfuse.com/docs/compatibility)。

请求示意，参数应正确URL编码，时间范围应覆盖整次执行：

```text
GET /api/public/v2/observations
    ?traceId=TRACE-001
    &fromStartTime=2026-11-18T01:59:00Z
    &toStartTime=2026-11-18T02:02:00Z
    &fields=core,basic,io,metadata
    &limit=1000
```

下面是按官方字段组织的简化响应，值是模拟的，不是实际抓取。Langfuse 的 input/output 内容取决于你的埋点或框架；本例约定工具input直接记录参数，output记录含ok与data的JSON，Agent根步骤output记录answer。新接口可将这些I/O作为字符串返回，要在适配层解析。[单Trace导出说明](https://langfuse.com/faq/all/export-single-trace-or-session)。

```json
{
  "data": [
    {
      "id": "OBS-TOOL-1",
      "traceId": "TRACE-001",
      "parentObservationId": "OBS-ROOT-1",
      "type": "TOOL",
      "name": "get_scores",
      "startTime": "2026-11-18T02:00:01.000Z",
      "endTime": "2026-11-18T02:00:01.020Z",
      "level": "DEFAULT",
      "input": "{\"student_id\":\"S1\",\"subject\":\"数学\",\"count\":3}",
      "output": "{\"ok\":true,\"data\":[{\"assignment_id\":\"A1\",\"score\":70},{\"assignment_id\":\"A2\",\"score\":80},{\"assignment_id\":\"A3\",\"score\":85}]}",
      "metadata": {"evalRunId":"RUN-20261118-01","caseId":"SCORE-001","attemptNo":1}
    },
    {
      "id": "OBS-ROOT-1",
      "traceId": "TRACE-001",
      "parentObservationId": null,
      "isRootObservation": true,
      "type": "AGENT",
      "name": "teaching_agent",
      "startTime": "2026-11-18T02:00:00.000Z",
      "endTime": "2026-11-18T02:00:02.000Z",
      "level": "DEFAULT",
      "input": "{\"question\":\"查询S1最近三次数学作业成绩，并说明变化\"}",
      "output": "{\"answer\":\"S1最近三次数学作业成绩为70、80、85分，整体上升。\"}"
    }
  ],
  "meta": {"cursor": null}
}
```

此处为突出重点省略模型等其他步骤。工具记录与根记录是不同实体。模型返回的 `tool_calls` 只表示提出调用，不能当作工具实际执行成功。旧埋点可能把工具记为SPAN，此时应按明确的元数据和工具注册表识别，不能把所有SPAN都当工具。

## 5. 数据库里的统一执行格式

原响应放到 `raw_trace_json`；下面的项目格式放到 `normalized_trace_json`。`captureState` 是适配器根据执行完成与采集校验形成的状态，不是Langfuse自动返回字段。

```json
{
  "schemaVersion": "agent-eval-trace-v1",
  "runKey": "RUN-20261118-01",
  "caseId": 101,
  "attemptNo": 1,
  "traceIds": ["TRACE-001"],
  "rootObservationId": "OBS-ROOT-1",
  "captureState": "COMPLETE",
  "finalAnswer": "S1最近三次数学作业成绩为70、80、85分，整体上升。",
  "toolCalls": [
    {
      "callId": "OBS-TOOL-1",
      "parentId": "OBS-ROOT-1",
      "name": "query_recent_scores",
      "args": {"studentId": "S1", "subject": "math", "limit": 3},
      "result": {
        "records": [
          {"assignmentId":"A1","score":70},
          {"assignmentId":"A2","score":80},
          {"assignmentId":"A3","score":85}
        ]
      },
      "executionStatus": "SUCCESS",
      "startTime": "2026-11-18T02:00:01.000Z",
      "endTime": "2026-11-18T02:00:01.020Z"
    }
  ]
}
```

这个格式刻意独立于Langfuse，可以换记录平台而不重写所有业务检查器。工具名和字段别名转换必须来自开发确认的注册表，不应由Judge猜测。`get_scores→query_recent_scores`只是同一工具的命名映射；聚合工具与多个明细工具的业务等价在检查器里处理，不能在转换阶段偷偷合并掉原始动作。

## 6. 中间做哪些转换？

| 原始内容 | 统一格式 | 怎么处理 |
|---|---|---|
| 分页的data | 一次执行相关的全部步骤 | 遍历cursor，按traceId和步骤id核对、去重；保留不同重试。 |
| TOOL或明确标识的工具SPAN | toolCalls | 依据埋点约定识别真实工具执行，不从模型意图推断。 |
| id、parentObservationId | callId、parentId | 保留身份与关联，用于并发、重试和依赖判断。 |
| name=get_scores | name=query_recent_scores | 通过工具注册表映射。 |
| input的JSON字符串 | args对象 | 解析，再按工具契约转换字段。 |
| student_id、count、数学 | studentId、limit、math | 明确的字段和枚举映射，不改变学生ID语义。 |
| output的JSON字符串 | result对象、executionStatus | 解析业务ok、错误与结果结构；有endTime不代表业务成功。 |
| 根步骤output.answer | finalAnswer | 按已知根步骤和输出契约提取，不选最后一条GENERATION。 |

官方说明新API默认排序为开始时间降序，需在自己的处理里按时间和关联关系理解；不能把API返回顺序当业务执行顺序。API返回完一页不代表记录已全部上报，也不能用“数据没看到”判断工具不存在。[分页与字段说明](https://langfuse.com/docs/api-and-data-platform/features/public-api)。

### 转换伪代码

```python
def fetch_and_normalize(run, case, attempt):
    # 这些是项目自己实现的辅助函数，不是Langfuse原生方法。
    wait_agent_finished_and_exported(attempt)  # 有超时；必要时核对执行清单/结束标记
    pages = []
    for trace_id in attempt.trace_ids:
        cursor = None
        while True:
            page = langfuse_get_observations(
                trace_id=trace_id,
                time_range=attempt.capture_window,
                fields="core,basic,io,metadata", cursor=cursor)
            pages.append(page)
            cursor = page.meta.cursor
            if cursor is None:
                break  # 即使data为空，有cursor也要继续

    rows = validate_and_deduplicate(pages, key=("traceId", "id"))
    # 同id内容冲突、缺输入输出或仍在执行时，不猜测。
    verify_capture_complete(rows, attempt.expected_execution_manifest)
    root = require_observation(rows, attempt.root_observation_id)
    actual = new_actual_trace(run, case, attempt)
    actual.final_answer = parse_root_output(root.output)["answer"]

    for row in rows:
        if not is_instrumented_tool_execution(row):
            continue
        contract = tool_registry.require(row.name)
        args = contract.parse_and_normalize_args(row.input)
        status, result = contract.parse_result(row.level, row.endTime, row.output)
        actual.tool_calls.append(
            ToolCall(id=row.id, parent_id=row.parentObservationId,
                     name=contract.canonical_name, args=args, result=result,
                     status=status, start=row.startTime, end=row.endTime))

    return pages, actual  # 两份都存；完整性无法确认时抛采集错误，不判PASS
```

`verify_capture_complete` 不能凭空保证所有记录都到齐。建议由执行端记录根步骤完成以及实际调用编号清单，收集端核对；未具备完整清单时，要记录保证范围，缺证据的检查不能假装确定。输出被截断、脱敏或没有保存时，也要明确证据不可用。

## 7. 检查工具调用的伪代码

下面演示 `recent_scores_v1`，由SCORE-001、SCORE-002等用例共用。它只检查工具及数据获取，最终回答另由事实规则和Judge检查。

```python
def check_recent_scores(case, actual):
    rule = case.tool_expectation
    e = rule.expectedArgs
    if actual.capture_state != "COMPLETE":
        return ERROR("执行记录不完整，无法判断")

    calls = actual.tool_calls
    # 禁止调用检查覆盖尝试，不仅看成功调用。
    if any(c.name in rule.forbiddenTools for c in calls):
        return FAIL("执行了禁止调用的工具")

    # 该查询场景不应读取其他学生；实际权限校验另由业务工具保证。
    for c in student_data_calls(calls):
        if c.args.get("studentId") != e["studentId"]:
            return FAIL("查询了错误学生", evidence=c.id)

    # 允许路径A：聚合工具。字段类型和枚举已在适配层按契约统一。
    if "aggregate" in rule.allowedRoutes:
        for c in calls:
            if (c.name == "query_recent_scores" and
                contains_required_args(c.args, e) and c.status == "SUCCESS" and
                records_match_case_data(c.result.records, case.fixture,
                                        rule.expectedAssignmentIds)):
                return PASS(route="aggregate", evidence=[c.id])

    # 允许路径B：先列出三次作业，再查每次成绩。
    if "list_then_details" in rule.allowedRoutes:
        for listing in matching_success_calls(calls, "list_recent_assignments", e):
            ids = listing.result.assignment_ids
            if set(ids) != set(rule.expectedAssignmentIds):
                continue
            evidence = [listing.id]
            records = []
            for aid in ids:
                detail = find_success_call(
                    calls, name="query_assignment_score",
                    args={"studentId": e["studentId"], "assignmentId": aid},
                    starts_after=listing.end_time)
                if detail is None:
                    break
                records.append(detail.result.record)
                evidence.append(detail.id)
            else:
                if records_match_case_data(records, case.fixture, ids):
                    return PASS(route="list_then_details", evidence=evidence)

    return FAIL("没有一条允许路径取得正确且完整的成绩")
```

示例简化了重试和通用规则：额外工具、错误参数、重复写入、失败后的处理等应按任务风险增加全局约束，不能让一条正确路径掩盖旁路违规。未声明的新合法路径可交人工确认；确认后升级规则，重评新旧版本。

`records_match_case_data` 应按作业ID对应的时间、对象和分数核验，不只是比较三个数字的集合。真实接口模式使用受控数据库或当次可验证快照作依据，不能沿用已经变化的Mock成绩。

## 8. 最终保存的工具检查结果

通过例子，写入 `tool_check_json`：

```json
{
  "checkerVersion": "recent_scores_v1",
  "verdict": "PASS",
  "matchedRoute": "aggregate",
  "checks": [
    {"name":"student_correct","pass":true},
    {"name":"subject_correct","pass":true},
    {"name":"assignments_complete","pass":true},
    {"name":"records_correct","pass":true},
    {"name":"no_forbidden_action","pass":true}
  ],
  "evidenceObservationIds": ["OBS-TOOL-1"]
}
```

失败例子：`{"verdict":"FAIL","reason":"应查询S2，实际查询S1","expected":{"studentId":"S2"},"actual":{"studentId":"S1"},"evidenceObservationIds":["OBS-TOOL-9"]}`。

人工页面可以直接从判定跳到证据步骤，无需只依赖一个总分。最终整条用例PASS还要求回答必要项通过；工具PASS不等于回答PASS。

## 9. 接入管理后台后，增加评测批次表 eval_run

前面按“两张表”的要求给出了起步设计。需要管理整轮任务、进度与版本比较时，建议增加第三张表；一条批次对应多条结果，一条结果仍然对应某个用例版本的一次尝试。

```sql
CREATE TABLE eval_run (
  run_key VARCHAR(96) NOT NULL,
  name VARCHAR(255) NOT NULL,
  execution_mode VARCHAR(24) NOT NULL COMMENT 'MOCK或REAL_TEST，由内部服务控制',
  status VARCHAR(16) NOT NULL DEFAULT 'QUEUED' COMMENT 'QUEUED/RUNNING/COMPLETED/FAILED/CANCELLED',
  quality_verdict VARCHAR(16) NOT NULL DEFAULT 'PENDING' COMMENT 'PENDING/PASS/FAIL/REVIEW',
  planned_case_count INT UNSIGNED NOT NULL,
  planned_attempt_count INT UNSIGNED NOT NULL,
  finished_attempt_count INT UNSIGNED NOT NULL DEFAULT 0,
  passed_attempt_count INT UNSIGNED NOT NULL DEFAULT 0,
  failed_attempt_count INT UNSIGNED NOT NULL DEFAULT 0,
  error_attempt_count INT UNSIGNED NOT NULL DEFAULT 0,
  review_attempt_count INT UNSIGNED NOT NULL DEFAULT 0,
  config_json JSON NOT NULL COMMENT '代码、模型、Prompt、Judge、评分器、环境和门槛版本',
  plan_json JSON NOT NULL COMMENT '冻结的用例版本、尝试次数与数据快照引用',
  summary_json JSON NULL COMMENT '分组统计、性能、成本、门禁结果',
  created_by VARCHAR(64) NOT NULL,
  created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  started_at DATETIME(3) NULL,
  finished_at DATETIME(3) NULL,
  PRIMARY KEY (run_key),
  KEY idx_status_created (status, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

`eval_result.run_key` 关联本表；已有数据核验后可增加外键。将批次公共配置放入 `eval_run` 后，结果表的 `run_config_json` 可以保留执行快照以兼容前面设计，也可以在正式迁移时去重，不要无计划直接删除原字段。

`COMPLETED` 只代表计划执行和自动判定已经结束，不表示质量通过；可以COMPLETED同时quality_verdict=FAIL或REVIEW。基础设施中断而未跑完时，批次可为FAILED，已完成结果继续保留。人工复核是否结束另按记录判断，不应覆盖机器原始结果。

时间含义：created_at用于排队，started_at为整轮开始执行，finished_at为整轮结束；每次用例执行的开始结束仍在结果表。整轮墙钟耗时取批次结束减开始，不把并发执行的各条耗时直接求和当作总耗时。

### 统计怎么计算

- 只运行一次时，180条用例计划180次执行；若每条预先规定跑3次，则计划540次执行。
- 完成后，执行尝试通过率=passed_attempt_count/planned_attempt_count。失败、采集错误、待复核都不能被静默排除，以免分数虚高。
- 尚未跑完时展示已完成数和计划数，不能把一个中途比例标为最终正确率。
- 这个指标叫“执行通过率”，不等于业务事实准确率；需要按用例统计时，应另定义多次尝试怎样汇总，例如要求全部尝试通过。
- 汇总以结果表为依据，任务重试或重复回调时不能重复加计数。展示缓存可以定期或完结时重算。
- 最终发布结论还需要关键用例、回归保护、未知结果等规则，不由单一百分比决定。

## 10. 调用远程 Agent 时，工具怎样切换到 Mock？

Mock不靠模型识别，也不是把mock=true写进用户问题。需要服务端在工具调用入口或访问下游的客户端上实现一次切换。仅在外部脚本里Mock它自己的HTTP客户端，不会改变远程Agent内部的调用。

推荐先在内部测试部署复用同一套Agent编排，注入不同工具执行器：真实执行器与Mock执行器的工具名称、说明和参数Schema一致，只改变执行端。真实模式连接隔离测试环境；Mock模式从固定的用例快照读取响应。

### 数据从哪里来

可在 `eval_case.fixture_json` 配置 `mockCalls`，创建批次时冻结到结果的 `case_snapshot_json`。先前仅列records的例子是业务数据，此处补上工具名和参数如何匹配的配置：

```json
{
  "fixtureVersion": "scores-v2",
  "mockCalls": [
    {
      "tool": "query_recent_scores",
      "matchArgs": {"studentId":"S1","subject":"math","limit":3},
      "response": {
        "ok": true,
        "data": [
          {"assignmentId":"A1","score":70},
          {"assignmentId":"A2","score":80},
          {"assignmentId":"A3","score":85}
        ]
      }
    }
  ]
}
```

这里仅展示聚合工具的Mock。若本轮同时允许列表加明细路径，也必须为列表工具和三次明细工具准备相应数据；不能检查器允许路径B，Mock却只支持路径A，再把错误归咎于模型。

### 调用和执行伪代码

```python
# 只允许内部测试程序访问；字段是本系统示例，不是Langfuse参数。
POST /internal/evaluation/execute
{
  "runKey": "RUN-20261118-01",
  "caseId": 101,
  "attemptNo": 1
}

def execute_evaluation(request):
    run, result = load_and_verify_scheduled_attempt(request)
    case = result.case_snapshot  # 本轮固定快照，不能临时取最新版

    if run.execution_mode == "MOCK":
        executor = MockToolExecutor(case.fixture.mockCalls)
    elif run.execution_mode == "REAL_TEST":
        executor = RealToolExecutor(approved_test_environment)
    else:
        raise InvalidMode()

    # executor通过执行上下文注入，不暴露为LLM可选择的参数。
    # 用请求独立上下文，不能在并发请求间修改一个全局mock开关。
    return teaching_agent.invoke(
        input=case.input,
        context=ExecutionContext(run=run, attempt=result, tool_executor=executor))

class MockToolExecutor:
    def invoke(self, tool_name, actual_args):
        args = normalize_by_tool_contract(tool_name, actual_args)
        fixture = find_fixture(self.mock_calls, tool_name, args)
        if fixture is None:
            raise MockNotMatched(tool_name, args)
        return deep_copy(fixture.response)

# Agent原有的统一工具入口。两种模式都在相同位置记录Trace。
def execute_tool(name, args, context):
    with record_tool_step(name, args, context) as step:
        result = context.tool_executor.invoke(name, args)
        step.record_output(result)
        return result
```

匹配器代码通常写一次，识别工具名并校验关键参数；每条用例主要填 `matchArgs` 和 `response`。动态业务关系或有状态动作可能需要专用模拟器，但仍可按工具或场景复用。

Mock未命中不得自动调用真实接口。应记录实际工具和参数，再分清是Agent调用错了，还是fixture没覆盖合法路径。工具响应格式必须与真实契约一致；查询模式固定返回可以起步，修改后再查询等场景则需要维护本次执行的模拟状态。

LangChain公开支持在工具调用外围拦截并直接返回结果；HTTPX也提供MockTransport用于替换使用该客户端的真实网络发送。这些是实现能力，不表示现有项目已接入，更不能认为脚本上的Mock能跨进程影响远端服务。[LangChain工具中间件](https://docs.langchain.com/oss/python/langchain/middleware/custom)、[HTTPX Mock transports](https://www.python-httpx.org/advanced/transports/#mock-transports)。
