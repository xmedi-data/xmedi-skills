---
name: xmedi-comments
description: >-
  用极媒数据拉取一条抖音视频或一篇小红书笔记的一级评论。短链先解析成作品 ID。
---

# 极媒数据 · 评论

用顾客自己的 API Key 取原始数据。先确认 `XMEDI_API_KEY` 已配置，需要时调用 `account_balance` 看余额（不扣费，单位是分）。

官网：https://www.xmedi.cn/skills/xmedi-comments

## 什么时候用

用户要某条抖音视频或某篇小红书笔记的评论。这一版只取一级评论，不取评论的回复，也不取公众号文章评论。

## 先拿到作品 ID

- 已经有抖音纯数字作品 ID，或 `https://www.douyin.com/video/` 长链：直接交给 `douyin_video_comments`。
- 只有 `v.douyin.com` 短链或整段分享文案：先调用 `douyin_resolve_id`。成功后再用返回的 `data.id` 调 `douyin_video_comments`。解析失败就停。
- 小红书可以把笔记 ID、长链或分享文案交给 `xhs_note_comments`（三个参数只能填一个）。分享短链认不出来时，先用 `xhs_resolve_id`，失败就停。
- 不要为了找 ID 去翻某个账号的作品列表，也不要改用关键词搜索。

`douyin_resolve_id` 和 `xhs_resolve_id` 的 `share_text`、`share_url`、`url` 只能填一个。已经有 ID 时不要再解析。

## 翻页

`douyin_video_comments` 和 `xhs_note_comments` 的下一页把 `data.next_cursor` 放进 `cursor`。用户没有说「下一页」或没有给出条数上限时，只取第一页。

## 停止

- 响应 `ok` 为 false，或 `error_code` 为 `INSUFFICIENT_BALANCE`：停。请用户到 https://www.xmedi.cn 充值。不要换工具重试。
- 每次把 `_meta.cost_fen` 和 `_meta.request_id` 告诉用户。费用单位是分。
- 只交评论字段。不要做情感判断，不要写舆情报告。
