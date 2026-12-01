# AI 应用开发面试｜官方学习资料

面试日期为 **2026 年 11 月 23 日（周一）**。按下表点开对应章节即可，建议先完成每项的自测，再决定是否阅读拓展。时间为复习预算，包含少量动手时间。

## 先看这套视频

LangChain 官方 Academy 的 **Quickstart: LangGraph Essentials – Python** 全课约 1 小时。直接看 Module 1 的第 1–5 课，顺序是 Nodes、Edges、Conditional Edges、Memory、Interrupt / Human in the Loop。看完后用纸画一遍「生成草稿 → 人工确认 → 执行或结束」，并指出 `state`、`checkpointer` 和 `thread_id` 在哪一步起作用。 [LangGraph Essentials 官方视频课程](https://academy.langchain.com/courses/langgraph-essentials-python)

长期记忆补看 **Introduction to LangGraph – Python** 的 Module 5 第 1–2 课，分别讲短期与长期记忆、LangGraph Store。还想区分「用户画像」和「历史记忆集合」，再看第 3–4 课。想补 reducer，回看 Module 2 第 1–2 课。课程示例与项目依赖版本可能不同，用项目锁定版本和当前 API 文档核对代码。 [LangGraph 官方进阶课程](https://academy.langchain.com/courses/intro-to-langgraph) · [Module 5 官方示例 notebook](https://github.com/langchain-ai/langchain-academy/tree/main/module-5)

## 按知识点查文档

| 优先级与预算 | 知识点 | 只看这些章节 | 看完自测 |
| --- | --- | --- | --- |
| 必学 · 35 分钟 | Python 协程、任务、事件循环、阻塞 | 中文文档的「协程」「创建任务」「并发运行任务」「超时」「在线程中运行」。 [Python 官方中文文档](https://docs.python.org/zh-cn/3.12/library/asyncio-task.html) | 解释调用 `async def` 得到什么，预测连续 `await` 和 `gather()` 的耗时，再把 `asyncio.sleep` 换成 `time.sleep` 看差别。 |
| 必学 · 25 分钟 | FastAPI 异步路由、依赖、同步 SDK | 中文「赶时间吗？」和「非常技术性的细节」中的路径操作函数、依赖、其他工具函数。 [FastAPI 并发中文文档](https://fastapi.tiangolo.com/zh/async/) | 讲清楚 `async def` 路由直接调用同步 OCR SDK 会发生什么，以及异步客户端、线程池、独立进程或队列分别适合的工作。 |
| 必学 · 30 分钟 | FastAPI 接口与流式输出 | `BaseModel` 请求体示例、`Depends` 首个示例，以及 SSE 页的 What are Server-Sent Events? 和 Stream SSE with FastAPI。 [FastAPI 请求体](https://fastapi.tiangolo.com/zh/tutorial/body/) · [FastAPI 依赖](https://fastapi.tiangolo.com/zh/tutorial/dependencies/) · [FastAPI SSE](https://fastapi.tiangolo.com/tutorial/server-sent-events/) | 画出 JSON 请求如何进入图，模型输出如何用 SSE 推送，人工确认如何通过新的 HTTP 请求返回。 |
| 必学 · 30 分钟 | LangGraph Node、Edge、State、Reducer | 读 Graphs、State → Reducers、Nodes、Edges → Conditional edges。再读 `Command` 的 `update` 和 `goto`。 [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) | 写两个返回部分更新的节点，说明共享字段默认如何更新，并行节点同一步写同一字段时为什么需要合适的 reducer。 |
| 必学 · 25 分钟 | Checkpoint、Checkpointer、`thread_id` | Persistence 的 Checkpointer vs. store；Checkpointers 的 Threads、Choose how to continue a thread、Checkpoints。 [Persistence](https://docs.langchain.com/oss/python/langgraph/persistence) · [Checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers) | 说明快照保存在哪个边界，复用同一 `thread_id` 如何提交新输入、在错误后继续、提交人工结果。 |
| 必学 · 30 分钟 | `interrupt`、恢复、HITL、幂等 | Pause using `interrupt`、Resuming interrupts、Approve or reject、Rules of interrupts。 [LangGraph Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) | 画出两个 HTTP 请求的流程，涵盖批准、拒绝、应用重启以及重复点击。说清楚恢复时哪些代码会重新执行。 |
| 必学 · 30 分钟 | 长期记忆、命名空间、写入与召回 | 先读 Memory overview 的 Short-term memory、Long-term memory、Writing memories 和 Memory storage。再读实践页 Add long-term memory。 [Memory 概念](https://docs.langchain.com/oss/python/concepts/memory) · [LangGraph Memory](https://docs.langchain.com/oss/python/langgraph/add-memory) · [Stores](https://docs.langchain.com/oss/python/langgraph/stores) | 用同一用户两个 `thread_id`、另一用户一个 `thread_id`，解释怎样共享同一人的偏好和隔离不同用户的数据。 |
| 必学 · 25 分钟 | LangChain LCEL、Runnable、Chain | 读 Runnable 的 Key Methods 和 Composition，跑一遍 `RunnableLambda` 串行和并发分支示例。 [Runnable API Reference](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable) | 写出 `prompt \| model \| parser`，逐步讲输入输出，解释 `invoke`、`ainvoke`、`batch`、`stream` 和 `RunnableParallel`。 |

### 对照实际项目再读

- 有模型调用、连接复用或连接重置的追问时，看 Making Async requests、Opening and closing clients、Streaming responses。可用 FastAPI lifespan 管理在一个应用进程内共享的客户端和连接池。`BackgroundTasks` 适合响应后的轻量工作，需跨进程执行或故障后恢复的任务应考虑任务队列。 [HTTPX Async Support](https://www.python-httpx.org/async/) · [FastAPI Lifespan](https://fastapi.tiangolo.com/advanced/events/) · [FastAPI Background Tasks](https://fastapi.tiangolo.com/tutorial/background-tasks/)
- 有 Agent 工具审批的追问时，看 LangChain 的 Human-in-the-loop，了解 `HumanInTheLoopMiddleware` 和 approve、edit、reject 三种决策。自己用 `StateGraph` 定义业务审批时，优先掌握前表的 LangGraph `interrupt()`。 [LangChain HITL middleware](https://docs.langchain.com/oss/python/langchain/human-in-the-loop)
- 有 token、节点更新或自定义进度的追问时，看 LangGraph Streaming 的 `messages`、`updates`、`custom` 三种流模式，区分内部事件与对前端传输的 SSE。 [LangGraph Streaming](https://docs.langchain.com/oss/python/langgraph/streaming)
- 只有十分钟复习 Python 视频时，可选 Visual Studio Code 官方演示的 5:04–9:33，按顺序看异步的收益、`gather` 以及 FastAPI 用法。代码与异常行为以 Python 和 FastAPI 文档为准。 [Async/Await in Python 官方视频频道演示](https://www.youtube.com/watch?v=6KmSX8KGnCM&t=304s)

## 面试前纠正这几个说法

1. **协程和阻塞。** 调用 `async def` 得到协程对象，可用 `await` 执行，也可用 `create_task` 调度。`await` 等待尚未就绪的异步 I/O 时，可以挂起当前任务，让事件循环继续调度其他任务。两次连续 `await` 写在同一协程里按顺序等待。FastAPI 管理的同步路由和依赖会进入线程池，路由里自行调用的同步函数按普通 Python 方式执行。 [Python 协程与任务](https://docs.python.org/zh-cn/3.12/library/asyncio-task.html) · [FastAPI 并发](https://fastapi.tiangolo.com/zh/async/)
2. **State 和 checkpoint。** State 是图中共享的数据。节点返回局部更新，reducer 决定字段怎样合并。Checkpointer 在 super-step 边界保存快照，并按 `thread_id` 跟踪。一个 super-step 可以有多个同时安排执行的节点，因此不能笼统说每个节点都对应一个完整 checkpoint。 [Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers)
3. **中断和恢复。** `interrupt(payload)` 交给调用方一个待处理的输入请求。加载同一线程的状态，再用 `Command(resume=answer)`，`answer` 会成为节点内该次 `interrupt()` 的返回值。节点从头重新跑，审批前的副作用可能重复。审批放独立节点，业务写入放到批准后的节点，并用业务操作 ID 对写入去重。默认 `invoke` 结果的中断字段是 `__interrupt__`，官方页内另一套 `stream_events(..., version="v3")` 示例使用流对象的 `interrupts`。 [LangGraph Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
4. **长期记忆。** 先确认值得保存的稳定事实，例如用户明确说「默认用中文答复」。以认证得到的租户和用户 ID 划分命名空间，把偏好按确定的 key 更新；大量非结构化历史可按相关性检索，再选少量结果拼入 prompt。实时提取能立刻读到新偏好，也会增加响应耗时；后台更新可减少主请求负担，会有更新延迟。`InMemoryStore` 适合演示，跨进程重启要使用持久化后端。`thread_id` 管同一线程的状态；用户命名空间管理跨线程偏好。 [Memory 概念](https://docs.langchain.com/oss/python/concepts/memory) · [Add long-term memory](https://docs.langchain.com/oss/python/langgraph/add-memory) · [Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)
5. **LCEL 和旧版 Chain。** LCEL 是 LangChain Expression Language，`A | B` 以 A 的输出作为 B 的输入；`RunnableParallel` 把同一个输入发给几个分支，返回按名称组织的结果。`ainvoke` 是异步入口，实际实现可能使用线程池包装同步代码。旧资料里的 `LLMChain` 在 LangChain v1 迁移到了 `langchain-classic`；LCEL 的 Runnable 仍可从 `langchain_core` 使用。 [Runnable API](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable) · [LangChain v1 迁移指南](https://docs.langchain.com/oss/python/migrate/langchain-v1)
6. **FastAPI SSE 版本。** 文档里的 `fastapi.sse.EventSourceResponse` 自 FastAPI 0.135.0 引入。面试时项目的流式接口按实际 `requirements` 或锁文件描述。 [FastAPI SSE](https://fastapi.tiangolo.com/tutorial/server-sent-events/)
