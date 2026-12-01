# 23｜图表公式文档的 RAG 处理方案调研

> 调研日期：2026-11-04。范围：官方文档、官方源码与官方示例。本文是处理模式调研，不代表已接入、上线或完成效果评测；不改动 Word 使用 Pandoc、PPT 使用 MinerU、PDF 使用 TextIn OCR 的最终选型，也不增加已决定取消的公式大模型纠正。

> 调研后的项目决定（2026-11-04）：以概念和方法讲解为主，图表与题目作为补充，采用简单处理。表格取消模型分类，统一按行切、每片重复原表第一行、片间 overlap 一行，命中后按 ID 补同表前后各一片；不增加表格语义分组、摘要、图片描述或公式纠正模型。以下外部能力与候选建议保留为调研记录，不作为当前实施清单；当前规则以 [06 文档第 24.8 节](D:/project/resume-interview/hp-grading-项目梳理/06-HP教学资源RAG产品与技术方案.md) 为准。

## 1. 框架中已经存在的处理模式

成熟框架提供的是可组合的解析、切分、检索和上下文组装能力，不是一条对所有图表公式都保证正确的流水线。下表将可核实的能力与使用边界分开。

| 框架/组件 | 官方能力或示例 | 解决的环节 | 不能据此推定的结论 |
| --- | --- | --- | --- |
| LangChain ParentDocumentRetriever | 子块用于检索，命中后通过 ID 读取父内容；父内容可为整份文档，也可预先切成较大片段 | 检索粒度与回答上下文粒度分离 | 父块不必是全表或全文，框架不会自动识别教学任务边界。[源码](https://github.com/langchain-ai/langchain/blob/master/libs/langchain/langchain_classic/retrievers/parent_document_retriever.py) |
| LangChain MultiVectorRetriever 官方 cookbook | 可以用表格摘要检索，再读取原表；图片可采用描述检索或多模态向量路径 | 为图表建立更适合查询的检索表示 | 示例不是所有图片都必须生成摘要的生产规定；摘要不等于原始证据。[官方说明](https://www.langchain.com/blog/semi-structured-multi-modal-rag) |
| LlamaIndex RecursiveRetriever | 官方例子用表摘要节点关联表查询引擎；命中后转到相应引擎 | 将定位表格与查询表内数据分开 | 适合结构化数据，不意味着需要把每张教案排版表导入 SQL/Pandas。[表格示例](https://developers.llamaindex.ai/python/examples/query_engine/pdf_tables/recursive_retriever/) |
| LlamaIndex 图像结构化检索示例 | 视觉模型抽取字段与摘要，再索引成文本节点，结合语义检索与元数据过滤 | 图片转为可检索信息 | 是收据数据上的演示，旧模型名称与代码不作为当前部署建议。[图像示例](https://developers.llamaindex.ai/python/examples/multi_modal/structured_image_retrieval/) |
| Unstructured | 先 partition 得到元素再切分；by_title 利用标题边界；当前 main 对 HTML 表格有按行/跨行组切分及续片表头处理 | 保留元素边界与表格结构 | 文档说明和 main 细节存在版本差异，需锁版本验证；TableChunk 类型不保证教学语义完整。[切分文档](https://docs.unstructured.io/open-source/core-functionality/chunking)、[main 源码](https://github.com/Unstructured-IO/unstructured/blob/main/unstructured/chunking/base.py) |
| Docling | 统一表示正文、表格、图片、层级、来源，坐标在可用时保存；原生 chunker 直接利用该结构 | 结构化中间表示与切分 | 数据结构能存坐标，不代表每种载体的解析路径都会产出坐标。[文档结构](https://docling-project.github.io/docling/concepts/docling_document/) |

## 2. 表格不是先统一变成普通长文本

Unstructured 的关键步骤是先得到元素再组块。公开文档描述完整元素优先、超大元素再拆、表格隔离及 `by_title` 章节边界；但不能把其中较概括的“超大表文本拆分”当作所有当前路径的完整行为。当前 main 的 HTML 表路径会按行及 rowspan 绑定组累积，超预算时继续拆；具备续片重复表头及 `table_id/chunk_index` 等关联信息，还有重建表格函数。这些是调研时的 main 能力，尚未核对对应稳定发行版本，不能直接当成本机已有功能。重建全表是存储能力，也不意味着查询时应无条件把全表交给模型。[文档](https://docs.unstructured.io/open-source/core-functionality/chunking)、[表切分源码](https://github.com/Unstructured-IO/unstructured/blob/main/unstructured/chunking/base.py)、[重建源码](https://github.com/Unstructured-IO/unstructured/blob/main/unstructured/chunking/dispatch.py)

Docling HybridChunker 在文档层级切分之上按 token 限制拆分，允许合并同标题/图注下的短相邻块；当前文档还列出表格续片重复表头，以及优先保留整行的切分能力。这支持“结构优先、预算约束”的方向，但不能保证超长行或混合排版教案一定完整。[官方切分说明](https://docling-project.github.io/docling/concepts/chunking/)

**对教学资料的推论：**物理表格可能是数据表、KV 信息区、教学过程表或整份文档的排版容器，也可能几者混在一起。先恢复行列与合并关系，再判断内容用途和逻辑边界。整份 Word 是一个表格时，`table_id` 只说明来源关联，不宜直接作为必须整体加载的父块。教学过程表如果各行遵循同一列角色，仍应保留列关系；不能因为文字长就全部摊平。

结构规范化与模型改写应区分：把解析结果统一到包含单元格、行列跨度、公式和图片引用的结构，是工程适配；让模型重新抄表则会增加内容变化风险。原生结构已足够时，没有必要先把表格渲染成图片再让视觉模型重建。

## 3. 摘要负责定位，原始内容负责提供证据

LangChain 官方 2023 年 cookbook 将检索表示与回答材料分开：表摘要参与向量查询，命中后取原表；图像可直接做多模态向量，也可生成文字描述进行文本检索，随后按链路选择是否传原图。这是处理模式示例，非现行模型推荐或准确率保证。[官方说明](https://www.langchain.com/blog/semi-structured-multi-modal-rag)

LlamaIndex 的节点引用示例也展示子块、生成摘要等引用节点关联源节点，命中引用后递归取回内容；其表格示例进一步关联专门查询引擎，说明“找到哪张表”和“怎样回答表内问题”可以分工。[节点引用](https://developers.llamaindex.ai/python/framework/integrations/retrievers/recursive_retriever_nodes/)、[表查询示例](https://developers.llamaindex.ai/python/examples/query_engine/pdf_tables/recursive_retriever/)

**项目层面的推论：**表格主题摘要或图片描述可以是额外检索入口，不应覆盖原文。生成摘要不是必选项，更不能在只有摘要命中时，直接把摘要当作未经核验的数学事实。若采用，应保存原始内容 ID、生成模型/版本和派生标记，保留回到原始材料的路径。

## 4. 图片与公式增强通常是独立配置

Docling 将图片分类、图片描述与公式理解设为分立的 enrichment：图片描述可调用本地或远程视觉模型，公式理解提取 LaTeX。官方明确额外模型执行会增加处理时间，多数增强默认关闭。这证明能力可以按需开启，不代表每张图、每个公式都必须再过一次视觉模型。[增强选项](https://docling-project.github.io/docling/usage/enrichments/)

**项目层面的推论：**装饰图片可不进入内容检索，但仍需先有可解释的识别或筛选依据；题目选项、函数图像和几何图不能仅因为“配图”就视为无意义。若用户查询只依赖邻近正文，保留原图和图文关联可能已经足够；若要求按图中细节检索，才需要额外文字描述或多模态索引。

公式需保留可用的 LaTeX/结构、所在正文或题目、来源关联。公式识别、公式纠正、数学推理是不同环节；支持提取 LaTeX 不能推出结果全部正确，也不能推出数学选择题中的错误选项应该被修正。

## 5. 父子块、相邻扩展与全表加载不是一回事

LangChain 源码的 `parent_splitter` 允许先生成较大父片段，再在父片段内部产生检索子块；不提供父切分器时才直接把传入文档作为父内容。因此“父子模式必然召回全文”不成立。[官方源码](https://github.com/langchain-ai/langchain/blob/master/libs/langchain/langchain_classic/retrievers/parent_document_retriever.py)

以下是基于上述机制的项目设计解释，并非框架自动保证：

| 方式 | 命中后补什么 | 主要边界 |
| --- | --- | --- |
| 固定父子块 | 子块预先关联的较大内容单元 | 父边界必须有依据，父块仍需预算；所需条件也可能落在父块外 |
| 动态相邻扩展 | 按同文件顺序补前后片段 | 邻接不等于语义关联，远处答案不能靠固定窗口保证找到 |
| 按关系补内容 | 补同题题干、选项、配图、答案或同教学活动内容 | 关系需解析或可靠标注，不能假设框架自动识别 |
| 全表加载 | 取同一物理表格全部内容 | 小表可行；整份教案一张表时容易导致全文膨胀 |

例如教案表依次包括导入、例题一、例题二、课堂练习，命中例题一的解答时，更合理的候选扩展目标是例题一的公共条件与分析，而非该物理表格的全部内容。实施时需对扩展范围、去重后 token 和总上下文设置限制；达到预算仍缺材料时，应继续检索所需部分，不能宣称 overlap 已保证完整。

## 6. 云产品与可部署参考架构如何组合这些能力

下表只确认公开能力，不据此宣称各产品已在本项目验证，也不将预览能力、示例和稳定产品混为一谈。

| 产品/架构 | 官方可确认的做法 | 成熟度与适用边界 |
| --- | --- | --- |
| Azure AI Search 多模态搜索 | 提取文字、图片和结构位置；可将图片描述转为文本索引，也可跳过描述，直接采用多模态向量；保存原图供返回使用 | 两条可配置路线，不要求同时启用；具体依赖、格式和区域支持需按配置核对。[官方说明](https://learn.microsoft.com/en-us/azure/search/multimodal-search-overview) |
| Azure Document Intelligence Layout | 返回表格单元格、行列索引与跨度；v4 Markdown 输出使用 HTML 表格承载合并格、多行表头 | 结构提取与业务含义判断不同；识别出表格不代表自动知道它是教案排版容器。[Layout](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/layout) |
| Google Document AI Layout Parser | 先产生结构树，按层级组织内容；切片携带祖先标题和表头；Gemini 增强可对图表生成文字描述 | 多个 Gemini 增强版本在当前文档中标为 Preview/Release Candidate；跨页表格、嵌套表格等仍有格式限制。[官方说明](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk) |
| NVIDIA RAG Blueprint | 入库图片描述、多模态检索、回答时 VLM 分开配置；支持把检索关联的原图交给 VLM 生成答案 | 官方提供部署参考，但配置有成本和限制；整页图像嵌入仍标为 experimental，不等同于成熟默认路径。[图片描述](https://docs.nvidia.com/rag/latest/image_captioning.html)、[多模态检索](https://docs.nvidia.com/rag/latest/multimodal-retriever.html)、[VLM 回答](https://docs.nvidia.com/rag/latest/vlm.html) |
| Dify 父子检索 | 官方产品说明区分 Paragraph 与 Full Doc：前者用有长度约束的段落父块，后者才用全文父块 | 此处引用 2024 年功能说明作为设计依据，不据此断言当前界面默认值；父子检索不必加载全文。[官方说明](https://dify.ai/blog/introducing-parent-child-retrieval-for-enhanced-knowledge) |

Azure 的按版面切片文档也展示“按结构分节，再在节内限制长度”的处理；当前页面推荐新管线评估 Content Understanding，说明具体产品入口仍会演进，稳定可借鉴的是保留结构与限制上下文的原则。[结构化切片](https://learn.microsoft.com/en-us/azure/search/search-how-to-semantic-chunking)

**调研归纳：**这些已发布产品、维护者示例和参考架构体现了可复用的设计模式，不能证明所有成熟团队都采用同一配置。不能从“支持视觉模型”推出“所有文档都应该视觉增强”，也不能从“可以返回整表”推出“所有命中都应该加载整表”。

## 7. 公式处理与普通 OCR、后置纠正应分开

Azure 的公式附加能力返回行内/独立公式类型、LaTeX 和多边形位置；相关附加能力面向 PDF/图片，不能将 Layout 支持 Office 推导为 Office 同样支持公式附加能力。[公式能力与格式限制](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept/add-on-capabilities)

Google Enterprise Document OCR 的可选 Math OCR 输出 LaTeX 与坐标，在 `visualElements` 中标注 `math_formula`。这是专门提取能力，不意味着必须先做通用 OCR，再让通用视觉大模型重读所有页面。[Math OCR](https://docs.cloud.google.com/document-ai/docs/enterprise-document-ocr)

**对本项目的建议：**继续保留 Pandoc/MinerU/TextIn 实际产生的公式和结构，把公式与题干、定义、变量含义、适用条件关联。检索可使用附近知识点文字与关键词；不要假定单独对 LaTeX 做普通文本向量就能充分支持所有数学检索。原始公式与供检索使用的规范化表示分开保存；不借规范化改写原始题目。专用识别、入库时结构增强、查询时看图回答、后置公式纠正是四个不同决策，本次未新增任何已取消的后置纠正链路。

## 8. 慧批教学资料的建议顺序（候选，未实施）

用户最终选择 Word→Pandoc、PPT→MinerU、PDF→TextIn OCR，且不做大模型公式纠正。本调研保留这些决定；以下是可在真实问答样例上比较的优化方向，不自动修改主方案。

| 优先级 | 候选处理 | 是否需要额外模型 | 为什么适合当前资料 |
| --- | --- | --- | --- |
| 先做 | 统一正文、表格、公式、图片引用与来源关联；保留原始解析输出 | 通常是解析适配，不必新增模型 | 三工具输出不同，直接把 Markdown 全文递归切分会丢掉可利用结构 |
| 先做 | 小表尽量整块；大行列表整行优先、续片携列标题；KV 保持键值关联 | 沿用已有文本表格分类；不要求 VLM | 先解决表头和字段关系丢失，比给表格重新抄写更直接 |
| 重点验证 | 排版大表按内部教学环节、任务或题目组织；稳定教学过程列仍保留列角色 | 优先真实标题、编号、原生结构；不足时再评估文本模型标边界 | 物理表格可能覆盖整篇文档，表格外框不能独自定义语义范围 |
| 重点验证 | 小块检索，命中后补题干/所属活动或有界邻居；去重并限制单组及总上下文 | 不必增加视觉模型 | 回应“片段过碎”和“全表取回过大”的矛盾，但依赖可用的结构关系 |
| 保留基础能力 | 图片存档并绑定题目、选项、标题、幻灯片；先利用已有图注和正文定位 | 不必自动生成描述 | 适合目前多数辅助配图的判断；题目选项、几何图不能自动视为装饰 |
| 有失败样本再加 | 为承载独有信息的图片生成描述，或试多模态索引 | 描述需要 VLM；多模态索引需要对应 embedding | 用来解决“按图中信息找不到资料”，不以描述数量作为收益 |
| 有失败样本再加 | 给难检索表格或逻辑单元增加主题摘要，命中后读取原始内容 | 文本 LLM 通常即可；解析丢结构时才评估视觉重建 | 摘要是新增检索入口，不覆盖原表、原公式；大表仍受扩展预算约束 |
| 本次不加入 | 全页或局部公式的额外视觉模型纠正 | 会增加模型调用 | 依照用户已确定的边界，不因调研自动开启 |

以上优先级是结合用户描述与已有测试的项目判断，尚无教学语料上的收益数据，不是外部产品直接保证的效果。

建议的处理关系是：

```text
原文件 → 已选解析器 → 结构化内容与原始资产
                       ├─ 正文/表片/题目片段 → 文本检索
                       ├─ 可选摘要/描述 → 额外检索入口
                       └─ 原表/原图/来源 → 保存原始内容

用户提问 → 召回与重排 → 按内容关联补上下文 → 去重、预算控制 → 回答
```

表格 ID、逻辑单元 ID、片段顺序、题图关联是不同信息，不用一个 `parent_id` 代替所有关系。位置只保存解析器实际提供的内容：例如 Word/PPT 原生路径未返回公式坐标时，不写成已有逐公式 bbox。

以“教案整篇是一张表”为例，命中例题一的分析，应尝试补齐例题一的公共条件与题图；整个物理表格可以完整存储以便复查，但不因此默认把导入、例题二和全部练习发送给回答模型。若所需内容确实超预算，必须继续分步获取或说明材料不足；不能在截断后仍声称语义完整。

## 9. 用什么验证优化值得做

保持同一批问题、同一语料、同一回答模型，先比较 A（现有分类与切片）和 B（结构切分、关联补上下文）；确认剩余失败与图片或难检索表格有关，再加入 C（选择性描述/摘要）。不要同时换解析器、Embedding、分块和模型后，把变化都归因于视觉增强。

| 样例类型 | 应检查什么 |
| --- | --- |
| KV 表、合并格、长教学过程表 | 字段值是否错配；跨片表头、列角色和所属环节是否保留 |
| 整篇 Word 一个大表 | 能否找到所需活动；是否误把全篇取回；是否丢公共条件 |
| 题干/答案异地、图像选项 | 对应关系是否正确；需要的题图是否随命中内容返回 |
| 装饰图与关键几何/函数图 | 是否浪费调用；重要图是否被漏掉；描述是否编造条件 |
| 含错误选项的数学题 | 是否忠实保留原题；有没有把干扰项擅自改成正确等式 |

同时记录检索命中、上下文完整性、回答证据支持、错误新增、去重后 token、入库耗时/成本和问答延迟。召回分数、生成描述数量、Markdown 文本量都不能单独代表效果提升。LangChain 早期表格实验展示了多条路线的取舍和结构破坏的失败，但其财报/白皮书样本与旧模型结果不外推为本项目准确率。[官方实验](https://www.langchain.com/blog/benchmarking-rag-on-tables)

已有项目证据可与本调研并读：[当前主方案](D:/project/resume-interview/hp-grading-项目梳理/06-HP教学资源RAG产品与技术方案.md)、[Office 四工具重测](D:/project/resume-interview/资料/markitdown-audit/round2/四工具Word与PPT重测对比报告.md)、[TextIn PDF 人工核对](D:/project/resume-interview/资料/markitdown-audit/TextIn菏泽PDF两版本人工核对.md)。本次未调用 OCR、上传文档、下载模型或变更上述选型。

