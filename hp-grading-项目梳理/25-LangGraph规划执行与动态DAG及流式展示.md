# LangGraph 规划执行、动态 DAG 与前端流式展示

> 整理日期：2026-11-10。本文汇总本次对话中的架构讨论，并统一术语、补全代码之间的关系。内容是技术方案说明，不代表 HP-Grading 当前仓库已经实现这些能力。代码片段用于说明接入方式，未在项目中安装依赖或进行集成验证。

## 1. 核心结论

1. ReAct 和 Plan-and-Execute 可以组合：外层规划任务，任务内部用 ReAct 完成工具调用。
2. Plan-and-Execute 可以只维护顺序任务列表，不一定要生成任务依赖图。
3. 如果 Planner 生成完整、合法的 DAG，可以通过一层通用转换代码构建 LangGraph 的节点和边，再编译执行。
4. 整张图由 LangGraph 运行时调度；ReAct Executor 每次收到的是当前任务说明及上下文，不是整张任务图。
5. 每个节点都需要执行函数，但执行函数可以是普通 Python 函数、工具调用、一次 LLM 调用或 ReAct 循环。
6. 一个 FastAPI 服务可以并发运行多个图；同一个已编译的图也可以承载多次独立运行。
7. 外层 Planner / Execute / Replanner 图，在 Execute 中调用动态任务图，是合理的子图结构。
8. 前端通过最外层图的流式接口接收过程事件，再由 FastAPI 通过 SSE 等协议转发。

## 2. ReAct 与 Plan-and-Execute 的区别

| 对比 | ReAct | Plan-and-Execute |
| --- | --- | --- |
| 主要流程 | 模型决定行动 → 工具执行 → 观察结果 → 再决定 | 生成多步计划 → 执行步骤 → 检查并更新计划 |
| 计划表示 | 可以在上下文中规划，但通常不独立管理完整计划 | 显式维护步骤列表或任务图 |
| 优点 | 接入简单，适合根据新信息逐步探索 | 长任务目标更清楚，便于跟踪进度、检查遗漏、分配工作 |
| 缺点 | 长任务可能绕路、重复调用工具或偏离目标 | 增加规划与状态管理开销，错误计划需要修正 |
| 并行能力 | 现代工具调用 Agent 也可以并行调用独立工具 | DAG 形式可以表达跨任务依赖与并行，但不是所有实现都自带 |
| 成本与延迟 | 取决于模型调用轮数、工具耗时和上下文规模 | 可能通过批处理、并行和小模型执行降低成本，但不保证更便宜或更快 |

ReAct 也能考虑全局计划；Plan-and-Execute 也能根据新结果重规划。两者的重要区别是有没有把计划作为独立状态管理。

一个常见组合是：

```text
Planner：拆解整体目标
    ↓
Executor：执行当前任务，内部使用 ReAct
    ↓
Replanner：决定结束、调整剩余任务或生成下一轮计划
```

这里的 Planner、Executor、Replanner 是职责划分，不要求每个职责都对应独立常驻的 Agent 实例。

## 3. 两类图，以及两种“动态”

### 3.1 控制流程图和任务依赖图

| 图 | 示例 | 环的含义 |
| --- | --- | --- |
| 外层控制流程图 | Planner → Execute → Replanner → Execute | 重复执行或重规划，通常是合理的控制循环 |
| 本轮任务依赖图 | 任务1、2完成后执行任务3 | DAG 调度要求无环，否则可能相互等待 |
| 任务内部 ReAct 图 | 模型 → 工具 → 模型 | 在当前任务内部反复选择行动 |

基础 Plan-and-Execute 可以只维护 `plan: list[str]`，每次执行第一步，再根据结果更新计划。它不需要动态构建任务 DAG。

### 3.2 每个请求不同，与执行过程中改变

- **每个请求生成不同 DAG**：生成完整计划 → 校验 → 构图 → 编译 → 执行。
- **同一次执行过程中不断改变计划**：需要阶段边界、重规划和已完成结果复用等设计。不能假设修改已经编译的 builder 会改变当前正在运行的图。

频繁重规划时，也可以保留一个固定的调度图，把任务计划、依赖与完成状态作为 State 数据管理。这样不要求每一轮都将所有任务映射成独立的 LangGraph 节点。

## 4. 五节点 DAG 的编排

讨论中的依赖关系是：

| 任务 | 前置依赖 |
| --- | --- |
| 1 | 无 |
| 2 | 无 |
| 3 | 1、2 |
| 4 | 2 |
| 5 | 3、4 |

```mermaid
flowchart LR
    S[开始] --> A[任务1]
    S --> B[任务2]
    A --> C[任务3]
    B --> C
    B --> D[任务4]
    C --> E[任务5]
    D --> E
    E --> F[结束]
```

假设五个节点已经注册，边的定义如下：

```python
from langgraph.graph import START, END

builder.add_edge(START, "1")
builder.add_edge(START, "2")
builder.add_edge(["1", "2"], "3")
builder.add_edge("2", "4")
builder.add_edge(["3", "4"], "5")
builder.add_edge("5", END)

graph = builder.compile()
```

`add_edge(["1", "2"], "3")` 表示任务1和任务2都完成后，才触发任务3。这种列表形式是 AND 汇合，不应简单替换成两条独立的入边；当分支长度不同时，两种写法的触发行为可能不同。

### 4.1 LangGraph 具体负责什么

| 问题 | 处理方式 |
| --- | --- |
| 模型有没有生成正确的业务依赖 | 由任务规则、Planner 和必要的业务校验决定 |
| 引用了不存在的任务、ID重复 | 构图前校验 |
| 任务依赖图是否有环 | 可以用 Python 标准库 `graphlib.TopologicalSorter.prepare()` |
| 前置任务是否完成、后续节点何时运行 | 按已声明的边交给 LangGraph |
| 多个节点写入同一 State 字段 | 配置 reducer 合并更新 |
| 没有数据依赖的任务是否可以安全并行 | 还要考虑文件、数据库等共享资源冲突 |

`builder.compile()` 不能代替模型生成的任务 DAG 的完整合法性校验。LangGraph 本身允许循环控制流程。

### 4.2 超级步会影响启动时机

对于这张图，典型推进过程是：

```text
第1步：任务1、2并行运行，等待这一批完成
第2步：任务3、4并行运行，等待这一批完成
第3步：运行任务5
```

如果任务2一秒完成，任务1一分钟完成，任务4通常仍需等待第一超级步结束后启动。业务依赖只需要任务2，不代表运行时会在任务2结束的一瞬间启动任务4。

如果要求“任意前置任务完成后，马上释放刚满足依赖的后继任务”，可以使用 `TopologicalSorter.get_ready()` / `done()` 配合异步执行器实现完成事件驱动的调度。图算法仍由标准库提供，但需要接入任务执行与失败处理。它也可以被封装成外层 LangGraph 的一个执行节点。

## 5. Planner 应该生成什么数据

依赖关系之外，还需要任务本身的说明。可以约定如下格式：

```json
{
  "tasks": [
    {"id": "1", "instruction": "查询产品A的价格", "depends_on": []},
    {"id": "2", "instruction": "查询产品B的价格", "depends_on": []},
    {"id": "3", "instruction": "比较两款产品价格", "depends_on": ["1", "2"]},
    {"id": "4", "instruction": "分析产品B是否满足预算", "depends_on": ["2"]},
    {"id": "5", "instruction": "综合价格与预算分析给出建议", "depends_on": ["3", "4"]}
  ]
}
```

转换程序负责把任务映射到执行函数，把 `depends_on` 映射为边。Planner 输出不会自动变成可执行 Python 代码，也不应依靠模型生成任意代码来注册节点。

### 5.1 可复用的 DAG 构图函数

下面展示构图层的核心逻辑。约定输入已通过任务格式校验；`state_schema` 和 `node_factory` 由业务侧提供。

```python
from graphlib import TopologicalSorter
from langgraph.graph import StateGraph, START, END


def build_plan_graph(tasks, state_schema, node_factory):
    if not tasks:
        raise ValueError("计划不能为空")

    task_ids = [task["id"] for task in tasks]
    if len(set(task_ids)) != len(task_ids):
        raise ValueError("任务ID不能重复")
    if any(not task_id or task_id in {START, END} for task_id in task_ids):
        raise ValueError("任务ID为空或使用了保留名称")

    dependencies = {
        task["id"]: list(task["depends_on"])
        for task in tasks
    }
    all_parents = {
        parent
        for parents in dependencies.values()
        for parent in parents
    }

    unknown = all_parents - dependencies.keys()
    if unknown:
        raise ValueError(f"依赖了不存在的任务: {sorted(unknown)}")

    # 有环时抛出 CycleError，执行前应将无效计划交回修正。
    TopologicalSorter(dependencies).prepare()

    builder = StateGraph(state_schema)
    for task in tasks:
        builder.add_node(task["id"], node_factory(task))

    for task_id, parents in dependencies.items():
        if parents:
            builder.add_edge(parents, task_id)
        else:
            builder.add_edge(START, task_id)

    for task_id in dependencies.keys() - all_parents:
        builder.add_edge(task_id, END)

    return builder.compile()
```

这个函数适用于执行前已有完整 DAG、所有已列出的任务都会执行的情况。若任务可以被条件跳过，固定等待所有前置节点的 AND 汇合需要重新设计。

## 6. Node Factory、ReAct 输入与结果返回

### 6.1 Node Factory 是普通函数

“Node Factory”只是本次讨论中对辅助函数的称呼，不是某个必须安装的组件，也不是这里特指的 LangGraph 内置 API。

它的作用是：输入任务说明，返回一个执行该任务的节点函数。

```text
任务3的描述
    ↓
make_task_node(task)
    ↓
返回 run(state, config) 函数
    ↓
LangGraph 调用该函数时，读取前置结果、执行当前任务、返回状态更新
```

### 6.2 ReAct 接收当前任务的消息

任务3的 ReAct Executor 可以收到：

```text
总体目标：比较产品A、B，并结合预算给出购买建议。
当前任务：比较两款产品价格。
前置结果：产品A为3000元，产品B为3500元。
请完成当前任务，并返回价格比较结果。
```

这个输入由程序组织成 `messages`。它仍然是普通 Agent 输入，不需要让 ReAct 解析整张图或承担全局依赖调度。

五个节点可以共用一个 ReAct Executor 定义，每次传入各自的任务消息。只有需要逐步探索、根据工具结果继续决定行动的任务才有必要使用 ReAct。

| 节点工作 | 可选择的执行方式 |
| --- | --- |
| 查询价格 | 直接调用 API |
| 比较已知价格 | 普通 Python 函数 |
| 搜索资料并判断适用性 | ReAct 循环 |
| 综合已有结果生成文字 | 一次 LLM 调用 |

### 6.3 State 与节点工厂示例

```python
import json
from typing import Annotated, Any, TypedDict
from langgraph.config import get_stream_writer


def merge_dict(left: dict, right: dict) -> dict:
    return {**left, **right}


class TaskState(TypedDict):
    goal: str
    plan_version: int
    results: Annotated[dict[str, Any], merge_dict]
    task_status: Annotated[dict[str, str], merge_dict]


def make_task_node(task):
    async def run(state, config):
        writer = get_stream_writer()
        task_id = task["id"]
        event_base = {
            "task_id": task_id,
            "plan_version": state["plan_version"],
        }
        writer({**event_base, "type": "task_started"})

        inputs = {
            parent: state["results"][parent]
            for parent in task["depends_on"]
        }
        prompt = (
            f"总体目标：{state['goal']}\n"
            f"当前任务：{task['instruction']}\n"
            f"前置结果：{json.dumps(inputs, ensure_ascii=False)}\n"
            "请完成当前任务并返回结果。"
        )

        # react_executor 是业务侧已经配置好的 Agent。
        response = await react_executor.ainvoke(
            {"messages": [{"role": "user", "content": prompt}]},
            config=config,
        )
        result = response["messages"][-1].content

        # 如有业务验收标准，应在此确认结果有效，再报告完成。
        writer({**event_base, "type": "task_completed"})
        return {
            "results": {task_id: result},
            "task_status": {task_id: "completed"},
        }

    return run
```

这个示例假设 ReAct 调用返回有效结果即视为完成；工具执行失败、重试、取消及业务验收规则需要按项目需求补充。若有重试，前端还应区分不同 attempt，避免把一次尝试结束误当作最终成功。

示例建议使用 Python 3.11+。若内层 ReAct 配置了独立的持久化会话，需要隔离任务的历史与检查点；不能让多个并行任务无意共享同一个可写会话。

### 6.4 节点结果究竟返回给谁

```text
LangGraph 调用任务节点
    ↓
节点调用 ReAct Executor
    ↓
ReAct 完成自己的模型与工具循环，将结果返回节点函数
    ↓
节点函数 return 状态更新
    ↓
LangGraph 通过 reducer 合并 State
    ↓
LangGraph 按边继续调度，将更新后的 State 传给后续节点
    ↓
图结束，最终输出返回最初调用图的业务代码
```

节点通常通过 State 交换结果，不需要自己主动调用下一个节点。ReAct 的一次调用内部可以包含多轮模型和工具操作。

## 7. Builder、编译结果与 FastAPI

### 7.1 补全 builder 和 invoke 的关系

```python
builder = StateGraph(TaskState)   # 构建器
# builder.add_node(...)
# builder.add_edge(...)

graph = builder.compile()        # 可执行图
result = await graph.ainvoke({   # 一次独立运行
    "goal": "比较产品并给出建议",
    "plan_version": 1,
    "results": {},
    "task_status": {},
})
```

`builder` 用来定义结构，编译后的 `graph` 用来执行。本文将 FastAPI 实例命名为 `api`，避免早先讨论中 `app` 同时指代图和 Web 应用带来的混淆。

### 7.2 一个服务可以承载多个图与运行

```text
FastAPI 服务
    ├── 请求A → Planner生成计划A → 编译图A → 运行A
    ├── 请求B → Planner生成计划B → 编译图B → 运行B
    └── 请求C → Planner生成计划C → 编译图C → 运行C
```

| 场景 | 做法 |
| --- | --- |
| 每个请求的任务和依赖不同 | 根据本次计划构图并编译 |
| 结构相同，只有用户输入不同 | 可以编译一次，重复调用同一个图 |
| 多个用户同时请求同一个图定义 | 可以并发运行，传入各自独立的 State |
| 多个不同图同时运行 | 可以放在同一服务中，受实际资源与并发限制约束 |

异步接口使用 `await graph.ainvoke(...)`。节点中的网络调用也应使用异步接口，避免在事件循环中执行阻塞操作。CPU 密集任务需要另行考虑线程或进程执行方式。

复用图不意味着共享每次运行的数据；节点应避免使用全局可变变量保存用户状态。使用 Checkpointer 时，不同会话应使用独立的 `thread_id`。每张图内部的 `max_concurrency` 也不等于整个服务的全局并发上限。

## 8. 外层图调用动态内层图

```text
外层图
    Planner → Execute → Replanner → 继续或结束
                  │
                  └── 内层任务图
                          1、2 → 3、4 → 5
                                      │
                                      └── 可选的 ReAct 图
```

外层 `execute` 可以这样实现：

```python
async def execute(state, config):
    task_graph = build_plan_graph(
        state["plan"]["tasks"],
        TaskState,
        make_task_node,
    )
    output = await task_graph.ainvoke(
        {
            "goal": state["goal"],
            "plan_version": state["plan_version"],
            "results": {},
            "task_status": {},
        },
        config=config,
    )
    return {"execution_results": output["results"]}
```

外层等待内层结束，再把输出交给 Replanner。内层和外层 State 可以不同，包装函数负责做输入输出映射。外层图结构可以固定，内层任务图每个请求不同。

这份示例在每轮计划开始时使用空结果。如果新计划需要引用上一轮产物，应显式传入已完成结果，并定义任务ID和计划版本的对应关系，不能直接照搬空字典初始化。

## 9. 前端如何展示任务状态与输出

### 9.1 从最外层消费一条事件流

等待最终结果使用 `ainvoke()`；需要过程事件时使用流式执行：

```python
async for part in outer_graph.astream(
    inputs,
    stream_mode=["updates", "custom"],
    subgraphs=True,
    version="v2",
):
    print(part)
```

上面使用 LangGraph 1.1+ 的 v2 输出格式。当前官方文档也提供 v1.2 引入的 Event Streaming 高层接口；本文沿用 `astream()` 展示底层进度事件的接线方式，两种接口的事件格式不要混用。

| 配置 | 用途 |
| --- | --- |
| `updates` | 节点返回的状态增量 |
| `values` | 每个超级步后的完整状态快照 |
| `custom` | 节点或工具通过 `get_stream_writer()` 主动发送的业务事件 |
| `messages` | LLM 输出片段及元数据，可按节点筛选 |
| `subgraphs=True` | 包含子图事件 |
| `part["ns"]` | 区分事件来自外层、任务子图还是更深的调用 |

对已经在同一运行上下文中调用的子图，可从最外层订阅这些事件。若把任务交给独立进程、远程服务或脱离上下文的后台任务，需要另外实现事件传输，不能依靠子图上下文自动跨进程传播。

### 9.2 用户界面事件与 State 更新是两条路径

```text
writer(进度事件) → 流式通道 → FastAPI → 前端更新任务卡片

return 状态更新 → LangGraph 合并 State → 后续节点读取数据
```

调用 `writer()` 不会自动持久化事件，也不会自动修改 State。前面的节点工厂同时发送业务事件，并返回 `task_status` 和 `results`，分别满足实时展示与后续执行需要。

任务1、2并行时，前端可能收到：

```json
{"type": "task_started", "task_id": "1", "plan_version": 1}
{"type": "task_started", "task_id": "2", "plan_version": 1}
{"type": "task_completed", "task_id": "2", "plan_version": 1}
{"type": "task_completed", "task_id": "1", "plan_version": 1}
{"type": "task_started", "task_id": "3", "plan_version": 1}
{"type": "task_started", "task_id": "4", "plan_version": 1}
```

这是多条 JSON 事件的示意，不是单份 JSON 文档。并行事件的到达顺序不固定，前端应按任务ID更新状态，不能依靠固定顺序识别任务。

任务2可以先报告完成，任务1继续执行；后续任务启动仍遵循超级步规则。示例中的 `task_completed` 表示当前节点的业务执行已成功返回，不等于整批状态已经提交或检查点已经持久化。

### 9.3 FastAPI 转发 SSE 的接线示例

假设 `outer_graph` 已构建，初始输入包含 `goal`、`plan_version`，Planner 会生成 `plan`。下面展示 HTTP 层如何转发流：

```python
import json
from uuid import uuid4

from fastapi import FastAPI
from fastapi.encoders import jsonable_encoder
from fastapi.responses import StreamingResponse
from pydantic import BaseModel

api = FastAPI()


class ChatRequest(BaseModel):
    question: str


def sse(event_name, payload):
    data = json.dumps(jsonable_encoder(payload), ensure_ascii=False)
    return f"event: {event_name}\ndata: {data}\n\n"


@api.post("/chat")
async def chat(body: ChatRequest):
    run_id = str(uuid4())

    async def events():
        try:
            async for part in outer_graph.astream(
                {"goal": body.question, "plan_version": 1},
                stream_mode=["updates", "custom"],
                subgraphs=True,
                version="v2",
            ):
                if part["type"] == "custom":
                    yield sse("progress", {
                        "run_id": run_id,
                        "namespace": part["ns"],
                        "data": part["data"],
                    })
                elif part["type"] == "updates":
                    # 实际产品应挑选需要展示的状态字段。
                    yield sse("state_update", {
                        "run_id": run_id,
                        "namespace": part["ns"],
                        "data": part["data"],
                    })

            yield sse("stream_end", {"run_id": run_id})
        except Exception:
            # 项目接入时应同时记录异常日志和关联ID。
            yield sse("run_failed", {"run_id": run_id})

    return StreamingResponse(
        events(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache"},
    )
```

这个接口使用 POST。前端可用 `fetch` 读取响应流，再用 SSE 解析器处理事件；浏览器原生 `EventSource` 使用 GET，不能直接向这个接口提交 JSON 请求体。网络分块不等于事件边界，前端需要按 SSE 协议缓冲并解析。

前端接到 `progress` 事件后，使用 `run_id + plan_version + task_id` 定位任务，更新“等待中、执行中、已完成、失败”等状态。Planner 的结构化计划准备好后，也应发送计划数据，供前端初始化任务列表和依赖图。

`stream_end` 表示这次流消费结束；若存在人工中断，不应自动把它等同于业务成功。业务完成可以由外层最终节点显式发出独立事件。需要断线续传或刷新后恢复进度时，还要保存事件或状态快照；本示例只展示当前连接的实时转发。

如果还需要逐字展示答案，可加入 `messages` 流模式，按节点元数据筛选面向用户的回答，再转换成前端文本增量事件。任务进度和回答文本可以通过同一条连接分别传输。

## 10. 动态图的生命周期与内存

| 对象 | 生命周期 |
| --- | --- |
| Builder / 编译后的图对象 | 不再被任何对象引用后，由 Python 内存管理机制回收 |
| 本次运行的状态与结果 | 不再被引用后可以回收；返回调用者的结果可能仍被保留 |
| Checkpointer 中的状态 | 由独立的存储保留、删除策略决定 |
| 文件、数据库记录、日志与事件 | 不会因图对象释放而自动删除 |

```python
async def handle_request(question):
    plan = await generate_plan(question)
    graph = build_graph_from_plan(plan)
    result = await graph.ainvoke(initial_state(question))
    return result
```

若 `graph` 是局部对象，没有被缓存、活动任务或其他对象引用，运行结束后通常不需要手工 `del graph` 或强制垃圾回收。释放对象也不意味着进程占用的内存会立刻下降。

长期存活的 `InMemorySaver` 或数据库 Checkpointer 中的数据，不会因为图运行结束就自动清空。释放图对象与删除检查点是两件事。需要恢复动态生成的图时，应保存计划和必要的版本信息，使服务能重建兼容的执行结构；Checkpointer 不是任意 Python 图定义的完整序列化。

## 11. 现成工具与各自边界

| 工具或模式 | 能解决什么 | 需要注意什么 |
| --- | --- | --- |
| LangGraph `StateGraph` | 节点执行、依赖汇合、并行分支、循环、状态流转 | 需要把任务数据接入节点和边 |
| `graphlib.TopologicalSorter` | 环检测、拓扑顺序、获取依赖满足的任务 | 不判断业务依赖是否遗漏，也不负责执行任务 |
| `TodoListMiddleware` | 显式列计划、跟踪任务清单、调整进度 | 不等同于严格的 DAG 调度器 |
| Deep Agents | 上下文管理、任务委派等完整 Agent 能力；可加入任务清单 | 不能直接等同于任意 DAG 的验证和调度系统 |
| 官方基础 Plan-and-Execute 示例 | Planner / Executor / Replanner 的顺序执行模式 | 不要求动态任务 DAG |
| LLMCompiler 参考实现 | 规划工具任务依赖，并在满足依赖后并行执行 | 查看过的官方历史教程假设模型不生成循环依赖、也不引用未来任务，不能当成任意 DAG 的完整校验器 |

当前官方 Python Deep Agents 文档说明，从 v0.7 起任务规划能力需要显式加入 `TodoListMiddleware`。版本不同默认配置可能不同，应以项目实际版本为准。

LangGraph 提供现成执行原语，但这里讨论的接入方式仍需一层通用的“Plan → 校验 → 节点与边 → 编译”代码，以及项目自己的业务执行函数。无需自己实现整套图算法。

## 12. 面试或设计讨论时的简洁表述

> 我们将整体请求编排和任务内部执行分层。外层采用 Planner、Execute、Replanner 控制流程；Planner 输出结构化任务及依赖后，先校验任务ID和 DAG 合法性，再转换为 LangGraph 的任务节点与依赖边。任务节点按需要调用工具、普通函数、模型或 ReAct Agent，结果通过 State 传递。前端从最外层订阅包含子图的事件流，由 FastAPI 转发任务进度和文本增量。对于 LangGraph 的超级步同步、任务会话隔离、计划版本及检查点恢复，我们单独定义处理规则。

这是一种方案表述。只有项目已经实现并验证的部分，才适合写成实际项目成果。

## 13. 官方参考资料

- [Plan-and-Execute 架构说明](https://www.langchain.com/blog/planning-agents)：ReAct、基础规划执行、ReWOO、LLMCompiler 的关系。
- [基础 Plan-and-Execute 历史示例](https://github.com/langchain-ai/langgraph/blob/23961cff61a42b52525f3b20b4094d8d2fba1744/docs/docs/tutorials/plan-and-execute/plan-and-execute.ipynb)：显式计划和执行、重规划循环。
- [LLMCompiler 历史示例](https://github.com/langchain-ai/langgraph/blob/23961cff61a42b52525f3b20b4094d8d2fba1744/docs/docs/tutorials/llm-compiler/LLMCompiler.ipynb)：依赖任务调度及其简化假设。
- [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)：节点、边、State、reducer、编译及超级步。
- [分支、汇合与循环](https://docs.langchain.com/oss/python/langgraph/graph-api-control-flow)：并行与列表形式依赖汇合。
- [LangGraph 子图](https://docs.langchain.com/oss/python/langgraph/use-subgraphs)：在节点内调用子图及输入输出转换。
- [LangGraph Streaming](https://docs.langchain.com/oss/python/langgraph/streaming)：流模式、子图命名空间、自定义事件。
- [LangGraph Event Streaming](https://docs.langchain.com/oss/python/langgraph/event-streaming)：当前文档推荐的高层事件流接口。
- [LangGraph Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)：检查点与 Store 的生命周期。
- [LangChain Agents](https://docs.langchain.com/oss/python/langchain/agents)：Agent 输入和工具调用循环。
- [预置中间件](https://docs.langchain.com/oss/python/langchain/middleware/built-in)：任务清单等能力。
- [Deep Agents](https://docs.langchain.com/oss/python/deepagents/overview)：规划、上下文与任务委派能力。
- [Python graphlib](https://docs.python.org/3/library/graphlib.html)：`TopologicalSorter` 与环检测。
- [FastAPI 异步处理](https://fastapi.tiangolo.com/async/)：服务并发与异步调用。
- [FastAPI StreamingResponse](https://fastapi.tiangolo.com/advanced/custom-response/#streamingresponse)：HTTP 流式响应。
