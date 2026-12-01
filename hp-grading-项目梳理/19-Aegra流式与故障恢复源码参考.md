# 19｜Aegra 流式与故障恢复源码参考

> 核查日期：2026-10-29。用户提及的名称为 aegro，本笔记暂按最符合讨论上下文的 [Aegra](https://github.com/aegra/aegra) 分析，尚待名称确认。
> 源码固定在提交 `9012768f6e13da81771164daf88dbf74c63f471b`。以下以生产模式及传统 run 级 SSE 路径为主；项目同时存在 Agent Protocol v2 的 thread 级流式路径，不能把本笔记当作所有协议版本的统一行为。

## 1. 核心结论

Aegra 把执行任务、保存最终状态、SSE 连接分开：生产 worker 执行并提交结果，SSE API 只观察输出。因此用户断线后是否继续执行是一个可选策略，不需要靠重连的 API 实例把所有 token 重新拼接后才能保存结果。该结论来自 [run_executor.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/run_executor.py) 与 [run_status.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/run_status.py)。

它的传统 SSE broker 实现使用 Redis Pub/Sub 加 Redis List 回放缓存，不是 Redis Stream；任务分发则使用另一个 Redis List 队列。见 [redis_broker.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/redis_broker.py) 和 [worker_executor.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/worker_executor.py)。

## 2. 生产任务调度与重启恢复

### 正常执行

1. API 将 run 和序列化执行参数保存到 PostgreSQL，再将 run ID 放进 Redis 任务队列。
2. `WorkerExecutor.submit()` 使用 `RPUSH`，worker 使用 `BLPOP` 领取 run ID。
3. `_acquire_and_load()` 用数据库条件更新原子领取：要求状态为 `pending` 且 `claimed_by IS NULL`，随后设置 `running`、所有者、租约到期时间，重建 `RunJob`。
4. worker 在后台执行 `execute_run()`，同时运行续租任务；不依赖 SSE 请求线程。
5. 结束时 `finalize_run()` 在数据库事务中写入状态和 output，按无其他活动 run 的条件更新 thread 状态；再向 SSE broker 发送结束事件。

来源：[任务准备](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/run_preparation.py)、[worker_executor.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/worker_executor.py)、[run_executor.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/run_executor.py)、[run_status.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/run_status.py)。

### worker 宕机

源码中的 `LeaseReaper` 周期查询 `running` 且租约到期的 run；用行锁与条件更新重新确认状态，增加 `_retry_count`，清除所有者和租约，改为 `pending` 后再次入队。超过重试预算则标记 `error`。对长时间 `pending` 的 run，它会检查任务是否已不在队列，再补投。

默认配置在官方指南中为：租约 30 秒、续租 10 秒、reaper 扫描 15 秒、后台任务最大执行时间 3600 秒、崩溃恢复重试预算 3。这里的租约心跳与 SSE 心跳用途不同。见 [lease_reaper.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/lease_reaper.py)、[worker 架构文档](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/docs/guides/worker-architecture.mdx)。

worker 的续租更新检查所有者，发现失去所有权时取消本地执行；释放租约同样检查所有者，避免旧实例清除新所有者的租约。Redis 领取异常时实现了 PostgreSQL pending 查询回退。见 [worker_executor.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/worker_executor.py)。这些机制不能自动保证外部工具的业务副作用恰好执行一次，写工具仍需要业务幂等。

### checkpoint 恢复的事实边界

官方指南描述新 worker 从最后 checkpoint 恢复；但源码核查不能直接等同于“从中断 token 或节点精确继续”：`LeaseReaper` 只增加重试计数，没有将输入改为 `None`；`RunJob.from_run_orm()` 从数据库重建原执行参数；`run_executor._resolve_input()` 返回原 `input_data` 或原 command。源码显示它会重新提交持久化的执行输入。重试到底如何与现有 checkpoint 合并、是否重复执行，取决于图、输入 reducer、command 和 durability 设置，需要专门验证。不得只凭文档的 resume 一词承诺不重复工具调用。

来源：[lease_reaper.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/lease_reaper.py)、[RunJob](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/models/run_job.py)、[run_executor._resolve_input](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/run_executor.py)。

### 发布时优雅停机

`WorkerExecutor.stop()` 等待在途任务，超过 drain 窗口后将尚未完成且非主动取消的 run 重置 pending、清租约并重新入队；停机取消在执行器中单独区分，不直接终结为用户取消。Redis 此时不可用时，数据库 pending 状态仍可供后续 reaper 补投。见 [worker_executor.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/worker_executor.py)、[run_executor.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/run_executor.py)。

## 3. 最终回答保存在哪里

`_stream_legacy()` 在流式执行中保留最新 `values` 事件作为最终图 output；`_stream_native_v2()` 类似地从 values 的 params.data 获取最终状态。`execute_run()` 将 output 交给 `finalize_run()` 保存至 PostgreSQL run 记录，成功提交之后再发结束通知。它没有依赖 SSE 接收者把所有 token 从头累计。

注意：这个 output 是图状态，不必然是一条纯文本回答；业务聊天历史展示需要依据图的 messages 等结构提取。它也没有自动包含 HP 打算放在 Java 中执行的链接过滤、内容检查等逻辑。

来源：[run_executor.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/run_executor.py)、[run_status.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/run_status.py)。

## 4. 传统 run 级 SSE：实时、回放、心跳

以下 broker 与 API 路径由主研究核查源码：

- 每个 run 有实时 Pub/Sub channel、List 回放缓存、事件计数器；事件 ID 通过 Redis `INCR` 分配。
- `_cache_event()` 使用 `RPUSH`、`LTRIM` 保留最近 10000 条事件，再设置 600 秒 TTL；每次写入刷新过期时间。这个回放缓存是有限窗口，不能当永久历史库。
- `StreamingService` 基于 `Last-Event-ID` 回放，再接实时订阅；cursor 找不到时回放现存缓存。不能据此承诺跨回放与实时切换绝对无窗口、无丢失。
- 创建并流式运行的 POST 接口支持 disconnect 策略，默认 cancel，可显式 continue；重新加入某 run 的 GET SSE 路径不同，不应混为同一断线行为。
- SSE 封装使用 `EventSourceResponse`，传入 ping 间隔和 comment heartbeat factory。配置 `KEEPALIVE_INTERVAL_SECS` 默认 5 秒；这是库内调度心跳，不是单独给每个连接手工创建 OS 线程。注释心跳不会作为普通业务事件触发原生 EventSource 的 onmessage。

来源：[redis_broker.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/redis_broker.py)、[streaming_service.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/streaming_service.py)、[api/runs.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/api/runs.py)、[core/sse.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/core/sse.py)、[settings.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/settings.py)。

## 5. 主动取消

跨实例取消分为两条路径：没有有效所有者时，API 用条件更新把活动 run 设为 interrupted 并提交线程状态；有有效所有者时，通过 Redis Pub/Sub 通知所有者取消本地 asyncio task、完成数据库终结。已终结任务不再被迟到的取消覆盖，`finalize_run()` 也只更新 pending/running 状态。

来源：[run_status.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/run_status.py)、[worker 架构文档的跨实例取消说明](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/docs/guides/worker-architecture.mdx)。

## 6. 对 HP 的可迁移结论

以下为设计推论，不是 Aegra 已提供的 Java 功能：

1. 将业务输出检查、可见内容发布、历史保存放进可恢复的 Java 后台任务，让 SSE 只读取并转发已经检查的事件。最终回答保存不再依赖用户重连。
2. 保留 turn 级 Stream 可以代替 Aegra 的 Pub/Sub + List；不必为了模仿框架更换当前传输组件。
3. Stream 保存事件，任务表保存执行参数、状态、所有者和恢复信息，两者职责不同。Pod 重启后依靠 worker/reaper 发现并重新触发处理。
4. 用户再次进入先查询 turn 状态与最终保存结果；仍在运行时重新加入流，已完成时展示最终结果；过期回放缓存不影响持久化历史。
5. HP 后续讨论更新为前端连续 60 秒无事件超时、仅自动重连一次；第二次也超时只显示临时提示，后台继续执行并保存结果。任务表、业务历史表中 Python 需要修改的内容均由 Java 提供写接口；读取业务任务信息同样经过 Java 是本次建议，尚非用户明确选择。Python 可以直接访问自己管理的 checkpoint 和 Redis。同一会话上一轮结束前不接受新问题。这些是 HP 的讨论决定或明确标注的建议，不是 Aegra 的实现。

## 7. 接管后是否自动清空旧回答（追加核查）

核查仍固定在上述提交。传统 run 级路径中，`LeaseReaper` 更新重试计数并重新投递同一个 run；`run_executor` 继续向该 run 的 broker 发布事件；`RedisBrokerManager` 使用 run_id 构造缓存与计数器 key。本次核查的恢复/发布路径没有发现“接管后发送 reset、要求前端清空本轮回答”的显式协议。`graph_streaming` 会发布包含 attempt 的 metadata，但其值取自 config.metadata.run_attempt（缺省为 1）；这不等于前端自动执行清空，也不能据此断言重试计数已自动接入该字段。

来源：[lease_reaper.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/lease_reaper.py)、[run_executor.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/run_executor.py)、[redis_broker.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/redis_broker.py)、[graph_streaming.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/graph_streaming.py)。

v2 路径将 LangGraph 原生消息事件转发进 broker，并转发 values 状态等事件；本次没有运行对应 SDK/UI，不能把服务端事件支持描述成已验证的浏览器自动清屏或重试后无重复展示。来源：[native_stream.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/event_streaming/native_stream.py)、[session.py](https://github.com/aegra/aegra/blob/9012768f6e13da81771164daf88dbf74c63f471b/libs/aegra-api/src/aegra_api/services/event_streaming/session.py)。

对 HP 的设计建议：如果恢复时必须重新生成当前未完成回答，先将带版本的 reset 写入同一 turn Stream，再发布新版本 delta；只清空当前 turn 的临时回答，保留此前历史。完整结果已在 checkpoint 中时优先补存并发送最终快照，不必重新生成。reset 需保留在回放日志中，不能仅通过一次在线回调通知；发布与保存需校验当前版本，拒绝旧执行者的迟到结果。这是自定义协议建议，不是 Aegra 已提供的功能。

本次为静态源码与官方文档核查，未运行故障注入测试，不把恢复路径描述当作所有场景下无丢失、恰好一次的实测保证。
