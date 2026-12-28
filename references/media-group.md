# 媒体组

1. 确认 `get_rich_text_schema.canInsertMediaGroups` 为真。使用[局域网上传](photo-upload.md)返回的 `mediaId`，或通过 `list_diary_images` 选择可读、本机有原件的 `kind: "photo"`。不能传路径、外部链接、Base64、图片心情、视频封面或实况照片。
2. 照片和视频可以同组，音频单独一组，普通文件单独一组。每组按展示顺序传入不同的 `mediaIds`，每次最多新增 9 个媒体，包含普通附件。仅图片时仍可用[照片示例](../examples/image-layout.json)的 `imageIds`。省略 `layoutTemplate` 时采用默认布局，也可从 `layouts` 中按实际数量挑选。
3. 媒体组独占一行，前一段结尾和组件后都要有换行。请将[混排示例](../examples/media-layout.json)中的占位符换成真实 ID。带照片或视频新建时遵守选时规则，先校验，按需预览，保存后核对附件。
4. 编辑旧文档时保留所有 `preserved` 操作和相对位置，不要重复插入已有附件。无法完整预览时告知用户，不要删除旧组件来绕过预览。
