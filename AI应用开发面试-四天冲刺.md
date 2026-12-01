# AI 应用开发面试四天冲刺

面试时间为 **2026 年 11 月 23 日周一**。按周四晚 2 小时、周五 3 小时、周六 3 小时、周日 3 小时、周一面试前 30 分钟安排。题目优先级来自简历措辞与技术主张，并非对具体公司题库的预测。

## 1. 简历风险与学习顺序

| 优先级 | 简历里触发追问的内容 | 优先补到什么程度 |
| --- | --- | --- |
| P0 | 慧批 Agent 的 ReAct、人工确认、Checkpoint、跨重启恢复 | 白板画出 `model → tools → model`，能说明图的状态、审批接口如何恢复、节点重跑和业务写入如何去重 |
| P0 | “熟练使用 Python、FastAPI 构建 AI 应用服务” | 能当场写 `async def` 路由和 Pydantic 请求体，解释并发、阻塞、超时、取消，以及生成任务和 SSE 连接的生命周期 |
| P0 | “长期记忆”“多轮对话” | 能从用户新开会话的例子讲完整的提取、去重、存储、加载和 prompt 注入过程，答出身份隔离和失败重试 |
| P1 | “熟悉 LangChain Core、Pydantic”，以及 ReAct 工具封装 | 能手写 LCEL 小链，讲清 `Runnable`、`invoke/ainvoke/astream`，分清工具 schema 和工具执行 |
| P1 | “2W+ 文档、混合召回、RRF、Rerank、VikingDB” | 能解释一次真实查询、版本过滤、为什么需要融合和精排，并给出评测口径 |
| P1 | 异步重批一致性、知识点打标 2 分钟到 30 秒、妙想规划式 Agent | 各准备一个可追问的案例；明确个人交付、异常处理、指标样本和统计口径 |

**第一件事是统一慧批链路口径。** 简历写“Java 后台消费 Python 模型流”，最新架构笔记把 Java 直接消费 Python HTTP 流标为早期方案，记录的链路是 `Java → RabbitMQ → Python Worker → Redis Stream → Java SSE`。面试前按当时上线版本核对：任务是谁发起的，Python 输出写到了哪里，前端重连读哪里，自己改过哪一段。能确认 PostgreSQL checkpointer、MongoDBStore、LangMem 和中间件的部署范围再报具体实现；无法复核的字段或配置按设计口径讲。业务接口、数据协议、权限、联调和上线交付都有独立的个人贡献可讲。[慧批架构 §1、§5、§9、§14、§18](<hp-grading-项目梳理/20-Agent消息链路与故障恢复架构.md>) · [个人贡献边界 §2](<hp-grading-项目梳理/08-HP简历项目表述与事实边界.md>)

## 2. 按 11.5 小时执行

| 日期 | 时间怎么花 | 当天闭卷验收 |
| --- | --- | --- |
| **11/19 周四** | 45 分钟学 Python 协程、事件循环和阻塞；45 分钟写 FastAPI 请求体和异步接口；30 分钟对着简历画 Java/Python/MQ/Redis/SSE 链路 | 可解释 `await f(); await g()` 为什么通常串行，写出并发和超时；可区分 `def` 路由与 `async def` 里直接调用同步 SDK |
| **11/20 周五** | 45 分钟学 State、Node、Edge、Reducer；35 分钟画 ReAct 和固定流程；70 分钟跑通审批练习；30 分钟闭卷讲 checkpoint、故障重跑和幂等 | 从空白写出图结构，用同一 `thread_id` 暂停后恢复，能指出恢复时哪段代码可能重跑 |
| **11/21 周六** | 60 分钟看短期/长期记忆与 Store，画自己项目的记忆读写；35 分钟写 LCEL；55 分钟演练 SSE 断线、Worker 宕机和审批；30 分钟回答记忆追问 | 两分钟讲完记忆写入和读取；能解释“第 11 轮有没有发给模型前 10 轮工具结果” |
| **11/22 周日** | 45 分钟复习 RAG 和指标；45 分钟复核上线链路、个人贡献、一个故障案例；45 分钟模拟面试；45 分钟回看录音并重答最弱三题 | 90 秒讲项目；白板画一条链路；每个量化指标能交代来源和口径 |
| **11/23 周一** | 面试前 30 分钟复述架构、审批与记忆，口头走一遍异步代码 | 不看资料讲一遍“用户确认后，Worker 写成功但在保存图进度前崩了，会怎样” |

如果总共只有 **6 小时**，用 90 分钟学 Python/FastAPI，120 分钟跑 LangGraph 审批和恢复，60 分钟讲长期记忆与项目链路，30 分钟写 LCEL，60 分钟做 RAG 与模拟面试。每个时段至少留 5 分钟闭卷复述。

## 3. 每个知识点去哪里学

| 学习内容 | 只看这些章节或示例 |
| --- | --- |
| Python 异步 | 中文官方《协程与任务》，看“协程”“创建任务”“任务取消”“任务组”“并发地运行任务”“超时”“在线程中运行”。`TaskGroup` 用 Python 3.11+。 [Python 3.12 官方文档](https://docs.python.org/zh-cn/3.12/library/asyncio-task.html) |
| FastAPI | 先看“并发和 async / await”里的路径操作、依赖和普通工具函数，再抄“请求体”的基础示例。流式练习可看 StreamingResponse。 [异步](https://fastapi.tiangolo.com/zh/async/) · [请求体](https://fastapi.tiangolo.com/zh/tutorial/body/) · [StreamingResponse](https://fastapi.tiangolo.com/advanced/custom-response/#streamingresponse) |
| LangGraph 图和 ReAct | 看 Graph API 的 State、Reducers、Nodes、Edges，再看 Quickstart 的 Graph API 版本，手画 `should_continue` 的两个分支。 [Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Quickstart](https://docs.langchain.com/oss/python/langgraph/quickstart) |
| Checkpoint / HITL | 阅读 Checkpointers 的 thread 和 checkpoint，Interrupts 的暂停、恢复、恢复时的节点重执行；再看 LangChain 的 HITL 示例，理解工具级 `approve/edit/reject` 取决于具体配置。 [Checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers) · [Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) · [HITL 中间件](https://docs.langchain.com/oss/python/langchain/human-in-the-loop) |
| LCEL / Chain | `LECL` 的正确缩写是 **LCEL**，全称 LangChain Expression Language。看 `Runnable` 文档的 Key Methods 和 Composition，理解 `RunnableSequence`、`RunnableParallel`。看到旧 `LLMChain` 课程时，用下面的小链先掌握当前 `Runnable` 写法。 [Runnable](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable) |
| 长期记忆 | 看 Store 的 `namespace/key`、跨 thread 访问和可选语义检索，再读自己项目架构 §18 的写入和读取。 [LangGraph Stores](https://docs.langchain.com/oss/python/langgraph/stores) · [LangChain 长期记忆](https://docs.langchain.com/oss/python/langchain/long-term-memory) · [MongoDBStore](https://docs.langchain.com/oss/python/integrations/memory/mongodb-long-term-memory) |
| RAG | 先手算一次 RRF，理解它使用名次，再看 VikingDB 标量过滤和混合检索。用自己的项目回答 BM25 在哪跑、RRF 在哪做、Reranker 对什么打分。 [Elastic RRF](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion) · [VikingDB 检索能力](https://docs.volcengine.com/docs/vector-database-vikingdb/overview-of-retrieval-capabilities?lang=zh) |

**视频先看约一小时的官方短课。** LangGraph Essentials 的 Module 1 只看 Lesson 1–5，覆盖 Nodes、Edges、Conditional Edges、Memory 和 Interrupt/HITL。跨会话记忆再补 Introduction to LangGraph 的 Module 5 前两节。每看一节就运行或重画一次，课程里的 API 写法用当前文档对照。[LangGraph Essentials](https://academy.langchain.com/courses/langgraph-essentials-python) · [Introduction to LangGraph](https://academy.langchain.com/courses/intro-to-langgraph) · [官方学习资料与章节索引](AI应用开发面试-官方学习资料.md)

## 4. 面试高频追问与答题要点

### Python 与 FastAPI

1. **`async def` 调用时发生什么？`await` 后一定切换吗？** 调用得到协程对象。协程被 `await` 或调度进 Task 后执行，遇到尚未就绪的可等待操作时可把执行权交回事件循环；如果结果已就绪，可以直接继续。解释 I/O 并发时，用“同时等模型、向量检索或数据库”的例子。
2. **`async def` 里直接用 `requests`、`time.sleep()` 会怎样？** 会阻塞所在事件循环。优先使用异步客户端和 `await asyncio.sleep()`；只有同步 I/O SDK 可用时，可有限度地用 `asyncio.to_thread()` 隔离。FastAPI 调度普通 `def` 路由和依赖时会用线程池，自己在异步函数里直接调普通函数仍然直接运行。CPU 重任务可考虑进程或独立 Worker。
3. **两个工具并发，怎么控制超时和失败？** 可用 `gather` 收集结果，用 `TaskGroup` 在一个子任务抛出普通异常时取消其余未完成的任务，用 `Semaphore` 限制并发。说清部分成功能否继续，取消时用 `finally` 释放资源；外部系统已经接受的请求或写入可能继续执行。练习接口用 Pydantic 校验请求，超时单独处理。
4. **SSE 断开、主动取消、Worker 重启分别如何处理？** SSE 断开是展示连接断开，重连可按事件 ID 回放；后台独立任务继续。用户主动取消走业务状态和取消信号。Worker 重启依赖重新接手任务和持久化 checkpoint。最终完整结果由业务层保存；单靠 FastAPI `BackgroundTasks` 或内存 Task 无法提供跨进程恢复。

### LangGraph 与 LangChain

5. **Node、Edge、State、Reducer 是什么？** Node 读当前状态并返回部分更新，Edge 负责执行顺序或路由，State 是图中的工作数据结构，Reducer 按字段决定如何合并更新。没有追加型 reducer 的普通字段通常被新值覆盖；同一步多节点写一个字段时要设计合并规则。消息用 `MessagesState` 或 `add_messages` 时还要注意按消息 ID 合并。
6. **ReAct 怎么循环？为什么还需要固定 Workflow？** 模型生成工具调用及参数，工具节点校验并执行，`ToolMessage` 带对应调用 ID 回给模型；没有工具调用或碰到终止条件则结束。教案的大纲、逐章生成、检查、批准、导出可以按确定步骤编排；自由问答允许模型选择下一步工具。准备说明业务权限如何落在服务端，以及循环上限和工具超时。
7. **Checkpoint 保存什么，恢复从哪开始？** Checkpointer 按 thread 持久化图的状态与执行进度，检查点以 super-step 为边界；框架也可保存同一步中已成功任务的 pending writes。尚未完成的节点可能重跑。SSE token 续传靠应用自己的事件流；正在生成的模型请求没有靠 checkpoint 从半截 token 续算的保证。
8. **`interrupt()` 和 HITL 怎么工作？** `interrupt(payload)` 暂停并将可序列化的审批信息返回给调用方。服务端校验身份、会话、当前待审批操作和参数，使用原 `thread_id` 提交 `Command(resume=决定)`。恢复时所在节点从开头执行，`interrupt()` 在这次调用中返回人给的值。工具审批、主动澄清和教案节点暂停可以共用这一机制；在任意 `except Exception` 中吞掉 interrupt 会破坏暂停语义。
9. **确认了两次，或工具写完后 Worker 崩了怎么办？** 审批记录绑定明确操作、目标及参数版本，业务状态用条件更新处理重复确认。写工具由业务端用稳定 `operation_id` 去重，持久化写入结果或用唯一约束与事务保护。审批前没有写副作用。写成后若 checkpoint 尚未落盘，新 Worker 可能重复调用，但相同操作能得到原结果；RabbitMQ 重投和图恢复都容许重试。
10. **Chain、LCEL、Agent 如何区分？** Chain 是把一组执行单元组成一个过程。LCEL 可用 `|` 把实现 Runnable 接口的步骤串起来，`invoke` 同步、`ainvoke` 异步、`batch` 处理多输入、`stream/astream` 流式消费。`ainvoke` 的底层有时会用线程池适配同步实现。Agent 根据模型输出决定下一步工具和是否继续循环；LangGraph 可显式定义该循环、路由和持久化。LCEL 小链也能作为图中一个节点。

把三种调用练到能闭卷写出来：正常发新消息是 `invoke(input, config)`，失败后在同一 thread 重试未完成工作可用 `invoke(None, config)`，人工审批恢复用 `invoke(Command(resume=decision), config)`。用 `get_state(config)` 看已保存的状态和下一步，并按项目锁定的版本验证调用细节。[Checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers) · [Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)

### 长期记忆与项目细节

11. **短期记忆、长期记忆、历史和 RAG 放哪？** 当前 thread 的消息和摘要在图 state，checkpointer 负责持久化；跨会话偏好按可信租户、用户和角色存入 Store；业务消息供页面历史和追溯；教学 RAG 保存教材知识并按当前查询取证据。判断第 11 轮模型看到什么，要查模型调用的实际输入、摘要规则和被取出的偏好。
12. **慧批长期记忆到底怎么写入和读取？** 以项目笔记 §18 为复习口径。定时扫描空闲会话 → Java 按会话游标返回已结束轮次的增量消息 → Python 按 token 预算组批 → LangMem 结合旧偏好提取和合并 → MongoDBStore 写成功再推进游标。下一次请求按可信身份取有效偏好，与近期消息一起有界地放入 prompt。例如老师多次要求“先讲班级共性问题，再讲个体”，下次新会话可复用；本轮明确指定的格式优先。 [项目架构 §18](<hp-grading-项目梳理/20-Agent消息链路与故障恢复架构.md>)
13. **为什么用会话游标？写入成功、游标推进失败呢？** 游标按 `(turn_no, message_index)` 精确记录处理进度；定时扫描时间边界用于选会话，任务恢复时需要两者各自推进。跨 MongoDB 和 Java 业务库的写入可能部分成功，重试允许重放同一窗口。用稳定窗口/记忆 ID、条件更新和去重来管理结果；用户偏好冲突按证据和新旧归并，并准备解释更正或删除路径。Store 提供保存与查找，应用决定何时提取、查哪些、何时注入。少量有效偏好按 namespace 读取即可，语义索引按需配置。
14. **教学 RAG 为什么用 BM25、Dense、RRF、Rerank？怎么证明有效？** 以指定教材版本的数学题为例，解释元数据怎么过滤，BM25 如何补关键词、Dense 如何补语义近似、RRF 如何按名次融合，Reranker 如何重新评分。准备同一组标注查询上 `BM25 / Dense / 混合 / 混合+重排` 的比较思路，讲 `Recall@K`、`MRR` 或 `nDCG` 选一个，以及回答引用正确率和延迟；已做与设想中的评测用各自的证据表述。
15. **为什么从两分钟降到约 30 秒？RabbitMQ 回调乱序怎么修？** 第一题讲候选知识点缩小后，模型仍调用多次却降低总耗时，并准备层间误筛、样本和平均值口径。第二题讲“旧版本慢、新版本快”的复现顺序，以及写结果时如何原子比较版本。操作去重、旧结果防覆盖各有自己的业务约束。对妙想项目另备一分钟，说明任务规划、工具调度和 SSE 停止，作为跨项目对照。

## 5. 三个低成本手练

1. **Python/FastAPI，25–40 分钟。** 写 `POST /ask`，用 Pydantic 接收 `question`，把两个 `await asyncio.sleep(0.15)` 的假查询串行运行，再用 `gather` 并发，比较约 0.30 秒和 0.15 秒。把其中一个改成 `time.sleep(0.15)`，用两个同时发起的请求观察阻塞。给一项添加超时和 `try/finally`，用 `/docs` 试一次非法参数。
2. **LangGraph，45–70 分钟。** 照 Interrupts 文档写 `START → propose → approve → apply 或 END`。State 有 `draft` 和 `approved`，`approve` 调用 `interrupt({"draft": state["draft"]})`，返回 `{"approved": decision}`，用条件边路由。用 `InMemorySaver` 编译，首次 `invoke` 看到暂停，原 `thread_id` 用 `Command(resume=True)` 进入 apply；另开线程测试拒绝。把一条 `print` 放到审批节点最前面，观察审批后执行第二次。练习中的 InMemorySaver 只覆盖进程存活期间；如果还有时间换 SQLite checkpointer，用同一个数据库文件测试跨进程恢复。 [Interrupts 示例](https://docs.langchain.com/oss/python/langgraph/interrupts) · [Checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers)
3. **LCEL 与记忆，25–30 分钟。** 执行下面的无模型小链，口头说明每步输入输出，再说真实版 `prompt | model | StrOutputParser()` 的数据流。然后用两张纸模拟 thread A、thread B，写一条 A 中提取出的偏好，描述 B 如何按用户读到它；更换用户后确认读不到。 [Runnable 一次输入、多步串联](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable)

```python
from langchain_core.runnables import RunnableLambda

extract_question = RunnableLambda(lambda data: data["question"].strip())
format_question = RunnableLambda(lambda question: f"请解释：{question}")
chain = extract_question | format_question
print(chain.invoke({"question": " checkpoint "}))
```

## 6. 周日晚的 45 分钟模拟面试

项目介绍可以从这段起步，换成你能证实的用例和个人交付。

> 慧批教学 Agent 帮老师从作业批改和学情数据里找教学问题。比如老师问最近几次作业里全班最常见的错误，Agent 先调用学情工具，由业务服务计算错题分布和正确率，再检索教材与讲解资料，最后用模型组织解释。我在这个项目里参与 Agent 工具定义、编排和 RAG，负责业务接口、数据协议与联调交付。面试里我可以重点展开 [自己负责的一个工具或故障]，讲它怎么做权限校验、错误处理和上线验证。

- 0–8 分钟，项目介绍加一轮追问。说清用户问题、业务事实来源、Agent 做什么和自己做了什么。只选一条用例贯穿，比如“老师分析最近两次作业，确认后修改一道题的标注”。
- 8–23 分钟，白板画图并模拟两个故障。先问“收到确认后如何继续”，再问“写成功但返回前杀掉 Worker，前端看到的半截内容怎么办”。
- 23–33 分钟，写最小异步 FastAPI 路由或审批图，逐行解释阻塞、状态更新和恢复。
- 33–42 分钟，追问长期偏好冲突与跨用户隔离，再讲一题混合检索评测。
- 42–45 分钟，为薄弱题各写一句开头。每题按“场景 → 实现 → 失败边界 → 如何验证”回答，基础概念 30 秒，项目题 60–90 秒，等面试官继续追问再展开。
