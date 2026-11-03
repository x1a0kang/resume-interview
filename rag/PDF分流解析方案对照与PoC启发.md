# PDF 分流解析方案对照与 PoC 启发

日期：2026-10-16。

核查对象：本地 `MODULAR-RAG-MCP-SERVER` 源码，以及当前 `rag-chroma-poc` 0.3.1。截图流程按本轮描述理解为“文件体检 → 逐页分类 → 多引擎分流 → 统一结构 / Markdown → 质量检查 → 切片向量化”。本报告只做静态代码核查及官方资料研究，不运行服务、不安装依赖、不调用收费模型、不读取凭据。**本地副本不能证明作者真实部署了截图中的全部工具。** 下文“未见实现”仅指核查的本地入口和相应模块。

## 1. 核心结论

截图描述的是一套可以建设的 PDF 解析架构，不是现有 MODULAR 本地副本的完整实现。本地实现更接近：

```text
整文件 SHA-256 / SQLite 历史检查
  → 固定 PdfLoader
  → MarkItDown 转文字 / Markdown
  → PyMuPDF 尝试抽内嵌图片并追加占位
  → LangChain 按字符切片
  → 可选片段清洗、元数据增强、图片描述
  → 向量编码与存储
```

入口硬编码 `PdfLoader`，加载、切片及增强依次执行；没有相应的逐页“文本 / 扫描 / 混合 / 复杂布局 / 乱码”分类和五种引擎路由代码。[Loader 实例](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/pipeline.py:145) · [加载与切片](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/pipeline.py:258) · [后处理顺序](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/pipeline.py:324)

最值得借鉴的是**根据提取结果决定是否升级解析、保留来源定位、用样本检查质量**。当前教学 PoC 仍是 PPTX / DOCX，先补这几件事即可，不需要把整套 PDF 工具链引进来。

## 2. 截图阶段与本地实际能力

| 截图阶段 | 本地 MODULAR 实际情况 | 证据与限制 |
| --- | --- | --- |
| 文件体检 | 路径存在、是否文件、扩展名、可读字节及文件哈希 | 没有显式页数上限、逐页异常字体、扫描比例或版式检测；底层解析可能报错不等于主动体检 |
| 逐页分类 | 未见对应分类器 | Loader 对全文调用一次 MarkItDown；PyMuPDF 的逐页循环用于找图片 |
| 多引擎分流 | 固定 MarkItDown；PyMuPDF 只作为图片抽取补充 | 未接 PaddleOCR、Unstructured hi_res、LlamaParse、pdfplumber 路由 |
| 统一结构 | `Document(id, text, metadata)`，图片另有记录 | 没有给每个正文元素统一输出页码、bbox、阅读顺序、元素类型 |
| 统一 Markdown | MarkItDown 返回全文 `text_content` | Markdown 输出不代表已可靠识别章节和图文关系 |
| 质量检查 | 检查正文非空及 splitter 是否返回片段；增强异常降级 | 未见乱码率、页覆盖、文字覆盖、表格单元格保真、公式保真等门槛 |
| 切片向量化 | 已有 | 使用递归字符切片，之后才做 LLM 片段增强 |

路径检查见 [BaseLoader](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/base_loader.py:76)；PDF 扩展名、MarkItDown 转换和 metadata 写入见 [PdfLoader](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/pdf_loader.py:93)；通用 `Document` 的实际字段只有 id / text / metadata，不能把类型注释里的可选字段当成解析器已经产出见 [数据结构](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/core/types.py:62)；非空检查见 [DocumentChunker](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/chunking/document_chunker.py:113)。

## 3. 依赖声明不能代替接入证据

`pyproject.toml` 直接声明 `markitdown[pdf]>=0.1.0`、`langchain-text-splitters` 等，没有直接列出 PaddleOCR、Unstructured、LlamaParse、pdfplumber。源码中 PyMuPDF 采用可选 import；Pillow 是直接 import，但这两项都没有在该文件直接声明。这里不能进一步断言“运行环境肯定缺包”：可能由其他方式或传递依赖安装，本轮没有检查安装环境。[依赖清单](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/pyproject.toml:26) · [图片相关 imports](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/pdf_loader.py:26)

MarkItDown 在本地以 `MarkItDown()` 初始化，没有启用插件、传入 LLM client 或云端文档服务。不能用上游最新版支持某功能，反推这个本地项目已启用它。[初始化](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/pdf_loader.py:77)

官方 MarkItDown 将内置格式转换、可选插件、云端转换分别说明；插件默认关闭，OCR 插件需要专门启用与模型 client。当前官方能力与本地最低版本声明、安装版本及接入方式也不是同一个概念。[MarkItDown 官方仓库](https://github.com/microsoft/markitdown)

## 4. 图片抽取：已有，但没有可靠图文还原

本地 PyMuPDF 分支调用每页 `get_images(full=True)`，再用 `extract_image(xref)` 保存内嵌图片，并记录页号、图片宽高及页内序号。[图片抽取](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/pdf_loader.py:222)

需要区分四点：

1. **内嵌图片不等于整页视觉内容。** 当前没有渲染整页，没有解析矢量图形，也没有识别扫描页后主动 OCR 的分支。抽出图片后生成 caption，不等于已识别页上全部文字、公式及图形条件。
2. **图占位实际追加全文末尾。** 代码注释声称页末插入，但实际是 `insert_position = len(modified_text)`、`modified_text += placeholder`；不是按页内坐标放回原文。[实际追加位置](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/pdf_loader.py:250)
3. **所谓 position 没有 bbox。** 记录的是宽、高、页和序号，未记录页内 x/y 坐标；没有完整正文阅读顺序结构。[记录字段](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/pdf_loader.py:266)
4. **图片失败静默降级为文字路线。** 抽图失败记录 warning，仍返回原文；这保障流程继续，但不保证内容完整。[降级](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/pdf_loader.py:296)

Caption 在切片后调用视觉模型、写入说明；它不应被视为准确 OCR 或数学题图的事实提取器。该阶段还会改变正文长度，之后没有再切片以保证初始字符预算。[视觉调用](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/transform/image_captioner.py:118) · [说明追加](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/transform/image_captioner.py:205)

## 5. 去重与质量：三个不同层面

| 层面 | 当前机制 | 不等价于什么 |
| --- | --- | --- |
| 整文件去重 / 幂等 | 原始字节 SHA-256；SQLite 中成功的同 hash 文件可跳过 | 不是文件内容质量评价，也不能识别不同字节文件的语义重复 |
| 图片描述避免重复请求 | 同一轮文档内按 image ID 缓存，收集唯一 ID 后调用 | 不是按图片内容 hash 去重；跨页同 logo 可能有不同 ID |
| 解析质量 | 非空检查、异常处理、规则清洗及 LLM 失败降级 | 不是公式正确、无乱码、无漏页、阅读顺序正确的验证 |

文件哈希分块读取及成功状态判断见 [FileIntegrityChecker](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/file_integrity.py:206)，Pipeline 的 force / skip 判断见 [入口去重](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/pipeline.py:236)。图片 ID 是 `文档hash前8位_页号_序号`，不是图片字节 hash；caption 缓存在每次文档处理时清空。[图片 ID](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/pdf_loader.py:302) · [caption 去重与缓存](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/transform/image_captioner.py:163)

Refiner 做去 HTML 标签、部分页脚和多余空白等规则清理，可选 LLM 清洗；失败回退原结果，并没有判断输出是否漏题干、改数字或破坏公式。[规则清理](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/transform/chunk_refiner.py:275) · [处理与降级](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/transform/chunk_refiner.py:114)

## 6. 官方工具能力与截图分流逻辑的边界

### PyMuPDF

可以逐页获取文字、文字块和坐标；普通文字提取可能不符合自然阅读顺序，`sort` 是按空间排序，并不等于理解多栏、题目和图示的语义关系。官方也建议先判断 OCR 是否有必要，再缓存 OCR 结果；PyMuPDF 集成 OCR 使用单独安装的 Tesseract，**不是仅安装 PyMuPDF 就自动使用 PaddleOCR**。[文字与阅读顺序](https://pymupdf.readthedocs.io/en/latest/recipes-text.html) · [OCR 指南](https://pymupdf.readthedocs.io/en/latest/recipes-ocr.html)

### PaddleOCR / PP-StructureV3

PP-StructureV3 是包含布局、表格、公式等能力的文档分析管线，官方提供逐页 PDF 结果和 Markdown 导出、合并示例。截图若笼统写“PaddleOCR”，还需要具体到采用哪条管线、模型和配置，不能假设任意 OCR 调用都能恢复层级及表格。[PP-StructureV3 官方使用文档](https://www.paddleocr.ai/main/en/version3.x/pipeline_usage/PP-StructureV3.html)

### Unstructured hi_res

`partition_pdf` 提供 `auto / fast / hi_res / ocr_only`；不同模式的布局处理、OCR、依赖和降级不同。官方说明 `hi_res` 也可能遇到多栏元素排序困难，因此“复杂版式交给 hi_res”是待验证策略，不是正确阅读顺序保证。[Unstructured 官方 partition 文档](https://docs.unstructured.io/open-source/core-functionality/partitioning)

### LlamaParse

官方提供 PDF、扫描件、Office 文件转 Markdown / JSON，以及上传并解析、获取结果的 API 示例。接入意味着增加外部服务调用与等待，不是本地 MODULAR 已包含的免费兜底路径。具体时间、成本、输出限制需按所选服务档位实测，本轮没有调用。[LlamaParse 官方文档](https://developers.llamaindex.ai/llamaparse/)

### pdfplumber / pdfminer.six

pdfplumber 基于 pdfminer.six，支持文字、对象位置、表格提取和可视调试，但不提供 OCR。它适合检查与处理已有文本层、线框或坐标等信息，不能作为扫描图像或错误字符映射的万能兜底；换解析器也未必能修复缺失的原始字符语义。[pdfplumber 官方仓库及能力比较](https://github.com/jsvine/pdfplumber)

**设计推论：** 页面类别并不互斥。一页可以既有原生文本，又有扫描区域、复杂表格与矢量图；“正文有可提取文字”不能证明整页信息已经覆盖。实际分流应依据缺失区域和质量结果，而不是强制五类各选一个工具。结构输出应先保留页 / 块 / 坐标等证据，再派生 Markdown；Markdown 本身不保存所有定位信息。

## 7. 对当前 PPTX / DOCX PoC 的最小启发

当前接口版本为 0.3.1，只接受 PPTX / DOCX，不接受 PDF。已按正文顺序提取文字与表格，整表共享缓存及 Markdown 切片已经实现，**不是本轮还要新增的功能**。[版本与扩展名](E:/project/rag-chroma-poc/app/main.py:13) · [表格共享缓存](E:/project/rag-chroma-poc/app/chunker.py:86)

结构层面目前区分 `TextBlock / TableBlock`，但没有识别标题层级，不自动补章节路径，当前返回结果也没有每片精确页码 / 段落位置；这些属于尚未完成的能力。[块类型](E:/project/rag-chroma-poc/app/reader.py:12) · [当前接口说明](E:/project/rag-chroma-poc/README.md:5) · [响应与来源限制](E:/project/rag-chroma-poc/README.md:45)

以下是建议，**均未因本报告而修改代码**：

1. 继续使用当前文件类型的原生解析，保留现有表格实现；先不把 PPTX / DOCX 全部转成 PDF，也不安装截图所有解析器。
2. 在读取阶段保留最小来源信息：PPT 幻灯片号、Word 段落 / 表格顺序。可先放解析 JSON，不必扩大用户已经简化的向量 metadata。
3. 用现有 warnings 加少量结果统计做抽查入口，例如哪些幻灯片没有文字、哪里有图片尚未识别、提取文字是否异常、表格是否漏单元格；异常只表示需要核对，不自动给出教学正确结论。
4. 优先根据标题样式或大纲级别识别层级；对当前全是 Normal 样式的样本，结合编号、相对字号、加粗和前后位置做规则推断，无法确认时保留普通文本。之后按主章节隔离、章内组合小节、超长小节递归切片；这仍不需要 LLM 整理全文。
5. 实际遇到图中条件缺失，再对指定页或图片试验一个 OCR / 视觉方案；先比较样本效果与耗时，再决定是否自动分流。
6. 将来用户确有 PDF 资料时，先做“文本提取 + 疑难页告警”，遇到扫描页再增加一种 OCR 兜底；复杂布局和云端解析等待真实失败样本推动，不提前建设五引擎系统。

现有图片提示见 [PPT 警告](E:/project/rag-chroma-poc/app/reader.py:125) 和 [Word 警告](E:/project/rag-chroma-poc/app/reader.py:159)。这些提示有助于暴露缺失，但当前仍没有 OCR，也没有验证图示条件、参考答案或数学推导正确性。

## 8. 核查范围与未验证项

- 核查了本地入口、PDF Loader、数据结构、Chunker、Refiner、ImageCaptioner、文件完整性模块、pyproject 依赖声明及当前 PoC 相关源文件。
- 官方页面用于核对工具公开能力，不证明参考项目安装了最新版或启用了这些功能。
- 没有解析真实 PDF，没有对 OCR 准确率、公式还原、阅读顺序、吞吐量或费用做性能实验。
- 没有调整 PoC、参考项目、运行服务、依赖或实际配置。
