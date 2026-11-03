# MarkItDown 统一接入与页面分类核查

日期：2026-10-16。

证据分两部分：截至本日查阅的 Microsoft MarkItDown 官方 `main` 源码 / 文档，以及本地 `MODULAR-RAG-MCP-SERVER`。**上游 main 不等于本机安装版本；本轮没有安装、运行解析器或调用模型。** 不读取密钥、不修改运行代码。当前教学 PoC 仍为 0.3.1，不因本文建议而变化。

## 1. 能否统一用 MarkItDown 处理 PDF / PPT / Word / TXT

**可以把 MarkItDown 作为统一格式转换入口。** 外部只保留一个“指定单文件 → 转为 Markdown”的接口，内部由各格式 converter 处理；这与一个个文件处理完全兼容，不需要目录扫描。[官方项目及支持格式](https://github.com/microsoft/markitdown)

Office 格式需要精确到 `.pptx / .docx`，不能把“支持 PowerPoint / Word”理解为默认处理全部旧 `.ppt / .doc`。纯文本也可接入；已有 TXT 不需要先变成图片或再 OCR。[格式说明](https://github.com/microsoft/markitdown)

统一入口是 API 的统一，**不是所有格式共用相同解析方法，也不是输出质量一致**：

| 格式 | 当前官方 main 的主要处理路径 | 必须了解的边界 |
| --- | --- | --- |
| PDF | pdfplumber 逐页分析坐标与部分 form / 表格；相应条件下或回退使用 pdfminer | 不是天然具备扫描 OCR、图片描述或可靠章节树 |
| DOCX | 文档预处理 → Mammoth 转 HTML → Markdown | 可通过样式映射保留部分文档语义；视觉上“大而粗”的文字不保证识别为标题 |
| PPTX | python-pptx 读形状，按 top / left 排序，处理标题、表格、图表、备注等 | 空间顺序不是教学语义顺序；默认图片引用不代表图片文件已经保存 |
| TXT | 文本格式转换入口 | 文本没有内嵌图片结构；编码、原有换行和标题书写仍影响结果 |

PDF 依据：[当前 converter 依赖](https://github.com/microsoft/markitdown/blob/main/packages/markitdown/src/markitdown/converters/_pdf_converter.py#L56) · [当前转换主路径](https://github.com/microsoft/markitdown/blob/main/packages/markitdown/src/markitdown/converters/_pdf_converter.py#L472)。DOCX 依据：[转换及 hook](https://github.com/microsoft/markitdown/blob/main/packages/markitdown/src/markitdown/converters/_docx_converter.py#L64)。PPTX 依据：[标题与元素处理](https://github.com/microsoft/markitdown/blob/main/packages/markitdown/src/markitdown/converters/_pptx_converter.py#L75)。

需要更新此前过于简化的理解：**当前 MarkItDown PDF converter 已不只是几行 pdfminer 调用**，有较长的逐页 pdfplumber 表格 / form 处理代码；但这仍不等于本地 MODULAR 建成了逐页质量分类及多引擎分流。本文描述当前 main，不反推最低依赖版本的能力。

## 2. 图片提取、落盘、OCR、描述是四件不同的事

| 操作 | 得到什么 | 不保证什么 |
| --- | --- | --- |
| 提取图片 | 原文件内嵌图的字节、可能还有尺寸和位置 | 不保证包含矢量图形、整页视觉内容或正确语境 |
| 图片落盘 | 把这些字节保存为 PNG / JPEG 等真实文件 | Markdown 中有文件名、data URI 不代表已经写盘 |
| OCR | 将图中的字符识别成文字 | 不保证理解几何关系、曲线含义和数学条件 |
| 图片描述 / caption | 用视觉模型说明图的内容 | 不保证逐字准确，不等于完整 OCR，更不保证公式和数值正确 |

### 2.1 MarkItDown 默认转换器

- **PDF：** 当前核心 converter 重点是文字、form / 表格，未见它内置图片抽取落盘、OCR 或视觉描述链路。不要把上游库能扩展这些功能与默认 converter 已完成混为一谈。[PDF converter](https://github.com/microsoft/markitdown/blob/main/packages/markitdown/src/markitdown/converters/_pdf_converter.py#L472)
- **PPTX：** 能拿到图片 blob；可选视觉 caption；默认可以输出 alt 与合成图片文件名引用，但这一分支没有把图片写成相应文件。开启 `keep_data_uris` 可把图片以内联 base64 引用，内联仍不等于独立文件落盘。[图片处理](https://github.com/microsoft/markitdown/blob/main/packages/markitdown/src/markitdown/converters/_pptx_converter.py#L157)
- **DOCX：** 提供 `_image_to_html` hook，默认值没有配置视觉 OCR；由 Mammoth 转 HTML 后再转 Markdown。不能单凭 DOCX 含图片就声称最终结果一定有可用图片文件、图片 OCR 或 caption。[转换与图片 hook](https://github.com/microsoft/markitdown/blob/main/packages/markitdown/src/markitdown/converters/_docx_converter.py#L64)

### 2.2 当前官方 OCR 插件是额外接入

Microsoft 官方仓库已有 `markitdown-ocr` 插件，覆盖 PDF / DOCX / PPTX / XLSX 的图片 OCR。需额外安装并显式启用 plugins，传 `llm_client / llm_model`；未传 client 会跳过 OCR，沿用标准 converter。[官方说明](https://github.com/microsoft/markitdown#markitdown-ocr-plugin)

插件文档描述了 DOCX / PPTX 的图片内联 OCR、PDF 无可提取文字时的整页 OCR、按图片字节缓存等。它与本地 MODULAR 自己的 ImageCaptioner 不是同一套实现；不能据插件存在推断本地已启用。[OCR 插件 README](https://github.com/microsoft/markitdown/blob/main/packages/markitdown-ocr/README.md#L81)

还有一个具体边界：PPTX 的内置 caption 可能优先使用同一模型，OCR 作为 fallback，并非“开了插件，每张图必定产出精确逐字 OCR”。插件 README 还声明与特定 MarkItDown 版本范围兼容，应以实际安装版本核对，不能只看 main 文档。[插件兼容说明](https://github.com/microsoft/markitdown/blob/main/packages/markitdown-ocr/README.md#L14) · [各格式行为](https://github.com/microsoft/markitdown/blob/main/packages/markitdown-ocr/README.md#L81)

### 2.3 本地 MODULAR 做的是另一路图片补充

本地 `PdfLoader` 实例化普通 `MarkItDown()`；PyMuPDF 额外逐页抽内嵌图片，保存图片并把占位统一追加全文末尾。后续 ImageCaptioner 再对占位对应的图片调用视觉模型生成描述。[普通实例化](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/pdf_loader.py:77) · [抽图及写盘](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/pdf_loader.py:222) · [占位实际位置](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/pdf_loader.py:250) · [视觉调用](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/transform/image_captioner.py:118)

因此它有“抽图、落盘、可选描述”，但没有由这段代码证明的“全页 OCR、精确图文阅读顺序与数学条件还原”。

### 2.4 PyMuPDF 能否直接处理 Word / PPT

**标准 PyMuPDF 的支持格式不含 DOCX / PPTX；PyMuPDF Pro 商业扩展支持 Office。** 普通 `pymupdf.open("x.docx")` 不能默认按 Pro 的能力理解；Pro 有独立安装、解锁和许可说明。本地 MODULAR 只是 import 普通 `fitz`，没有 Pro 接入。[官方格式列表](https://pymupdf.readthedocs.io/en/latest/how-to-open-a-file.html#supported-file-types) · [Pro 官方说明](https://pymupdf.readthedocs.io/en/latest/pymupdf-pro/index.html) · [本地 import](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/pdf_loader.py:26)

处理 `.docx / .pptx` 的内嵌图可通过对应原生格式解析器完成，并不需要先把它们转换为 PDF。PyMuPDF 的 PDF 抽图方案不能直接复制到标准 Office 读取上。

## 3. MODULAR 的 ChunkRefiner 能否跨 Chunk 重组

**不能。它处理一个已有 Chunk 的内容，保持原数量、原顺序和原 ID，不读取相邻 Chunk。**

源码证据：

1. `_refine_single_chunk(chunk)` 参数只有当前片段；先规则清洗 `chunk.text`，再把该文本传 `_llm_refine`。[单片处理](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/transform/chunk_refiner.py:100)
2. 输出沿用 `id=chunk.id` 和原 `source_ref`；并行任务逐片提交，按原索引写回预分配列表。[输出 ID](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/transform/chunk_refiner.py:132) · [逐片调度](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/transform/chunk_refiner.py:147)
3. Prompt 仅填入当前 text，没有前后片或整文；指令禁止新增信息、显著缩短、改含义、增加 Markdown 标题等。[模型输入](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/transform/chunk_refiner.py:375) · [Prompt](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/config/prompts/chunk_refinement.txt:11)
4. Pipeline 已完成切片后才调用 refiner。后面是 metadata 和 caption，不是把全部片段重新整理、重切。[Pipeline 顺序](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/pipeline.py:290) · [Refiner 阶段](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/pipeline.py:324)

所以它不能修复“题干在 A、答案在 B，原切分边界不合理”的问题，也不能把多个短片重新合并。即使某片被模型改得更通顺，也不代表它恢复了未输入的上下文。

## 4. 文件体检和逐页分类怎么做，本地 MODULAR 有没有

### 4.1 本地已有的是文件基本校验与去重

当前查到的逻辑是：路径存在 / 是文件 → 读取字节算 SHA-256 → 查询 SQLite 中该 hash 是否处理成功 → 决定跳过或继续 → `.pdf` 扩展名校验 → MarkItDown 转换。它不是页面质量分类器。[路径校验](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/base_loader.py:76) · [哈希与成功记录](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/file_integrity.py:206) · [Pipeline skip](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/ingestion/pipeline.py:236) · [PDF 校验](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/pdf_loader.py:93)

在本地 loader 与 ingestion 相关模块中，未见“扫描 / 混合 / 复杂布局 / 乱码”标签、质量阈值或对应引擎路由。PyMuPDF 的逐页循环用于 `get_images()`，不能把它解释成逐页分类。[循环用途](E:/project/别人的项目/MODULAR-RAG-MCP-SERVER/src/libs/loader/pdf_loader.py:222)

### 4.2 可采用的规则：先收集信号，再给多个标签

以下是应用层设计说明，**尚未实现，不是库自带标准分类或经过本项目验证的阈值**。

| 范围 / 标签 | 可以采集的信号 | 判断边界 |
| --- | --- | --- |
| 文件体检 | 文件真实格式、大小、能否打开、PDF 页数、是否需要密码、解析异常 | 成功打开不等于正文完整；密码受限要明确报错 |
| 有文字层 | 去空白后的提取字数、文字块、字符 bbox | 有字可能只是页码或旧 OCR 层；不是整页覆盖率证明 |
| 扫描候选 | 文字很少或没有，加上页内大图覆盖、整页栅格图等 | 空白页、纯图题和故意无字页也会如此，需要留不确定状态 |
| 混合候选 | 存在可读文字，又有含文字或图示条件的图片区域 | 图像可能只是 logo；不能看到图片就一律 OCR |
| 复杂布局候选 | 多栏文字块、表格/线框、重叠区域、旋转文字、密集图文 | 规则是启发式，常需对照渲染页；空间排序不代表语义排序 |
| 疑似乱码 | 替换字符、异常控制字符、不合理字符分布、字体映射异常 | 数学符号本来就特殊；不能把公式中的符号全部判为乱码 |

PyMuPDF 可以提供页面文字/块、图片位置、页面尺寸、绘图信息等底层信号，并有文档密码状态。官方 OCR 指南建议按“整页图、无字、大量小矢量”等判断 OCR 是否可能必要；这些是候选信号，不是可靠的互斥五分类输出。[页面 API](https://pymupdf.readthedocs.io/en/latest/page.html) · [文档 API](https://pymupdf.readthedocs.io/en/latest/document.html#Document.needs_pass) · [OCR 判断指南](https://pymupdf.readthedocs.io/en/latest/recipes-ocr.html)

类别会重叠：例如“混合 + 多栏 + 疑似乱码”可以同时成立。实现上适合存 `has_text_layer / scan_candidate / mixed_candidate / layout_complex / garbled_candidate` 这类 flags，以及触发原因，而不是强制每页只能选一种类型。具体字数、覆盖比例和乱码比例阈值，应使用真实资料调参；本报告不虚构通用阈值。

混合页若 OCR，需处理原生文字和 OCR 文字重复；OCR 结果应保留页 / 区域定位。图片覆盖计算还需考虑重叠、裁剪与旋转，不能把所有 bbox 面积简单相加。对疑似乱码，换 pdfminer / pdfplumber 也不保证修复错误字符映射，必要时才尝试页面渲染后的 OCR 或人工核对。

## 5. 对本地第一版的建议与当前边界

面对 PDF / PPTX / DOCX / TXT 的多格式需求，将 MarkItDown 作为统一默认转换入口是合理方向；先用现有 PPTX / DOCX 样本对照其标题、表格、公式与图片输出，再决定哪些格式需要保留补充处理。**统一转换入口与复用已验证的表格切片逻辑可以兼容**，可在 Markdown 块识别后继续使用现有切片规则。不增加入库前整文 LLM 改写；也不复制 MODULAR 逐片 refiner 来解决跨片边界问题。

当前 PoC 0.3.1 仍只接受 PPTX / DOCX，普通文本递归切片、Markdown 表格共享缓存均已实现；没有标题层级识别、PDF 分类 / OCR，也没有入库前 LLM 增强。[版本与格式](E:/project/rag-chroma-poc/app/main.py:13) · [当前说明](E:/project/rag-chroma-poc/README.md:5) · [整表共享缓存](E:/project/rag-chroma-poc/app/chunker.py:86)

后续若增加 PDF，先保留单文件处理及最小信号统计，确有扫描/缺字样本再接一种 OCR 路线；不把截图上的所有工具同时引入。本轮仅交付研究笔记，没有修改任何解析、切片、依赖或服务配置。
