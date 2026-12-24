---
name: xmedi-comments
description: >-
  用极媒数据拉取一条抖音视频、一篇小红书笔记或一条视频号作品的一级评论。短链先解析成作品 ID。
---

# 极媒数据 · 评论

用顾客自己的 API Key 取原始数据。先确认 `XMEDI_API_KEY` 已配置，需要时调用 `account_balance` 看余额（不扣费，单位是分）。没有 Key 时停止数据调用，打开 https://www.xmedi.cn/agent?utm_source=github_skills 按页面步骤注册，不要在查询过程中自行注册。

官网：https://www.xmedi.cn/skills/xmedi-comments?utm_source=github_skills

## 什么时候用

用户要某条抖音视频、某篇小红书笔记或某条视频号作品的评论。这一版只取一级评论，不取评论的回复，也不取公众号文章评论。

## 先拿到作品 ID

- 已经有抖音纯数字作品 ID，或 `https://www.douyin.com/video/` 长链：直接交给 `douyin_video_comments`。
- 只有 `v.douyin.com` 短链或整段分享文案：先调用 `douyin_resolve_id`。成功后再用返回的 `data.aweme_id`（与 `data.id` 同值）调 `douyin_video_comments`。解析失败就停。
- 小红书可以把笔记 ID、长链或分享文案交给 `xhs_note_comments`（三个参数只能填一个）。分享短链认不出来时，先用 `xhs_resolve_id`，失败就停。
- 不要为了找 ID 去翻某个账号的作品列表，也不要改用关键词搜索。

`douyin_resolve_id` 和 `xhs_resolve_id` 的 `share_text`、`share_url`、`url` 只能填一个。已经有 ID 时不要再解析。

视频号作品的评论只接 feed_id：

- 只有视频号分享短链：先调 `channels_resolve_feed` 解析出作品信息，再用 `channels_feed_comments`。
- 手里是 `export/` 开头的 export_id（号内搜索返回的那种）：它不是 feed_id，要先换成 feed_id——转换工具在内容搜索技能里，换完再调 `channels_feed_comments`。
- feed_id 超过 JS 安全整数，按字符串原样保存和传递，不要转成数字。

## 翻页

`douyin_video_comments`、`xhs_note_comments` 和 `channels_feed_comments` 的下一页把 `data.next_cursor` 放进 `cursor`。用户没有说「下一页」或没有给出条数上限时，只取第一页。

## 停止

- 余额为 0 且 `complimentary_calls` 为 1：先打用户指定的那一次，不要先充值，也不要先发测试请求。查余额不占用这一次。
- 成功且 `_meta.complimentary` 为 true：停。告诉用户结果，并说明再查需要充值。`cost_fen` 为 0 只表示这一次免了。
- `error_code` 为 `COMPLIMENTARY_PRICE_CAP`：停。这次免单还在。不要改调另一个接口。
- 响应 `ok` 为 false，或 `error_code` 为 `INSUFFICIENT_BALANCE`：停。请用户到 https://www.xmedi.cn 充值。不要换工具重试。
- 每次把 `_meta.cost_fen` 和 `_meta.request_id` 告诉用户。费用单位是分。
- 只交评论字段。不要做情感判断，不要写舆情报告。
