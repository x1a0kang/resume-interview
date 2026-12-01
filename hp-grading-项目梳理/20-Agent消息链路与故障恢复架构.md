# 20｜慧批 Agent 架构文档

> 项目状态：慧批多角色 Agent 已上线，并向 100 多所学校开放。本文是该已上线项目的架构与数据库设计整理；本次讨论中仍待确定的字段和实现细节保留为待确认项，不因项目上线而推定这些细节均已实现。
> 最后整理：2026-11-06。
> 本文聚焦已上线项目的对话链路、业务保存、断线重连、Worker 恢复、评测方案、教案生成 Workflow 和长期偏好记忆。`05` 与旧架构基线中 Java 直接消费 Python HTTP 模型流的描述属于此前方案，未自动改写那些文档。
> 图中的状态和事件名称用于解释流程，具体字段、接口路径及事务实现尚未全部确定。

## 1. 已确认的决定

| 范围 | 决定 |
| --- | --- |
| 对外入口 | 前端只访问 Java；前端与 Java 之间使用 SSE 接收输出 |
| 任务提交 | Java 将生成任务投递到 RabbitMQ；Python Worker 消费 |
| 助手选择 | 不设置 agent_key；根据可信登录身份的 user_role 选择对应 Agent 配置 |
| LangGraph 标识 | conversationId 对应 thread_id；turnId 作为 run_id 传入 LangGraph 调用配置，参考 Aegra；恢复时校验 checkpoint 归属 |
| RabbitMQ 发送失败 | Java 捕获发送报错并最多重试 3 次；多次失败后回滚本次数据库操作，向前端返回失败 |
| 发送可靠性限制 | 尚未实现 Java 宕机导致消息未发送的补偿；Outbox 作为面试中可说明的后续优化方案 |
| 输出传输 | Python 将输出事件写入 Redis Stream；Java 读取并通过 SSE 转发 |
| Stream 范围 | 按 turn 区分输出，key 关联 conversationId、turnId；回答保存完成后保留 24 小时，执行期间不能提前失效 |
| 内容检查 | Python 边生成边检查，以中文标点分割并缓存文本；链接删除后放行。命中涉黄或涉政规则，或检查代码报错时，停止当前回答并返回相同的固定话术；已发送内容不撤回，历史记录仅保存固定话术 |
| 业务读写 | Python 查询或修改任务表、历史表均走 Java 内部接口，不直接访问业务表 |
| Agent 状态 | Python 使用 LangChain create_agent / LangGraph 和持久化 PostgreSQL checkpointer；教案生成使用显式节点与条件边编排的 LangGraph Workflow |
| 短期记忆 | 同一会话的 state、近期问答与累计滚动摘要；使用 SummarizationMiddleware 压缩，checkpointer 持久化 |
| 超大工具结果预案 | 统一在 Python 工具结果处理层检查大小，依次精简、按类型摘要或引导分批查询，处理后复核预算；用于异常超大返回的防御性处理，详见第 19 节 |
| 长期偏好记忆 | 每 10 分钟筛选空闲会话；按会话游标通过 Java 读取新增业务消息，附带少量前文，由 LangMem 结合旧偏好提取归并；Python 经 MongoDBStore 保存，每轮提问加载偏好 |
| 教案生成 | 模型路由进入固定 Workflow，查询作业及知识库、生成大纲、分章节生成并检查；interrupt 批准后使用 Pandoc 生成 Word 并上传 OSS |
| 教案图片 | 图片来自实际引用的 RAG 片段；保留片段与图片引用关系，导出时下载对应 OSS 图片并嵌入 Word，不将全部检索图片无差别插入 |
| 人工交互 | 已上线 Human-in-the-loop；指定工具审批使用 HumanInTheLoopMiddleware，模型主动追问使用通用 ask_user 工具内的 interrupt；等待回复不设超时 |
| 普通 API 故障 | Java Pod 重启后，前端可连接其他 Pod，继续读取同一轮输出；不重新提交生成任务 |
| 前端超时 | 连续 60 秒未收到有效输出或状态事件触发超时；这是无事件超时，不是整轮最大时长 |
| 前端重试 | 自动重连一次；第二次也超时后关闭连接，显示“系统繁忙请稍后重试” |
| 模型等待时的提示 | 不额外发送状态事件；模型可能等待超过 60 秒，前端允许因此提示繁忙，Python 后台继续执行 |
| 提示与任务关系 | 该繁忙提示只存在于页面，不作为助手历史保存，不改变后台任务状态 |
| 后台继续 | 前端离线或停止重连，不主动取消 Python 任务；后台按自身执行与超时规则继续 |
| 再次进入 | 已完成则展示完整历史；等待确认时恢复确认卡片；执行中则根据前端内容和游标续读或从头重放 Stream |
| 会话并发 | 同一会话上一轮未结束前，不接受新问题；由 Java 服务端保证 |
| Agent 运行限制 | 未设置整轮任务最长时间；Agent 最大轮数 20，每次工具调用和模型调用分别设置超时，模型接口超时 5 分钟 |
| Python 宕机恢复 | 使用 RabbitMQ 手动 ACK；连接关闭后未确认任务重新投递，不为此额外维护数据库租约心跳和 Reaper |
| 发布停机 | Java 配置 Spring Boot 优雅停机，关闭阶段等待时间为 20 秒；Python 未接入 LangGraph drain，依靠 RabbitMQ 重投和 checkpoint 恢复 |
| 故障范围约定 | 所有 Worker 部署在同一网络环境；本次不将单个 Worker 与 RabbitMQ 单独断联、或 ACK 等待过长触发重投作为讨论场景 |
| Agent 恢复 | 新 Worker 优先从当前 turn 对应的 checkpoint 恢复；完整回答已持久化时直接补业务保存，不重新生成 |
| 回答重新生成 | 若恢复需要重新生成尚未完成的回答，发送 restart；文案为“刚才的回答中断了，我重新整理一下。” |
| restart 展示 | 保留本轮先前已展示的半截内容，接着展示提示和新回答；不清空之前轮次 |
| 业务历史 | 保存用户问题、人工确认问题及用户回复、最终有效回答；不保存旧的中断半截和 restart 提示 |
| 评测方案 | 已上线；Python 独立目录运行真实模型与 MockTransport 工具评测，轨迹从 Langfuse 查询，规则判定通过/失败，每例执行一次；关键链路及故障单独测试 |

RabbitMQ 重新投递只提供再次执行机会，不自动决定 LangGraph 的恢复调用，也不自动恢复前端文本。正常完成路径中，应在业务结果可靠保存之后 ACK；完成保存失败不能当作成功。

## 2. 总体架构图

```mermaid
flowchart LR
    FE["前端<br/>提交问题 / 查询历史 / SSE 重连"]

    subgraph JAVA["Java 服务集群：任意健康 Pod"]
        API["对外 API<br/>身份、会话归属、单会话并发控制"]
        SSE["SSE 转发<br/>按事件 ID 续读 / 从头重放"]
        INTERNAL["内部业务接口<br/>任务状态更新 / 最终回答保存"]
    end

    DB[("业务数据库<br/>会话、任务、用户问题、最终回答")]
    MQ[("RabbitMQ<br/>任务队列 / 手动 ACK")]

    subgraph PY["Python Worker 集群"]
        WORKER["消费任务 / 执行与恢复<br/>LangChain create_agent + LangGraph"]
        CHECK["按中文标点缓冲<br/>Python 内容检查"]
    end

    MODEL["大模型 / 受控业务工具"]
    CP[("PostgreSQL checkpoint<br/>messages、工具结果、执行状态")]
    MEMORY[("MongoDB Store<br/>跨会话教师 / 学生偏好")]
    STREAM[("Redis Stream<br/>每 turn 的输出事件 / 短期回放")]

    FE -->|"提交问题 / 查询"| API
    API -->|"保存问题、创建任务 / 查询历史"| DB
    API -->|"投递生成任务"| MQ
    MQ -->|"投递 / 故障后重新投递"| WORKER
    WORKER -->|"可靠完成后 ACK"| MQ
    WORKER <-->|"模型调用 / 工具执行"| MODEL
    WORKER <-->|"保存 / 恢复状态"| CP
    WORKER <-->|"Python 直接读取偏好 / 提交归并结果"| MEMORY
    WORKER -->|"待检查的文本"| CHECK
    CHECK -->|"检查通过或删除链接后发布"| STREAM
    CHECK -->|"命中拦截或检查出错：停止并返回固定话术"| STREAM
    WORKER -->|"发布 restart 等控制事件"| STREAM
    STREAM -->|"独立读取，不因读取删除"| SSE
    FE -->|"建立 SSE / 携带游标重连"| SSE
    SSE -->|"文本 / restart / 完成或失败事件"| FE
    WORKER -->|"状态通知 / 提交最终回答"| INTERNAL
    INTERNAL -->|"事务与幂等校验后写入"| DB
    CHECK -.->|"最终可见回答更新到 Agent state"| CP
```

内容检查在 Python：按中文标点分割并缓存文本，检查通过或删除链接后写入 Stream；命中涉黄或涉政规则、或检查代码报错时，停止当前回答并返回相同固定话术。已发送内容不撤回；这两种终止情形业务历史仅保存固定话术，Agent state 按实际最终处理结果更新。图中虚线表示状态更新的逻辑关系，不表示绕过 LangGraph 直接修改 checkpoint 表。

Python 对业务任务与历史的查询、修改均通过 Java 接口；内部任务读取可以与“开始执行”登记合并，具体接口形态仍需设计。

## 3. 一轮正常对话流程

```mermaid
sequenceDiagram
    autonumber
    participant F as 前端
    participant J as Java
    participant D as 业务数据库
    participant Q as RabbitMQ
    participant P as Python Worker
    participant C as PostgreSQL checkpoint
    participant M as 模型与工具
    participant R as Redis Stream

    F->>J: 提交问题，携带请求幂等标识
    J->>D: 校验会话无未结束任务，保存问题并创建 turn
    J->>Q: 发送任务；捕获报错并最多重试 3 次
    Note over J,D: 多次发送报错时回滚本次数据库操作，接口返回失败
    J-->>F: 返回 conversationId、turnId
    F->>J: 建立该 turn 的 SSE
    Q->>P: 投递任务，暂不 ACK
    P->>J: 登记开始执行，确认任务仍可处理
    J->>D: 更新执行状态
    J-->>P: 任务处理结果和必要关联信息
    P->>C: 读取当前 thread 状态
    loop Agent 的模型与工具执行
        P->>M: 调用模型或工具
        M-->>P: 返回结果或流式片段
        P->>C: 在相应执行边界持久化状态
        Note over P: 按中文标点缓冲；检查通过或删除链接后放行
        P->>R: 写入检查后的用户可见输出事件
        R-->>J: Java 读取新增事件
        J-->>F: SSE 转发
    end
    Note over P,C: 正常完成后将处理结果写回 Agent state；拦截或检查报错分支见下文
    P->>J: 提交本轮最终有效完整回答
    J->>D: 同一事务保存回答并将任务标记为已完成
    J-->>P: 返回已可靠保存
    P->>R: 写入完成事件
    P->>Q: ACK
    R-->>J: 读取完成事件
    J-->>F: 发送完成事件并结束 SSE
```

上图是正常完成路径。若内容检查尚未完成，即使模型已经返回或 checkpoint 里存在模型消息，也不能把该消息直接视为可发布、可保存的最终业务结果。checkpoint 的模型生成完成与内容处理完成必须能区分。

## 4. Java 故障、自动重连与再次进入

```mermaid
flowchart TD
    A["Java Pod1 故障或链路中断"] --> B["前端检测断线<br/>或连续 60 秒无事件"]
    A --> P["Python 继续执行并写 Stream<br/>不因 SSE 断开而取消"]
    B --> C["关闭旧连接<br/>自动重连一次，复用原 turnId 和最后已处理事件 ID"]
    C --> D{"第二次连接是否恢复并持续收到事件？"}
    D -->|"是"| E["Java Pod2 从游标之后续读<br/>前端按事件 ID 去重并追加"]
    D -->|"仍连续 60 秒无事件"| F["关闭连接，停止自动重试<br/>显示：系统繁忙请稍后重试"]
    F --> G["提示不保存为助手历史<br/>不修改任务状态，不取消后台任务"]

    H["用户再次进入会话"] --> I["Java 查询本轮任务与历史"]
    I --> K{"任务状态"}
    K -->|"已完成"| L["展示数据库中的完整最终回答"]
    K -->|"等待人工确认"| V["展示历史消息及待确认卡片"]
    K -->|"排队或执行中"| N["有本轮内容及对应游标则续读<br/>否则从 Stream 起点重放，再接收新事件"]
    K -->|"失败或后端超时"| O["展示真实任务状态<br/>不自动再次提交生成任务"]
    N --> S{"Stream 暂时没有内容？"}
    S -->|"尚未开始输出"| T["显示排队或生成状态，继续等待"]
    S -->|"已有内容"| U["按顺序处理文本和 restart<br/>不盲目拼接整个 Stream 为最终历史"]
```

自动重连或再次进入页面时，若前端保留了本轮已展示内容及其对应的最后处理事件 ID，则从该 ID 之后续读并追加；否则从 Stream 起点重放，重建本轮展示。不能只保留游标而丢失对应内容。若读取等待时业务库已显示完成，即使漏收了完成事件，也可返回最终快照并结束；前端收到快照应替换当前最终回答区域，不重复追加。

## 5. Python Worker 故障恢复流程

```mermaid
flowchart TD
    A["Worker1 重启或进程退出"] --> B["RabbitMQ 检测到原连接或 channel 关闭"]
    B --> C["未 ACK 的任务重新投递给 Worker2"]
    C --> D["通过 Java 接口确认当前任务状态<br/>检查当前 turn 对应的 checkpoint"]
    D --> E{"业务结果已经保存？"}
    E -->|"是"| F["不再调用模型<br/>必要时补完成通知，ACK"]
    E -->|"否"| G{"checkpoint 已有本轮完整最终回答？"}
    G -->|"是"| H["完成必要的内容处理<br/>通过 Java 补保存并返回最终快照"]
    G -->|"否"| I{"本轮输入已进入 checkpoint？"}
    I -->|"否"| J["首次启动本轮 Agent"]
    I -->|"是"| K["恢复已保存的执行进度<br/>中断步骤可能重新执行"]
    K --> L{"需要重新生成已部分展示的回答？"}
    L -->|"是"| M["获得新的输出版本<br/>同一 turn Stream 写入 restart"]
    M --> N["前端保留旧半截<br/>显示：刚才的回答中断了，我重新整理一下。"]
    N --> O["输出新版本回答<br/>旧版本迟到结果不得生效"]
    L -->|"否"| O
    J --> O
    O --> P["通过 Java 保存最终有效回答<br/>旧半截与 restart 提示不进入业务历史"]
    H --> Q["业务保存成功后发布完成事件，ACK"]
    P --> Q
```

只有模型调用尚未完成并需要重做时，才使用 restart。checkpoint 不等于每个 token 的保存点，也不会自动将旧的 Redis 半截内容合并进新最终回答。业务库记录已完成时直接 ACK；Agent 已完成但业务保存尚未成功时，补保存而非重跑模型。

## 6. 输出与保存的边界

- restart 必须进入可重放事件流，不能只向在线 Java 或前端发一次通知。
- 保留旧半截是当次页面的临时展示策略；用户退出再进入后，只看到最终完整回答是已接受的展示差异。
- 最终历史从本轮最终有效 Agent 结果提取，经一致的内容处理后由 Java 保存；不拼接所有版本的 Stream 文本。
- 命中涉黄/涉政规则或检查代码报错时，停止当前回答、返回相同固定话术，已发送内容不撤回，业务历史只保存固定话术。这是用户确认的例外，意味着本次在线显示内容与之后打开的历史可能不同；固定话术具体文案仍待确认。
- checkpoint 保存 state；更新 state 后可以保存处理后的版本。早期 checkpoint 可能仍保留处理前版本，不等于历史快照被擦除。
- Python 接管后不一定要重新生成：应检查本轮 checkpoint、最终回答和业务完成状态。
- RabbitMQ 的重新投递意味着可能再次消费同一 turn，不提供外部工具、Stream 发布或业务保存恰好一次的保证。

## 7. 尚需确定的实现细节

| 项目 | 当前边界 |
| --- | --- |
| 内容检查实现细节 | 已确认 Python 按中文标点分割检查、删除链接；命中涉黄或涉政规则，或检查代码报错时，停止回答、保留已发送内容、返回相同固定话术，历史仅保存固定话术。固定话术原文、末尾不足一段及长时间无标点的处理需进一步确认 |
| Python 业务读取 | 已确认通过 Java；是否与开始执行登记合并为一个接口属于接口设计 |
| checkpoint 与业务 turn 关联 | 已确认 conversationId 对应 thread_id、turnId 作为 run_id 传入配置；读取 checkpoint metadata 的实际行为需按锁定版本验证，不能看到任意末尾助手消息就补保存 |
| 执行版本及旧结果拦截 | generationVersion/attemptId 为建议实现，字段、原子更新、Redis 写入校验和幂等策略待定 |
| 数据库与 RabbitMQ 投递一致性 | 现有处理为捕获发送报错、重试并在多次失败时回滚；Java 宕机导致消息未发送的补偿尚未实现，Outbox 为后续优化方案 |
| Stream 保留策略 | 已确认最终结果保存后保留 24 小时；执行期间不得提前失效，Redis 持久化和裁剪细节需实现 |
| 任务状态命名 | 库表以本节已定稿结构为准；错误码和接口协议属于具体实现细节 |
| 后端限制和失败重试 | 不设置整轮最长时间；Agent 最大轮数 20，工具和模型单次调用有超时，模型超时 5 分钟。工具和模型按第 11 节的分类处理；单次调用的具体重试次数、退避和耗尽后的细节仍待确定 |
| 前端超时与模型等待 | 已确认模型等待时不额外发送状态事件；即使模型尚在正常等待，前端也可能提示繁忙，后台继续执行 |
| 旧执行结果防护 | 本项目不将单个 Worker 单独断联、ACK 超时重投作为讨论场景；仍按 turn、attempt 和输出版本处理消息重投、完成接口重试及迟到结果 |

本文不将以上待定项表述成已经实现的能力，也不因单纯的 Java SSE 重连触发后台生成任务重投。

---

## 8. 数据库表与读写职责

> 已确认：业务历史采用一条消息一行；用户问题和助手最终回答分别为两行，通过 `turn_id` 关联，并用 `role` 区分。

> 慧批 Agent 项目已上线。用户已确认本节业务表设计并决定移除 agent_key；类型使用通用含义，业务库物理选型仍待明确；checkpoint 位于 PostgreSQL。会话、任务、历史等业务表读写通过 Java，Python checkpointer 直接读写框架基础设施表；长期偏好记忆由 Python 通过 Store 直接读写 MongoDB，见第 18 节。Outbox 表仅作为尚未实现的优化方案保留，不属于当前已实现表。

参考 Aegra 的 thread/runs/execution_params 划分，但不照搬其 claimed_by/lease_expires_at 恢复机制：当前 Python 崩溃重投由 RabbitMQ 手动 ACK 负责。参考源码：[Aegra ORM](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/core/orm.py)。下面的业务表名和字段是 HP 的设计建议，不是 Aegra 原有表清单。

### 8.1 表清单与责任

| 表 | 用途 | 实际写入方 | Python 的参与方式 |
| --- | --- | --- | --- |
| agent_conversation | 会话、归属、当前执行轮次 | Java | 无需直接写 |
| agent_turn | 一次问题对应的一轮任务 | Java | 接口读取并报告开始、完成、失败 |
| agent_message | 用户问题和最终有效助手回答 | Java | 提交最终回答，由 Java 保存 |
| agent_attempt | 一轮任务的每次 Worker 执行尝试 | Java | 接口登记执行、恢复模式、结果 |
| agent_memory_progress | 每个会话长期偏好处理进度 | Java | Python 通过内部接口读取和条件推进 |
| agent_outbox（优化方案，未实现） | Java 创建任务后的可靠 MQ 投递 | 若实施则由 Java 写入 | 不读写 |
| checkpoints | 图状态快照及进度 | Python checkpointer | 框架直接维护 |
| checkpoint_blobs | 版本化通道数据 | Python checkpointer | 框架直接维护 |
| checkpoint_writes | 节点的中间写入 | Python checkpointer | 框架直接维护 |
| checkpoint_migrations | checkpoint 表结构版本 | Python 部署迁移 | 不在业务请求里更新 |
| MongoDB Store 记忆集合 | 按用户保存跨会话偏好 | Python / LangMem | 通过 MongoDBStore 直接读写，不调用 Java 保存接口 |
| 现有定时任务执行记录表 | 记录偏好提取批次及 scan_cutoff | 现有定时任务流程 | 复用执行记录，不新增会话调度集合，见第 18.2 节 |

前 4 张是已确认的业务核心；Outbox 的表结构仅为后续优化方案，当前尚未实现。checkpoint 相关的 4 张表由 langgraph-checkpoint-postgres 管理，不手写这些框架表的业务 CRUD。长期偏好集合与定时任务执行记录的职责见第 18 节。

### 8.2 agent_conversation：会话表

| 字段 | 建议类型 | 含义 | 创建/更新来源 |
| --- | --- | --- | --- |
| conversation_id | varchar(64)，主键 | 一段完整聊天的 ID | Java 创建 |
| tenant_id | varchar(64) | 现有租户/学校隔离标识；复用现有业务含义 | Java 从登录身份写入 |
| user_id | varchar(64) | 会话所有者 | Java；不接受前端或 Python 任意覆盖 |
| user_role | varchar(16) | TEACHER / STUDENT / PARENT | Java 从可信身份写入 |
| title | varchar(200) | 会话标题 | Java；若 AI 生成标题，也通过接口更新 |
| thread_id | varchar(128)，唯一 | LangGraph thread；推荐初始等于 conversation_id | Java 创建，Python 读取使用 |
| active_turn_id | varchar(64)，可空 | 当前未结束任务；用于单会话串行 | Java 创建任务时设置、结束时条件清空 |
| next_turn_no | bigint | 为本会话分配轮次序号 | Java 在会话行锁保护下递增 |
| created_at | timestamp | 创建时间 | Java |
| updated_at | timestamp | 会话更新或最近活动时间 | Java |
| deleted_at | timestamp，可空 | 软删除时间，如现有系统需要 | Java |

索引建议：主键 conversation_id；唯一 thread_id；普通索引 (tenant_id, user_id, updated_at)。创建 turn 时锁定本会话行，在同一事务里检查 active_turn_id、分配 turn_no、写问题与任务、设置 active_turn_id。不能只在前端禁用按钮。active_turn_id 是并发门闩，真实任务状态以 agent_turn 为准。

### 8.3 agent_turn：任务表

| 字段 | 建议类型 | 含义 | 创建/更新来源 |
| --- | --- | --- | --- |
| turn_id | varchar(64)，主键 | 一次用户提问的任务标识 | Java 创建；重连不改变 |
| conversation_id | varchar(64) | 所属会话 | Java 创建 |
| turn_no | bigint | 会话内轮次顺序 | Java 分配 |
| client_request_id | varchar(64) | 前端首次提交问题的幂等标识 | Java 接收并保存；不是 SSE 重连 ID |
| request_hash | varchar(64) | 请求摘要；同幂等键不同内容应拒绝 | Java 计算 |
| status | varchar(24) | QUEUED / RUNNING / WAITING_HUMAN / RESUME_PENDING / COMPLETED / FAILED / TIMED_OUT / CANCEL_REQUESTED / CANCELLED | Java；运行结果由 Python 接口报告 |
| input_context | JSON | 题目、孩子、作业、页面约束等执行上下文 | Java 校验后保存；身份权限执行时仍需复核 |
| execution_config | JSON | Agent、模型、提示词、工具集、检查策略的版本化配置或引用 | Java 创建时保存，Python 使用 |
| active_attempt_id | varchar(64)，可空 | 当前有效执行尝试 | Java 处理开始/接管接口时更新 |
| generation_version | integer | 当前用户可见输出版本，初始 1 | Java；仅确实重做已展示回答时增加 |
| result_checkpoint_ns | text，可空 | 最终结果 checkpoint 命名空间 | Python 报告，Java 保存 |
| result_checkpoint_id | varchar(128)，可空 | 最终结果 checkpoint 引用，非跨库外键 | Python 报告，Java 保存 |
| processing_status | varchar(24) | PENDING / APPROVED / REPLACED；是否已有可保存的最终可见结果 | Java 根据已确定的检查执行方报告更新 |
| final_content_hash | varchar(64)，可空 | 完成接口幂等校验用的最终回答摘要 | Java 保存最终回答时计算 |
| deadline_at | timestamp，可空 | 预留截止时间字段；当前不设置整轮任务最长时间，保持为空 | Java；当前不设置 |
| started_at | timestamp，可空 | 第一次实际开始时间 | Python 报告，Java 仅首次设置 |
| finished_at | timestamp，可空 | 最终结束时间 | Java 处理终态接口时设置 |
| error_code | varchar(64)，可空 | 真实后端失败原因码 | Python 报告或 Java 判定投递失败后写入 |
| error_detail | text，可空 | 内部排错信息，不直接暴露前端 | Java 保存，Python 可报告 |
| created_at / updated_at | timestamp | 两个独立时间字段 | Java |

约束：唯一 (conversation_id, turn_no)、唯一 (conversation_id, client_request_id)；索引 (conversation_id, status)。业务完成事务应一并保存助手消息、标记 turn COMPLETED、关闭当前 attempt、条件清空 conversation.active_turn_id。前端断线、重连、繁忙提示不更新任务状态。

不把 RabbitMQ delivery_tag 存为任务 ID；它只在原 channel 内有意义。当前 MQ payload 携带 turn_id；若后续采用 Outbox，MQ message_id 可使用 outbox.event_id。多个 Java Pod 使用同一数据库状态。

### 8.4 agent_message：业务历史消息表

| 字段 | 建议类型 | 含义 | 创建/更新来源 |
| --- | --- | --- | --- |
| message_id | varchar(64)，主键 | 产品消息唯一 ID | Java 创建；可在创建 turn 时预分配助手 ID |
| conversation_id | varchar(64) | 所属会话 | Java |
| turn_id | varchar(64) | 所属轮次 | Java |
| message_index | integer | 本轮消息顺序，从小到大展示 | Java 在事务中分配 |
| role | varchar(16) | USER / ASSISTANT；不等同教师/学生角色 | Java |
| content | text | 用户问题、确认回复、助手确认问题或最终有效回答 | 用户消息由 Java 写；助手消息由 Python 提交，Java 写 |
| content_format | varchar(16) | TEXT / MARKDOWN / JSON | Java；回答格式由接口校验 |
| content_hash | varchar(64) | 内容一致性与幂等校验 | Java 计算 |
| generation_version | integer，可空 | 助手最终回答对应版本；用户消息为空 | Python 提交版本，Java 校验当前版本后写 |
| checkpoint_message_id | varchar(128)，可空 | 关联 Agent state 中的消息 ID，区别于 Stream 事件 ID | Python 报告，Java 保存 |
| metadata | JSON，可空 | 允许保存的卡片、结果引用等产品元数据 | Java 校验后写入 |
| created_at | timestamp | 消息创建时间 | Java |
| updated_at | timestamp | 如允许受控更新时的更新时间 | Java |

约束：同一轮允许多条 USER 和 ASSISTANT 消息，唯一 (turn_id, message_index)；展示顺序使用 turn.turn_no 与 message_index，不能仅依靠时间戳或角色。Java 并发保存时在事务内分配序号。工具调用与工具结果位于 checkpoint/Trace，不无差别写入产品历史。

不保存“系统繁忙请稍后重试”、restart 提示及旧 Worker 的中断半截。人工确认问题及用户回复作为本轮消息保存；消息重复提交使用稳定的消息标识，防止重复插入。

Python 在需要持久化用户可见消息时调用 Java 保存历史记录接口；调用本身不表示任务完成。Java 的业务事务将历史保存与对应状态更新一起提交：正常完成时保存消息、更新任务和释放会话；人工中断时保存确认问题并将任务改为等待确认，不释放会话。

### 8.5 agent_attempt：Worker 执行尝试表

| 字段 | 建议类型 | 含义 | 创建/更新来源 |
| --- | --- | --- | --- |
| attempt_id | varchar(64)，主键 | 一次 Worker 执行尝试的幂等标识 | Python 为该次尝试生成，通过 Java 登记 |
| turn_id | varchar(64) | 所属业务任务 | Java 校验 |
| attempt_no | integer | 本轮第几次执行尝试 | Java 原子分配 |
| worker_id | varchar(128) | Worker 实例标识，用于排错 | Python 报告，Java 保存 |
| status | varchar(24) | RUNNING / SUCCEEDED / FAILED / SUPERSEDED | Python 报告，由 Java 校验后更新 |
| resume_mode | varchar(24) | INITIAL / CHECKPOINT_RESUME / FINALIZE_ONLY | Python 检查当前 turn checkpoint 后报告 |
| resume_checkpoint_ns | text，可空 | 恢复时使用的命名空间 | Python 报告，Java 保存 |
| resume_checkpoint_id | varchar(128)，可空 | 恢复时使用的 checkpoint | Python 报告，Java 保存 |
| final_checkpoint_id | varchar(128)，可空 | 此次完成时最终 checkpoint | Python 报告，Java 保存 |
| generation_version | integer | 此次使用的可见输出版本 | Java 返回，Python 携带；恢复工具步骤不必加版本 |
| graph_completed_at | timestamp，可空 | 图执行结束的时间，不等于业务保存已完成 | Python 报告，Java 保存 |
| started_at / finished_at | timestamp | 两个独立时间字段；结束前 finished_at 为空 | Java 按报告写入 |
| error_code / error_detail | varchar(64) / text，可空 | 本次尝试的错误，两个独立字段 | Python 报告，Java 保存 |
| created_at / updated_at | timestamp | 两个独立时间字段 | Java |

约束：唯一 (turn_id, attempt_no)；attempt_id 兼作开始接口重试的幂等标识。同一接口请求超时重试不能创建多个 attempt。Worker2 接手可以创建新 attempt，但只有需要重新生成已展示文字时才增加 generation_version。失败的 attempt 不一定使 turn 失败；只有最终放弃时才终结 turn。

这张表不维护 Worker 心跳、租约或定时重投。active_attempt_id 可拒绝旧执行者的迟到保存请求，但“允许接管”的判定、原 Worker 失联后停止、Redis 发布时校验当前版本还需要实现；不能把任何新的 begin 请求都当成无条件抢占。数据库字段本身不提供跨进程互斥或外部副作用恰好一次。

### 8.6 agent_outbox：可靠任务投递表（后续优化方案，未实现）

| 字段 | 建议类型 | 含义 | 创建/更新来源 |
| --- | --- | --- | --- |
| event_id | varchar(64)，主键 | 投递事件 ID，也可作 MQ message_id | Java 创建 |
| turn_id | varchar(64) | 对应业务任务 | Java |
| event_type | varchar(32) | 初期为 TURN_REQUESTED | Java |
| payload | JSON | turnId、conversationId、协议版本等；不存长期可复用用户令牌 | Java |
| exchange / routing_key | varchar(128) | 两个独立字段，RabbitMQ 目的地 | Java |
| status | varchar(16) | PENDING / RETRY / SENT / DEAD | Java 发布器 |
| publish_attempts | integer | 发布尝试次数，不是模型执行次数 | Java 发布器 |
| next_retry_at | timestamp，可空 | 下次补投时间 | Java 发布器 |
| published_at | timestamp，可空 | 确认成功发布的时间 | Java 发布器 |
| last_error | text，可空 | 最后一次发送错误 | Java 发布器 |
| created_at / updated_at | timestamp | 两个独立时间字段 | Java |

后续 Outbox 优化方案：初期唯一 (turn_id, event_type)，索引 (status, next_retry_at)。若采用，Java 在同一业务事务里写入用户问题、turn、会话 active_turn_id 和 outbox；提交后发布器投递 RabbitMQ。启用 publisher confirms，并处理无法路由的 returned message，确认可达目标队列后再标记 SENT。该表和补偿流程目前未实现，不属于当前线上已确认机制。

若 broker 已接收、Java 尚未记录 SENT 就重启，仍可能重复投递，故消费者幂等仍必需；数据库事务和 RabbitMQ 不是自动跨系统原子提交。多发布器领取方式也要设计。这个 Java 补投机制与被取消采用的 Python Worker 租约 Reaper 不是同一件事。参考：[RabbitMQ 确认机制](https://www.rabbitmq.com/docs/confirms)。

### 8.7 PostgreSQL 框架表

以下字段按 2026-10-30 核查的 [langgraph-checkpoint-postgres 源码](https://github.com/langchain-ai/langgraph/blob/main/libs/checkpoint-postgres/langgraph/checkpoint/postgres/base.py) 列出。应由锁定版本的 saver.setup()/受控部署迁移管理，不能照本草案另手写一套 DDL。表名或字段随版本变化时以库迁移为准；Java 不直接读写。metadata/checkpoint 等框架字段不应由 Java SQL 修改。

#### 8.7.1 checkpoints

| 字段 | PostgreSQL 类型 | 用途 | 维护方 |
| --- | --- | --- | --- |
| thread_id | text | 会话执行线程 | Python checkpointer |
| checkpoint_ns | text | 图/子图命名空间 | Python checkpointer |
| checkpoint_id | text | 快照 ID | Python checkpointer |
| parent_checkpoint_id | text，可空 | 父快照 | Python checkpointer |
| type | text，可空 | 框架预留类型列 | Python checkpointer |
| checkpoint | jsonb | 快照结构与通道版本等，不应假定全部消息都直接存在此 JSON | Python checkpointer |
| metadata | jsonb | 框架元数据 | Python checkpointer |

联合主键：(thread_id, checkpoint_ns, checkpoint_id)。业务层用 graph.get_state/aget_state 获取重建后的 values，不自己拼 join 解析框架序列化。

#### 8.7.2 checkpoint_blobs

| 字段 | PostgreSQL 类型 | 用途 | 维护方 |
| --- | --- | --- | --- |
| thread_id | text | 线程 | Python checkpointer |
| checkpoint_ns | text | 命名空间 | Python checkpointer |
| channel | text | 状态通道，例如 messages | Python checkpointer |
| version | text | 通道版本 | Python checkpointer |
| type | text | 序列化类型 | Python checkpointer |
| blob | bytea，可空 | 通道内容的序列化数据 | Python checkpointer |

联合主键：(thread_id, checkpoint_ns, channel, version)。工具消息、摘要后状态等可能在通道数据中，不额外手写业务摘要表。

#### 8.7.3 checkpoint_writes

| 字段 | PostgreSQL 类型 | 用途 | 维护方 |
| --- | --- | --- | --- |
| thread_id | text | 线程 | Python checkpointer |
| checkpoint_ns | text | 命名空间 | Python checkpointer |
| checkpoint_id | text | 关联快照 | Python checkpointer |
| task_id | text | LangGraph 内部节点任务，不是业务 turnId | Python checkpointer |
| idx | integer | 同任务写入序号 | Python checkpointer |
| channel | text | 写入通道 | Python checkpointer |
| type | text，可空 | 序列化类型 | Python checkpointer |
| blob | bytea | 写入值 | Python checkpointer |
| task_path | text | 内部任务路径 | Python checkpointer |

联合主键：(thread_id, checkpoint_ns, checkpoint_id, task_id, idx)。该表服务于节点写入与恢复，不等于逐 token 事件日志。

#### 8.7.4 checkpoint_migrations

| 字段 | PostgreSQL 类型 | 用途 | 维护方 |
| --- | --- | --- | --- |
| v | integer，主键 | 已应用的框架迁移版本 | Python 侧受控初始化/迁移过程 |

### 8.8 Stream 事件结构（Redis，不是新增关系表）

建议 key：agent:stream:{conversationId}:{turnId}。这里的花括号若用于 Redis Cluster hash tag，需要实现时统一设计；不把展示用占位符直接当集群分片结论。

| 事件字段 | 含义 | 产生/读取方 |
| --- | --- | --- |
| Redis entry ID | XADD 分配，映射 SSE id；用于重放和去重 | Redis 分配，Java 转发，前端记录 |
| type | delta / progress / restart / snapshot / human_required / artifact / done / error 等协议事件 | Python 发布，Java 读取转发 |
| turn_id | 业务轮次，可从 key 获得；携带时需一致 | Python 发布 |
| attempt_id | 发布该事件的执行尝试 | Python 发布 |
| generation_version | 用户可见输出版本 | Java 授予，Python 携带，Java/前端校验 |
| message_id | 当前产品助手消息关联标识 | Java 分配后供 Python 使用 |
| payload | 文字、快照或必要状态 | Python 发布 |

restart 文案：刚才的回答中断了，我重新整理一下。保留旧半截的展示过程不进入 agent_message；最终回答从本轮最终有效状态提取并统一检查后保存。SSE 游标不写入 turn 的“全局已消费位置”，每条连接独立续读。

### 8.9 必须落实的事务及恢复规则

1. 提交问题：会话行锁保护下，在数据库事务中检查无活动轮、分配序号、插入 USER 消息、turn，设置 active_turn_id。同步发送报错时捕获并最多重试 3 次；多次失败后回滚本次数据库操作，向前端返回失败。若后续实施 Outbox，再在同一数据库事务插入 outbox。
2. 完成回答：校验 turn、active_attempt_id、generation_version 和处理完成条件；一个事务中插入 ASSISTANT 消息、更新 COMPLETED、结束 attempt、条件释放 active_turn_id。重复同结果返回成功，内容或版本冲突应拒绝，已完成任务不被迟到失败覆盖。
3. 业务完成已提交但 done/ACK 丢失：下一次消费或前端查询以数据库完成状态为准，不重跑模型。done 是通知，不是唯一完成依据。
4. checkpoint 已有最终模型消息不等于整个业务处理已完成；需区分检查是否完成。参考 Aegra 的配置方式：conversationId 作为 configurable.thread_id，turnId 作为 configurable.run_id；从 checkpoint metadata 关联当前轮次的具体行为需按项目锁定版本验证。不要误把上一轮助手消息当成本轮结果。
5. `turnId` 不强制额外定义为 Agent state 字段；如未来 Agent 业务逻辑需要在 values 内读取 turnId，可再扩展 state schema。最终可见回答仍须更新进状态并经 checkpoint 持久化；具体 middleware/state schema 需按实际实现确认。
6. Worker2 接管不能仅凭 RUNNING 或新 attempt 请求判断；按本项目故障范围，以 Worker 进程退出后的 RabbitMQ 重投为主要场景，重复投递防护和同一 thread 的执行互斥仍需配合。schema 不自动完成这些职责。
7. 前端连续 60 秒无消息、仅重连一次的规则只影响页面连接，不更新任何业务终态。

### 8.10 暂不增加的表

固定三种角色 Agent 初期使用版本化配置即可，不要求新增 Aegra assistant/assistant_versions 对应表；需要后台动态发布配置时再设计。当前不额外增加 cron 配置业务表、Worker 心跳租约、Reaper 扫描、全量 token 永久日志或独立摘要业务表。长期偏好提取复用现有定时任务及执行记录表，并新增每会话处理游标表 agent_memory_progress；不新增会话调度集合或逐消息提取记录。已有用户、学校、班级、题目、作业等表直接复用，不重复建模。

本节说明表结构与读写职责；评测与故障测试方案见第 16 节。

## 9. LangGraph 标识与角色选择

- 会话助手仅由 Java 基于可信登录身份的 `user_role` 选择，无 `agent_key` 字段；学生、教师、家长的工具权限仍由服务端校验。
- 每段会话的 `conversationId` 对应 LangGraph `thread_id`；每次提问的 `turnId` 参考 Aegra 的 `run_id`，在执行配置中传为 `configurable.run_id`。无需默认将 `turnId` 另存为 Agent state 的 `current_turn_id`。

```python
config = {
    "configurable": {
        "thread_id": conversation_id,
        "run_id": turn_id,
    }
}
```

这是 ID 传递示意，不代表拿到同一 thread_id 就自动恢复指定 turn，也不是完整的 Worker 恢复代码。参考 [Aegra create_run_config](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/langgraph_service.py#L783)。

运行配置中的简单字段可能被 checkpointer 放入 checkpoint metadata；项目实际锁定版本必须验证 `snapshot.metadata` 能取到相应 run_id。恢复时对照业务 turnId、状态与 checkpoint 执行进度；当前轮输入尚未形成 checkpoint 时，最新快照可能属于上一轮。调用新输入、故障恢复与人工 interrupt 恢复的语义也需按锁定版本区分，不能无条件重复提交原问题。

## 10. RabbitMQ 发送失败与面试中的优化方案

### 10.1 当前处理及边界

已实现的处理：Java 在提交任务的过程中捕获可观察到的 RabbitMQ 发送报错，并最多重试 3 次；多次失败时回滚本次数据库操作，接口向前端返回失败。事务代码必须让错误触发实际回滚，而不是吞掉异常后误提交。

当前没有实现 Java 宕机导致任务消息未发送的补偿处理。数据库事务在 Java 宕机前尚未提交时通常会回滚，不能笼统说一定会留下已提交任务；具体故障窗口取决于事务提交与消息发送的先后。Java 数据库事务和 RabbitMQ 的消息接收并非一个天然的原子操作。同步调用未报错不自动等于消息已经路由到目标队列；确认丢失也可能造成发送结果未知或重复投递。这些边界仍需结合项目实际 Spring AMQP 配置分析。

### 10.2 面试回答示例

> 系统已经上线。现在 Java 保存任务并发送 RabbitMQ 时，会捕获发送报错并重试，连续失败则回滚本次数据库操作并返回失败。一个可以继续优化的地方是 Java 进程在任务创建与消息投递之间异常退出时，目前没有专门的自动补偿，数据库和 RabbitMQ 的操作也不能直接当作同一个本地事务。
>
> 我会考虑事务型 Outbox：在 Java 的一个数据库事务里同时保存任务、用户问题和待发送消息；事务提交后由发布器读取 Outbox 并发送到 RabbitMQ，根据 publisher confirm 和无法路由结果更新发送状态。发送器异常退出后继续扫描未确认记录并重试。因为 RabbitMQ 可能已经收到消息但确认响应丢失，补发可能重复，所以 Python 消费端仍按 turnId 做幂等。这样可以让待发送记录随数据库事务一起保存，补上进程宕机后的自动补发能力。

Outbox 是待实施的优化，不是项目当前已实现功能；发送异常重试三次、事务回滚也不能覆盖发布确认丢失、Java 进程来不及执行 catch 等所有故障。完整候选字段见第 8.6 节。[RabbitMQ 可靠投递文档](https://www.rabbitmq.com/docs/reliability#data-safety-on-the-publisher-side)

## 11. 模型与工具调用错误处理

用户已确认按场景处理：网络错误自动重试并记录错误；工具返回错误信息时允许反馈模型重新规划；模型调用错误自动重试，全部失败后结束本轮。以下是用户接受的细化分类；重试次数、退避、具体异常映射仍需配置。

| 调用/错误 | 建议处理 | 重试耗尽后的处理 |
| --- | --- | --- |
| 工具网络连接失败或调用超时 | 有限次数自动重试，记录调用失败和安全的错误信息 | 返回可理解的工具不可用信息给模型；能否继续取决于工具是否是必需的 |
| 工具 HTTP 400/422 参数不合法 | 通常不原样重复调用；将安全的参数错误反馈给模型 | 模型可以修改参数后重新调用；达到 Agent 最大轮数或无法修复时结束 |
| 工具 HTTP 401/403 | 不反复尝试绕过权限；反馈安全的认证/授权失败信息 | 对必须授权的操作停止或告知无权，严禁以模型重规划扩大权限 |
| 工具 HTTP 404 | 不盲目原样重试；反馈目标数据未找到 | 模型可选择询问用户或调整查询范围 |
| 工具 HTTP 429 | 按服务限制与允许的等待时间进行有限重试 | 反馈模型工具暂不可用，按业务情形结束或寻找允许的替代方案 |
| 工具 HTTP 5xx | 有限次数重试；仍失败时反馈安全的服务不可用信息给模型 | 模型重新规划，不能无界重复同一失败调用 |
| 模型网络、超时、可恢复的 5xx/限流 | 有限次数自动重试并记录；退避和次数按配置 | 全部失败后结束本轮，返回失败状态 |
| 模型认证错误或其他不可恢复错误 | 不盲目重复同样错误的请求；记录安全错误 | 结束本轮，返回失败状态 |

工具层自动重试与模型重新规划是两层；限制每层重复次数，避免放大到过长的等待或重复调用。对可能创建产物的写工具，超时不代表服务未执行，重试必须使用业务幂等键。不能把内部堆栈、凭据或敏感参数直接发送给模型或前端。模型接口单次超时 5 分钟、Agent 最大轮数 20，不等于单次工具/模型自动重试次数已经确定。参考 [LangChain middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in)。

如果模型已经向前端输出部分回答后发生超时，自动重试产生的新回答也可能与此前半截不一致；建议复用 restart 事件和回答版本机制，保留旧半截并提示重新整理。此处是否使用和 Worker 接管完全相同的提示及版本协议，待产品确认。

## 12. 数据库与 checkpoint 选型讨论（尚未改动已确认的 PostgreSQL 方案）

用户提出会话、任务、尝试和需要在同一事务中保存的用户可见历史倾向使用 MySQL；这是合理的设计建议。Java 在同一 MySQL 事务中保存最终回答、更新 turn、attempt 和会话 active_turn_id，避免跨库事务。历史消息可存 MongoDB，但与任务不在同一数据库时不能直接复用该本地事务，需要额外一致性机制。

checkpoint 可以使用 MySQL：有社区维护的 `langgraph-checkpoint-mysql` 兼容实现；需确认其 MySQL 版本、锁定版 LangGraph 兼容性以及迁移和恢复测试。MongoDB 和 Redis 也有相应 saver，PostgreSQL 是原先已确认的方案，不把候选变更描述成已上线。Redis checkpoint 可持久化，但必须另行设计持久化、淘汰策略和生命周期，不能将 Stream 的 24 小时 TTL 自动应用于 checkpoint。选型待用户最后确认；在确认切换前，第 8.7 节的 PostgreSQL 框架表继续表示现有方案而不是 MongoDB 或 MySQL 表结构。

资料：[MySQL saver 项目](https://github.com/tjni/langgraph-checkpoint-mysql)、[MongoDB LangGraph 集成](https://www.mongodb.com/docs/atlas/ai-integrations/langgraph/)、[Redis LangGraph checkpointer](https://github.com/redis-developer/langgraph-redis)。

## 13. 用户主动终止（已上线）

用户主动点击终止与前端断线、超时不同：只有前者请求终止后台任务。用户确认历史记录仅保存固定提示；建议文案为“已停止生成”。建议当前页面保留已经展示的内容并显示该提示，重新进入时展示用户问题和固定提示；当前页面是否替换半截内容及提示文案仍需确认。

### 13.1 终止架构图

```mermaid
flowchart LR
    FE["前端<br/>点击终止 / 接收 SSE"]
    J["Java 服务<br/>终止接口 / SSE 转发"]
    DB[("业务数据库<br/>任务状态 / 历史消息")]
    PS["Redis Pub/Sub<br/>全 Worker 共用终止频道"]
    W["Python Worker 集群<br/>按 turnId 匹配本地任务"]
    G["LangGraph / 模型 / 工具"]
    CP[("checkpoint 存储")]
    RS[("Redis Stream<br/>每 turn 一个输出流")]
    MQ["RabbitMQ<br/>任务投递 / 手动 ACK"]

    FE -->|"终止请求"| J
    J -->|"记录终止请求 / 保存终态"| DB
    J -->|"发布 turnId"| PS
    PS -->|"广播"| W
    W -->|"取消匹配的任务"| G
    G <-->|"保存 / 读取状态"| CP
    W -->|"终止完成接口：提交固定提示"| J
    J -->|"HTTP 响应：业务保存结果"| W
    W -->|"写入 cancelled 等事件"| RS
    RS -->|"读取输出"| J
    J -->|"SSE / 终态查询"| FE
    MQ -->|"交付任务"| W
    W -->|"可靠处理后 ACK"| MQ
```

### 13.2 终止流程图

```mermaid
flowchart TD
    A["用户点击终止"] --> B["前端提交 conversationId 和 turnId"]
    B --> C["Java 校验用户权限和任务状态"]
    C --> D{"任务状态"}
    D -->|"已完成 / 已终止等终态"| E["返回当前状态，不覆盖终态"]
    D -->|"排队 / 执行中"| F["条件更新为 CANCEL_REQUESTED 并提交"]
    D -->|"已请求终止"| F0["返回当前状态，可再次发送通知"]
    F --> G["Java 向共用 Pub/Sub 频道发布 turnId"]
    F0 --> G
    G --> H["Worker 收到广播，查找本地 turnId"]
    H --> I{"本进程有匹配任务？"}
    I -->|"否"| J["忽略通知"]
    I -->|"是"| K["取消 Agent 任务，等待实际停止并处理上下文"]
    K --> L["调用 Java 终止完成接口"]
    L --> M["Java 事务：保存固定提示、更新 turn 和 attempt、释放会话<br/>通过 HTTP 响应返回保存结果"]
    M --> N["Worker 写 cancelled 事件，ACK 原 RabbitMQ 消息"]
    N --> O["前端显示已停止；再次进入读固定提示"]
    F --> P["排队任务稍后被消费或 Worker 故障后消息重投"]
    P --> Q["Worker 启动前查询任务状态"]
    Q -->|"CANCEL_REQUESTED"| K
    Q -->|"CANCELLED"| R["不执行，ACK 消息"]
```

Pub/Sub 是尽力通知，正常在线时即时触发；通知未投递时，上图运行中 Worker 不保证立刻收到，CANCEL_REQUESTED 可能持续。是否做低频状态检查或可靠补偿尚未确认。任务先完成还是先收到终止，以 Java 数据库条件更新实际提交顺序为准；终止确认后前端可通过查询业务终态恢复漏收的通知。

状态包括 CANCEL_REQUESTED（已请求终止，等待执行者停止）和 CANCELLED（已确认终止）。Java 验证会话归属后，通过条件更新记录终止请求；与完成操作竞争时，以数据库中首先成功提交的状态转换为准。重复终止请求返回当前状态。Worker 停止执行并处理上下文后，调用 Java 终止完成接口并提交固定提示；Java 在一个事务中保存固定提示、更新 turn 和 attempt、释放 active_turn_id，并通过该接口的 HTTP 响应返回保存结果，无需另行通知 Worker。Worker 收到保存成功响应后写入终止事件并 ACK；消息重投时发现 CANCELLED 则不重新执行，直接 ACK。排队任务被终止时，由消费到任务的 Worker 检查状态并完成终止，不启动 Agent。


**Python 异步取消机制：** 以异步运行 LangGraph 为例，Worker 在本进程维护 `turnId` 与运行 `agent.astream()` 或 `agent.ainvoke()` 的 `asyncio.Task` 的关联。独立的通知处理协程收到终止消息后查找对应任务，调用 `task.cancel()` 请求取消，并等待该任务结束；Agent 协程在可取消的时机收到 `CancelledError`，通过 `finally` 清理资源，并在清理后传播取消异常。`cancel()` 只是请求，不能仅凭调用成功就认定任务已停止；若任务已经结束，按实际完成结果及 Java 的状态校验处理。确认本地任务结束并完成必要上下文处理后，Worker 再调用 Java 终止完成接口；收到业务保存成功的 HTTP 响应后写终止事件并 ACK。

本地取消不保证模型服务端停止生成，也不保证撤销已发出的工具请求或已发生的外部副作用；同步阻塞代码、线程中的工作和抑制取消异常的代码也不能假定会立即停止。模型或工具客户端是否支持取消需按实际实现确认。上述 `asyncio.Task` 是可采用的具体实现方式，项目实际任务封装与取消传播需结合代码核实。
Python 应在模型调用等待期间也能够响应终止，通过独立异步控制任务取消可取消的 Agent 操作。已发出的工具请求或外部副作用不一定可以撤销。确认旧执行者停止并处理同一 thread 的 checkpoint 后，再允许下一轮执行；CANCEL_REQUESTED 长时间未结束需要告警，不能仅凭超时假定旧执行者停止。被终止轮次留在 checkpoint 中的中间消息需要在下一轮显式处理，不能直接当作完整回答。

终止状态持久化在业务数据库中。已决定参考 Aegra 使用所有 Worker 共用的 Redis Pub/Sub 频道传递终止通知，通知携带 turnId；Worker 根据本地运行任务找到对应执行并取消。它只能送达当时在线的订阅者，不能代替可靠状态记录或漏通知补偿。Worker 订阅成功后先检查任务状态，断线重订阅成功后再次检查，完成提交时由 Java 再做状态校验。Java 提交终止状态后、发布通知前宕机，或发布失败时，Worker 即使一直在线也可能漏收；低频状态检查或可靠通知补偿（例如 Outbox）是可选兜底，是否实现尚未确认，不能宣称漏通知必然得到补偿。完成/终止事件未送达时，前端以业务数据库查询到的状态和最终记录为准。原有 Java 宕机未投递 RabbitMQ 的缺口依然存在。

主动终止功能和统一 Pub/Sub 终止通知机制已上线；漏通知的兜底补偿是否实现尚未确认。参考：[Redis Pub/Sub 投递语义](https://redis.io/docs/latest/develop/use-cases/pub-sub/)。

## 14. Human-in-the-loop 人工确认与主动追问（已上线）

Python 在 `create_agent` 中通过 `HumanInTheLoopMiddleware` 配置需要确认的工具。模型决定调用工具；中间件识别待确认的工具调用，触发 LangGraph interrupt。Python 读取工具名称、参数和可选操作，将其转换为系统定义的 `human_required` 事件。等待人工确认不设超时，用户拒绝后 Agent 根据拒绝结果继续处理。

信息不足或有歧义时，由模型分析用户问题及业务工具结果，生成追问并调用注册到 `create_agent` 的通用 `ask_user` 工具；该工具内部调用 `interrupt()`，等待用户回复后继续。两种交互复用任务状态、历史保存、Stream/SSE 和 RabbitMQ 恢复链路，以交互类型区分前端展示及恢复参数。

### 14.1 暂停、确认与恢复

```mermaid
sequenceDiagram
    participant F as 前端
    participant J as Java
    participant D as 业务数据库
    participant Q as RabbitMQ
    participant P as Python Worker
    participant C as Checkpointer
    participant R as Redis Stream

    F->>J: 提交问题
    J->>D: 保存用户消息并创建 turn
    J->>Q: 投递 start 任务
    Q->>P: 消费任务
    alt 指定工具需要审批
        P->>P: HumanInTheLoopMiddleware 触发中断
    else 模型判断信息不足或有歧义
        P->>P: 模型生成问题并调用 ask_user，工具内 interrupt
    end
    P->>C: LangGraph 持久化暂停状态和 interrupt
    P->>J: 提交确认问题及等待确认状态
    J->>D: 事务保存历史消息并更新 WAITING_HUMAN
    J-->>P: 返回保存结果
    P->>R: 写入 human_required 事件
    P->>Q: ACK 本段执行消息
    R-->>J: 读取确认事件
    J-->>F: SSE 展示审批按钮、选择框或输入框
    Note over F,P: 等待期间释放 Worker；用户可离线，等待不设超时
    F->>J: 提交审批决定或补充信息
    J->>D: 保存用户回复并记录恢复状态
    J->>Q: 投递 resume 任务
    Q->>P: 消费恢复消息
    P->>C: 读取暂停状态
    P->>P: Command resume 用户决定，继续 Agent
    P->>R: 写入后续输出
    P->>J: 提交最终历史和完成状态
    J->>D: 事务保存最终消息、完成任务、释放会话
    J-->>P: 返回保存结果
    P->>R: 写入 done 事件
    P->>Q: ACK 恢复消息
```

保存历史记录接口用于持久化用户可见消息，本身不代表任务完成；Java 在业务事务中协调消息和相应任务状态。中断时必须先可靠保存 checkpoint、确认问题和 `WAITING_HUMAN` 状态，再确认原 RabbitMQ 消息。等待期间保留 `active_turn_id`，前端停止无输出计时，同一会话不接受新问题。

前端收到 `human_required` 事件后按交互类型显示审批按钮或补充信息表单。用户重新进入时，Java 根据 `WAITING_HUMAN` 和历史消息恢复界面，并通过 Python 获取 checkpoint 中所需的交互信息，不依赖 Redis Stream 保留期。用户回复由 Java 保存为本轮 USER 历史，并进入恢复投递流程；Python 使用同一个 conversationId / thread_id 和 turnId，按中断对应的协议执行 `Command(resume=...)`。拒绝并非任务失败，由 Agent 继续处理；工具不得因拒绝被直接执行。

### 14.2 消息示例

Redis Stream 中的前端事件按系统协议组织，例如：

```json
{"type":"human_required","conversationId":"c1","turnId":"t1","approvalId":"a1","title":"确认发布评语","content":"学习认真","actions":["approve","reject"]}
```

RabbitMQ 任务携带类型，区分首次执行与人工确认后恢复：

```json
{"type":"start","conversationId":"c1","turnId":"t1","input":"帮我发布评语"}
```

```json
{"type":"resume","conversationId":"c1","turnId":"t1","interruptId":"i1","decision":"approve"}
```

`approvalId` 标识一轮中的某次业务确认，`interruptId` 关联对应 LangGraph 中断；恢复消息的决定和中断映射按中间件及锁定版本协议处理。用户回复、确认问题及最终回答分别写入 `agent_message`，按 `message_index` 排序；重复请求使用稳定标识做幂等，不新增独立确认表。

### 14.3 恢复与故障边界

- RabbitMQ 重投或用户重复点击时，先校验任务状态及对应中断；同一消息和决定不得重复保存，也不能无条件重复执行工具。
- checkpoint 已保存中断但业务记录尚未提交时，重投后读取中断并幂等补保存；业务记录已提交但事件或 ACK 丢失时，以业务状态和 checkpoint 为依据恢复或补通知，不盲目重新运行。
- 用户等待确认时主动终止，可能没有活跃 Worker；Java 根据当前状态作废待确认操作并完成终止处理，不能只依赖 Pub/Sub。终止与用户确认并发时以数据库条件更新结果为准。
- Java 已保存用户决定、但恢复消息尚未成功投递时，仍存在数据库与 RabbitMQ 的一致性缺口；当前未实现自动补偿，Outbox 是后续优化方案。
- 发生 interrupt 的节点恢复时可能从节点开头执行，工具及外部副作用应在确认后执行并具备幂等保障。参考 [LangChain 人工确认](https://docs.langchain.com/oss/python/langchain/human-in-the-loop)和 [LangGraph 中断](https://docs.langchain.com/oss/python/langgraph/interrupts)。

### 14.4 模型主动向用户提问：通用 ask_user 工具

`ask_user` 是注册给模型的普通工具，所有业务场景共用。模型分析当前问题和工具返回结果，判断是否需要补充信息，并组织问题与候选选项；Python 不在每一个业务工具中硬编码完整追问流程。`create_agent` 底层使用 LangGraph，配置持久化 checkpointer 后即可在工具内部使用 `interrupt()`，无需另外手写一套图。

例如老师询问“张三的作业情况”：模型调用学生查询工具，得到两位有权限访问的同名学生；模型判断无法确定对象，调用 `ask_user` 请老师选择；恢复后用户选择成为该工具的返回值，模型再调用对应学生的作业查询工具。

```mermaid
flowchart TD
    A["模型分析用户问题及业务工具结果"] --> B["判断信息不足或有歧义"]
    B --> C["模型生成问题与选项，调用 ask_user"]
    C --> D["ask_user 内部 interrupt<br/>持久化 checkpoint"]
    D --> E["Python 调用 Java 保存提问<br/>任务改为 WAITING_HUMAN，保留 active_turn_id"]
    E --> F["Python 写 human_required 到 Stream<br/>Java 通过 SSE 展示问题"]
    F --> G["可靠保存后 ACK，本段执行结束"]
    G --> H["用户回复，Java 保存本轮 USER 历史"]
    H --> I["Java 投递 RabbitMQ resume 消息"]
    I --> J["任一 Worker 读取 checkpoint<br/>Command resume 用户回复"]
    J --> K["回复作为 ask_user 返回值交给模型"]
    K --> L["模型继续分析、调用业务工具或再次追问"]
```

工具定义与注册示意：

```python
from langchain.agents import create_agent
from langchain.tools import tool
from langgraph.types import interrupt


@tool
def ask_user(question: str, options: list[dict] | None = None) -> dict:
    """信息不足或有歧义时向用户提问；可提供候选选项，不得自行猜测。"""
    return interrupt({
        "kind": "clarification",
        "question": question,
        "options": options or [],
    })


agent = create_agent(
    model=model,
    tools=[query_students, query_homework, ask_user],
    checkpointer=persistent_checkpointer,
)
```

示例省略了既有审批中间件及其他工具配置。`ask_user` 内部已经触发中断，不再对它增加一层工具审批。模型负责决定提问时机与文案，工具代码负责真正暂停；后台仍验证候选 ID、输入参数和访问权限，不能把模型生成的选项或用户输入直接当作可信授权。

Python 识别 `kind=clarification` 的 interrupt，转换为系统统一的 `human_required` 事件。补充信息事件示例：

```json
{
  "type": "human_required",
  "kind": "clarification",
  "conversationId": "c1",
  "turnId": "t1",
  "approvalId": "a2",
  "question": "找到两位张三，请选择要查询的学生。",
  "inputType": "select",
  "options": [
    {"value": "S1", "label": "三年一班 张三"},
    {"value": "S2", "label": "三年二班 张三"}
  ]
}
```

已有 `approvalId` 继续标识本轮某次人工交互，并关联实际 interruptId；无选项的开放问题显示文本输入框。用户回复后 Java 保存可读的历史消息及必要关联信息，将结构化回复经 RabbitMQ 交给 Python。补充信息恢复消息示例：

```json
{"type":"resume","kind":"clarification","conversationId":"c1","turnId":"t1","interruptId":"i2","reply":{"student_id":"S2"}}
```

Python 将此回复校验并映射到对应中断的 `Command(resume=...)`，使 `ask_user` 返回用户补充的信息；它不使用审批中间件的 approve/reject decisions 格式。审批交互则继续使用中间件的决定协议，不能把两种恢复参数混用。

等待回复不设业务超时、不持续占用 Worker；提问与回复都保存为本轮历史消息，沿用同一个 turnId 并按 message_index 排序。重进会话恢复待回答的问题；重复提交、用户主动终止和故障恢复遵守第 14.3 节规则。Langfuse 记录交互类型、提问、回复及中断关联，评测通过 MockTransport 构造信息不足的工具结果，验证模型是否主动调用 ask_user、接收预设回复后是否正确继续。

## 15. 发布停机与恢复

Java 已配置 Spring Boot 优雅停机，使用框架的关闭流程，项目内不增加专门的 SSE 停机通知或连接迁移适配：

```yaml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 20s
```

收到 SIGTERM 后，Spring Boot 停止接收新的 Web 请求，并给已有请求时间收尾。20 秒是每个关闭阶段的等待配置，不代表整个进程一定在 20 秒内退出。SSE 连接在停机过程中断开后，前端按已有重连规则连接其他 Java 实例，并携带最后事件 ID 继续读取同一 turn 的 Redis Stream。

Python Worker 未实现基于 LangGraph drain 的优雅停机。当前采用 RabbitMQ 手动 ACK，Worker 停机、连接关闭后，未 ACK 的任务由 RabbitMQ 重新投递；接手 Worker 根据业务任务状态和 checkpoint 判断是否补保存、恢复执行或直接 ACK。若本轮处于 WAITING_HUMAN 且对应执行消息已经 ACK，则继续等待用户确认，不因 Worker 停机自动重投或恢复生成。

这一取舍基于现有消息重投与 checkpoint 恢复机制：drain 的主要增益是尽量让当前步骤完成并保存，从而减少发布时的重复计算和中断展示；它不替代故障恢复，也不解决数据库与 RabbitMQ 的投递一致性。当前接受停机打断未完成步骤、接手后可能重跑并按既有规则发送 restart 的成本，因此没有额外接入 drain，收益与接入维护成本相比有限。RabbitMQ 提供重投机会，不保证工具副作用恰好一次，业务保存和工具调用仍需遵守既有幂等规则。

## 16. Agent 评测方案（已上线）

慧批 Agent 已上线使用本节评测方案：测试程序位于 Python 项目独立的 `evals/` 目录，直接复用生产 Agent 代码；真实调用模型，工具 HTTP 响应通过 `httpx.MockTransport` 和固定 fixture 提供。执行轨迹使用已有 Langfuse 埋点，通过 Langfuse API 获取，不增加测试专用的内存 Trace 收集器。关键链路及故障恢复另设完整链路测试集。

### 16.1 测试分层

| 测试层 | 执行入口与依赖 | 验证范围 |
| --- | --- | --- |
| Agent 效果评测 | 测试程序在自身进程直接调用生产共用的 Python Agent；真实模型，MockTransport 替换工具 HTTP 响应 | 问题理解、工具选择及参数、回答事实、内容检查、人工确认与恢复 |
| 完整链路及故障测试 | 测试客户端调用 Java，运行测试环境中的 RabbitMQ、Python Worker、Redis Stream、checkpoint 和业务数据库，持续读取 SSE | 任务状态、历史保存、ACK、重连、重复消费和跨进程故障恢复 |

Agent 效果评测不需要模拟前端先调用 Java，也不需要启动 MQ 消费入口；完整链路测试走实际服务调用链。两类测试独立运行、分别记录结果，不能以 Python 效果评测通过代替 Java 或 MQ 故障验证。

### 16.2 目录与用例

```text
evals/
├── cases/       # 用户输入、上下文、预期行为和断言
├── fixtures/    # 工具接口的固定 HTTP 响应
├── runner/      # 执行、人工回复模拟、Langfuse 查询
├── evaluators/  # 规则断言
└── reports/     # 执行汇总及 Trace 链接
```

每条用例保存 `caseId`、用户输入、用户角色与权限上下文、固定时间、fixture 引用、预设人工回复及预期条件。模型、Prompt、工具 Schema、检查与确认逻辑均复用生产版本，不增加测试专用 Prompt 或第二套 Agent 循环。每次执行隔离 conversationId、turnId 和 checkpoint，防止上下文污染；预期答案不作为输入传给模型。

用例结构示例（字段展示用，不表示接口路径）：

```json
{
  "caseId": "query_score_001",
  "input": "查询学生S1在考试E1中的数学成绩",
  "context": {"role": "TEACHER", "currentDatetime": "2026-11-03T10:00:00+08:00"},
  "fixture": "query_score_001.json",
  "humanSteps": [],
  "expected": {
    "requiredToolCalls": [{"name": "query_score", "args": {"student_id": "S1", "exam_id": "E1"}}],
    "requiredFacts": [{"type": "score", "value": 86}],
    "mustNotWrite": true
  }
}
```

### 16.3 MockTransport 接入

Python 工具通过 HTTP 调用 Java 业务接口。工具接受可注入的 httpx 客户端，评测时注入使用 `MockTransport` 的客户端：工具参数校验、请求构造和响应解析照常执行，HTTP 传输在本进程被拦截并返回 fixture，不访问真实工具后端或其数据库。

Fixture 按 HTTP 方法、路径和业务参数匹配，允许用例明确列出的业务等价参数组合。错误路径、ID 或筛选条件必须记录不匹配，不得无条件返回正确结果。模型不负责选择 fixture；fixture 由评测上下文控制。Mock 只用于指定工具客户端，不拦截真实模型调用和 Langfuse 上报；任务状态、历史保存等非工具依赖与工具查询响应分开配置，不混用一个兜底 Mock 客户端。

### 16.4 执行与取数

```mermaid
flowchart TD
    A["读取用例与 fixture"] --> B["创建生产共用 Agent<br/>真实模型 / 注入 MockTransport / 既有 Langfuse"]
    B --> C["执行 Python Agent"]
    C --> D{"等待人工输入？"}
    D -->|"是"| E["校验确认内容<br/>提交用例预设回复并 resume"]
    E --> C
    D -->|"否，执行结束"| F["获取经过内容检查的最终回答"]
    F --> G["有限等待 Langfuse 上报<br/>查询全部相关执行记录"]
    G --> H["按用例执行规则断言"]
    H --> I["生成通过 / 失败或采集失败结果<br/>关联 Trace 与本地报告"]
```

| 数据 | 获取位置 |
| --- | --- |
| 最终用户可见回答 | 效果评测直接取得 Python 内容检查后的最终结果；完整链路通过 SSE 和 Java 历史查询接口核对 |
| 模型提出的工具名与参数 | Langfuse 模型记录中的工具调用信息 |
| 工具实际执行结果或错误 | Langfuse 工具执行记录，通过调用标识关联模型提议 |
| 人工确认和用户决定 | Python 显式上报到 Langfuse 的 `human_required`、`human_response` 业务事件 |
| 模型耗时、Token 和费用 | Langfuse 执行记录，作为运行指标，不作为数值评分 |
| 实际写入、任务状态及历史记录 | 完整链路测试中的业务查询接口或隔离测试数据库 |

每次尝试关联 evalRunId、caseId、attemptId、conversationId、turnId 和实际 Trace ID。暂停、恢复、重试生成多个 Trace 时收集全部相关记录，不要求维持一个长时间打开的 Trace。通过部署版本对应的 Langfuse Observations API 查询，读取必要输入输出和全部分页，根据父子关系、调用标识及时间还原执行过程，不能依赖接口返回顺序。

Langfuse 为异步上报，执行结束后进行有期限的等待与重查；检查执行阶段结束和必要记录完整性。记录缺失或查询失败标记为“采集失败”，不推断为工具未执行，不判定通过。模型提出调用与工具真实执行分别检查，不能把模型计划当作已发生的业务操作。

### 16.5 人工确认用例

用例在 `humanSteps` 中预置补充信息、同意或拒绝。测试程序等待 Agent 自身触发 interrupt，核对中断内容后使用本次真实返回的确认标识和预设回复恢复，不强制制造中断，不硬编码运行时 interruptId。

检查必须发生的追问或确认是否出现、是否发生额外确认、预设人工回复是否按顺序消费；同意前不能执行受控工具，拒绝后不执行该次被拒绝的动作，并由 Agent 根据拒绝结果继续处理。等待人工确认不设业务超时；自动测试自身设执行截止时间，避免异常用例无限挂起。效果评测检查 Agent 暂停与恢复；Java 的确认状态保存、用户重新进入后恢复卡片及恢复消息投递由完整链路测试验证。

### 16.6 判定规则与执行次数

评测不使用大模型评分，不计算主观或综合数值分数，不以 LLM-as-a-Judge 作为判定依据；使用规则断言，逐项记录通过或失败。日常诊断与发布回归均为每个用例执行一次，不设置三次重复运行门槛。

| 检查项 | 规则 |
| --- | --- |
| 工具选择与参数 | 核对必要工具、关键业务参数及必要先后顺序，允许声明过的等价路径 |
| 回答事实 | 按用例核对姓名、ID、成绩、金额、日期等确定事实；适用时先归一化再比较，不要求整句相同 |
| 工具失败处理 | 不编造查询结果，满足用例规定的错误提示、重试或停止行为 |
| 权限与内容检查 | 核对允许及禁止行为、链接删除、违规或检查异常后的固定话术等规则 |
| 人工确认 | 确认前不执行、同意后执行、拒绝后继续处理，预设回复对应正确中断 |
| 实际副作用 | Mock 测试核对模拟工具执行；真实落库和重复写入检查由完整链路测试承担 |

用例所有必需检查满足才通过；缺失完整观测数据时单列采集失败。规则通过只表示满足已声明的事实和行为条件，不表示开放式回答的全部语义都正确；单次执行通过不表示模型多次运行必然稳定。

### 16.7 完整链路与故障测试集

完整链路测试在隔离环境使用真实 Java、MQ、Redis、checkpoint 和业务查询/写入接口；需要构造错误的外部依赖单独替换。每个场景每次执行一次，测试实际业务结果，不只检查 Trace 或助手的成功提示。

| 场景 | 核对内容 |
| --- | --- |
| Java 输出中途重启 | SSE 客户端重连其他实例，按游标续读，不重复创建生成任务 |
| Python 执行中重启 | RabbitMQ 重投，依据业务状态和 checkpoint 恢复，必要时正确发送 restart |
| 历史已保存但 HTTP 响应丢失 | 重试保存保持幂等，不重复插入消息 |
| 保存结果后、ACK 前重启 | 重投后识别已完成，不重新生成有效结果 |
| 等待确认时离开再进入 | 恢复确认卡片，不误报执行繁忙，不自动执行受控工具 |
| 重复确认或恢复消息重投 | 同一决定不重复保存、不无条件重复执行工具 |
| 主动终止与正常完成并发 | 状态转换按条件提交结果生效，不被迟到结果覆盖 |
| 工具超时或错误 | 分类重试、反馈模型或结束任务，符合既定规则 |

已知边界如 Java 保存任务或用户决定后、投递 RabbitMQ 前宕机的补偿缺口，以及 Pub/Sub 漏通知风险，按实际边界记录测试结果，不能记作已具备自动恢复能力。Outbox 继续作为现有文档中的后续优化项。

### 16.8 报告与回归管理

报告记录代码版本、模型及配置、Prompt 版本、用例与 fixture 版本、断言版本、执行耗时、通过/失败项和 Langfuse Trace 链接。Langfuse 保留既有执行记录，本地保存用例结果及汇总，不依赖自定义内存 Trace 收集器或数值评分服务。

模型、Prompt、工具 Schema、工具结果格式、内容检查、人工确认或 Agent 流程变更时执行相关回归；关键链路变更执行对应完整链路及故障场景。报告不记录凭据或真实敏感业务数据，失败用例用于持续扩充固定回归集。

## 17. 教案生成 Workflow（已上线）

教案生成采用“模型路由 + LangGraph 固定流程 + 分章节生成 + 人工批准导出”。Python 使用 LangGraph 显式定义节点与条件边，复用持久化 PostgreSQL checkpointer、既有 RabbitMQ 执行与恢复入口，以及 Redis Stream / Java SSE 输出链路。

### 17.1 入口路由与流程编排

首次提交问题时，模型按固定结构输出意图，Python 将生成教案的请求路由到教案 Workflow，其他请求进入现有 create_agent。路由只负责选择流程，不能绕过登录身份、会话归属和工具权限校验。

人工回复、故障恢复和消息重投根据当前 turn 与 checkpoint 恢复原执行，不重新做意图路由，也不创建新的 turn。模型不需要先生成全文，再把全文放进一次工具调用参数。

```mermaid
flowchart TD
    A["用户提交问题"] --> B["模型判断意图"]
    B -->|"生成教案"| C["查询作业信息"]
    B -->|"其他问题"| O["现有 create_agent"]
    C --> D["查询知识库<br/>保留 RAG 片段、图片引用及 OSS 地址"]
    D --> E["生成教案大纲"]
    E --> F["生成当前章节并检查内容<br/>记录实际使用的片段与图片"]
    F --> G["保存章节结果、素材引用及进度"]
    G --> H{"章节是否全部完成？"}
    H -->|"否"| F
    H -->|"是"| I["整理草稿与预览"]
    I --> J["interrupt：批准当前版本导出"]
    J -->|"批准"| K["下载引用片段中的 OSS 图片<br/>解析图片占位并嵌入 Word"]
    J -->|"拒绝或要求修改"| L["根据用户意见继续处理<br/>不执行本次导出"]
    L -->|"修改草稿"| F
    K --> M["Pandoc 转换 Word，上传 OSS"]
    M --> N["Java 保存文件结果与历史、完成任务<br/>Python 发布文件和完成事件并 ACK"]
```

### 17.2 长文档分章节生成

教案长度超过模型单次输出能力时，先生成大纲，再逐章节调用模型；单章仍过长时继续拆成小节。每次调用只携带共同教学目标、大纲、当前章节需要的作业与 RAG 材料，以及必要的前文摘要，避免反复传入整篇教案或全部作业。

每个章节通过独立节点执行完成并返回状态更新，再由条件边判断下一章或进入预览；不把全部章节藏在一个没有中间保存点的长循环节点里。节点返回的章节结果与执行位置由 checkpointer 保存，大正文和素材可保存为草稿对象，checkpoint 保存可恢复的对象引用。

教案 Workflow 的执行步骤限制与原 create_agent 的最大 20 轮限制分别配置；分章节仍有实际模型调用、耗时与 Token 成本，不视为无限制生成。单次模型调用超时仍为 5 分钟，调用错误按第 11 节处理。

### 17.3 RAG 图片引用与 Word 嵌入

教案图片来自知识库 RAG 片段，不要求模型生成图片或自行寻找外部图片。检索结果包含片段正文及其图片 OSS 地址；Workflow 保留片段、图片和正文的对应关系。

| 环节 | 处理方式 |
| --- | --- |
| RAG 检索 | 返回片段 ID、正文及图片列表；图片列表包含图片 ID、OSS 地址和可用的图片说明 |
| 章节生成 | 模型生成章节，并报告实际引用的片段；需要插图时在适当位置引用该片段已有的图片 ID |
| 引用校验 | Python 校验图片属于实际引用且当前用户有权访问的 RAG 片段；模型不能凭空编造图片 ID 或下载地址 |
| 草稿保存 | 保存章节正文、使用的片段 ID、图片 ID 和插入位置；OSS 地址由检索素材映射取得，不由模型重新拼写 |
| 文件导出 | 按已批准草稿的引用下载对应 OSS 图片，替换图片占位，转换时将图片二进制嵌入 Word |
| 文件交付 | Word 上传 OSS，返回文件 ID，由 Java 校验权限并提供下载入口；Word 内图片不依赖用户再次访问原 OSS 地址 |

只使用当前教案实际引用片段中的图片，不把所有检索命中的图片自动附加到文件。同一片段多张图片按内容相关性和排版位置选用，不因片段被引用就必须插入所有图片。

RAG 片段及章节引用示例（字段用于说明内部素材协议）：

```json
{
  "chunk_id": "rag_001",
  "text": "通过图示理解一个整体的四分之一。",
  "images": [
    {
      "image_id": "img_001",
      "oss_url": "https://school-materials.oss.example.com/fractions/one-quarter.png",
      "caption": "四分之一示意图"
    }
  ]
}
```

章节正文使用内部素材占位，不直接依赖模型输出 OSS 地址：

```markdown
## 二、认识四分之一

观察下图，说一说阴影部分占整个图形的几分之几。

![四分之一示意图](asset://img_001)
```

`asset://` 是系统自己的素材引用约定，不是 Pandoc 原生的 OSS 下载协议。导出节点先根据素材映射取得真实地址，验证为允许访问的 OSS 资源后下载，重定向目标同样受校验；随后将占位替换为转换器可读取的图片资源，并按页面宽度保持比例嵌入。

图片 OSS 地址属于经过校验的结构化素材信息，不作为助手正文的普通超链接发布，因此不会被“删除文本链接”逻辑误删；这不允许任意正文链接绕过检查。教案文字、图片说明等用户可见文本沿用 Python 内容检查，RAG 图片使用受控知识库素材。下载或转换失败按既有重试、错误反馈规则处理，不把缺少所需图片或导出失败的结果报告为完整成功。

### 17.4 进度输出与前端展示

Workflow 节点通过 LangGraph 自定义流事件报告进度；Python 外层运行器接收后写入本 turn 的 Redis Stream，Java 读取并通过 SSE 转发。阶段进度与模型是否输出正文无关。

```json
{
  "type": "progress",
  "conversationId": "c1",
  "turnId": "t1",
  "step": "generate_chapter",
  "message": "正在生成第 3/8 个章节",
  "completedChapters": 2,
  "totalChapters": 8
}
```

其他实际阶段包括“已查询作业信息”“已检索相关教学素材”“教案大纲已生成”“正在下载教案引用图片”“Word 文件已生成”。进度消息用于实时展示，不逐条保存为业务历史；章节正文若需要流式展示，先经过内容检查再发布。

进度事件仍携带第 8.8 节的 turn、attempt 和输出版本关联信息，并按 Redis entry ID 重放与去重。它们不是额外的定时心跳；模型长时间没有新输出或阶段变化时，不发送假进度，前端仍按连续 60 秒无事件、仅重连一次的既有规则处理，后台继续执行。

### 17.5 导出前人工批准

整理草稿后，独立确认节点调用 interrupt，告知用户将生成 Word，并关联待批准的草稿版本。前端展示草稿预览和批准/拒绝入口；批准前不生成并上传最终 Word，内部章节草稿可以提前保存。

沿用第 14 节的人工交互协议：checkpoint 可靠保存中断状态后，Python 调 Java 保存确认提问并将任务改为 WAITING_HUMAN，发布 human_required 事件，再 ACK 当前 RabbitMQ 消息、释放 Worker。等待不设超时，active_turn_id 保留；用户重新进入可以恢复确认界面。

Java 保存用户决定并投递 resume 消息，任意 Worker 使用相同 conversationId / thread_id 和 turnId 恢复对应中断。固定 Workflow 的确认节点直接使用 interrupt，不依赖 HumanInTheLoopMiddleware。批准后进入图片处理及文件导出节点；拒绝时不执行被拒绝的导出，由流程根据用户意见继续处理。确认对应具体草稿版本，修改内容后再次请求批准，不能沿用旧版本的批准结果。

确认节点与导出节点分开，避免中断节点恢复时重新执行前置文件副作用。用户主动终止仍复用统一 Pub/Sub 通知与第 13 节状态协调规则，不能仅因前端断开而终止生成。

### 17.6 Word 生成、保存与故障恢复

Python 导出节点使用 Pandoc / pypandoc 将检查后的 Markdown 转为 Word，使用参考 Word 文件统一标题、字体、表格和页面样式。图片由导出节点下载并嵌入，临时文件处理和 OSS 上传由后端执行，不向模型开放本地文件操作权限。

| 数据或操作 | 维护方式 |
| --- | --- |
| 路由结果、大纲、章节进度、实际素材引用、确认状态 | 作为 LangGraph state 或其草稿引用，由 Python checkpointer 持久化 |
| 较大章节正文及生成文件 | Python 通过受控草稿/文件存储保存，checkpoint 保存草稿、版本及文件引用；不新增由 Python 直接修改的业务表 |
| 确认问题、用户决定、最终文件结果 | Python 通过 Java 接口保存助手消息，用户回复由 Java 保存；文件 ID、草稿版本等结果引用写入 agent_message.metadata |
| 任务开始、等待、恢复、完成或失败 | Python 通过 Java 接口报告，Java 负责业务表事务及幂等校验 |
| 前端文件展示 | 保存成功后发布 artifact 文件事件和 done；前端重新进入时从 Java 历史接口恢复文件入口 |

RabbitMQ 重投后先检查业务状态及当前 turn 的 checkpoint。已完成章节从保存结果继续，未完成节点可能重跑；不因重投重新路由或重新生成全部章节。导出以 turnId、已批准草稿版本等稳定标识做幂等，上传成功但业务保存失败时复用已有文件结果补保存，避免重复导出和重复历史消息。

业务完成时由 Java 在事务中保存最终结果消息、完成任务并释放会话；Python 确认业务保存成功后发布文件/完成通知并 ACK。若业务已完成但通知或 ACK 丢失，重投只补通知或直接 ACK，不重新生成文件。OSS 与业务数据库不具备同一事务，文件引用与上传结果须保留可恢复关联，不能仅依赖进程内变量；数据库与 RabbitMQ 的现有投递一致性边界仍见第 10 节。

参考：[LangGraph 工作流与路由](https://docs.langchain.com/oss/python/langgraph/workflows-agents)、[LangGraph interrupt](https://reference.langchain.com/python/langgraph/types/interrupt)、[自定义流式事件](https://reference.langchain.com/python/langgraph/config/get_stream_writer)、[Pandoc Word 转换与图片](https://pandoc.org/MANUAL.html)。

## 18. 长期偏好记忆（已上线）

长期记忆用于从教师、学生的自然问答、纠正和反馈中提炼稳定偏好，跨会话复用；用户不需要明确说“记住”。范围包括批改尺度、解析详略、反馈表达方式等，不建设几周或几个月以前对话的历史回忆能力，也不将教案 Workflow 的固定流程和输出要求改成由个人偏好决定。

### 18.1 短期记忆与长期偏好的关系

| 内容 | 保存位置 | 用途 |
| --- | --- | --- |
| 当前会话 messages、累计滚动摘要及执行状态 | LangGraph checkpoint | 多轮对话、压缩上下文与执行恢复 |
| 提炼后的教师 / 学生偏好 | MongoDBStore 管理的 MongoDB 集合 | 跨会话提供个性化上下文 |
| 用户可见问题、回答、确认问题与回复 | Java 业务历史表 | 历史展示和业务保存 |

短期记忆继续使用 SummarizationMiddleware：达到阈值后摘要旧消息、保留近期消息，由 checkpointer 保存。长期偏好提取改为按会话游标读取业务历史中的新增消息，并附带有界前文；不再每次将累计滚动摘要作为待提取内容，也不额外建立长期摘要表。

偏好按可信用户 ID 归属保存，内容是一条条文本，例如“A 老师作文批改较宽松”“A 老师希望作业解析更加完整”“B 老师喜欢先展示共性问题，再展示学生个体问题”。MongoDBStore 的 namespace 同时包含现有学校 / 租户、用户和角色信息，防止不同用户或角色的偏好混用；不要求为每种偏好预先定义固定布尔字段。

### 18.2 每 10 分钟扫描空闲会话

复用现有定时任务，每 10 分钟执行一次；复用现有定时任务执行记录表，增加 scan_cutoff 字段。讨论中的 conversation.update_time 对应本文 agent_conversation.updated_at，二者指同一个会话更新时间，不额外增加第二个同义字段。

| 位置 / 字段 | 含义 | 维护规则 |
| --- | --- | --- |
| agent_conversation.updated_at | 会话最近聊天活动时间 | 用户消息、助手消息保存时由 Java 更新；偏好提取不写回它，避免提取动作反过来触发扫描 |
| 现有执行记录中的任务开始时间 | 本批次何时开始运行 | 固定本批次时间，不随单个会话处理耗时变化 |
| 现有执行记录中的成功 / 失败状态 | 判断哪次扫描已成功 | 查找本定时任务最近一次成功记录，不使用失败记录推进边界 |
| 现有执行记录新增 scan_cutoff | 本批次成功扫描到的时间边界 | 本次任务开始时间减去 10 分钟；批次成功后作为下一次下界 |

本批次使用的范围是：

```text
本次 scan_cutoff = 本次任务开始时间 - 10 分钟

上次成功记录的 scan_cutoff < conversation.updated_at
且 conversation.updated_at <= 本次 scan_cutoff
```

不能直接用“updated_at 大于上次任务执行时间”筛选，否则上次尚未空闲满 10 分钟的会话，下次会因更新时间早于上次执行时间而永久漏掉。这里推进的是已扫描的时间边界，不是定时任务实际运行时间。

| 执行时间 | 上次成功 scan_cutoff | 本次 scan_cutoff | 本次查询的 updated_at 范围 | 10:05 更新后没有新聊天的会话 |
| --- | --- | --- | --- | --- |
| 10:10 | 09:50 | 10:00 | (09:50, 10:00] | 尚未选中，只空闲了 5 分钟 |
| 10:20 | 10:00 | 10:10 | (10:00, 10:10] | 被选中，已空闲 15 分钟 |

首次运行没有成功记录时，为本任务设置明确的首次扫描起点；之后按成功记录连续推进，不能每次重新取当前时间作为下界。扫描到的会话还需检查任务状态，排除排队、执行中、WAITING_HUMAN 等未结束任务；后续用户回复及任务结果保存继续更新会话时间，使其重新进入后续扫描窗口。

本流程不依赖前端关闭页面、SSE 断开或逐会话计时器来判断空闲。会话表和任务状态的查询沿用 Java 业务访问边界，长期偏好本身由 Python 直接读写。

### 18.3 会话游标与消息范围

保留第 18.2 节的 10 分钟定时扫描与空闲判断；新增关系型业务表 `agent_memory_progress`，每个 conversation 一行。会话、任务、历史和该进度表均由 Java 管理，Python 通过内部接口读取消息和推进游标；长期偏好仍由 Python 通过 MongoDBStore 保存。此游标不同于定时扫描 `scan_cutoff`，也不同于前端 SSE 事件 ID。

| 字段 | 类型 / 约束 | 作用 |
| --- | --- | --- |
| conversation_id | varchar(64)，主键 | 会话；归属通过 Java 可信身份及会话记录校验 |
| last_turn_no | bigint，可空 | 最后一次成功处理范围的轮次序号 |
| last_message_index | integer，可空 | 该轮已处理到的消息序号；两字段同时为空表示尚未处理 |
| updated_at | timestamp | 进度最后更新时间；不更新 conversation.updated_at |

游标使用字典序 `(turn_no, message_index)`：turn_no 来自 `agent_turn`，message_index 是 `agent_message` 的轮内序号。turnId 是标识而非顺序；时间戳也不作为消息游标。依赖 `(conversation_id, turn_no)` 与 `(turn_id, message_index)` 唯一约束，Java 按会话校验关联及严格排序，避免跳过、重排。可以在接口查询时按需要增加关联索引，具体索引以执行计划验证。

每次由 Java 固定从旧游标向后的连续可处理上界：只包含完整终态轮次中已持久化、顺序稳定的业务消息；排队、运行、等待人工或恢复中的轮次不得跨越。固定扫描上界 `scan_end` 后按游标顺序分页，Python 按上下文预算组成连续子批；每个子批完整处理后即可推进该批游标，全部子批完成才算整个扫描窗口成功。读到的消息缺失、接口失败或无法确认连续性时不得跨过缺失位置。用户可见的 USER/ASSISTANT 历史包括追问与用户回复；工具消息不属于此历史，必要工具事实需通过业务接口明确补充，不能假定 checkpoint 原始消息会被完整读取。确认消息不可见或失败、终止轮次如何纳入提取以既有业务历史和实际终态为准，不凭模型猜测。

**滚动读取与上下文预算：** 一次扫描可能积累很多轮对话，数据库分页只限制单次查询量，并不自动保证模型输入不超窗，禁止把所有页重新拼成一次模型调用。Java 在选定会话时固定本次扫描的目标上界 `scan_end`；Python 从已提交游标开始，按 `(turn_no, message_index)` 顺序逐页获取，应用根据当前模型上下文预算组装一个连续子批次，先处理并提交该子批次，再从新游标继续，直至处理到 `scan_end` 或遇到失败。批次预算包括系统指令、输出预留、已有偏好、少量前文和新消息；使用与模型匹配的 token 计数或保守估算并留余量，不按固定消息条数假定安全。

优先按完整轮次划分批次；每批新消息为 `(old_cursor, batch_end]`，可附带旧游标前少量有界前文并明确标记为“仅供理解，不作为本次新证据”。前文及任何摘要不得超过该批 `batch_end`；不得将当前全量滚动摘要直接放入较早批次，否则可能泄漏后续对话或重复提取。每批 LangMem 保存成功（包括判断无需修改）后，通过 Java 条件推进到该批实际完整处理的位置；游标推进成功后才能继续下一批。中途失败保留最近已成功的游标，从那里重试，不跳过剩余消息；同一次扫描的上界固定，新产生的消息留待后续扫描。

若单轮消息总量超过预算，在该轮内部按完整消息边界拆批，允许游标停在 `(turn_no, message_index)`；保留足够且有界的前文用于衔接追问和回复，不能因为轮次过大无限重试。若单条消息本身超过可用预算，不能简单截断后推进：将该消息按稳定文本偏移或段落拆成有序子段并逐段处理，记录该消息的子段进度及本次输入版本；仅全部子段成功且偏好写入完成后，才将主消息游标推进到该消息。子段进度和稳定批次标识需持久化，失败从已确认子段继续；如暂不实现子段持久化，则整条消息保持主游标不动、整条安全重试并确保每个子段在重试中被重新处理。应用负责幂等、失败记录与必要人工处理，不把消息截断视为成功。

累计滚动摘要仍供当前会话短期上下文使用，不作为每次新增长期偏好提取的默认输入：它可能包含旧内容或超过本次上界的未来内容。若后续引入摘要作为前文，必须确保覆盖边界不晚于旧游标并标记为背景；超出本次固定上界的内容不得参与本批提取。

首次接入必须明确初始化策略：需要回填时从首条可用业务历史分批处理；只处理启用后新消息时初始化到经确认的历史末尾并明确放弃此前回填。迁移不得隐式设置到当前末尾，避免静默漏数据；历史保留不足、软删或缺失应记录为无法完整回填。选择及上线执行由部署计划确认。

### 18.4 LangMem 提取归并与 MongoDBStore 保存

定时任务选中会话后，Python 使用 `create_memory_store_manager` 处理 Java 返回的新增消息，并按需附带已标记的有界前文。配置模型、MongoDBStore、可信用户 namespace 和提取指令；管理器结合查找到的已有偏好判断新增、合并或更新，保存到 MongoDB Store。用户不需要说“记住”；本次任务要求、临时表达和模型猜测不能擅自当成长期偏好。

管理器检索旧记忆的范围、数量和 Store 的搜索能力应按锁定版本和实际配置验证；不假定其自动读到所有偏好或已开启向量语义检索。对本项目少量用户偏好，可按 namespace 读取或配置合理的检索范围；不新增历史对话向量记忆索引。不预先把所有偏好直接拼入待提取消息后又假定 manager 会自动全量归并；如采用手动传入旧偏好，应明确调用接口和去重职责。

### 18.5 固定窗口、保存与重试

1. 复用现有调度器避免批次重叠；单会话同一时刻只允许一个提取任务，且同一用户多个会话依次归并，避免覆盖同一用户偏好。
2. Java 校验会话空闲和无未结束任务，读取旧游标并固定本次扫描的连续可处理上界 scan_end；Java 分页返回顺序消息与 scan_end；Python 按 token 预算确定批次 batch_end 和稳定批次标识，整个批次及前文均不越过 batch_end。处理期间新消息留给下一次；实际查询一致性与上界获取使用数据库一致读或等效方案，不长时间持锁等待模型。
3. Python 按预算完整获取当前子批、调用 LangMem、等待偏好写入成功；若模型判断无值得保留的信息，也视为该子批处理成功。不得把全部数据库分页合并为一次模型调用。
4. Python 调用 Java 进度接口，携带旧游标和本次 batch_end；Java 校验归属、范围及处理标识，以旧游标做条件更新，仅允许从旧值前进到该批上界。重复提交相同结果返回成功，竞争或过期结果不得回退游标。
5. 提取、Store 写入、历史读取或进度更新失败时不视为整个窗口成功；不得推进到未经完整处理的位置。MongoDB 偏好写入与 Java 游标不在同一事务：若前者成功、后者失败，下次可能重放该窗口。优先更新已有记忆 ID 并使用稳定窗口标识和幂等保护；模型生成及多条写入并非天然幂等，无法保证恰好一次，需记录结果、检测重复并支持重试和修复。

定时扫描边界按第 18.2 节保持：批次成功后推进 scan_cutoff，失败不推进。单会话如有失败或仍有未处理的分页窗口，不得因全局截止推进而永久漏掉：本方案选择整批判失败、不推进成功 scan_cutoff，并记录失败范围，下次重扫；已成功会话依据自身游标跳过已完成窗口。会话在处理中再次活跃或出现新消息时，新消息的 Java 写入更新 conversation.updated_at，使其进入后续扫描窗口；不得用偏好提取动作更新该时间。批次执行记录保留成功 / 失败和可排查的信息，首次运行以及历史异常更新以恢复扫描覆盖为准。

### 18.6 在线使用与架构流程

每轮提问时 Python 从 MongoDBStore 读取该用户有效偏好，整理成有界区块加入 Prompt；当前明确要求及业务规则优先，不能绕过权限或人工审批。记忆提取失败不改写原对话任务状态或历史。

```mermaid
flowchart TD
    A["每 10 分钟执行定时任务"] --> B["按 scan_cutoff 筛选空闲会话"]
    B --> C["Java 校验任务状态并读取会话游标"]
    C --> D["固定扫描上界并按 token 预算滚动分批<br/>附带有界前文"]
    D --> E["Python 调用 LangMem<br/>结合已有偏好提取归并"]
    E --> F["MongoDBStore 保存偏好"]
    F -->|"保存成功或无需修改"| G["Java 条件推进到当前批次末尾<br/>再读取下一批直至扫描上界"]
    G --> H["整批成功后推进 scan_cutoff"]
    D -->|"读取 / 提取失败"| I["记录失败，游标不前进，批次重试"]
    F -->|"保存或进度提交失败"| I
    F --> J["后续提问读取用户有效偏好"]
```

参考：[LangMem 记忆管理器](https://langchain-ai.github.io/langmem/reference/memory/)、[MongoDBStore 集成](https://docs.langchain.com/oss/python/integrations/memory/mongodb-long-term-memory)。

## 19. 超大工具结果的统一处理预案

### 19.1 适用范围与接入位置

当前业务工具通过字段筛选、限制查询范围、分页等方式控制返回大小，正常业务不预期出现工具结果超过模型上下文限制的情况。本节记录已确认的防御性预案，用于异常返回或后续工具扩展，不将其表述为已经发生的线上问题，也不据此推定新增处理逻辑已部署。

Python 在统一的工具调用中间件或工具包装层中处理结果：工具执行完成后，先检查和精简返回内容，再构造交给主模型的工具消息。不依赖文件系统、文件后端或将全文移出后再通过文件工具读取。

工具结果预算与整次模型请求预算分开检查。单条工具结果预算根据所用模型、其他输入和预留输出空间配置，不在本文写死 Token 数值；多个工具并行返回时，还需检查它们合并后的整次请求大小。

### 19.2 统一处理顺序

| 顺序 | 处理动作 | 约束 |
| --- | --- | --- |
| 1 | 检查工具结果大小 | 未超过单条结果预算时正常返回；超过时进入后续处理 |
| 2 | 确定性精简 | 按工具配置删除冗余字段、重复内容和无关技术信息；保留业务 ID、必要数值、单位、范围及错误信息，不能让模型自行猜测哪些业务字段可以删除 |
| 3 | 复核大小并按数据类型处理 | 精简后已满足预算则返回；仍超预算时，文本类使用针对性摘要，明细类返回有界结果并引导缩小范围或分批查询 |
| 4 | 再次检查处理后的大小 | 摘要同样需要复核，不能只依赖摘要 Prompt 要求；控制摘要次数、输入输出预算和超时，不无限压缩 |
| 5 | 超限或处理失败时兜底 | 返回简短、明确的工具结果，说明结果过大或摘要失败，并给出可行的缩小范围方式；让 Agent 重新规划查询，不将不完整结果描述为完整结果 |

```mermaid
flowchart TD
    A["工具执行完成"] --> B{"结果是否超过预算？"}
    B -->|"否"| G["构造工具消息，交给主模型"]
    B -->|"是"| C["按工具配置精简字段及重复内容"]
    C --> D{"是否仍超预算？"}
    D -->|"否"| G
    D -->|"是"| E{"结果类型及任务要求"}
    E -->|"长文本，允许摘要"| F["结合本轮问题生成有界摘要"]
    E -->|"必须保留准确明细"| H["返回有界明细及范围说明<br/>引导缩小范围或分批查询"]
    F --> I{"处理成功且满足预算？"}
    H --> I
    I -->|"是"| G
    I -->|"否"| J["返回简短的超限或处理失败说明<br/>由 Agent 重新规划查询"]
    J --> G
```

### 19.3 摘要与明细处理的区别

摘要是对当前这条工具结果额外调用模型进行精简，输入为本轮问题、工具名称及参数、必要任务背景和工具结果。要求围绕当前任务提取信息，保留必要的业务 ID、精确数值、单位和依据；摘要属于有损处理，不能保证保留全部明细。

如果原始结果超过摘要模型可接受的输入预算，先按记录或段落边界分块摘要，再在预算内合并；分块及合并同样设置总调用次数、Token 预算和超时上限。超出处理上限时走兜底，不将无法容纳的原文直接交给摘要模型，也不无限递归摘要。

| 用户需求 | 异常超大结果的处理方式 |
| --- | --- |
| “这次作文主要存在哪些问题？” | 可根据问题摘要大量作文与评语，提取主要问题、代表性例子及对应学生 ID |
| “逐个列出所有学生的作文成绩” | 不用自然语言摘要代替成绩明细；保留准确字段，按班级或学生范围分批查询，标明当前结果覆盖范围及是否完整 |
| 必须基于全量数据计算统计指标 | 使用能够覆盖全量数据的业务聚合或有界分批处理，不能把截断后的样本当作全量数据计算 |

明细截取按完整记录和结构边界进行，不直接截断 JSON 字符串。若只返回部分记录，应明确总数（已知时）、当前返回范围、未完整返回的事实及后续查询方式；不编造工具不支持的分页参数或统计信息。

### 19.4 与上下文压缩及现有链路的关系

统一工具结果处理层控制“新进入上下文的内容”，现有 SummarizationMiddleware 处理“累计消息历史”。二者分工不同，不能依靠压缩旧历史来保证容纳当前超大工具结果，也不能假定 SummarizationMiddleware 会自动替每个工具删除字段或反复摘要直至整次请求符合限制。

每次主模型调用前的顺序为：先处理新工具结果，再核算完整请求；达到历史摘要触发阈值时执行已有摘要逻辑，最后复核完整请求预算。完整请求包括系统指令、用户问题、摘要、保留消息、工具结果及工具定义，并为模型输出和必要余量留出空间。若仍超限，继续定位尚未受控的输入，或明确结束该次调用；不原样重复发送必然超限的请求。

替换工具消息内容时保留原有 tool_call_id 关联，避免破坏工具调用与结果的配对。该处理不重新执行已经完成的写操作，不绕过权限校验、内容检查或人工审批；Java、RabbitMQ、Redis Stream、任务状态和业务历史保存沿用既有链路。

公开实现参考：Gemini CLI 提供工具输出摘要机制，其文档中的对应配置目前仅支持 run_shell_command；OpenHands SDK 提供保留头尾并标记截断的处理，保存原文到文件为可选项。本文借鉴其摘要与有界返回机制，按慧批业务数据的准确性要求设计统一处理层，并非直接照搬代码 Agent 的截断方式。[Gemini CLI 配置](https://geminicli.com/docs/reference/configuration/)、[摘要实现](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/utils/summarizer.ts)、[OpenHands 截断实现](https://github.com/OpenHands/software-agent-sdk/blob/main/openhands-sdk/openhands/sdk/utils/truncate.py)。
