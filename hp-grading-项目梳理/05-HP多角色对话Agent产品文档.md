# 05｜HP 多角色对话 Agent 产品文档

> 架构基准：以 [20-Agent消息链路与故障恢复架构.md](20-Agent消息链路与故障恢复架构.md) 为准。本文已按该文档更新旧描述，保留角色场景和领域代码盘点；消息协议、存储职责、故障恢复和已知边界以第 20 文档为最终依据。
> 文档类型：已上线项目的产品与技术说明。
> 状态：慧批多角色 Agent 与 RAG 已上线，并向 100 多所学校开放。
> 最后更新：2026-11-04。
> 核心链路：前端 SSE → Java → RabbitMQ → Python Worker → Redis Stream → Java → 前端。业务消息、任务和状态由 Java 接口保存；Python checkpointer 直接保存执行状态，MongoDBStore 直接保存长期偏好。
> 普通对话使用 create_agent；教案经模型路由进入显式 LangGraph Workflow。人工交互、主动终止、评测和长期偏好按第 20 文档执行，Outbox 等明确保留的优化项不能写成已实现。

## 1. 产品定义

产品暂定名为**慧批智能助手**。教师端显示“教学助手”，学生与家长端显示“学习助手”；底层共用 Agent Runtime，但按角色提供不同的入口、工具、数据范围和表达方式。

它不是把现有页面查询搬进聊天框，而是解决以下页面难以自然完成的问题：

1. 跨多次作业、多个题目和多个维度综合分析；
2. 用户用自然语言提出目标，系统通过追问逐步明确范围；
3. 根据用户反馈持续调整解释、讲评和学习计划；
4. 生成可继续修改的教学或学习成果；
5. 在一次会话里组合查询、分析、解释和后续行动。

一个场景至少满足上述两项，才进入 Agent 核心能力。单纯“查分数”“查某题详情”“查批改进度”仍以现有页面为主，只作为对话过程中的支撑工具。

## 2. 核心用户价值

| 角色 | 现有问题 | Agent 的核心价值 |
| --- | --- | --- |
| 教师 | 批改结果分散在作业、题目和学生维度；备讲评需要人工归纳 | 把一段时间或一次作业的真实数据转成可追问、可修改的讲评与干预方案 |
| 学生 | 能看到答案和批改详情，但不会因此自动理解错因或形成订正计划 | 通过连续对话完成诊断、启发式讲解、订正和巩固 |
| 家长 | 能看到结果，但难以理解趋势、问题优先级和家庭可执行动作 | 将一段时间的学习事实翻译成克制、可操作的家庭辅导建议 |

## 3. 角色场景地图

产品任务按钮进入绑定流程；首次自由文本由模型判断是否属于教案生成，教案进入固定 LangGraph Workflow，其他问题进入当前角色 create_agent。人工回复和故障恢复直接恢复原 turn 与 checkpoint，不重新做意图路由。

### 3.1 教师：教学决策协作 Agent

教师端包含固定教案 Workflow，以及讲评共创、开放诊断等动态对话场景。它们复用角色、权限、工具和 RAG；教案流程及输出要求由产品定义，不因个人偏好改变。

| 场景 | 典型请求 | 执行方式与边界 | 编排与处理 | 最终产物 |
| --- | --- | --- | --- | --- |
| 学情驱动的教案生成 | “结合最近几次作业，生成分数除法复习教案。” | 模型识别教案后进入固定 LangGraph Workflow | 查询作业与 RAG、大纲、分章生成与检查、预览和 interrupt 批准、图片处理与导出 | 草稿和 Word 文件引用，支持阶段进度及恢复 |
| 批改后的讲评方案共创 | “这次作业只留 20 分钟讲评。不要逐题讲，帮我找出最值得讲的两个问题，并说明为什么。” | “取本次批改结果→聚合→生成总结”本身只是 Workflow；真正不固定的是教师如何选择教学目标、排除哪些错误、是否参考历史表现，以及如何根据反馈改变讲评策略 | 根据目标选择本次或历史数据；调用题目、学生、错因和知识点工具；验证某个问题是偶发还是持续；提出讲评取舍；接受“压缩时间、换重点、补证据”等修改 | 讲评目标、顺序、重点题、典型错误、时间分配；在小程序中预览并按需导出 DOC/PDF |
| 开放式教学诊断与复盘 | “最近两个班应用题正确率都下降了，是题目变难了，还是某个知识点没掌握？” | 问题通常先有假设但没有固定分析口径；需要根据初步结果继续拆分班级、作业、题型、知识点和时间范围 | 先澄清比较口径；动态调用聚合工具；根据 observation 继续下钻或提出数据不足；区分事实、推断和待验证项；直到形成可以解释的结论或明确无法判断 | 带数据依据的诊断结论、待验证问题和教学复盘草案 |

开放式教学决策由 Agent 动态推进，教案由显式 Workflow 控制。两者通过共享输出流和 Java 保存接口连接前端，不把教案写成一次生成全文或完全自由规划的 Agent 工具。

### 3.2 学生：个性化答疑与讲题 Agent

学生端只保留一个主产品场景，不再把“整份作业复盘、引导式订正、变式推荐、学习计划”拆成多个看似独立但重叠的 Agent 功能。推荐题继续使用现有推荐接口和按钮，不作为聊天卖点。

个性化答疑 Agent 内部包含以下连续能力：

1. 带入当前题目、学生作答、标准答案、解析、知识点和批改结果；
2. 判断学生是在问题意、概念、某一步推导、错误原因还是完整解法；
3. 信息不足时询问学生原来的思路，而不是直接猜测错因；
4. 根据学生反馈在提示、举例、图形化解释、完整讲解之间切换；
5. 学生说“还是不懂”时，改变解释路径，而不是重复原答案；
6. 在适当时让学生复述关键步骤或回答一个很短的检查问题，判断是否可以结束；
7. 若需要同类题，调用现有推荐题能力并以操作卡展示，不要求学生通过聊天完成本来已有按钮的操作。

这个场景必须使用 Agent，因为后续动作取决于学生每一轮的新回答，无法在开始时确定完整步骤。这里的“订正”和“理解检查”是答疑过程的一部分，不再作为独立产品功能。

### 3.3 家长：学习报告分析与学习计划 Agent

家长端有两个核心 Agent 场景。分数、正确率、班级平均、题目难度和知识点错因仍由确定性工具计算；Agent 负责从不完整的自然语言中确定分析目标、补齐条件、选择工具、解释结果并支持连续修改。

#### 3.3.1 分析孩子的学习报告

家长的请求不一定天然带有固定周期和学科，例如：

> “孩子最近学习怎么样？”

Agent 不应直接假设“最近”等于一周，也不应默认分析全部学科后输出一份很长的报告。它需要结合入口上下文和已知身份，判断还缺少哪些关键条件，并使用快捷选项降低家长的输入成本：

```text
Agent：您想看哪个时间范围？
[最近一周] [最近一个月] [本学期] [自定义]

Agent：想先看哪些内容？
[全部学科] [数学] [语文] [英语]
```

如果家长从“查看孩子周报”按钮进入，则默认带入本周和全部学科，可以直接生成第一版结果，不重复追问；之后仍允许家长说：

- “改成最近三周，只看数学。”
- “排除上周没完成的那次作业再分析。”
- “为什么分数提高了，应用题正确率反而下降？”
- “和班级平均相比，主要差在哪些知识点？”
- “具体是哪几道题导致这个判断？”

此时 Agent 根据新问题重新选择统计、作业、题目、知识点、错因和题目难度工具，直到证据充分或明确说明无法判断。

学习报告建议包含：

- 分析对象、时间范围、学科和纳入的作业数量；
- 分数与正确率变化；
- 与孩子自身历史及班级整体指标的对比；
- 主要知识点、错因和代表题目；
- 已有改善、持续问题和数据不足项；
- 可以继续追问的方向，以及“基于本报告制定计划”的入口。

#### 3.3.2 制定孩子的学习计划

在周末、法定假期或寒暑假前，Agent 结合孩子近期真实作业表现、学校已有任务和家庭时间约束，与家长共同制定一份可以执行并允许反复修改的学习计划。

```text
家长点击“生成本周末学习计划”
→ 自动带入孩子身份和本周作业范围
→ Agent 查询各学科表现、题目难度、知识点和错因
→ 将孩子自身变化与允许展示的班级整体数据进行比较
→ 判断优先内容及证据是否充分
→ 只询问当前计划真正缺少的条件，例如可用时间和希望安排的学科
→ 生成计划草案
→ 家长提出“周六没时间”“数学控制在 30 分钟”“先完成学校作业”等修改
→ Agent 重新安排并在家长确认后结束
```

假期计划还要动态处理假期长度、休息日、各学科比例、复习与预习边界。例如：

> “国庆七天，前三天外出，只安排数学和英语；每天最多 40 分钟，不要提前学新课。”

计划建议包含：

- 计划周期、每天预计时长和休息安排；
- 优先学科、知识点和选择依据；
- 回看哪些已批改题目；
- 是否调用现有推荐题能力补充少量练习；
- 家长需要参与的环节和可以直接使用的提问方式；
- 数据不足、题目过少或结论不稳定时的说明。

如果产品只是“读取本周数据→套模板→生成周末计划”，它仍然是 Workflow。Agent 的必要性来自动态取数、按需追问、多目标取舍、自然语言修改以及判断何时可以结束。

#### 3.3.3 其他可支持的分析

只要工具和权限允许，同一个 Agent 还可以回答单次作业、某学科、某知识点、某类错因和指定题目的问题。这些属于通用分析能力，不需要分别包装成新的产品模块。

“这次变化需要担心吗”具有合理语义，但没有搜索日志、客服记录或用户访谈时，不能认定它是家长的高频原话，因此不作为核心入口文案，只作为 Agent 应理解的自由提问。

Agent 只能陈述数据支持的学习表现；不能根据错题自行推断“粗心、懒惰、态度差”等人格、心理或家庭原因。家长主动补充的家庭情况可以作为本次计划约束，但必须与系统事实区分记录。

### 3.4 Agent 场景中的 RAG 接入点

Agent 统一编排业务工具、文档 RAG 和题目服务，但不是每个对话都要调用 RAG：

| Agent 场景 | Domain Tools | 文档 RAG | 题库/推荐服务 | RAG 的具体作用 |
| --- | --- | --- | --- | --- |
| 教案生成 Workflow | 查询作业与学情 | 检索教材、教参片段及图片引用 | 按固定流程需要提供练习材料 | 支持章节内容与素材依据，引用图片下载后嵌入 Word |
| 批改后的讲评方案共创 | 查询本次及历史批改结果 | 检索教材方法、教参重难点和第三方方法总结 | 提供课堂例题和巩固练习 | 把批改统计转成有教材依据的讲评内容 |
| 开放式教学诊断与复盘 | 负责主要分析和统计 | 仅在教师继续询问“教材如何处理、接下来怎样讲”时调用 | 仅在需要补充练习时调用 | 不参与正确率下降等事实判断，只补充教学处理建议 |
| 学生个性化答疑 | 查询当前题目、本人作答和批改结果 | 学生要求课本方法、教材定义或换教材思路时调用 | 学生需要同类题时调用 | 根据指定教材改变讲解路径 |
| 家长学习报告分析 | 查询孩子表现和允许展示的统计 | 通常不调用 | 通常不调用 | 报告是业务事实分析，不应为了使用 RAG 检索教材 |
| 家长学习计划 | 查询孩子表现、学校任务和时间约束 | 仅在计划需要说明当前教材复习顺序时调用 | 按需提供少量公开练习 | RAG 是可选补充，不是计划生成的前置条件 |

教材版本由服务端根据学校地域、学科、年级、学期和学年解析后作为检索硬过滤条件。RAG 默认不向用户展示引用；用户明确询问课本位置时，只返回教材版本、册次和章节。

## 4. 按钮、Workflow 与 Agent 的关系

### 4.1 入口与执行规则

- **任务按钮：**携带预定义 actionCode 与页面上下文，经 Java 校验后进入绑定流程。
- **首次自由文本：**模型识别教案意图，教案进入固定 Workflow，其他请求进入当前角色 create_agent。
- **人工回复：**恢复原 turn 的 interrupt，不当作新问题，也不重新路由。
- **SSE 重连：**查询状态并续读共享输出，不重新投递生成任务。

### 4.2 固定 Workflow 与开放 Agent

```text
Java 创建 turn 并投递 RabbitMQ
→ Python Worker 检查任务、身份与 checkpoint
   ├─ 首次请求 → 模型路由 → 教案 Workflow / 当前角色 create_agent
   ├─ 人工回复 → Command(resume=...) 恢复同一 turn
   └─ 故障重投 → 恢复、补保存或 ACK
→ 检查后的文本和进度写入每 turn 的 Redis Stream
→ 任意健康 Java Pod 经 SSE 转发
```

模型根据业务工具结果发现信息不足时调用 ask_user，工具内部 interrupt；指定受控工具由 HumanInTheLoopMiddleware 审批。Workflow 固定节点不必全部作为模型工具开放。审批不代表所有正式数据修改接口均已开放，实际操作仍受角色白名单与业务权限限制。

### 4.3 不建议做成无边界的单 Agent

底层可以共用一套 Agent Runtime，但应按教师、学生、家长配置不同的目标说明、工具白名单、数据域和结束条件。教师 Agent 不能调用家长/学生身份下的工具，学生答疑 Agent 也不能获得修改标准答案或查看班级数据的能力。

因此，更准确的产品表述是：

> 一套角色感知的智能助手平台：固定任务使用 Workflow，自由文本中的教案经模型路由进入固定流程，其他问题由角色 Agent 编排工具；人工回复恢复同一 turn。

## 5. 不作为核心场景

以下能力可以支持，但不作为 Agent 的主卖点：

- 查询某道题为什么扣分；
- 查询某份作业是否批完；
- 查询当前得分、答案、解析或排名；
- 用一句指令直接修改答案或分数；
- 把固定报表换成聊天方式展示。

原因是它们在详情页、状态页或报表中通常更快。只有当这些查询成为跨作业分析、持续辅导或多步行动的一部分时，对话才产生额外价值。

固定周报/月报本身属于报表能力；从模糊问题确定报告范围、围绕报告连续下钻、解释矛盾指标和据此制定计划，才属于 Agent 能力。

## 6. 产品交互

### 6.1 入口

不只提供一个空白聊天框，而是提供角色化、上下文化入口：

| 位置 | 推荐入口文案 | 自动带入的上下文 |
| --- | --- | --- |
| 教师工作台 | “和教学助手一起备讲评” | 当前班级、学科、最近已批完作业 |
| 作业分析页 | “围绕这次作业继续分析” | 作业、班级、题目与统计范围 |
| 教师小程序讲课页面 | “和教学助手准备本次讲评” | 当前作业、班级、聚合统计和当前查看题目 |
| 教师备课/作业布置页 | “根据班级学情设计教学与作业” | 当前班级、学科、教学进度和历史作业 |
| 教师学情分析页 | “继续追问变化原因” | 当前班级、学科、时间范围和当前筛选条件 |
| 学生作业结果/题目详情页 | “问问学习助手” | 当前学生、题目、作答、批改结果和解析 |
| 学生首页 | “向学习助手提问” | 当前学生身份；先从已经批改的作业和题目中选择上下文 |
| 家长首页/孩子档案 | “生成周末/假期学习计划” | 已绑定孩子、各学科近期作业和历史表现 |
| 家长周报/月报 | “围绕这份报告继续问” | 当前孩子、报告时间范围、学科和统计口径 |
| 家长作业通知/结果页 | “围绕这次作业继续问” | 当前孩子、题目批改详情、班级整体指标和历史参照范围 |

### 6.2 角色化对话首页

教师：`一起准备讲评`、`根据学情设计备课方案`、`分析最近教学变化`。  
学生：`这一步为什么错`、`换一种方式讲`、`先提示我不要给答案`。  
家长：`分析孩子最近的学习`、`生成本周末学习计划`、`生成假期学习计划`。

对话首页不能只有一个空输入框。它至少包括：

1. 一句话角色说明，告诉用户助手服务谁；
2. 3 个核心能力卡片，说明可以完成什么任务；
3. 结合当前身份、最近作业和时间节点生成的推荐问题；
4. 最近使用过的班级、孩子、作业或题目上下文；
5. 输入框中的角色化占位文案。

用户不需要知道底层有哪些 Tool，也不应直接看到 `queryHomeworkResult` 等技术名称。产品应把工具翻译成用户能力：

| 角色 | 用户可见的能力说明 |
| --- | --- |
| 教师 | “我可以分析您有权限的班级和作业，与您一起准备备课、讲评和教学复盘。” |
| 学生 | “我可以结合你已经批改的题目和作答，回答具体哪里不懂，并根据你的反馈换一种讲法。” |
| 家长 | “我可以分析已绑定孩子的作业和学习变化，也可以一起制定周末或假期学习计划。” |

### 6.3 两种启动路径

#### 明确任务按钮进入 Workflow

按钮向服务端传递一个可信任务信封：

```json
{
  "role": "PARENT",
  "actionCode": "GENERATE_WEEKLY_LEARNING_REPORT",
  "sourcePage": "WEEKLY_REPORT",
  "studentId": "已绑定孩子 ID",
  "defaultTimeRange": "THIS_WEEK",
  "defaultSubjects": ["ALL"]
}
```

服务端只接受预先登记且当前角色有权执行的 `actionCode`。它直接启动报告 Workflow，不调用 Agent。Workflow 生成结果后，页面可以提供“围绕这份报告继续问”；该按钮只负责打开对话并绑定报告 ID、统计口径和筛选条件，用户真正输入文字时才进入 Agent。

#### 直接进入聊天框

自由文本识别教案意图后进入固定 Workflow 或当前角色 Agent；能力引导与上下文选择遵守以下规则：

1. 根据登录身份展示对应能力卡片，教师、学生和家长看到不同内容；
2. 展示 3—5 条可直接点击的完整示例问题，而不是只写“请输入您的问题”；
3. 输入框上方展示可选上下文，例如班级、孩子、最近作业或已批改题目；
4. 用户只说“帮我分析一下”时，Agent 先确认分析对象、时间和学科；
5. 能从身份和页面上下文确定的信息自动补全，只询问真正影响结果的缺失项；
6. 用户问“你能做什么”或明显不知道如何开始时，重新展示能力卡片，并推荐一个最贴近当前数据的任务；
7. 超出能力范围时，明确说明限制，并给出 1—3 个当前可以完成的替代任务。

示例问题建议使用“对象 + 范围 + 目标”的自然表达，但不要求用户学习固定句式：

- 教师：“分析六年级二班最近三次数学作业，帮我准备明天的讲评。”
- 学生：“结合我这道题的作答，告诉我第二步为什么错，先不要直接给答案。”
- 家长：“看看孩子最近一个月的数学学习情况，重点说说反复出错的知识点。”

### 6.4 多轮澄清规则

- 不为了体现对话而机械追问；已有上下文可以确定时直接执行。
- 一轮最多询问 1—2 个高影响条件，并优先提供可点击选项。
- “最近”没有明确范围时必须澄清，或明确展示系统采用的默认范围并允许一键修改。
- 多个孩子、班级、学生姓名、学科或作业可能匹配时，模型调用 ask_user 生成问题及选项，由 interrupt 暂停，不能自行猜测。
- 提问与回复保存为同一 turn 的历史消息；等待期间为 WAITING_HUMAN，不设超时，通过 RabbitMQ resume 恢复。
- 每次范围发生变化，都要在回复中重新标明分析对象、时间、学科和纳入数据量。
- 用户中途改变目标时保留仍然有效的上下文，重新规划剩余步骤。

### 6.5 回复结构

回答不应只有大段文字，建议由四部分组成：

```text
结论摘要
→ 数据依据（作业、题目、时间范围）
→ 可操作建议或下一步
→ 推荐追问 / 保存、生成、继续订正等动作
```

教师和家长可查看所使用的业务数据范围；默认不展示 RAG 来源。用户明确询问课本位置时，只返回教材版本、册次和章节。学生端使用适龄表达，默认先提示后答案。任何结论都应标明分析范围与数据不足。

### 6.6 教案 Workflow 与文件交付

“讲课平台”是教师小程序的讲课页面，可以带入作业和班级上下文。教案进入固定 LangGraph Workflow，不由模型一次输出全文后重复作为 Tool 参数提交。

```text
查询作业 → 查询 RAG → 生成大纲
→ 分章节生成、检查并保存草稿 → 展示预览
→ interrupt 批准当前草稿版本
→ 下载实际引用 RAG 片段的 OSS 图片
→ Pandoc / pypandoc 按参考 Word 样式生成 DOCX
→ 上传 OSS → 经 Java 保存最终文件引用及结果
→ 前端展示下载入口
```

每章通过节点输出保存进度，条件边控制下一章；单章过长时再拆小节。大正文和素材位于受控草稿/文件存储，checkpoint 保存状态与引用。真实阶段 progress 经 Redis Stream 和 Java SSE 展示。

模型使用片段图片 ID 指定插入位置，Python 校验素材、映射 OSS 地址并下载后嵌入 Word；不插入全部检索图片。asset:// 是自定义占位，由导出节点转换，不是 Pandoc 原生下载协议；结构化素材地址不作为正文链接删除。

批准前可以保存内部草稿，不生成并上传最终 Word。内容修改后重新批准，拒绝时不执行被拒绝导出；导出按 turn 与已批准版本幂等。业务历史 metadata 保存文件引用，模型不直接操作本地文件或对象存储，下载由 Java 授权的前端入口完成。

既有报表 PDF 与教案 Word 区分，不推定教案已支持所有导出格式。完整流程见第 20 文档第 17 节。

## 7. 角色权限与数据边界

- 教师只能访问有权限的学校、班级、作业和学生；涉及单个学生的信息只用于明确教学目的。
- 学生只能访问本人作业、结果和学习记录。
- 家长只能访问上游账号体系中已经明确绑定并授权的孩子；登录身份 ID 和家长—孩子关系是现有产品能力。
- 学生不能获得教师工具、班级汇总、其他学生结果或标准答案修改能力；家长不能获得教师工具或标准答案修改能力。
- 家长可以查看本人孩子的题目和批改详情，也可以使用班级平均分、班级平均正确率、题目难度等班级整体指标。
- 家长不能查看其他学生的姓名、作答、分数或任何可反推个体身份的数据；默认不提供个人排名和学生横向名单。
- 输出不得把分数波动直接解释为学习态度、心理状态或家庭原因。

## 8. 异常与降级

| 情况 | 产品行为 |
| --- | --- |
| 批改尚未完成 | 说明缺少哪些结果，可先分析已完成部分或建议稍后再试 |
| 时间范围内作业太少 | 明确样本不足，不输出趋势性判断 |
| 知识点/错因标签缺失 | 使用题目与批改事实做有限总结，并标记依据不足 |
| 学生要求直接给未作答题答案 | 先确认是订正还是进行中作业；默认采用分级提示 |
| 家长未绑定孩子 | 引导完成绑定，不允许通过姓名搜索孩子 |
| 数据之间冲突 | 展示冲突、停止强结论，并提供查看原始记录或联系教师入口 |
| Java / SSE 故障 | 携原 turnId 和游标重连其他 Pod，不重复提交任务 |
| 连续 60 秒无有效事件 | 仅重连一次，第二次超时提示繁忙；提示不写历史，后台继续 |
| 等待补充或批准 | 展示 human_required，停止无输出计时，恢复原 turn，等待不设超时 |
| 主动终止 | Java 保存请求，经统一 Pub/Sub 通知 Worker；实际停止后保存固定提示 |
| 内容命中拦截或检查异常 | Python 停止回答，返回同一固定话术；已发送内容不撤回，历史仅保存话术 |

## 9. 已上线范围与业务边界

### 9.1 多角色对话与固定任务

教师支持讲评与开放诊断，学生支持已批改题目答疑，家长支持学习报告与计划。教案经模型路由进入固定 Workflow，分章生成并支持 RAG 图片、预览和批准导出。

### 9.2 共用平台能力

RabbitMQ 执行、Redis Stream 回放、SSE 重连、checkpoint 恢复、审批与主动追问、主动终止、Langfuse 评测和长期偏好按第 20 文档执行，不再列为整体尚未设计或未来才接入。

### 9.3 不由框架能力推定的业务范围

审批不自动开放全部答案、分数和重批接口；未在角色白名单内的操作使用既有页面。其他格式、多模态入口和管理角色能力也不能仅凭底层框架支持写成已上线。

Outbox 自动补投、Pub/Sub 漏通知兜底等保留第 20 文档明确的未实现或未确认边界。

## 10. 成功指标

### 教师

- 讲评草案完成率、保存/复制率、二次修改率；
- 从进入助手到形成可用讲评的时长；
- 教师对问题归纳和建议可用性的评价。

### 学生

- 有效答疑完成率、“仍未理解”率和主动追问率；
- 同一问题重复更换讲法后的理解反馈；
- 无依据回答率、直接泄露答案率和平均答疑轮数。

### 家长

- 周末/假期计划生成完成率、确认率和二次修改率；
- 周报/月报后的有效追问率，以及从追问进入计划生成的比例；
- 计划时长、学科和家庭约束的满足率；
- “看不懂结果”“不知道怎么安排”等反馈下降情况。

### 安全与质量

- 越权访问、未确认写入、其他学生数据泄露：目标均为 0；
- 业务事实引用正确率、无依据强结论率、低数据量误判率；
- 首次响应时延、完整任务时延和人工转接率。

## 11. 产品依赖与待确认问题

已有可复用基础：作业、题目、blank、答案、解析、分数、批改任务、知识点、错因，以及教师/学生/班级外部查询能力。

已确认的产品基础：

1. 用户登录后已有明确身份 ID；
2. 已存在家长账号以及家长—孩子绑定关系；
3. 可以根据身份 ID 获取不同时间的多次作业历史；
4. 教师数据关联路径为“教师 → 班级 → 已布置作业 → 学生 → 学生提交 → 批改结果”；
5. 所谓“讲课平台”是教师小程序中的讲课页面，支持按题目聚合查看作业、学生、错因和知识点；Agent 草稿由受控存储和 Workflow 保存，不把该页面的既有查询能力当作草稿编辑与保存实现；
6. 教案批准后生成 Word，引用的 RAG 图片下载后嵌入；既有报表 PDF 与此区分；
7. 学生答疑只针对系统中已经批改的题目，不支持拍照或输入新题；
8. 家长可以查看本人孩子的题目批改详情、题目难度和知识点错因；
9. 家长可以查看班级平均分、班级平均正确率等整体指标，但不能查看其他学生个体数据。

三角色项目已上线，不再将首发角色、Runtime、人工交互和评测整体列为尚未设计。具体字段、文案与可靠性边界按第 20 文档保留，不在本文另作结论。

RAG 的领域方案见 [06-HP教学资源RAG产品与技术方案.md](06-HP教学资源RAG产品与技术方案.md)；与 Agent 链路、教案和记忆冲突时以第 20 文档为准。

## 12. Agent Tool 需求与现有代码匹配

### 12.1 Tool 设计原则

Tool 是提供给 Agent 调用的稳定业务能力，不等同于把现有 Controller 原样注册给大模型。

1. Tool 输入必须使用业务 ID 和明确筛选条件，不能允许模型拼接 SQL；
2. 身份、角色、家长—孩子绑定、教师—班级关系由 Runtime 注入和 Policy Guard 校验，不允许模型自行声明权限；
3. 分数、正确率、平均值和趋势由确定性代码计算，大模型只解释结果；
4. 班级分析优先返回聚合指标和少量授权样本，不能把全班所有原始作答直接塞入上下文；
5. 产物使用明确对象、版本和幂等控制；教案保存/导出由 Workflow 节点承载，受控写 Tool 按角色白名单与审批执行，不原样开放全部领域修改接口；
6. Tool 返回统一包含 `scope`、`data`、`evidence`、`dataQuality` 和 `nextCursor` 等信息，使 Agent 能判断证据范围和数据是否充分。

身份鉴权、会话存储、Tool 白名单、最大调用次数、是否结束等属于 Agent Runtime/Harness，不作为模型可以自由调用的业务 Tool。

### 12.2 产品场景要求的 Tool 清单

以下 17 项是领域能力与旧接口的封装关系盘点，不是当前上线缺口清单，也不代表必须注册成 17 个模型工具。教案保存/渲染/导出在 Workflow 节点内执行，相邻查询按 12.5 合并。

| 编号  | Tool 建议名                      | 主要角色     | 主要用途                            | 关键输入                                          | 核心输出                                          |
| --- | ----------------------------- | -------- | ------------------------------- | --------------------------------------------- | --------------------------------------------- |
| R01 | `list_accessible_contexts`    | 全部       | 为直接聊天提供可选班级、孩子、作业和已批改题目         | 上下文类型；当前身份由服务端注入                              | 有权限的对象列表及最近使用项                                |
| R02 | `search_homeworks`            | 全部       | 按角色、时间、学科、班级、学生和状态查询作业          | 时间范围、学科、classId/studentId、状态                  | 作业列表、提交/批改状态和关联 ID                            |
| R03 | `get_homework_detail`         | 教师、家长    | 查询作业名称、学科、班级、教师、时间、定标信息         | homeworkId                                    | 作业基本信息与 labelingId                            |
| R04 | `get_class_homework_analysis` | 教师       | 为讲评、备课和开放诊断提供一个或多个作业的班级分析       | classId；homeworkId/homeworkIds 或时间范围；学科与筛选条件  | 每次作业的平均得分率/正确率、题目/知识点/错因聚合、难度、样本量、可选数值差值和数据质量 |
| R05 | 趋势解释能力（合并到 R04，不注册独立 Tool）    | 教师       | 基于 R04 返回的多次作业分析判断改善、下降、偶发或证据不足 | R04 的 homeworkAnalyses[] 与教师问题                | 由模型生成的变化解释、依据和不确定性                            |
| R06 | `get_student_learning_report` | 家长       | 生成任意时间和学科范围的孩子学习报告              | studentId、时间范围、学科、排除条件                        | 分数/正确率趋势、知识点、错因、代表题目                          |
| R07 | `get_class_benchmark`         | 教师、家长    | 比较孩子或一次作业与班级整体表现                | classId、homeworkIds、题目/知识点范围                  | 班级平均分、平均正确率、样本量和统计口径                          |
| R08 | `get_question_context`        | 全部       | 获取题目事实，供讲评、答疑和报告下钻              | labelingQuestionId/questionId                 | 题干、blank、答案、解析、分数、知识点、难度                      |
| R09 | `get_student_question_review` | 学生、家长、教师 | 获取指定学生已批改题目的作答和批改详情             | studentId、studentHwId/reviewTaskId、questionId | 学生作答、逐空结果、评分、点评和图片                            |
| R10 | `get_error_reason_summary`    | 教师、家长    | 按作业、学生、知识点、题目和时间聚合错因            | 范围、分组维度                                       | 错因数量、比例、关联题目和证据 ID                            |
| R11 | `get_representative_answers`  | 教师       | 为讲评挑选典型错误作答                     | homeworkId、questionId、错误类型、数量                 | 经授权的典型作答及选择依据                                 |
| R12 | `list_pending_homeworks`      | 家长       | 制定周末/假期计划时优先纳入学校已有任务            | studentId、计划周期、学科                             | 未完成/待订正作业及截止时间                                |
| R13 | `recommend_questions`         | 全部       | 按题目或知识点补充少量练习                   | 原题/知识点、年级、难度、数量、排除项                           | 推荐题和来源信息                                      |
| R14 | `save_teaching_plan`（教案为节点） | 教师 | 保存草稿与版本引用 | 草稿、班级/作业及版本 | 草稿 ID、版本及状态 |
| R15 | `generate_teaching_plan_file`（教案为节点） | 教师 | 批准后将 Markdown 与引用图片转换成 Word 并上传 | 草稿、已批准版本、幂等标识 | 文件 ID、版本和下载引用 |
| R16 | `save_learning_plan`          | 家长       | 保存或更新周末/假期学习计划                  | studentId、planDraft、周期、version                | planId、version、任务列表                           |
| R17 | `search_teaching_resources` | 授权角色 | 检索教学资料，教案节点也可调用 | 查询、学科、教材版本及 ACL | 片段 ID、文本、图片 ID 与素材映射 |

RAG 已上线，按角色及场景开放。通用交互另有 ask_user、审批中间件与 Workflow interrupt，不能因旧清单未列出就视为未实现。

### 12.3 既有 HP 与 ChatBI 领域代码能力盘点

本表保留此前对原领域仓库的代码依据，说明可复用数据源，不以旧仓库是否包含新 Agent 代码否定第 20 文档的上线能力。下文封装缺口属于旧接口适配说明。

| 编号 | 现有能力 | 主要代码依据 | 当前可提供的数据 | 结论 |
| --- | --- | --- | --- | --- |
| E01 | 登录身份上下文 | `BaseController#getUserId/getUserType` | 请求头中的 userId、userType | 可复用，但只有身份头，不等于完整数据域鉴权 |
| E02 | 教师基本信息 | `TeacherIntegration#batchTeacher` | 教师、学校、学科等 | 可直接封装批量基础信息查询 |
| E03 | 学生基本信息 | `StudentIntegration#batchQueryStudent` | 学生、班级、学号等 | 可直接封装；必须先校验调用者数据域 |
| E04 | 班级基本信息 | `ClassIntegration#batchQueryClassBase*` | 班级、学校、年级、学段 | 可直接封装基础信息；现接口不能按 teacherId 查询任教班级 |
| E05 | 作业基本信息 | `HwIntegration#findHwByHwId/batchFindHwList` | 作业、班级、教师、学科、时间、labelingId | 单作业可直接复用；批量接口只有 ID/时间条件，缺少角色化过滤 |
| E06 | 学生作业提交 | `HwIntegration#findStudentHwByHwId/batchHwStudentInfos/batchStudentHwByTaskIds` | studentId、studentHwId、reviewTaskId、状态、提交/批改时间 | 可以从作业串到学生提交和批改任务 |
| E07 | 学生题目快照和图片 | `HwIntegration#getReviewQuestionSnapshot/getStudentHwAnswerImages` | 指定学生作业的题目快照和作答图片 | 可作为题目答疑上下文来源之一 |
| E08 | 批改任务与结果 | `ReviewTaskService`、`ReviewManager`、`ReviewFeignController` | 总分、题目/blank 正确性、得分、作答文本、答案、解析、点评、错因 | 查询能力完整，适合封装批量和单题 Tool |
| E09 | 定标题目详情 | `LabelingQuestionService/Manager`、`QuestionFeignController` | 题干、blank、答案、解析、分数、图片位置 | 可直接封装，但建议与标签合并成一个 Agent Tool |
| E10 | 题目标签和难度 | `QuestionTagService`、`QuestionTagFeignController`、`QuestionTagDTO` | knowledgePointIds、知识点路径、difficultyValue | 可直接批量查询 |
| E11 | 知识点体系 | `KnowledgePointService/Manager` | 知识点树、节点和子节点 | 可直接查询知识点名称和层级 |
| E12 | 错因体系与记录 | `ErrorReasonService`、`ErrorReasonRecordService` | 错因树；按 user/学科/时间/reviewTask/question 查询记录 | 原始查询可复用，聚合统计需新增 |
| E13 | 推荐题 | `QuestionRecommendService/Manager`、`QuestionGenerateFeignController` | 按原题或知识点推荐题目，包含题干、答案和解析 | 可以接入，但不是学生 Agent 的独立产品场景 |
| E14 | PDF 生成记录 | `PDFGenerateService/Manager/Task` | 题目练习 PDF、作文报告、生成状态和 pdfUrl | 基础设施可复用，但不能直接生成通用讲评 DOC/PDF |
| E15 | 对象存储 | `TOSUtil`、`OSSUtil`、`FileController` | 字节上传、URL 转存、签名访问 URL | 可复用到 Agent 文件产物 |
| E16 | 单次大模型调用与日志 | `LLMUtil`、`LLMRequestRecordMongoRepository` | 单轮文本/图片请求、token 与请求记录 | 不是 Agent Runtime；没有 Tool Calling 和多轮会话 |
| E17 | 周报相关枚举 | `PDFBizTypeEnum.STUDENT_WEEK_ANALYSIS_REPORT`、`LlmBizEnum.WEEKLY_REPORT_*` | 表明系统曾为学生周报/PDF和建议预留业务类型 | 当前仓库未发现完整周报查询与聚合链路，不能视为现成 Tool |
| E18 | 答案、分数、批改结果修改与重批 | `HomeworkLabelingService#updateBlankAnswer/updateQuestionScoreAndAnswer`、`ReviewTaskService#updateReviewResult`、`ReviewFeignController`、`EssayService#updateResultScore` | 修改定标答案/分数、学生批改结果、作文分数，以及单题或批量重批 | 原产品有对应入口；是否注册为 Agent Tool 以角色白名单为准，不能仅凭旧接口存在推定已开放 |
| E19 | 单次作业题目与学生分析 | ChatBI `HwAnalysisController/Manager` | 题目正确率、常错题、分数分布、学生提交与错题情况、知识点掌握等 | 应作为班级分析 Tool 的主要确定性数据源 |
| E20 | 学生周报与学习状态 | ChatBI `StudentWeekAnalysisController/Manager`、`StudentWeekReportDTO` | 正确率/得分率及变化、排名、知识点、作业列表、学科素养和建议 | 可直接支撑家长学习报告；任意时间范围需增加统一查询 Facade |
| E21 | 班级周报与教学分析 | ChatBI `ClassWeekAnalysisController/Manager`、`ClassWeekReportDTO` | 班级作业量、正确率、薄弱知识点、作业详情与教学建议 | 可直接支撑教师周讲评和多作业分析 |
| E22 | 教师/学校/区域分析 | ChatBI `SchoolBoardController/Manager`、`DistrictBoardController/Manager` | 教师、班级、学校排名与趋势，区域概览和日使用趋势 | 可作为管理视角扩展，不默认暴露给普通教师/家长 |
| E23 | 分析建议与报表产物 | ChatBI Advice MQ Listener、`PdfGenerateController`、作文/周报相关服务 | 异步大模型建议、版本校验、PDF/Excel 生成与查询 | 可复用现有异步产物基础，统一到 Agent 草案版本模型 |

### 12.4 领域能力与旧接口的适配矩阵

“需封装、需新增”描述相对于旧 Controller 的适配工作，不作为当前 Agent 项目的待办状态。

状态定义：

- **A｜可直接封装**：现有接口已能返回主要数据，只需增加 Agent Schema、鉴权和错误码；
- **B｜需要聚合封装**：底层数据存在，但要新增面向 Agent 的聚合 Service/Facade；
- **C｜依赖上游接口**：业务系统已存在该关系或数据，但当前 HP 仓库没有合适的集成接口；
- **D｜需要新建**：当前没有对应持久化或执行能力；
- **E｜RAG 阶段**：由独立 RAG 能力提供。

| 产品 Tool | 匹配状态 | 可复用能力 | 主要缺口 |
| --- | --- | --- | --- |
| R01 `list_accessible_contexts` | C | E01—E04 | 缺教师—班级、家长—孩子、学生—历史作业的角色化查询接口；不能用学校全部班级代替教师班级 |
| R02 `search_homeworks` | C/B | E05、E06 | 现有 `BatchHwReqDTO` 只有 hwIds/startTime/endTime，缺 teacherId/classId/studentId/subject/status 和服务端权限过滤 |
| R03 `get_homework_detail` | A | E05 | 增加调用者对作业的访问校验和稳定 Tool Schema |
| R04 `get_class_homework_analysis` | A/B+C | E19、E21，必要时补充 E05—E12 | 单作业和按周分析已有明确实现；需增加统一 Facade 支持任意作业集合/时间范围，并补角色化历史作业查询 |
| R05 趋势解释能力 | 合并 | R04 | 不新增 Tool；模型读取 R04 的多作业结果后解释变化，避免与 R04 职责重叠 |
| R06 `get_student_learning_report` | A/B+C | E20，必要时补充 E05—E12 | 现有学生周报可直接复用；需扩展为任意时间和学科范围，并接入家长—孩子权限关系 |
| R07 `get_class_benchmark` | A/B | E19—E21 | ChatBI 已有班级平均正确率、分数分布等确定性聚合；只需统一口径、样本量和权限输出 |
| R08 `get_question_context` | B | E09—E12 | 数据已经存在，需要合并题目、答案解析、知识点、难度和错因，避免 Agent 连续调用多个细粒度接口 |
| R09 `get_student_question_review` | B | E06—E09 | 单题结果和快照存在，需要校验学生本人/绑定家长/任课教师关系并统一输出 |
| R10 `get_error_reason_summary` | A/B | E12、E19—E21 | ChatBI 已有题目/知识点分析，HP 有错因记录；需要统一错因分类和跨作业时间范围聚合 |
| R11 `get_representative_answers` | B | E06—E10 | 需定义典型样本选择规则、数量限制、教师权限和返回脱敏策略 |
| R12 `list_pending_homeworks` | C | E05、E06 | 当前集成以“按作业查学生提交”为主，缺按 studentId 查询待完成任务的上游接口 |
| R13 `recommend_questions` | A | E13 | 增加角色权限、数量上限、去重和来源说明即可接入 |
| R14 `save_teaching_plan` | D（相对旧接口） | 受控草稿存储 | 教案节点保存正文、版本与引用，checkpoint 保存执行状态 |
| R15 `generate_teaching_plan_file` | B+D（相对旧接口） | E14、E15 | 教案批准后用 Pandoc、参考 Word 样式及引用图片导出，Java 保存文件引用 |
| R16 `save_learning_plan` | D | 无 | 需新增计划、每日任务、关联题目、状态和版本模型；是否同步学生端待产品确认 |
| R17 `search_teaching_resources` | E（RAG 领域） | 独立教学资料索引 | 提供 ACL、混合检索、重排和素材引用，不复用题目去重集合 |

### 12.5 高层能力目录与通用交互

业务能力按角色组合，教案保存/导出属于固定节点，不要求始终暴露给模型。以下列出能力名称，不把数量写成永久固定的工具总数：

```text
业务查询与产物：
search_homeworks / get_class_homework_analysis / get_question_context
get_student_question_context / get_student_learning_report
get_representative_answers / recommend_questions / save_learning_plan
search_teaching_resources

通用交互：ask_user
教案节点：保存草稿、批准导出、生成 Word 并上传
```

#### 为什么删除 `get_class_learning_trend`

趋势不是新的数据资源，而是对一个时间范围内多次作业分析结果的解释。如果 `get_class_homework_analysis` 已经支持 `homeworkId/homeworkIds/timeRange` 三种范围，并返回按作业排列的统计序列，再建立 `get_class_learning_trend` 只会造成职责重叠，让模型难以判断应该调用哪一个。

合并后的链路为：

```text
教师 ID（AuthContext）
→ 上游教师—班级关系校验
→ Agent Tool Facade 按 homeworkId/homeworkIds/timeRange 统一查询
→ 单次作业优先复用 ChatBI HwAnalysis
→ 周期分析优先复用 ChatBI ClassWeekAnalysis
→ ChatBI 尚未覆盖的明细再通过 HP Review/QuestionTag/ErrorReason 补齐
→ 由确定性服务统一得分率、正确率、知识点/错因比例、难度和样本量口径
→ 按时间返回 homeworkAnalyses[]、必要数值差值和 dataQuality
→ 模型结合教师问题判断持续改善、持续薄弱、偶发变化或证据不足
```

原先仅审查 HP 时，会误以为所有统计都要从批改明细重新聚合。纳入 ChatBI 后，单作业分析、学生周报和班级周报已有可复用实现；真正缺少的是面向 Agent 的统一查询 Facade、任意时间范围适配，以及教师—班级、家长—孩子的服务端权限校验。

输出不能只给“平均分变化”。不同作业总分和难度可能不同，至少应返回：

```text
每次作业：提交人数、有效样本量、平均得分率、平均正确率、题目难度分布
知识点序列：每个知识点在各次作业中的题目数、作答人数、正确率
错因序列：主要错因的数量和占比变化
数据质量：作业过少、样本不足、知识点标签缺失、不同作业难度不可比
```

担心的不是模型看不懂前后差异，而是不能让模型从全量学生原始记录中自行算平均分、正确率和比例。确定性代码负责基础指标与必要的数值差值，模型负责结合难度、样本量和知识点分布解释变化。若时间范围内只有一份有效作业，返回 `INSUFFICIENT_HISTORY`，模型只能做单作业总结，不能虚构趋势。

合并逻辑如下：

- `list_accessible_contexts` 更适合作为 Context Builder 和前端选择器的能力。系统在进入会话时预加载最近班级、孩子、作业和已批改题目，不必让模型先调用一个 Tool 才知道用户能访问什么；
- `get_homework_detail` 可并入 `search_homeworks` 或班级分析结果，只有当完整作业元数据经常被单独查询时再拆出；
- `get_student_question_review` 与学生/家长所需的题目事实合并为 `get_student_question_context`，一次返回题干、标准答案、解析、学生作答和逐空批改结果；
- `get_class_benchmark`、`get_error_reason_summary` 先作为班级分析和学生报告中的可选统计模块，不必立即成为独立 Tool；
- `list_pending_homeworks` 在上游查询能力补齐后，可并入 `get_student_learning_report` 的计划输入数据；
- `search_teaching_resources` 独立提供 RAG；各业务场景共用 ask_user，不为每个查询工具硬编码整套追问。

底层 E05—E13 继续作为这些 Tool 的领域服务和数据来源，不直接全部暴露给模型。这样可以控制 Tool 数量、减少模型规划难度，并将权限、聚合口径和数据裁剪固定在服务端。

### 12.6 Tool 数量与动态暴露策略

企业落地没有“必须少于多少个”的硬阈值。17 个 Tool 对能力强的模型并非绝对过多，但如果名称相近、职责重叠、参数复杂，17 个已经足以明显增加选错 Tool、漏调 Tool 和参数填错的概率。判断数量是否合适应看以下四点：

1. 每个 Tool 是否对应一个清楚且互斥的业务动作；
2. 模型完成高频任务是否通常只需要 1—3 次 Tool 调用；
3. 相似 Tool 是否会让模型难以区分；
4. Schema 总长度、返回数据量和调用链是否可控。

HP 不应在每次推理时暴露完整 Tool Catalog，而应使用三级筛选：

```text
系统全部 Tool
∩ 当前角色允许的 Tool
∩ 当前角色与页面上下文允许的 Tool
= 本次模型调用可见的 Tool Set
```

按角色和场景配置的可见能力：

| 角色 | 默认可见 Tool | 数量 |
| --- | --- | --- |
| 教师 | 作业、班级、题目、典型作答、推荐题、RAG 和 ask_user；教案使用 Workflow | 按场景裁剪 |
| 学生 | 本人题目上下文、ask_user，按需推荐题和 RAG | 按场景裁剪 |
| 家长 | 孩子作业/报告/题目、学习计划、ask_user，按需推荐题和 RAG | 按场景裁剪 |

这里的“可见”是指模型本轮可以选择调用，不是指前端向用户展示内部 Tool 名称。产品界面仍然展示“分析本周学习”“讲解这道题”“制定周末计划”等用户语言。

从调用协议看，每一次允许模型做 Tool Calling 的模型推理，都必须明确当前可用 Tool 的定义和参数 Schema。普通模型 API 通常随每次请求传入；少数平台可以通过会话 ID 或预注册配置引用已有定义，但 HP 后端仍要记录本轮允许使用的 Tool Set。一轮用户对话也可能包含多次模型推理：先决定调用 Tool，拿到 observation 后再判断是否继续调用或生成答案。

用户身份在登录和建会话时已经确定，因此不需要每轮让模型重新判断身份。Runtime 在会话建立时形成角色白名单，并在每次 Tool 真正执行前重新校验权限。后一个校验不能省略，因为家长绑定、教师任课关系、作业归属和账号状态可能在会话期间变化。

### 12.7 AuthContext 与 Tool 入参规则

Tool 是否需要多个 ID，与“多少种角色会使用它”没有直接关系。关键是：完成这个业务动作，需要用户明确选择哪些目标资源。

Runtime 应在服务端注入以下上下文，不能交给模型填写：

```text
AuthContext
├── actorId            当前登录账号 ID
├── actorRole          teacher / student / parent
├── tenantId/schoolId  组织与学校范围
├── boundChildIds      家长绑定的孩子范围
├── classScope         教师可访问的班级范围
└── permissionSet      当前角色的操作权限
```

模型只提供目标资源和业务筛选条件，例如 `classId`、`homeworkId`、`questionId`、时间范围和学科。具体规则是：

- 学生查询自己的批改题目时，Tool 不接受可改变主体的 `studentId`，服务端强制使用当前学生身份；
- 家长只有一个绑定孩子时可省略 `studentId`；绑定多个孩子时，由家长选择目标孩子，服务端再校验该 ID 是否属于 `boundChildIds`；
- 教师查询班级或学生时可以传 `classId`、`studentId`，但这些都是“目标资源”，不是调用者身份，Policy Guard 必须验证其属于教师的数据域；
- 同一个 Tool 被多个角色使用时，可以保持同一 Schema，由服务端按角色执行不同权限判断。只有当业务语义、输出内容或合规规则差异很大时，才应拆成不同 Tool。

例如 `get_student_question_context` 的模型参数可以是：

```json
{
  "studentId": "可选，仅家长多孩子或教师指定学生时使用",
  "studentHwId": "目标学生作业 ID",
  "questionId": "目标题目 ID"
}
```

模型不能传 `parentId`、`teacherId` 或“我是管理员”等权限声明。Tool Executor 会将模型参数与可信 `AuthContext` 合并，再进行资源级鉴权。

### 12.8 为什么现有 Controller 不应原样注册成 Tool

现有接口当然可以复用，但“作为 Tool 的底层实现”与“将接口原样交给模型”是两件事。HP 应在 Controller/Service 上方增加一层 `AgentToolFacade`：

```text
LLM
  → Agent Tool Schema
  → Tool Executor / Policy Guard
  → AgentToolFacade（鉴权、编排、聚合、裁剪、口径）
  → 现有 Controller 对应的 Service / Integration
  → MySQL、MongoDB、Redis、上游服务
```

不能直接暴露的主要原因如下：

1. **接口鉴权不等于资源鉴权。** 当前 `BaseController` 能读取 `userId/userType`，但一个接受 `studentId` 或 `hwId` 的接口，不一定会证明该家长绑定了这个学生、该教师任教这个班级。模型参数不能成为权限依据；
2. **现有接口通常过细。** 完成一次学生单题答疑，底层可能要分别查询学生作业、题目快照、批改结果、标准答案、知识点和难度。让模型自己串六个接口会增加延迟、失败点和规划错误；高层 Tool 应由确定性代码一次编排完成；
3. **返回 DTO 面向内部系统，不面向模型。** 其中可能有无关字段、历史字段、内部状态码、大图 URL 或全班原始作答。直接返回既浪费 Token，也可能泄露超出当前任务的数据；
4. **统计口径必须固定。** 每次作业的正确率、平均得分率、错因比例和必要数值差值应由服务端代码计算，并返回样本量、时间范围、难度和缺失数据；模型负责解释变化，不拿全量学生原始记录自行统计；
5. **参数需要边界。** Agent Tool 要限制最大时间范围、最大题数、分页大小、可选枚举和超时，避免模型发起无界批量查询；
6. **错误必须可推理。** Tool 应把底层异常统一为 `FORBIDDEN`、`NOT_FOUND`、`DATA_INCOMPLETE`、`VERSION_CONFLICT` 等稳定结果，让 Agent 知道应该追问、换条件还是结束；
7. **写操作需要额外协议。** 保存计划、修改内容和导出文件需要草案确认、`expectedVersion`、`idempotencyKey`、审计记录和异步状态，这些通常不是原 Controller 单接口天然具备的；
8. **需要统一治理。** Tool 层承担 Trace、审计、限流、超时、重试、熔断、敏感字段裁剪和指标监控，不能把这些判断散落在 Prompt 中。

以学生单题答疑为例，模型只看见一个高层 Tool：

```java
@AgentTool("get_student_question_context")
public StudentQuestionContext execute(Input input, AuthContext auth) {
    policyGuard.checkQuestionAccess(auth, input);
    StudentHomework homework = hwIntegration.findStudentHomework(input);
    ReviewResult review = reviewTaskService.getQuestionResult(homework, input.getQuestionId());
    QuestionDetail question = labelingQuestionService.getQuestion(input.getQuestionId());
    QuestionTag tag = questionTagService.getTag(input.getQuestionId());
    return assembler.toSafeAgentContext(homework, review, question, tag);
}
```

这层并不复制原有业务逻辑，而是复用现有 Service/Integration，补上 Agent 所需的授权、跨接口编排、稳定 Schema 和数据裁剪。

如果某个现有接口已经同时满足“资源级鉴权、稳定且紧凑的 Schema、参数有界、错误明确、读写幂等、语义正好对应一个用户任务”，它可以近似一对一封装成 Tool。例如单作业详情和推荐题接口比较接近这种情况，但仍建议经过 Tool Executor，而不是把 Controller URL 和内部 DTO 直接交给模型。

### 12.9 精简入口与基于会话历史的续接

#### 12.9.1 教案路由与普通对话

首次自由文本由模型输出固定结构的意图：教案进入显式 LangGraph Workflow，其他问题进入当前角色 create_agent。按钮有 actionCode 时进入绑定流程，不能继续描述为“取消所有前置路由”。

人工回复用原 turn 的 Command(resume=...) 恢复；故障重投检查业务状态和 checkpoint；SSE 重连只读共享输出流。以上三者不重新识别意图、不重复创建任务。

#### 12.9.2 Workflow 结果如何衔接 Agent

直接走 Workflow 不代表失去对话能力。Workflow 产出应保存 `artifactId/reportId`、输入范围、统计口径和证据 ID。用户在结果页点击“继续追问”时，以这些数据创建 Agent 会话：

```text
周报按钮
→ LearningReportWorkflow
→ reportId=R1001
→ 页面展示固定报告
→ 家长问“改成最近三周，只看数学”
→ Agent Session(reportId=R1001, role=PARENT)
→ Agent 重新选择查询范围并生成新分析
```

这样固定流程保持确定性，开放追问才使用 Agent。

#### 12.9.3 缺少信息时如何暂停与续接

模型结合当前问题及工具结果调用 ask_user，生成问题和选项；工具内部 interrupt，将执行位置保存到 checkpoint。

```text
家长：分析孩子最近的数学学习
→ 模型发现时间范围不明确，调用 ask_user
→ 保存 interrupt，经 Java 保存提问及 WAITING_HUMAN
→ 发布 human_required，可靠保存后 ACK，释放 Worker
→ 家长回复“最近一个月”
→ Java 保存本轮 USER 回复，投递 RabbitMQ resume
→ Python 在同一 conversationId / turnId 使用 Command(resume=...)
→ 回复成为 ask_user 返回值，模型继续查询和分析
```

等待不设超时，active_turn_id 保留，同一会话不接受另一个新问题；重进恢复卡片，后台仍校验候选 ID 与权限。

任务真正结束后的新问题才新建 turn。不能把 interrupt 追问写成“本轮完成、补充后创建新 turn”。输入结合累计摘要、近期消息、可信身份、页面上下文与有效长期偏好。

#### 12.9.4 一套 Runtime，三个角色配置

`ParentAgent`、`TeacherAgent`、`StudentAgent` 不是三个独立系统。更准确的表达是同一个 Agent 执行框架使用不同 `AgentProfile`：

```text
Agent(role=TEACHER)  → 教师 Prompt + 教师 Tool Set + 教师数据域
Agent(role=STUDENT)  → 学生 Prompt + 学生 Tool Set + 学生数据域
Agent(role=PARENT)   → 家长 Prompt + 家长 Tool Set + 家长数据域
```

之所以写 `Agent(role=PARENT)`，只是为了明确它不能看到教师 Tool、其他学生数据，并使用适合家长的表达方式，不表示需要额外部署一个“家长 Agent 服务”。

### 12.10 模型调用、会话保存与 Prompt Cache：概念澄清

模型推理依赖当前输入。Java 保存业务历史与任务，Python 从 checkpoint 恢复会话状态，并从 MongoDBStore 加载跨会话偏好；Prompt Cache 只优化模型计算，不替代这些持久化。

#### 12.10.1 模型调用与后端会话保存是同一条链路

绝大多数模型推理都只根据本次输入生成本次输出。即使模型平台提供 conversation/thread/previous-response ID，本质上也是平台替应用保存或引用部分历史，并不意味着模型拥有永久记忆。

HP 的实现可以直接理解为：

```text
用户发送消息
→ Java 保存问题、创建 turn，将任务及可信上下文投递 RabbitMQ
→ Python Worker 恢复 checkpoint、加载偏好；达到阈值时同步摘要
→ 选择本轮允许使用的 Tool Schema
→ 裁剪并组装模型输入
→ 调用模型
→ 执行 Tool，必要时再次调用模型
→ Python 检查事件后写 Redis Stream，Java 经 SSE 转发
→ Python 调 Java 保存可见消息与状态，checkpointer 保存执行状态
→ 后台定时任务另行提取偏好，经 Store 保存，后续请求读取
```

后端通常需要保存：

```text
conversationId / turnId / attemptId
用户与助手消息（包含人工提问和回复）
当前角色
当前孩子/班级/作业/题目
Tool 调用记录与必要结果摘要
当前报告或计划草案
```

以上数据分属业务表、checkpoint、文件存储和 Trace，不是全部作为普通聊天消息写入同一张表；详细职责以第 20 文档第 8 节为准。

“Agent Runtime”不是一种神秘的新技术，只是对执行 Agent 循环的后端代码的统称。除了会话保存，它还负责：选择 Tool、执行 Tool、把 observation 交回模型、限制最大调用次数、处理错误和判断本轮是否结束。普通对话由 create_agent 承担循环，教案显式编排 LangGraph，Java 保持前端唯一入口。

#### 12.10.2 Tool Schema 是否每次传递

对于普通无状态模型 API，本次希望模型调用哪些 Tool，就在本次请求中提供哪些 Tool 的名称、说明和参数 Schema。后端可以根据登录角色、页面上下文和 Agent 当前状态每轮组装。

如果模型平台提供服务端会话或已注册工具能力，传输形式可能有所不同，但应用层仍应明确记录“本轮模型被允许使用哪些 Tool”。平台的会话功能不能代替 HP 自己的身份、资源权限和业务审计。

#### 12.10.3 Prompt Cache 通常是模型服务商的优化

Prompt Cache 指模型服务商复用相同输入前缀的内部计算。它不是 HP 在 Redis 里缓存一段模型回答，也不是后端自己实现模型的 KV Cache。

```text
经常相同的前缀：System Prompt + 安全规则 + Tool Schema
每轮变化的内容：会话消息 + Tool observation
```

不同模型平台可能是：

- 自动识别相同前缀并缓存，HP 不需要额外开发；
- 要求请求中传一个缓存配置或缓存标识，HP 只需按平台文档接入；
- 完全不支持，此时正常发送 Prompt 即可。

HP 后端能做的主要是让 System Prompt、Tool 顺序和 Tool 描述保持稳定，并观察平台返回的 cached tokens、耗时和费用指标。缓存真正如何存储和复用由模型服务商完成。

Prompt Cache 不保存完整会话、不自动记住 Tool 结果、不替代数据库和鉴权。同一个 Prompt 命中缓存后，模型仍然会生成新的回答。因此它只是可选的成本/延迟优化，不作为 HP Agent 的核心产品能力，也不应当作为简历中的主要技术亮点。

### 12.11 鉴权究竟放在 Tool 里面还是 Tool 调用之前

“调用 Tool 之前鉴权”指的是：**模型已经生成 Tool Call 和参数，但在任何业务查询或修改真正发生之前进行鉴权。** 它不是要求在模型选择 Tool 之前就知道所有资源 ID。

推荐执行顺序：

```text
1. 用户请求进入 Runtime，校验登录凭证
2. 模型输出 Tool Call(name, arguments)
3. Tool Executor 校验 Tool 是否在当前角色白名单
4. 校验参数 Schema、数量、时间范围和枚举
5. Runtime 注入可信 AuthContext
6. Policy Guard 根据 AuthContext + 目标资源 ID 做资源级鉴权
7. 鉴权通过后才调用 AgentToolFacade/领域 Service
8. 对返回结果做字段裁剪和隐私检查
9. 记录审计与 Trace，再把 observation 交给模型
```

工程上，第 3—6 步可以写在统一的 Tool Executor 拦截器中，也可以把第 6 步放在每个 Tool Handler 的第一行。两种说法并不冲突。推荐采用两层防御：

- Tool Executor 统一检查登录态、角色白名单、参数边界和通用策略；
- Tool/领域 Service 再检查具体资源归属，防止该 Service 被其他入口调用时绕过权限。

不要先查询完数据再鉴权。对于写操作，还应在最终提交瞬间再次检查权限和版本，防止“预览时有权限、确认时权限已经变化”的竞态问题。

### 12.12 两个客户端与三种角色的会话模型

HP 实际有教师端和学生端两个客户端；学生端登录时再选择学生或家长角色。客户端数量与权限角色数量是两个维度：

```text
clientType = TEACHER_APP / STUDENT_APP
actorRole = TEACHER / STUDENT / PARENT
```

Agent Session 应记录本次选择的角色。学生端切换“学生/家长”时，应重新签发或刷新包含角色、绑定关系版本和数据范围的会话凭证，不能只改前端变量。

如果系统当前约定“家长解绑唯一孩子后立即退出登录”，Agent 也必须同步失效：

1. 新的用户消息不再进入原 Agent Session；
2. 尚未开始的 Tool Call 返回 `AUTH_CONTEXT_EXPIRED`；
3. 正在执行的查询在返回敏感数据前重新检查绑定关系，失效则丢弃结果；
4. 尚未保存的 Agent 草案、待执行的导出任务和临时下载权限立即失效；
5. 如果存在尚未完成的异步业务任务，在返回敏感结果或提交正式变更前再次鉴权，无法通过则停止；
6. 前端回到登录或角色选择页。

不能因为 Agent 在解绑前已经开始思考，就允许它继续访问孩子数据。模型会话历史也不能作为权限依据。可通过 `authVersion/bindingVersion`、短时访问令牌、解绑事件清理 Session 缓存等方式实现及时失效。

### 12.13 受控写操作、人工审批与历史保存

#### 12.13.1 审批机制与业务白名单分开

指定工具已使用 HumanInTheLoopMiddleware 审批，不能继续写成“确认机制尚未实现”。角色白名单决定模型能提出哪些操作，审批控制这些操作执行，不自动开放全部答案、分数或重批接口。

未开放的正式数据修改继续说明既有页面。领域代码有对应能力，不等于都已注册为模型 Tool；产物也需要权限、版本和幂等控制。

#### 12.13.2 暂停与恢复

```text
模型提出受控工具调用 → middleware interrupt、保存 checkpoint
→ Python 经 Java 保存提问与 WAITING_HUMAN，发 human_required 后 ACK
→ Java 保存用户决定并投递 resume
→ Python 恢复同一 turn，执行获准操作或根据拒绝结果继续处理
```

拒绝不是自动失败，也不能执行被拒绝动作。等待不设超时，不增加独立确认表；用消息 metadata 关联交互与 interrupt。

#### 12.13.3 保存历史不等于完成任务

Python 需要保存可见消息时调用 Java 历史接口。中断保存提问及 WAITING_HUMAN，保留活动轮；正常完成时保存结果、完成任务并释放会话。

同一 turn 可有多条 USER/ASSISTANT 消息，Java 事务分配 message_index，结合 turn_no 排序；重复请求使用稳定标识幂等。业务消息、任务与 attempt 由 Java 维护，checkpoint 与偏好 Store 由 Python 直接维护。

#### 12.13.4 教案直接使用 Workflow interrupt

当前草稿获批准后才处理图片、生成 Word 并上传，内容修改后重新确认。确认和导出节点分开，不要求套用工具审批中间件。

### 12.14 已确认的工程职责

| 范围 | 当前职责 |
| --- | --- |
| 入口 | Java 权限、会话和 turn；教案模型路由及固定 Workflow，其他走角色 Agent |
| 执行 | RabbitMQ 投递，Python Worker 执行，可靠保存后 ACK |
| 输出 | Python 检查后写每 turn 的 Redis Stream，Java SSE 转发 |
| 业务数据 | Java 接口维护查询、消息、turn/attempt、事务与幂等 |
| 短期状态 | PostgreSQL checkpointer 保存消息、工具结果、摘要和 interrupt |
| 长期偏好 | LangMem 后台归并，Python 经 MongoDBStore 直接保存，每轮加载到 Prompt |
| 教案 | 分章生成、批准导出、嵌入 RAG 图片、Word 上传 OSS |
| 评测 | 独立 evals、真实模型与 MockTransport、Langfuse 轨迹、规则判定，每例一次 |
| 已知缺口 | 同步发送报错可重试回滚；Java 宕机未投递的 Outbox 自动补偿尚未实现 |

物理存储、接口和待定字段按第 20 文档保留边界，不在本文另作冲突结论。

## 13. Agent 与 RAG 的服务边界和语言选型

### 13.1 综合结论：同一个独立 Python AI 应用层

Agent 与教学 RAG 位于独立 Python AI 应用层，共享模型、检索、检查与评测。Java 保持业务事实、权限、任务和历史职责，ChatBI 提供确定性统计；执行与输出使用 RabbitMQ 和 Redis Stream。

这修正了此前“新增独立 Java Agent 服务”的单独判断。只看 Agent Tool Calling，Java 完全可以完成；但把完整 RAG 需求纳入后，若在线 Agent 使用 Java、RAG 又使用 Python，会形成额外的 Java Agent → Python RAG 网络层，并重复模型网关、会话、Trace、Schema 和错误协议。Agent 本来就需要把 Domain Tools、Document Retriever 和 Question Retriever 组合进同一份 ContextPack，同一个 Python AI 应用层更简单。

### 13.2 当前部署与消息链路

```text
教师端 / 学生端
→ Java API：鉴权、保存用户问题和 turn
→ RabbitMQ：投递，Python 手动 ACK
→ Python Worker：create_agent / 显式教案 Workflow
→ 每 turn 的 Redis Stream
→ 任意健康 Java Pod 的 SseEmitter
→ 前端

Python → Java 内部接口：业务查询、状态报告、历史保存
Python → PostgreSQL checkpointer：框架状态
Python → MongoDBStore：长期偏好
独立 ingestion worker：文档解析、OCR、分块、Embedding 与索引
```

Java SSE 读取器不持有唯一生成上下文，也不从 Python HTTP 连接收齐全文后保存。Java 重启时 Worker 继续执行，其他 Pod 根据游标续读。

FastAPI 承载需要 HTTP 的内部辅助、交互查询与 RAG 接口；对话由 RabbitMQ 消费入口启动，不以持续 HTTP 模型流维持任务。

### 13.3 原 Java 领域与分析服务继续负责什么

当前 `hp-grading` 仍是 Java 8、Spring Boot 2.3.12 的 Maven 多模块项目：

```text
hp-grading
├── hp-grading-api
└── hp-grading-service
```

HP-Grading 继续负责：

- 作业、班级、学生、题目和批改结果的权威数据；
- 单作业/跨作业聚合所需的底层批改事实；
- 教师—班级、家长—孩子等资源权限的最终校验；
- 修改答案、分数、批改结果和重批等现有功能；
- RabbitMQ 异步批改、版本、防倒灌和任务状态机。

ChatBI 继续负责：

- 单次作业题目与学生分析；
- 学生/班级周报和教师/学校/区域统计；
- 正确率、得分率、知识点、错因、排名等确定性聚合口径；
- 既有建议生成和 PDF/Excel 报表能力。

Python 查询或修改业务数据、任务和历史均走受控 Java 接口，Java 做最终资源鉴权。checkpointer 维护框架表，MongoDBStore 维护偏好集合；这两类 AI 状态直接访问不代表放开业务库直连。

### 13.4 为什么这里选择 Python

市场上不存在所有公司统一的语言标准：Java 企业使用 Spring AI/LangChain4j 是正式路线，Python 也不是 Agent 的原理要求。HP 选择 Python 的理由是这次新增的是完整 AI 应用层，而不只是给一个 Java Controller 增加模型调用：

1. Agent 与 RAG 在线查询共享模型、上下文、Retriever、Reranker、Trace 和评测，放在同一语言和服务中更容易组合；
2. 文档解析、Embedding、Reranker、RAG Evaluation 和 Milvus/VikingDB SDK 通常优先提供 Python 用法；
3. LangChain `create_agent` 提供高层 Agent Loop，底层使用 LangGraph runtime；PostgreSQL saver 持久化 Agent state/checkpoint，应用层仍负责会话/turn 业务记录、任务触发、重试和幂等；
4. 原 Java 8/Spring Boot 2.3 栈过旧，不适合直接引入当前现代 Java Agent 框架；
5. Python 服务与原 HP 通过稳定 Facade API 解耦，不要求升级核心批改链路；
6. 稳定的领域工具和检索适配接口使应用层与原业务系统解耦，模型及检索能力可以独立测试。

如果公司只有 Agent、没有 RAG/文档处理，而且 Java 服务已经升级到 Java 17 和现代 Spring Boot，那么使用 Spring AI 的独立 Java 服务同样合理。这里选择 Python 是基于 HP 已确认的完整需求，不应表达成“企业 Agent 一定使用 Python”。

### 13.5 技术栈分层

| 层 | 组件及职责 |
| --- | --- |
| 对外服务 | Java / Spring Boot、SseEmitter、业务事务、资源鉴权 |
| 执行投递 | RabbitMQ，首次任务与 resume 区分 |
| Python 应用 | FastAPI、Pydantic、create_agent、显式 LangGraph Workflow |
| 输出与控制 | 每 turn 的 Redis Stream，全 Worker 共用 Pub/Sub 终止频道 |
| 短期状态 | PostgreSQL checkpointer、SummarizationMiddleware |
| 长期偏好 | LangMem、MongoDBStore |
| 文件 | OSS、Pandoc / pypandoc、参考 Word 样式、RAG 图片 |
| 观测评测 | Langfuse、独立 evals、httpx.MockTransport、规则断言 |

不把 Celery、其他项目的 ORM 或存储方式写成慧批必需组件。RAG 的索引与重排细节见第 06 文档，与 Agent 链路冲突时以第 20 文档为准。

### 13.6 面试中的准确表达

> 慧批多角色 Agent 已上线。Java 负责入口、权限和业务状态，通过 RabbitMQ 投递 Python Worker；普通对话使用 create_agent，教案使用显式 LangGraph Workflow。检查后的事件写每 turn 的 Redis Stream，由 Java SSE 转发，Java 重启后其他 Pod 可续读。Python 经 Java 接口保存业务历史及状态，checkpoint 支持执行恢复，MongoDBStore 保存长期偏好。人工交互使用 interrupt/resume，终止采用统一 Pub/Sub。Python 依靠未 ACK 重投和 checkpoint 恢复，Java 配置 20 秒关闭阶段等待。Java 创建任务后、投递前宕机的自动补偿尚未实现，Outbox 是后续优化。

### 13.7 业务数据与 AI 状态边界

会话、turn、message、attempt 的结构和职责见第 20 文档第 8 节，不再整体描述成后续设计；具体物理存储和该文档保留的待定项不在此另行定稿。

其他项目与开源 Harness 仅供学习，不作为慧批功能是否上线、使用何种消息协议的依据。

## 14. “直接套开源 Agent”与自研业务 Agent的边界

### 14.1 结论

“企业做 Agent 不必自己使用 LangChain/LangGraph 开发，直接套 Pi、Codex 等成熟 Agent”这句话只在部分场景成立：

- 企业内部 Coding Agent、运维助手、研究助手、通用办公 Agent和快速 PoC，可以优先复用成熟 Agent/Harness；
- 嵌入既有产品、面向外部用户、具有复杂领域权限和稳定数据口径的业务 Agent，通常仍要开发自己的业务应用层；
- 使用 Agent Runtime 不等于从零自研 Agent；无论采用框架还是应用层 Tool Loop，HP 仍需开发自己的 Context、Tool、权限、UI 和评测；
- 直接套 Pi/Codex 也不等于零开发。真正上线仍要补身份、会话、业务 Tool、鉴权、事件适配、审计和评测。

HP 属于第二类，不建议把 Coding Agent 改造成学生/家长/教师产品的核心 Runtime。

### 14.2 四个容易混淆的层次

```text
第一层：Model
  DeepSeek / Qwen / OpenAI / Claude 等，只负责生成和 Tool Call

第二层：Agent Runtime / Harness
  Model→Tool→Observation 循环、状态、事件、重试、暂停与恢复
  例：LangGraph、Pydantic AI、Pi Agent Core、托管 Agent API

第三层：业务 Agent 应用层
  身份、角色 Prompt、Context Builder、Domain Tool、权限、业务状态、评测
  例：HP 教师/学生/家长 Agent

第四层：产品入口
  小程序聊天页、按钮、SSE、文件下载、运营配置、反馈入口
```

Pi/Codex 更接近“第二层已经完成，并附带一套面向代码/文件/终端的第三、四层产品”；LangGraph主要提供第二层能力，让企业自己实现适合业务的第三、四层。

### 14.3 什么叫“套壳”

行业里“套壳”不是一个严谨架构术语，常指下列一种或多种做法：

1. **界面套壳**：保留现成 Agent 后端，只换 Logo、页面和聊天入口；
2. **Prompt 套壳**：增加一段行业 System Prompt，让通用 Agent 自称“教育助手”；
3. **Tool 套壳**：给现成 Agent 接 REST API、MCP Server 或插件，使其可以读取公司数据；
4. **Runtime 嵌入**：通过 SDK、CLI 子进程或独立服务调用现成 Agent，把事件转发到自己的产品；
5. **Fork 改造**：复制开源仓库，删除不需要的工具并增加自己的身份、会话和业务逻辑。

前三种通常很快，但产品边界较浅；后两种经常已经接近二次开发，维护成本不一定低于使用 Pydantic AI 或 LangChain Core 构建一个小而明确的领域 Agent。

### 14.4 以 Pi 套成 HP Agent，需要做什么

如果强行采用 Pi，大致链路是：

```text
HP 小程序
→ 自建 Java/Python Gateway
→ 将 userId、role、threadId 映射为 Pi session
→ 调 Pi Node/TypeScript Runtime
→ 禁用默认 Shell、文件写入等 Coding Tools
→ 注册 HP/ChatBI 的业务 Tool 或 MCP Server
→ 将 Pi 事件转换为小程序 SSE 协议
→ Tool 调用再次进行教师/学生/家长资源鉴权
→ 将消息、引用、文件和 Trace 同步到 HP 自己的数据库
→ 建立 HP 场景评测和上线治理
```

也就是说，Pi 可以省掉一部分 Tool Loop、上下文压缩和事件循环，但以下部分一个也省不掉：

```text
AuthContext
三角色 Tool 白名单
教师—班级、家长—孩子、学生—作业资源校验
HP/ChatBI Facade
业务会话与小程序历史展示
RAG Evidence/citation
DOC/PDF 产物
Trace、数据脱敏、Evaluation
```

Pi 的编程工具与工作目录模型不是慧批的教育产品边界；慧批还需要多角色数据域、受控业务工具、人工交互与既有任务系统。这一比较仅解释选型，不代表当前项目实际部署了 Pi。

### 14.5 什么时候套现成 Agent 最合适

| 需求 | 推荐方案 | 原因 |
| --- | --- | --- |
| 公司内部代码开发、代码审查、仓库维护 | 直接采用 Codex/Pi 等 Coding Agent | 产品目标和工具假设一致 |
| 两周做内部知识助手 PoC | Dify、Pydantic AI、托管 Agent 平台或现成聊天 Harness | 先验证价值，减少基础设施开发 |
| 内部运维故障调查，用户是可信工程师 | 在沙箱和严格权限下扩展现成 Agent | 需要文件、日志、Shell、搜索等通用工具 |
| 面向家长/学生的学情与讲题助手 | 使用领域 Agent 应用层 + 框架 Runtime | 权限、事实口径、引用、产品交互均高度定制 |
| 明确参数的周报、入库、文档解析任务 | 确定性 Workflow | 没有必要引入 Agent 或套壳 |

### 14.6 LangChain 与 LangGraph 的分工

```text
create_agent：普通对话的模型 / Tool / Observation 循环
显式 LangGraph：固定教案节点、分章节执行、确认与导出
共同能力：checkpoint、interrupt / Command(resume=...)、状态与事件
```

不能把“普通 Agent 不必手写图”扩大为整个项目不定义节点和边。conversationId 对应 thread_id，turnId 按第 20 文档作为 run_id 传入；人工回复恢复原 turn，结束后的新问题才新建 turn。

checkpoint 保存进度，RabbitMQ 提供重投机会，Stream 提供回放，SSE 面向前端传输。短期摘要和长期偏好分别在 checkpoint 与 Store，观测轨迹在 Langfuse。

### 14.7 HP 的架构判断

HP 不应“从零造 Agent 框架”，也不应“给 Coding Agent 换个教育 Prompt”。正确做法位于两者之间：

```text
复用成熟框架负责 Runtime 通用能力
+
开发 HP 特有的领域 Agent 应用层
```

这意味着简历和面试中不能把“使用 LangGraph”当成核心亮点；真正的工程亮点是：

- 把确定性批改 Workflow 与开放式 Agent 控制面分开；
- 将 Controller 重构为少量高层 Domain Tool；
- 用 AuthContext 和领域 Facade 实现两层鉴权；
- 区分业务事实、教学资料 RAG 和模型解释；
- 建立会话历史、任务状态、上下文压缩、Trace、引用与 Evaluation Harness。

## 15. PoC、套壳边界与 Python Harness 参考

### 15.1 PoC 是什么

PoC 是 **Proof of Concept（概念验证）**。它不是一个可上线的完整产品，而是用最小成本回答一个关键问题：

> 这个方案在技术上和业务上，是否真的可行？

以 HP 家长学情 Agent 为例，一个 PoC 可以只包含：

```text
1 个角色：家长
1 个入口：纯文本对话
2～3 个只读 Tool：孩子作业列表、作业分析、知识点分析
一小批脱敏或 Mock 数据
20～50 条代表性测试问题
```

PoC 重点验证：模型会不会选对 Tool、能否正确补问范围、是否只使用授权孩子的数据、是否能基于 Tool 结果给出可靠报告。它不要求完整小程序页面、自动扩缩容、所有角色、全部 Tool 和生产级运维。

几个常被混淆的阶段：

| 阶段 | 核心问题 | 典型产物 |
| --- | --- | --- |
| PoC | 能不能做成 | 可运行的最小技术链路和测试结论 |
| Prototype | 产品交互应该长什么样 | 可演示页面或交互原型 |
| MVP | 最小产品是否有人愿意真实使用 | 面向一小批真实用户的可用版本 |
| Production | 能否稳定、安全、低成本地规模化运行 | 完整权限、监控、评测、容灾与运营体系 |

### 15.2 HP 不是“全部自研”，而是“套底座，不套产品”

不推荐的两个极端：

```text
极端一：把 Pi/Coding Agent 换一个教育 Prompt，直接当 HP Agent
极端二：从模型 HTTP API 开始，自己重新实现 Tool Loop、状态恢复、追踪和评测框架
```

推荐边界：

| 复用成熟框架 | HP 自己开发 |
| --- | --- |
| 模型适配与流式输出 | 教师、学生、家长的产品入口与引导 |
| Tool Calling 循环 | HP/ChatBI Domain Tool 与 Facade |
| Tool Calling 循环、模型适配 | AuthContext、数据域鉴权与 Tool 白名单 |
| 消息结构与上下文处理钩子 | 业务事实、RAG 证据和模型结论的隔离 |
| Trace、评测的基础能力 | 学情报告、讲题、备课文档等领域能力 |

一句话：**不套一个与教育业务不匹配的完整 Agent 产品；复用通用 Runtime/Harness，开发 HP 特有的领域应用层。**

### 15.3 Python 中值得参考的 Agent/Harness 项目

#### A. Pydantic AI 与 Pydantic AI Harness：最接近 Python 版 Pi 的学习材料

官方仓库：<https://github.com/pydantic/pydantic-ai>

Harness 文档：<https://pydantic.dev/docs/ai/harness/>

值得学习的部分：

- 类型化 Agent Loop、Tool 参数和结构化输出；
- 消息历史、上下文处理、Memory 和持久化接口；
- Tool 权限边界、执行环境与安全控制；
- Trace、Evaluation 以及可测试的依赖注入；
- Coder Harness 如何组织文件、Shell、计划、子任务与上下文压缩。

它与 Pi 一样能帮助理解“完整 Harness 由哪些部件组成”，但使用 Python，对当前学习成本更友好。HP 不需要复制其 Coding Tools；应迁移的是状态、上下文、安全和评测的设计思想。

#### B. Deep Agents：LangChain/LangGraph 生态中的 Python Agent Harness

官方文档：<https://docs.langchain.com/oss/python/deepagents/overview>

官方仓库：<https://github.com/langchain-ai/deepagents>

它提供规划、文件系统、子 Agent、长期 Memory，并基于 LangGraph 获得持久执行、流式事件和 Human-in-the-loop。这里用作 Harness 学习参考，不代表慧批采用了完整 Deep Agent 产品。

#### C. OpenHands Software Agent SDK：Python 的完整 Coding Agent 参考

官方仓库：<https://github.com/OpenHands/software-agent-sdk>

它的核心 SDK 和 Agent Server 以 Python 实现，具有 Agent、Conversation、Tool、事件、远程执行环境等较完整的结构。它和 Pi 一样主要面向代码任务，因此不适合作为 HP 产品直接套壳，但适合阅读 Conversation、Agent Runtime、Tool 执行与沙箱隔离的工程实现。

#### D. smolagents：最适合看懂最小 Agent Loop

官方文档：<https://huggingface.co/docs/smolagents/main/index>

官方仓库：<https://github.com/huggingface/smolagents>

它用较少代码实现 Multi-step Agent、ToolCallingAgent 和 CodeAgent。适合先看懂 `模型决策 → Tool 调用 → Observation → 再决策` 的循环，但它不是 HP 所需的完整会话、权限、checkpoint 和评测平台。

#### E. LangGraph：`create_agent` 使用的底层 Runtime

官方仓库：<https://github.com/langchain-ai/langgraph>

LangGraph 提供状态、节点/边、checkpoint、中断恢复和事件。普通对话由 create_agent 构造，教案显式编排；追问和审批 interrupt 后恢复原 turn，Worker 故障由 RabbitMQ 重投，再决定恢复、补保存或 ACK。

### 15.4 学习参考与当前落地路线

```text
学习 Harness 组成：Pydantic AI Harness
        ↓
理解消息历史、Context、Memory 与评测
        ↓
慧批实现：create_agent / 显式教案 LangGraph + checkpointer
        ↓
Java/ChatBI 通过受控接口提供业务能力；RabbitMQ 与 Stream 连接执行及输出
```

学习材料不等于部署组件；当前分工如下：

- **Pydantic AI Harness 用作源码和架构参考**；
- **慧批普通对话使用 create_agent，教案显式编排 LangGraph；共享 checkpointer、既有消息链路及幂等规则**；
- **HP 的角色权限、业务 Tool、Context Builder、RAG Evidence 和 Evaluation 由项目自己实现**。

## 16. 已上线执行架构与框架职责

本节按 [第 20 文档](20-Agent消息链路与故障恢复架构.md) 整理，替换旧的“Java 后台线程消费 Python HTTP 模型流”方案。详细表结构、状态和可靠性边界不在本文另行定义。

### 16.1 一条正常请求的链路

```text
前端提交问题
→ Java 校验身份、会话归属及单会话并发
→ 保存 USER 消息、创建 turn，投递 RabbitMQ
→ Python Worker 消费，暂不 ACK
→ 登记执行、检查任务、恢复 checkpoint、加载有效偏好
→ 模型路由：教案 Workflow / 当前角色 create_agent
→ 模型与工具执行，在执行边界保存状态
→ Python 检查用户可见文本，写每 turn 的 Redis Stream
→ Java 独立读取 Stream，SseEmitter 转发
→ Python 调 Java 保存最终消息与对应状态
→ 保存成功后发布 done，ACK
```

人工中断时保存提问与 WAITING_HUMAN，再结束当前执行并 ACK，不把它当作任务完成。Java 保存回复后投递 resume，任意 Worker 恢复同一 turn。

### 16.2 Java、FastAPI 与 Worker 的职责

| 组件 | 职责 |
| --- | --- |
| Java 对外 API | 身份、会话归属、并发控制，首次提交、人工回复与主动终止 |
| Java SseEmitter 读取器 | 读取共享输出、按游标续读，不持有唯一生成上下文 |
| Java 内部接口 | 业务查询、历史保存、turn/attempt 状态、事务与幂等 |
| Python Worker | 消费 RabbitMQ、执行或恢复、内容检查、状态与结果报告 |
| FastAPI | 需要 HTTP 的内部辅助、交互查询和 RAG API，不靠 HTTP 模型流维持任务 |
| Pydantic | 请求、身份上下文、工具参数、结构化结果及事件契约 |
| LangGraph / create_agent | 模型工具循环或固定节点流程、checkpoint、中断恢复 |
| LangMem / MongoDBStore | 后台归并偏好和在线加载，不直接修改业务历史 |

Java SSE 断开不取消 Worker。Python 查询、修改业务数据均走 Java；checkpointer 与 Store 由 Python 直接访问各自存储。

### 16.3 Pydantic 与消息类型

Pydantic 是校验库，不是 Pydantic AI Agent 框架。它约束 conversationId、turnId、消息类型、工具参数、候选选项和文件引用，不能替代资源归属鉴权。

首次任务与补充信息恢复消息示例：

```json
{"type":"start","conversationId":"c1","turnId":"t1","input":"分析张三的作业"}
```

```json
{"type":"resume","kind":"clarification","conversationId":"c1","turnId":"t1","interruptId":"i1","reply":{"student_id":"S2"}}
```

可信用户、角色与学校由后端注入。补充信息 reply 与审批中间件 approve/reject decisions 的格式不同，Python 按交互类型映射对应中断。

### 16.4 create_agent 与显式 Workflow

普通对话通过 create_agent 配置模型、业务工具、ask_user、提示词和持久化 checkpointer；摘要使用 SummarizationMiddleware，指定工具审批使用 HumanInTheLoopMiddleware。模型根据结果组织追问，ask_user 内部调用 interrupt。

教案显式定义 LangGraph 节点和条件边，固定执行查询、大纲、分章生成、检查、预览、批准和导出。确认节点直接 interrupt，不要求将固定步骤全部包装成模型工具。Workflow 步骤限制与普通 Agent 最大 20 轮分别配置。

### 16.5 conversation、turn、消息与 checkpoint 标识

| 标识 | 当前含义 |
| --- | --- |
| conversationId | Java 产品会话，整段聊天保持稳定 |
| thread_id | 对应 conversationId 的 LangGraph 状态分区 |
| turnId | 一次业务任务；重连、人工回复不新建 |
| run_id | 按第 20 文档参考 Aegra 的配置方式传入 turnId |
| attemptId | Worker 某次执行尝试，不等于业务轮次 |
| message_id / message_index | 产品消息标识和本轮顺序，同一 turn 可有多条 USER/ASSISTANT 消息 |
| checkpoint_id | 执行快照，不等于业务消息或 SSE 事件 |
| Redis entry ID | SSE id 和续读游标，每条前端连接各自维护 |

运行配置示意：

```python
config = {
    "configurable": {
        "thread_id": conversation_id,
        "run_id": turn_id,
    }
}
```

checkpoint metadata 中如何读取当前 turn 关联需按锁定版本验证，不能把任意最新助手消息当成本轮结果。Java 业务保存与 Python checkpoint 不是跨库原子事务，以关联、幂等和恢复协调。

### 16.6 短期摘要与长期偏好

短期记忆位于当前 thread 的 state。SummarizationMiddleware 达到阈值后摘要旧消息、保留近期窗口，checkpointer 保存更新后的状态。后续输入不默认回查 Java 全量历史，不把摘要阈值和保留数示例当作已定参数。

长期偏好由 LangMem 从按会话游标读取的新增业务消息及有界前文中提取，并结合旧偏好归并，经 MongoDBStore 保存，见 16.13。每轮读取偏好加入 Prompt，不等于每轮额外调用模型提取。压缩进度事件需应用层写入共享 Stream；普通模型等待不额外发送心跳或假进度。

### 16.7 SSE 重连与再次进入

```text
连续 60 秒无有效事件 / 检测断线
→ 关闭旧连接，只自动重连一次
→ 任意 Java Pod 复用 turnId 和最后已处理事件 ID 续读
→ 第二次也超时：显示“系统繁忙请稍后重试”，关闭连接
→ Python 继续生成、检查与保存
```

繁忙提示不写助手历史、不改变状态、不取消后台。重新进入时：完成则读业务历史；等待人工输入则恢复卡片；执行中有内容与对应游标就续读，否则从 Stream 起点重放。不能只保留游标却丢失对应内容。

Java 独立 XREAD，不因某 Pod 读过就删除事件，不要求唯一订阅者。Stream 关联 conversationId 与 turnId，最终结果保存后保留 24 小时，执行中不能提前过期。无限期 WAITING_HUMAN 的恢复也不能只依赖短期 Stream。

### 16.8 Worker 恢复与业务保存

RabbitMQ 手动 ACK；进程退出、连接/channel 关闭后未确认任务重投。接手者经 Java 检查状态，再读取当前 turn 的 checkpoint：

- 业务已完成：不重跑模型，必要时补通知，ACK。
- checkpoint 已有完整结果但业务未保存：完成内容处理并补保存。
- 输入未进入 checkpoint：首次启动；否则恢复进度，未完成节点可能重跑。
- 必须重做已部分展示的回答：写可重放的 restart，文案“刚才的回答中断了，我重新整理一下。”，页面保留旧半截后接新回答。

业务历史仅保存最终有效回答，不拼接所有 Stream 版本，不保存 restart 或旧半截。处理后结果可以更新 state 并保存 checkpoint，但 checkpoint 不是逐 token 日志。

Java 保存历史接口不等于任务完成接口：正常结束、中断、终止分别在事务中协调消息与状态。同一 turn 可有多条用户、助手消息，以 turn_no 和 message_index 排序，保存重试保持幂等。

详细结构使用第 20 文档的 conversation、turn、message、attempt，不为当前 Worker 故障恢复增加租约心跳或 Reaper。

### 16.9 内容检查与调用错误

Python 按中文标点分段缓冲，检查后发布，正文链接删除。命中涉黄/涉政规则或本地检查代码报错时停止本轮回答，返回相同固定话术；已发送内容不撤回，业务历史仅保存话术。文案、末尾不足一段等未定项保持第 20 文档边界。

| 情形 | 处理 |
| --- | --- |
| 工具网络失败、超时、429、5xx | 有限重试，耗尽后给模型安全错误，按工具必需程度决定后续 |
| 工具 400/422 | 反馈参数错误，由模型修正，不盲目原样重试 |
| 工具 401/403 | 不绕过权限，对必须授权的操作停止或说明无权 |
| 工具 404 | 反馈未找到，模型可追问或调整范围 |
| 模型可恢复网络、超时、限流、5xx | 有限重试，耗尽后结束 |
| 模型认证等不可恢复错误 | 不盲目重复，记录并结束 |

Agent 最大轮数 20，模型单次调用超时 5 分钟，工具各自设置超时，不设整轮最长时间。自动重试次数和退避仍按第 20 文档待定边界，写工具超时重试使用业务幂等键。

### 16.10 主动终止

Java 校验权限，条件更新 CANCEL_REQUESTED，向所有 Worker 共用的 Redis Pub/Sub 频道发布 turnId。匹配 Worker 取消本地执行并确认实际停止，经 Java 保存固定提示、更新 CANCELLED、结束 attempt 和释放会话，再写终止事件并 ACK。

断线或超时不等于主动终止。Pub/Sub 是尽力通知，状态才是持久依据；漏通知即时兜底尚未确认。WAITING_HUMAN 时可能没有活跃 Worker，由 Java 根据状态作废交互并处理终止，不仅依靠广播。

固定提示原文和当前页面是否替换半截内容仍按第 20 文档保留，不擅自定稿。

### 16.11 一轮家长分析示例

```text
家长：“孩子最近数学学得怎么样？”
→ Java 创建 T1，保存问题，投递 RabbitMQ
→ Python 恢复 C1/thread，模型发现时间范围缺失
→ ask_user → interrupt → 保存提问及 WAITING_HUMAN，发布卡片并 ACK
→ 家长选择“最近一个月”
→ Java 在 T1 保存 USER 回复，投递 resume
→ Python Command(resume=...) 继续并调用学生报告工具
→ Java 领域接口验证绑定关系，返回统计与数据质量
→ Python 检查回答并写 Stream，Java SSE 转发
→ Java 事务保存最终结果、完成 T1；Python done 与 ACK
```

用户重新进入恢复原交互，不因补充范围创建 T2；T1 真正结束后提出新的独立问题，才创建后续 turn。

### 16.12 教案固定流程

```text
首次请求模型路由
→ 查询作业与 RAG 片段 / 图片
→ 大纲、分章节生成、检查与保存
→ 展示预览，interrupt 批准草稿版本
→ 下载实际引用片段图片，解析内部素材占位
→ Pandoc / pypandoc 生成 Word、上传 OSS
→ Java 保存文件引用与完成结果，Python 通知并 ACK
```

图片不由模型编造地址，结构化素材引用不按普通正文链接删除。修改后重新批准，导出以 turn 和版本幂等。真实 progress 不是定时心跳，长时间没有事件仍适用前端超时。详见第 20 文档第 17 节。

### 16.13 定时提取长期偏好：会话游标方案

现有每 10 分钟定时任务、`scan_cutoff` 和空闲会话筛选保留；新增 Java 管理的 `agent_memory_progress` 表，按 conversation 保存 `(last_turn_no, last_message_index)`。

```text
本次 scan_cutoff = 本次任务开始时间 - 10 分钟
上次成功 scan_cutoff < conversation.updated_at <= 本次 scan_cutoff
```

排除排队、执行中、等待人工等未结束任务。Java 固定本次扫描的连续可处理上界 `scan_end`，再按 `(turn_no, message_index)` 分页读取。分页不等于模型分批：Python 按模型上下文预算滚动组装连续子批，预算包含指令、已有偏好、前文和输出预留，不能把全部分页拼成一次模型调用。优先按完整轮次分批；每批使用游标后的新增消息，允许附带旧游标前少量前文并标记为背景，不作为新证据，前文不越过当前批次上界。Python 将每批交给 LangMem，结合 MongoDBStore 中的已有偏好提取归并；不再每批将可能含旧内容或未来内容的累计滚动摘要当作新增输入。短期会话摘要仍由 SummarizationMiddleware 与 checkpointer 管理。

每批保存成功或确认无需更新后，以旧游标条件推进到该批最后一条已完整处理消息，再读取下一批，直到固定的 `scan_end`；中途失败从最近已提交游标重试，新消息留待后续扫描。单轮超过预算时可按消息边界分批；单条消息超过预算时按稳定偏移或段落拆分，记录子段进度，全部子段处理成功后才推进主消息游标，不能截断后标记为完成；若无子段持久化则保持主游标不动并整条安全重试。

偏好保存成功或确认无需更新后，Python 调用 Java 进度接口，以旧游标作条件将进度推进到本次上界；失败不推进。MongoDB 写入与 Java 游标不具备跨库原子性，保存成功但推进失败时可能重放，需稳定窗口标识、幂等保护和重复检查。每批的全部分页和完整消息处理完成后才推进；拆分到消息内部时，所有子段完成后才推进该消息。初始化明确选择历史回填或仅从启用时末尾开始，不得静默漏历史。

单会话处理互斥，同一用户的多个会话依次归并。任一会话失败或仍有待处理窗口时，本批不推进成功 scan_cutoff，后续重扫；已成功会话通过自身游标跳过旧窗口。用户新消息更新会话时间，留待后续扫描。每轮提问仍读取 MongoDBStore 中的用户偏好加入 Prompt，当前要求和业务规则优先；业务历史及游标读取更新均通过 Java，偏好由 Python 直接读写。详见第 20 文档第 18 节。

### 16.14 已上线评测

| 范围 | 当前做法 |
| --- | --- |
| Python 效果评测 | 独立 evals，复用生产 Agent，真实模型 + MockTransport 工具响应 |
| Mock 边界 | 指定工具 HTTP 客户端，按方法、路径与参数匹配，不伪造模型或观测数据 |
| Trace | 查询已有 Langfuse 埋点，收集相关 Trace/Observations，不增加测试专用内存采集器 |
| 最终结果 | Python 内容处理后的结果；完整链路另核对 SSE 与 Java 历史 |
| 人工交互 | 等实际 interrupt 后校验并提供预设回复/同意/拒绝，不强制制造追问 |
| 判定 | 规则通过/失败，不用 LLM 评分或主观综合分数，每例一次 |
| 链路与故障 | 单独运行 Java、MQ、Redis、checkpoint、业务保存及重启恢复测试 |
| 观测缺失 | 有限等待异步上报、读取必要分页，缺失单列采集失败，不判通过 |

工具提议不等于真实执行，副作用与重复写入需用业务结果验证。中断、恢复和重试可能关联多个 Trace，应收集完整记录；规则事实检查不等于开放语义全部正确。详见第 20 文档第 16 节。

### 16.15 停机与可靠性边界

Java 使用 Spring Boot graceful shutdown 和 timeout-per-shutdown-phase: 20s，即每个关闭阶段等待配置，不承诺进程恰好 20 秒退出，不增加专门 SSE 迁移适配。

Python 没有做 LangGraph drain，依靠 RabbitMQ 未 ACK 重投和 checkpoint 恢复，接受未完成步骤重跑。不能写成 drain 保证本轮无中断结束。

Java 同步投递 RabbitMQ 时捕获报错并最多重试 3 次，多次失败回滚本次数据库操作并返回失败。Java 在保存任务与投递之间宕机的自动补偿尚未实现，Outbox 仍为优化；catch 重试和数据库事务不能据此被描述为已覆盖所有宕机场景。
