# 一次确认，写入两篇日记

用户要把两天的散步记录写成日记。先调用 `get_diary_context`，确认当前会话的 `canCreateDiary` 为真，并按手机当地日历核对日期。

用户希望两篇都归到“生活 / 运动”。用 `list_tag_catalog` 核对父子路径和实际 ID。示例中的 `exercise-id` 仅为占位，必须替换为子标签真实 ID。将目标标签和下面两篇内容一起展示。

| 日期 | 时间 | 标题 | 正文 |
| --- | --- | --- | --- |
| 2026-10-01 | 08:30 | 河边晨跑 | 跑到第二座桥时，太阳刚好露出来。 |
| 2026-10-02 | 19:10 | 饭后散步 | 沿着桂花树走了一圈。 |

问用户“要把这两篇一起保存到一叶日记吗？”如果用户只想看草稿，就停在这里。若用户调整了其中一篇，先更新预览。

用户确认后，逐条调用 `create_diary`。以下参数只作示例。实际写入时为每篇生成独立的请求 ID，保留该 ID 供相同请求重试。

```json
{"date":"2026-10-01","time":"08:30","title":"河边晨跑","content":"跑到第二座桥时，太阳刚好露出来。","tagIds":["exercise-id"],"requestId":"example-walk-01","confirmed":true}
```

```json
{"date":"2026-10-02","time":"19:10","title":"饭后散步","content":"沿着桂花树走了一圈。","tagIds":["exercise-id"],"requestId":"example-walk-02","confirmed":true}
```

收到 `saved` 或 `already_saved` 后，记下返回的 `savedDiaryId`。如果第二篇超时，只重试第二篇并沿用原请求 ID。逐篇回读 `get_diary.tags`，按标签 ID 搜索验证两篇都命中。最后分别报告保存结果，手机上无需再次确认。

## 给已写好的两篇日记补标签

先读两篇 `get_diary`（`section: "body"`），逐篇核对当前标签。展示要添加的标签路径和两篇目标。用户确认后，用 `batch_update_diary_tags` 一次补齐。以下 ID、毫秒时间戳及版本仅为示例，实际调用须用最新回读值。

```json
{
  "diaries": [
    {"id": "entry-1", "expectedUpdatedAt": 1790814600000, "editVersion": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"},
    {"id": "entry-2", "expectedUpdatedAt": 1790939400000, "editVersion": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb"}
  ],
  "addTagIds": ["exercise-id"],
  "confirmed": true
}
```

已有同一标签的日记不会重复添加。若返回冲突，整批没有保存。不要自动删除旧正文中的井号文字。
