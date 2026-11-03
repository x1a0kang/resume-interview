# 教学资料 Chroma 本地 PoC 分步方案

> 更新：2026-10-16。  
> 项目目录：`E:/project/rag-chroma-poc/`。  
> 目标：先用最少组件跑通单文件读取、切片、入库、召回重排、生成与评测。  
> 已确认 Embedding：`qwen3.7-text-embedding-flash`，纯文本。  
> 原始资料：[资料评估](RAG资料评估.md)、[文件清单](资料清单.json)。

### 最新决定：MarkItDown 统一读取，先不做章节切分

2026-10-16 已实现接口 **0.5.2**：单文件通过 MarkItDown 0.1.8 转 Markdown，支持 DOCX/PPTX/PDF/TXT/MD 等格式；输出完整 `markdown`、`markdown_file / markdown_url / preview_url` 和 `images`。Word/PPT 图片通过转换器 hook 保存；PDF 正文仍由 MarkItDown 转换，PyMuPDF 补充抽图和页码/坐标。图片提供本机路径与 HTTP 下载地址，可交给后续 OCR/视觉服务。每张表逐表调用 DashScope `qwen3.7-flash`，关闭思考，只判断关系型/非关系型；按行切片、表格上限1024 token，并记录逐表调用耗时。分类失败降级为非关系型并给warning。章节切分继续暂缓，Markdown 标题不作为强制边界。

实际样本所需的 Office 兼容包装、公式属性与合并单元格在内存中修复后交给 MarkItDown；不修改源文件。转换后的 Markdown 表格经块识别，继续复用已有表格共享缓存切片。完整接口、图片定位含义及调用示例以 [项目 README](../../rag-chroma-poc/README.md) 为准。

下面 2026-10-15 的决定保留为演进背景；读取方式以本节和第3节的0.5.2说明为准。

2026-10-15 用户确认放弃用 LLM 整理全文或逐片内容的方案。直接从 PPTX/DOCX 提取文字、公式和表格，按原文顺序执行切片，再进行 Embedding 和 Chroma 入库；0.5.0 仅对每张表增加一次二分类调用，不改写正文、不生成上下文或元数据。第四步检索后的大模型总结与评测仍保留。

同日进一步确认并已实现：取消强制 Parent 分组，普通文本交给 LangChain `RecursiveCharacterTextSplitter`，用 `cl100k_base` 计数，优先段落、换行、中文标点等边界。接口不返回 `parents / parent_count`，metadata 没有 `parent_id`。标题文字仍作为原文保留，不推断标题树、不自动给每片补标题路径。参考项目的具体区别见 [切片调研](参考项目文档整理与切片调研.md)。

**表格处理当前实现（0.5.2）：** 每表模型分类；关系型重复首行，非关系型首行只在首片保留；按行切片，1024 token 上限。响应和日志都记录单表分类耗时。0.3.1 的整表共享缓存与按列装片是历史版本规则，不再代表当前实现。详见[表格 LLM 分类与 1024 token 切片方案](表格LLM分类与1024Token切片改造方案.md)。

## 1. 按四步实现

| 步骤 | 实现内容 | 产物与检查 |
| --- | --- | --- |
| 1 | 接口指定单文件，MarkItDown 转 Markdown、导出图片并切片 | 返回全文、预览/下载链接、图片清单、Chunk 和本地 JSON |
| 2 | 安装本地 Chroma，调用 Qwen Embedding 写入 | 持久化 Collection，检查记录和向量数量 |
| 3 | 提供检索接口，Chroma dense 召回后调用 Qwen Rerank | 返回排序后的片段和来源关联 |
| 4 | 根据片段调用大模型总结，增加小型评测 | 比较召回、重排和最终回答的效果 |

第1步已实现：0.5.2 共33项单测通过；24份原始资料全部解析成功，得到234个 Chunk、15张表、179张图片（每文件内按字节内容去重），源文件hash未变。当前执行环境没有 DashScope Key，15张表均走分类失败回退，不能作为模型分类结果。报告为项目的 `data/markitdown-verification.json`；旧0.4.0统计和更早的0.3.1统计不适用于当前切片。PDF另用合成的原生文字页和图片页验证。这是读取/切片验证，不代表内容审核或检索效果；第一版不加BM25。

## 2. 第一步的调用方式

提供 `POST /documents/parse`，每次处理请求中指定的一个文件，不扫描输入目录，也不要求把文件移动到项目目录。

```json
{
  "file_path": "E:/project/面试/rag/数学 九年级全 知识点剖析/专题1 二次函数及其图象.pptx",
  "subject": "数学",
  "grade": 9,
  "chunk_tokens": 500,
  "overlap_tokens": 75
}
```

路径是本机 API 服务可访问的绝对路径。支持 `.pptx / .docx / .pdf / .txt / .md / .html / .htm / .csv / .json / .xml`；学科和年级由调用方指定。

响应给出原文件名及哈希、全文 `markdown`（`text` 为兼容别名）、全文预览与下载地址、图片清单、`chunks`、数量、切片器与tokenizer、读取提示和结果文件路径。JSON保存在 `data/parsed/`；全文和图片在 `data/documents/<document_id>/`，原文件不修改。启动和调用方法见 [项目 README](../../rag-chroma-poc/README.md)。

## 3. 读取和切片规则

### 3.1 PPT

MarkItDown 的 PPTX converter 读取文字、表格、图表、备注，按幻灯片内形状坐标排序；原始兼容包装与常见数学结构先在内存中修复。图片通过 hook 导出，并记录转换后 Markdown 行号与幻灯片号。空间排序不保证教学语义顺序，不建立Parent或章节切分。

### 3.2 Word

通过 MarkItDown 的 Mammoth/HTML 路径转 Markdown，先修复部分公式属性，并把合并单元格覆盖位置展开为空格位。图片通过 hook 放在转换后原位置，记录 Markdown 行号而非 Word 页码。完整 Markdown 保留转换器排版；切片阶段识别表格块，交由逐表分类和按行切片，不生成通用列头。

### 3.3 公式和图片

Word 常见 OMML 由 MarkItDown 转为 LaTeX；PPT常见原生公式在兼容处理后成为可读文本，复杂结构仍需核对。图片已导出为真实文件，清单给出本机路径、HTTP地址和出现位置；尚未OCR，不假装已经读取图中条件。PDF图片引用列在对应页末，原位置以页码与bbox为准，未恢复复杂图文混排。HTML/Markdown外部图片不主动下载，矢量绘图未保证导出为图片。

PPTX/DOCX 单文件内部包含 XML 与关系结构，解析库会处理它们。这是读取单个文件的实现细节，与目录扫描、批量上传或让用户提供 ZIP 没有关系，API 只接收一个文件路径。

### 3.4 Chunk 参数

- 长度预算可设 400～600 token，默认 500；400 不是每片硬下限，完整段落、短文档和末尾片段可能更短。
- overlap 参数可设 50～100 token，默认 75；这是目标值，按句段单元组合后实际重叠可能更少或为零。
- 使用 `RecursiveCharacterTextSplitter`，`length_function` 调用 `cl100k_base`；不是 MODULAR 的 1000 字符、200 字符配置。
- 分隔符依次为双换行、换行、中文句号/叹号/问号/分号、英文标点、逗号、空格，最后字符兜底；保留标点在前一片段末尾。
- 普通文本递归切片，遇表格结束当前区域。每张表先让 Qwen3.7 Flash 判断关系型或非关系型；关系型重复首行，非关系型首行只保留一次。表格按完整行优先切片，不再按列拆分，也没有80%填充目标。
- 普通正文预算仍是400～600 token；表格使用独立1024 token上限，Markdown格式与转义均计入。只有单行自身超限，才使用LangChain按单元格顺序拆分并产生warning。模型调用只发生在文件处理时，不在检索时。

第一步使用本地 `cl100k_base` 作为切片计数标准，并在响应明确返回 tokenizer 名称；它不等同于 Qwen 的计费 token。首版先统一一个可复现的计数标准，后续需要精确对齐时再替换。

## 4. 最小数据结构

本地JSON保存文件信息、完整`markdown`（`text`兼容别名）、图片清单和切片结果，不保存Parent列表。图片详细信息不增加到Chunk metadata。Chunk记录包含正文、token数和metadata；普通文本保留以下四项：

```json
{
  "id": "chunk-id",
  "subject": "数学",
  "grade": 9,
  "hash": "sha256-of-chunk-text"
}
```

表格仅多一个`table_position`：`single / first / middle / last`。同一原表的全部输出连续，以原表而非每一行判断首尾，为后续按文档顺序补邻居提供边界；不额外加表格ID或总片数。

后续Chroma record ID使用这里的`id`，`documents`保存Chunk正文，`embeddings`保存向量，metadata沿用上述字段。文件来源保存在本地JSON中。

文件hash仍为原始文件字节的完整SHA-256，`document_id`取前24位；Chunk hash为实际正文（含Markdown）UTF-8的完整SHA-256。Chunk ID改为`<document_id>:000001`，按整份文件输出顺序从1编号，不再使用旧哈希ID。同一输入与配置重复处理得到稳定ID；切片参数变化时后续入库需整套替换同文件记录并清理旧尾部，不混存多种配置。旧JSON不得混作本版结果。

## 5. 第二步的最简入库方式

```text
请求指定单个文件
  → 复用第一步读取与切片
  → Qwen Embedding
  → Chroma upsert
  → 返回写入数量
```

Chroma 使用本地 `PersistentClient`，数据目录为 `E:/project/rag-chroma-poc/data/chroma/`。先使用一个 Collection，向量模型固定 `qwen3.7-text-embedding-flash`，建议 1024 维，批次先取 10 条；具体已有接口地址和鉴权由环境变量配置。

**第一版不做独立向量缓存。** 接口成功返回向量后直接写 Chroma。此前“先缓存成功向量”是为了节约失败重试成本的可选优化，若以后需要，可放本地 `data/embeddings/`，不属于当前前置工作。

保留简单稳定 ID 和 upsert，避免同内容重试重复新增；文件更新时先完整生成本次切片与向量，再替换该文件旧片段。具体实现第二步再完成。

依据：[Chroma 本地客户端](https://docs.trychroma.com/docs/run-chroma/clients)、[Chroma upsert](https://docs.trychroma.com/docs/collections/update-data)、[Qwen 模型](https://help.aliyun.com/en/model-studio/qwen3-7-text-embedding-flash)。

## 6. 第三步的检索与重排

```text
问题 + 学科/年级
  → 同一个 Qwen Embedding 模型生成 query 向量
  → Chroma dense 召回，例如 Top20
  → Qwen Rerank 对问题与候选片段打分
  → 根据返回 index 对应原片段，按相关性返回 Top5
```

Top20/Top5 是起始参数，不是效果承诺。Rerank 具体模型名、接口地址在这一步接入时确认；不能将 rerank 的分数替换成向量距离。先保留单路 dense，不加入 BM25。

表格标记已就绪：重排后对`first`补后一片、`middle`补前后各一片、`last`补前一片、`single`不补。由文档ID加顺序计算记录ID精确读取，去重并限总上下文预算，不递归扩展。此邻接取回尚未实现，待第三步一起接入。

## 7. 第四步的总结与评测

模型输入为用户问题和重排后的片段，第一版不补父块。证据不足时说明不足；当前资料是教辅/PPT/教案，不冒充教材原文。

先用少量人工检查的问句看三件事：正确片段是否被召回；重排是否让正确片段更靠前；总结是否被资料支持且没有数学错误。之后再记录命中率、重排效果、生成效果、时延和成本，不把评测平台作为启动条件。

## 8. 取消的首版复杂流程

`APPROVED / PENDING_REVIEW / QUARANTINED` 原本表示人工审核通过、待复核、隔离：解析器可给完整性提示，但内容正确性通常要人工判断。它不是文档自带字段，也不能让代码无依据地自动断定。

**本地第一版取消这套标记和审核门禁。** 返回读取提示，由使用者查看切片；尤其注意已有评估发现的错答案、公式和缺图问题。没有标记不表示系统已经审核内容正确。

第一版也不引入语料扫描器、授权工作流、构建快照、版本发布指针或独立缓存层。代码结构保持 `API + reader + chunker`，后续依次加 Chroma、模型适配和检索模块。




