# 24｜慧批 Agent 核心指标与 Langfuse 评测

> 当前收敛版，2026-11-09。替代此前过宽的指标清单。效果只保留三项；耗时、成本另报。以下范围为建议目标，不是实测或行业标准。独立指标移除不代表任务条件、权限或审批要求不再测试。

## 1. 指标与建议范围

| 指标 | 测量和计算 | 初始目标 |
| --- | --- | --- |
| 任务成功率 | 预先标注最终产物、必要事实、有效约束、审批及禁止行为；全部必要条件满足才通过。成功任务数/执行任务数 | 动态任务90%–95%，成熟目标≥95%；固定教案Workflow95%–98% |
| 用例级工具调用正确率 | 读取真实执行轨迹，检查必要工具、关键参数、必要顺序、漏调用和禁止调用，允许声明的等价路径。全部工具要求满足的用例数/工具类用例数 | 95%–98%以上 |
| 业务事实正确率 | 对实体、属性、数值、单位和时间范围联合核验，必要时人工复核。正确可核验事实总数/输出可核验事实总数 | 99%–99.9%；关键身份及成绩错误单列阻断 |
| 耗时，独立于效果 | 真实链路的首次有效响应及完整交付P50/P95，人工等待单列 | 普通短答首次有效响应P95≤8秒、完整≤30秒；复杂分析完整P95≤90秒；3000–5000字含图Word教案完整P95约3–8分钟预算 |
| 成本，独立于效果 | 整类任务全部执行费用，含失败、重试、检查与恢复/成功任务数 | 先按实际模型费率、Token和重试情况测基线，不预填人民币目标 |

事实正确率按事实计，任务和工具通过率按用例计，不能把它们直接平均。无事实输出时事实指标记不适用；遗漏必要事实仍令任务失败。规则只验证已标注、可核验内容，不等于开放教学推理全部正确；复杂语义人工抽检。

## 2. Langfuse 中几个对象怎么对应

- Dataset：版本化评测题集。可以先继续用本地JSON；不是必须先上传到Langfuse。
- Dataset item：一个测试场景，保存input、expected_output及metadata。预期字段仅供评测器使用，不进入模型输入。
- Trace / Observation：一次执行及其中的模型、工具等步骤。人工恢复、跨进程重试可能有多个Trace；用evalRunId、caseId、attemptId、conversationId、turnId归并，不假定一个任务只有一个Trace。
- Score：评测器计算的结果。任务、工具的通过/失败可映射为0/1；这是规则结果，不是LLM主观评分。
- Experiment / dataset run：同一版本Agent在固定数据集上的一次实验，可比较模型或Prompt改动。

Langfuse记录和展示数据，并不自动知道慧批什么算成功。评分规则由项目提供；工具名、参数是否正确也不会因为接入CallbackHandler就自动判定。

## 3. 推荐落地顺序

1. 创建或使用已有Langfuse项目，从项目设置获取Public Key、Secret Key及部署地址，使用环境变量LANGFUSE_PUBLIC_KEY、LANGFUSE_SECRET_KEY、LANGFUSE_BASE_URL。
2. 沿用生产Agent与LangChain/LangGraph CallbackHandler，确认能看到模型输入输出、模型提出的工具调用及工具实际执行结果。对审批、等待、恢复和最终有效结果显式埋点，CallbackHandler不会自动补齐全部Java/MQ业务状态。
3. 第一批可先做60个交付任务，教师、学生、家长各20个，涵盖多步调用、缺信息、工具失败和多轮修改。此数量只是起步建议。固定模型、Prompt、工具Schema、时间和fixture版本；每条运行一次，隔离checkpoint和会话。
4. 真实调用模型；业务工具HTTP用MockTransport匹配方法、路径和参数返回固定fixture，错误参数不得得到正确数据。完整链路、文件可用性和故障恢复另设真实环境验收。
5. 等待异步轨迹上报，在限定时间内按API读取全部相关Observation与分页，重建实际执行；缺记录记采集失败，不判工具未调用或测试通过。
6. 用本地规则判定任务及工具通过/失败，计算正确事实数与事实总数；语义无法确定时人工复核，先不引入LLM裁判。写明每项失败原因与版本。
7. 将结果写回Scores。工具不适用、事实不适用不上传0或1；采集失败也不填通过。模型错误/超时属于任务失败，采集失败属于不可判定，单列并补测。
8. 运行结束生成报告，按角色和场景汇总。较成熟后把数据集同步到Datasets，用SDK Experiment runner或项目现有runner创建实验和版本比较，避免为一个用例重复执行Agent。

## 4. 接入与回写代码示意

以下按本次查询到的Langfuse当前Python文档示意；具体兼容性按项目锁定版本检查。当前文档Python SDK v5要求langchain-core>=1，不能把旧v2示例和新SDK混用。

```python
from langfuse import get_client
from langfuse.langchain import CallbackHandler

langfuse = get_client()

# agent为项目已有的生产Agent；现有config中的thread_id等必须保留。
result = agent.invoke(
    agent_input,
    config={**existing_config,
            "callbacks": [*existing_config.get("callbacks", []),
                          CallbackHandler()]},
)

# 以下结果由本地评测器根据最终结果及完整Langfuse轨迹计算。
# 未采集完整时不进入这段写分逻辑。
langfuse.create_score(
    trace_id=representative_trace_id,
    name="task_success",
    value=float(task_passed),
    data_type="BOOLEAN",
    comment=task_reason,
)
# 同样可写tool_correct；不适用时不写。
langfuse.flush()  # 测试脚本结束前发送缓冲；不是逐Token刷新。
```

以上不是可独立运行的完整评测器，agent、config、轨迹查询及判定函数均需连接项目代码。多个Trace对应同一任务时，仅在约定代表Trace上写一次任务汇总分，并保留全部关联；避免每个Trace都写一份使任务重复计数。

业务事实可以写numeric类型fact_correct_count及fact_total_count两个中间计数，报告用Σcorrect/Σtotal；不要直接平均每条回答的事实正确率，因为每条回答事实数量不同。它们是一个事实指标的分子和分母，不是新增效果指标。

## 5. 一个评测场景怎么判

请求：查询学生S1最近三次数学作业成绩并总结变化。

固定fixture：成绩70、80、85分，满分均为100，三个时间点固定。

- 工具检查：正确查询学生S1、数学、指定三次作业；不能查S2或最近一次；不调用写工具。
- 事实检查：姓名/身份及成绩与三个时间点匹配，趋势为上升；不能写成70、80、95，也不能凭空推断学习态度。
- 任务检查：所需成绩和变化均已提供，未遗漏必要结论，符合禁止行为。

调用正确但输出95分：工具通过，事实出现错误，任务失败。
回答只有前两次且都准确：已输出事实可全部正确，但遗漏必要事实，任务失败。
需要文件的任务分析正确但导出失败：事实可通过，任务失败。

## 6. 查看结果与汇总

在Traces检查单次模型/工具轨迹及Scores；使用Datasets/Experiments后，查看同一题集不同run的分数和失败案例。按模型、Prompt、fixture和评测器版本比较。

- 任务成功率=Σtask_success/已执行交付任务数。若观察完整且每任务恰好一个0/1分，等于该分数均值。
- 工具通过率=Σtool_correct/工具适用用例数，不能把不适用或采集缺失当通过。
- 事实正确率=Σfact_correct_count/Σfact_total_count，必要事实缺失由任务断言拦截。
- 所有计划执行数、失败、不可判定和适用数同时列出，避免缺失分数导致均值虚高。
- 耗时和成本按任务归并全部执行与恢复，不把Python Trace时长当Java→MQ→SSE端到端耗时。模型价格缺失时先补充价格配置，不能把未知费用当0元。

## 7. 官方参考

- [LangChain/LangGraph集成与CallbackHandler](https://langfuse.com/integrations/frameworks/langchain)
- [Datasets](https://langfuse.com/docs/evaluation/experiments/datasets)
- [SDK Experiments](https://langfuse.com/docs/evaluation/experiments/experiments-via-sdk)
- [通过API/SDK写入Scores](https://langfuse.com/docs/evaluation/evaluation-methods/scores-via-sdk)

本文是接入和评测设计，没有连接实际慧批运行环境，没有运行真实模型测试，不包含实测指标。
