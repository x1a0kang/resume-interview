# HP 教学资源 RAG：公开产品指标与项目测评方案

调研日期：2026-11-09。本文是调研与建议，不是 HP 已执行的实验报告；不替换 06 主文档。

## 项目事实

依据 `06-HP教学资源RAG产品与技术方案.md` 开头、第 1、3、11、23、24 节，以及 `12-3-RAG问答.md` 的补充 R2/R6：

- 公司 RAG 已上线，个人负责切分、Embedding、关键词与向量混合召回、融合和重排；模型与方案和算法同事共同讨论。
- 文档 RAG 主要支持授权教学资源的方法讲解、易错点、班级讲评、学生讲解和教师备课。批改事实来自 Domain Tools，练习推荐属于题库链路。
- 现有材料未提供固定 RAG 评测集、质量数值、基线对比和延迟实测结果。批改准确率 96%/97% 不能转用为 RAG 指标。
- Word/PPT/PDF 新解析器、表格 1024 token 按行切片、重复首行、重叠一行及同表前后邻片扩展属于最新确认方案，接入和上线状态待核验。解析转换成功不等于检索和生成改善。

## 官方公开成绩

以下为厂商公开实验，不是跨场景的统一线上质量或 SLA，不按不同测试集的数字给产品排名。

### Azure AI Search：检索排序

微软 2024-11-19 官方文章 Table 1，固定 `text-embedding-3-large` 配置：

| 测试集与指标 | Hybrid | Hybrid + 新 SR | Hybrid + QR + 新 SR |
| --- | ---: | ---: | ---: |
| Customer，NDCG@3（原文百分制） | 48.5 | 69.4 | 69.3 |
| MIRACL，NDCG@10（原文百分制） | 70.5 | 79.3 | 79.4 |

这说明重排在该实验中改善排序；Customer 上追加 QR 并未继续改善，不能说所有优化都必然上涨。NDCG 69.3 可写为 0.693，不是答案准确率 69.3%。Customer 是内部测试集，MIRACL 是公开基准。

性能条件：SR 对 50 个、每个 2048 token 的文档平均 158ms；QR 对 32 token 查询生成 10 个改写平均 147ms。均为组件平均耗时，不能当 RAG 端到端 P95。

来源：[微软官方实验](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/raising-the-bar-for-rag-excellence-query-rewriting-and-new-semantic-ranker/4302729)。

### Pinecone Assistant：答案质量

官方文章 Table 4 图片，经下载并视觉核对：

| 测试集 | Correctness | Completeness | Overall / Answer Alignment |
| --- | ---: | ---: | ---: |
| NQ | 76.27 | 83.94 | 83.74 |
| FinanceBench | 84.18 | 78.42 | 80.27 |
| Open Australian Legal | 96.48 | 85.10 | 89.24 |

沿用原图百分制。FinanceBench 使用 138 道问题、79 份文件，标准答案由人工提供；原 150 题中 12 题链接损坏被排除。指标从标准答案抽取原子事实，再判断生成答案对事实的支持、矛盾或遗漏，GPT-4o 用于评估。不是整题答对比例。Overall 逐题计算后汇总，不能直接从表中的两个均分重算。

官方作者目录确认发布日期为 2024-06-25，不声称是 2026 最新版本成绩。正文声称所有指标均胜过对照，但图片中的 NQ Correctness 低于对照，因此只引用核对后的表格，不照抄宣传概括。

来源：[Pinecone 官方 Benchmarking AI Assistants](https://www.pinecone.io/blog/ai-assistant-quality/)、[当前评估接口文档](https://docs.pinecone.io/guides/assistant/evaluate-answers)。接口文档里的 correctness 0.5 等是首都问题的单条示例，不能当产品实测成绩。

### Glean：成对人工盲评

2026-02-12 更新的官方文章：约 280 条自身内部部署的查询，强调跨来源复杂问题；四名初始评分者进行随机交换答案顺序的盲评，评估 Correctness 和 Completeness，质量团队复核。有明确偏好时，Correctness 的胜负比相对 ChatGPT 为 1.9:1、相对 Claude 为 1.6:1。平局不计入该比值，不能改写成绝对正确率；数据来自厂商内部，不是所有客户线上总体。文章明确没有测延迟与成本。

来源：[Glean 官方企业搜索评测](https://www.glean.com/blog/enterprise-search-evaluation-2026)。这个方法适合借鉴为教师对改版前后教学答案的盲评。

### Amazon Bedrock AgentCore：官方工程示例

2026-11-02 官方文章公布部件工程助手的合成数据运行快照：Correctness 0.968、Faithfulness 0.981、Response Relevance 0.968、Goal Success Rate 0.892。文章描述 36 条策划查询、六个类别，表头称 30-day avg，同时正文明确是 synthetic dataset run snapshot。

因此可说明成熟平台能按这些维度评估，但不能说 Bedrock 的生产客户统一有 96.8% 准确率。这是 Agent + RAG 示例，不是纯检索基准。文章还指出正确安全拒答被目标成功评估器计为未达目标，显示评判标准必须适配业务。

来源：[AWS 官方工程助手文章](https://aws.amazon.com/blogs/machine-learning/agentic-engineering-intelligence-with-amazon-nova-multimodal-embeddings-and-amazon-bedrock-agentcore/)。

### Anthropic：补充的技术方案实验

2024-09-19 的 Contextual Retrieval 是技术方案实验，不是 Claude 聊天产品线上成绩。以 Gemini Text 004 embedding、多个知识领域平均值、Top20 为条件，检索失败指标 `1 - Recall@20` 从 5.7% 降至 2.9%，加入 Cohere rerank 后降至 1.9%。对应 Recall@20 从 94.3% 到 97.1%、98.1% 是依据公式换算；不代表答案正确率。重排从 150 个候选中选 20 个。

来源：[Anthropic 官方实验](https://www.anthropic.com/research/contextual-retrieval)。

## HP 推荐测评设计

以下样本量、K、并发数都是启动建议，尚未执行。

### 1. 建立教师审核的 Golden Set

先做 300 题：240 条可回答、60 条无证据或应说明边界的问题。覆盖学生概念/错因讲解、班级讲评、教师备课、资料定位，并按学科、学段、版本、Word/PPT/PDF、表格/公式依赖分层。100 题开发调参、200 题锁定测试；关联同一资料或同类问法的样本尽量整组划分，避免泄漏。

另建至少 100 条权限回归用例，包含跨学校、教师内容对学生、失效资料等，不和普通质量均分混合。

每题保存：query、taskType、school/role、subject/grade、适配教材版本、语料版本、canAnswer、reference、requiredFacts、evidenceSpans、allowedDocuments、预期拒答或降级类型。标准答案可用模型起草，必须由学科教师审核。

证据用原文件版本与位置标记，避免绑定一种切分策略生成的 chunk ID；一个事实允许多个等价证据。只在请求有权访问且适用的资料范围内标注相关证据。

### 2. 指标与计算

| 优先级/指标 | 具体计算 | 用途 |
| --- | --- | --- |
| 必测：Evidence Recall@20 | 每题 Top20 覆盖的必要事实证据数 / 该题必要事实总数，按题平均 | 查漏召回；属于业务证据覆盖口径，报告时明示，不冒充标准文档 ID Recall |
| 必测：NDCG@5 或 MRR@5 | 按人工相关等级算排序；或首个相关结果倒数排名，未命中记 0 | 验证重排有没有把可用资料放到前面 |
| 必测：Faithfulness | 对每题回答拆事实，计算上下文支持的事实数 / 回答事实总数，再按题平均 | 查生成是否编造；空答、拒答单独统计，不给无声明答案自动满分 |
| 必测：教师验收通过率 | 可回答题中通过教师量表的题数 / 可回答题数 | 整题效果：事实/数学正确、必要条件完整、符合学段、完成任务、无虚构出处；误拒计失败 |
| 必测：拒答/降级 | 不可回答题的正确处理比例；可回答题的误拒比例分别报告 | 防止靠大量拒答获得高忠实度 |
| 必测：P95、成本 | 同一负载下端到端延迟分位数及模型/检索/重排费用 | 控制在线体验；拆分组件耗时 |
| 回归：权限泄漏 | 出现禁止资料的用例数 / 权限用例总数；检查候选、扩展片段、模型输入和输出 | 要求该测试集零泄漏，报告样本数，不能推断所有生产请求绝对安全 |
| 专项：条件/公式保真 | 抽查证据中的定义条件、公式、表头是否在解析、切片、最终上下文保留 | 评估最新解析及表格优化 |

Ragas 可批量计算 Faithfulness；其 LLM Context Recall 是标准答案声明被上下文支持的比例，与文档 ID Recall@K 口径不同。准确注明实现、版本、裁判模型及提示词。教学数学正确性和教材适配由教师抽查校准，不能只看 LLM 分数。

来源：[Ragas Faithfulness](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/faithfulness/)、[Ragas Context Recall](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_recall/)。

### 3. 消融对比与失败归因

同一语料快照、同一问题、同一权限和生成模型下对比 BM25、Dense、Hybrid、Hybrid+Rerank。单独比较查询构造策略，避免同时改变所有因素。记录各方案候选数、输出 K、最终上下文 token；明确是否固定 token 预算以及缓存冷热、并发、重试处理。

最新解析/表格方案另做对照：旧解析+旧切片，对比新解析+按行切片+邻片扩展；最好进一步分离解析器与切片两个因素。邻片加入后按必要事实去重计算覆盖，不能靠重复片段抬高分数。

保存每题的检索排序、重排排序、实际模型上下文、回答、裁判理由、人工审核及耗时。失败分为：源资料缺失/错误、解析损坏、路由过滤错误、漏召回、重排错序、上下文截断、生成错误。汇报总体、任务分组、前后变化、回归样本；小幅提升用配对 bootstrap 区间等方法检查稳定性。

### 4. 面试表达

现阶段有依据的说法：

> 我负责教学资源 RAG 的切分、Embedding、混合召回与重排，已用于教学讲解、讲评和备课。现有记录还没有一套可复核的质量统计，所以暂时不报精确准确率。针对这个场景，我准备按检索、证据、教学答案和运行成本分层评估：用教师审核的真实问题标注必要事实和出处，对比 BM25、Dense、Hybrid 与重排，测证据 Recall@20 和 NDCG@5；生成侧测忠实度、教师验收率、无证据正确降级及误拒率，同时看 P95 和成本。新表格切片还会专门验证条件、公式和表头保留情况。

完成实测后再填：测试集规模与日期、语料快照、基线及改后每项数值、绝对百分点变化、失败原因和性能代价。不要把公开厂商成绩、目标值或举例数据写成本人项目实绩。
