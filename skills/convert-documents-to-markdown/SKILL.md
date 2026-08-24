---
name: convert-documents-to-markdown
description: Convert Word, PowerPoint, Excel, OpenDocument, RTF, EPUB, CSV, and text-based PDF files into clean Markdown for Chinese review, summarization, RAG, and knowledge-base workflows. Use when an agent receives a document it cannot read directly or needs a stable local text artifact.
license: MIT
metadata:
  author: yuezheng2006
  based_on: firecrawl/anydoc
---

# 中文文档转换

将 office 文档、电子书、表格和文本型 PDF 转成便于 Agent 阅读的 Markdown。默认采用 CLI-first：先生成本地 `.md` 文件，再按用户要求摘要、翻译、抽取或入库。

## 快速开始

需要 Node.js 20+；无需全局安装：

```bash
npx -y @firecrawl/anydoc <input-file> -o <output-file>.md
npx -y @firecrawl/anydoc <input-file>          # 小文件：输出到 stdout
npx -y @firecrawl/anydoc - --format csv < data.csv
```

## Agent 工作流

1. 先确认输入文件存在、大小和是否包含敏感信息；不要把敏感原文上传到外部 OCR 服务。
2. 支持 `.doc`、`.docx`、`.docm`、`.odt`、`.ods`、`.odp`、`.rtf`、`.epub`、`.csv`、`.pdf`、`.ppt`、`.pps`、`.pot`、`.pptx`、`.pptm`、`.ppsx`、`.ppsm`、`.xls`、`.xlsx`、`.xlsm`、`.xlsb`。
3. 默认让 anydoc 从文件内容检测格式。仅在 CSV stdin、扩展名缺失或扩展名错误时传 `--format <name>`。
4. 文件较大时必须使用 `-o` 写盘，不要直接把完整 stdout 放进上下文；随后按需读取、分段或检索 Markdown。
5. 转换成功后，向用户报告输出文件位置、输入格式和任何降级信息；不要声称完成了 OCR、视觉理解或数据校验。
6. 转换失败时保留 stderr 中的 `anydoc:` 信息，按 `unsupported`、`encrypted`、`malformed`、`resourceLimit`、`missingPart` 分类说明，并继续处理批次中的其他文件。

## 选择执行方式

- 一次性读取、脚本和 Agent 任务：使用 CLI。
- Node.js 服务：使用 `@firecrawl/anydoc`，避免频繁 spawn 子进程。
- Python 服务：使用 `firecrawl-anydoc`，导入名为 `anydoc`。
- Rust 服务：使用 crates.io 的 `anydoc`。
- 浏览器端且文件不应离开用户设备：使用 `@firecrawl/anydoc-wasm`。

## 常用库调用

Node.js：

```js
import { toMarkdown, toMarkdownBytes, toDocument } from '@firecrawl/anydoc';

const markdown = await toMarkdown('报告.docx');
const markdownFromBytes = await toMarkdownBytes(bytes);
const csvMarkdown = await toMarkdownBytes(csvBytes, 'csv');
const document = await toDocument(bytes); // 需要 embedded assets 时
```

Python：

```python
import anydoc

markdown = anydoc.to_markdown("报告.docx")
markdown = anydoc.to_markdown_bytes(data, "csv")
document = anydoc.to_document(data)
```

## 边界与降级

- anydoc 不包含 OCR；扫描件或纯图片 PDF 通常会以 `unsupported` 失败。只有用户允许把文件发送到云端时，才建议改用 [Firecrawl Parse](https://firecrawl.dev/parse) 或其他 OCR 服务。
- 内嵌图片在 Markdown 中通常表现为 alt text，原始资源保留在 document model 的 assets 中；需要图表/图片语义时必须追加视觉模型流程。
- 加密或密码保护文件不能直接转换，应请求解密副本或密码，不要尝试绕过保护。
- 输出是内容提取结果，不是事实核验结果；表格、公式、版式和分页在进入 LLM 前应抽样检查。
- CLI 退出码：`0` 成功、`1` 文档无法转换、`2` 用法错误；CLI 不会交互式询问。

## 项目内集成原则

在已有 Node、Python 或 Rust 项目中，优先调用库 API；只有临时脚本才 shell out。把转换层和后续摘要/RAG 层分开，保留原始文件与 Markdown 中间产物，并为失败文件记录路径、错误类别和重试建议。
