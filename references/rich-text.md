# 富文本读写

每次任务以手机的 `get_rich_text_schema` 为准。通过 `get_diary_context.richText` 确认会话能否新建、编辑、插入媒体组或分割线。只读接口不会保存日记。

## 准备

1. 阅读已有日记时传 `get_diary({"id":"目标日记 ID","section":"rich"})`，得到完整 `delta`、受保护组件的 `preserved` 列表，以及可编辑时的 `editVersion` 和 `updatedAt`。只修改一处文字时优先使用原有 `edits`，保留周围格式。只读正文、评论、附件列表不能重建原排版。
2. 用户提供纯文本或 Markdown 时，可用 `convert_rich_text`，参数为 `format`（`text` 或 `markdown`）和 `content`。返回的 `delta` 由手机转换。文本模式保留星号等字面内容。Markdown 只支持手机声明的子集，链接、图片、HTML 等不支持的结构需按提示调整。不要静默删掉用户要求的内容。
3. 自行排版时生成完整 JSON 数组。每项含 `insert`，可带 `attributes`。不要传字符串化 JSON、`ops` 包装对象、`delete` 或 `retain`。完整请求不超过 32 KiB，文档最多 512 项操作、8000 个 UTF-16 单元（不计结尾一个换行）。最后必须有换行。
4. 将格式设置在正确的位置。文字上的 `bold`、`italic`、`underline`、`strike`、`code` 使用 `true`，`color` 与 `background` 使用 `#RRGGBB`。标题、列表、引用段、代码段、对齐、缩进设置在段尾换行符上。取消样式时去掉该属性。

## 校验与预览

先调用 `validate_rich_text`，新建传 `{"delta":[...]}`，编辑需同时传原日记 `id` 和 `editVersion`。当 `valid` 为假时，读取 `errors` 的错误码和修正建议。若有 `index`，从 0 开始定位操作。修正后重新校验，不向用户声称已保存。

排版复杂或用户要求预览时，调用 `preview_rich_text`，参数同上，可另传 `width`（240–720 逻辑像素，默认 375）。返回 PNG 图片及其尺寸。只预览文档，不包含手机其他界面。用户审阅过完整 PNG 时，提交时同时传回该次的 `previewVersion`，不要跨会话使用。若收到 `PREVIEW_CHANGED`，重新预览，等用户确认后再保存。过长或含不支持预览的组件时，说明具体原因，不要把组件删除后冒充完整预览。可把长文分段做展示，保存时仍提交用户审阅的完整文档。

## 提交

在对话里展示内容、时间、心情和标签路径，整批确认一次。只要是预览或试排，就不要调用写入工具。

- 新建用 `create_diary`，传 `date`、唯一的 `requestId`、`confirmed: true` 和 `delta`。标题需要直接写进文档，省略 `title` 和 `content`。可同时设置 `time`、`mood`、`tagIds` 和 `attachmentMediaIds`。带照片或视频新建时必须指定日期和时间，详见[选时与上传](photo-upload.md)。相同请求重试要保持所有内容和顺序不变。
- 整篇修改用 `update_diary`，传 `id`、`expectedUpdatedAt`、`editVersion`、`confirmed: true` 和完整 `delta`。同一请求中不传 `edits`，可同时更改时间、心情和标签。任何保护标识缺失、过期、重复或来自其他日记都会被拒绝。冲突时重新读取，核对差异后再修改。
- 保存后用 `get_diary` 的 `section: "rich"` 核对文字、格式和组件顺序，必要时结合图片列表与预览检查。版本变化后保护标识会改变，不要用旧标识继续写入。标签另按 `tags` 验证。

示例见 [带划线的文字](../examples/styled-text.json)、[清单](../examples/checklist.json)、[工作日报](../examples/daily-report.json)。
