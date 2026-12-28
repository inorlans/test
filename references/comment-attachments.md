# 评论和回复的附件

先检查 `get_diary_context.commentAttachments`。不存在时不发送附件参数，只有计数的旧记录不推测文件内容。评论使用独立的附件列表，不把附件挂到日记正文，也不修改日记的时间、地点或标签。

## 上传与发送

1. 确定日记 ID，回复时用 `list_diary_comments` 核对同篇内的目标评论 ID。按[附件上传说明](photo-upload.md)在电脑上用 `node scripts/media.js inspect` 检查选定文件。评论不用 `--location`，不必为照片或视频选择时间。没有可用的 Node.js 环境就说明跳过的范围，不要悄悄省掉用户要求的附件。
2. 在 Agent 对话中展示日记、回复对象、文字和文件清单，得到确认后执行 `node scripts/media.js upload -- photo.jpg notes.pdf`。只传用户指定的文件。上传中断后可在同一会话内按原命令续传。按返回的 `mediaId` 去重并保持顺序。也可选用 `list_diary_images` 返回的本机可读普通照片 ID。
3. 调用 `add_diary_comment`，传 `attachmentMediaIds` 和 `confirmed: true`。单次最多 9 个，支持静态图片、视频、音频和普通文件。可省略 `content` 发送纯附件，省略 `replyToCommentId` 则为顶层评论。`createdAt` 仅在用户指定评论发表时间时传入，使用 UTC 毫秒。以下为参数示例，请替换占位 ID。

```json
{"id":"DIARY_ID","replyToCommentId":"COMMENT_ID","requestId":"UNIQUE_REQUEST_ID","attachmentMediaIds":["PHOTO_ID","PDF_ID"],"confirmed":true}
```

4. 原请求重试要保留相同 `requestId`、文字、时间和附件 ID 及顺序。保存成功会释放上传暂存文件。收到冲突、连接中断或回执不确定时，先回读核对，不能换 ID 重发。核实 `attachmentCount`、`attachmentItems`、`createdAt` 和 `replyTo` 后再汇报。

## 阅读和下载

- 用 `list_diary_comments` 分页。`attachments` 是类型统计，`attachmentItems` 列出各个附件，顺序由 `position` 决定。`attachmentId` 用于移除，不能作为上传 ID。`imageId` 可以传给 `get_diary_images` 取照片缩略图或视频封面，最多 8 个。实况照片仅支持静态预览。
- 用户需要原文件时，取该项的 `downloadPath`。仅允许当前 MCP 同源的 `/mcp/comment-attachments/` 路径，使用相同 Bearer 凭据发起 GET。禁止跟随重定向、自动执行文件或覆盖已有文件。不要公开链接、凭据或私有路径。原文件可能保留 EXIF。链接或文件不可用时重新读取列表，不能拼接文件名或改用任意远程地址。
- 切换会话、附件变化或删除后必须重读列表。受保护日记和不可读评论不能下载。

## 编辑和移除

调用 `update_diary_comment`，从同一条最新评论取得版本。只传要改的字段。`attachmentMediaIds` 追加，不会替换旧附件。只允许移除本条评论的 `attachmentId`。先显示具体将删除的附件、将追加的文件和保留项，明确确认后提交。可在同一次请求中替换附件、改文字和调时间。移除最后一个附件时须保留非空文字，想删掉整条评论应单独确认删除范围。

```json
{"id":"DIARY_ID","commentId":"COMMENT_ID","expectedUpdatedAt":1797120000000,"editVersion":"CURRENT_VERSION","removeAttachmentIds":["OLD_ATTACHMENT_ID"],"attachmentMediaIds":["NEW_UPLOAD_ID"],"content":"更新后的补记","confirmed":true}
```

只修改文字或时间时省略附件参数。保留附件并清空文字可传 `content: ""` 和 `confirmed: true`。出现 `COMMENT_CONFLICT` 时重新读取评论并核对变动。旧记录附件尚未迁移或无法安全识别时，保留原内容并提示在手机端处理。
