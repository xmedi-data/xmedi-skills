---
name: xmedi-social-search
description: >-
  用极媒数据按关键词搜索微信公众号文章、抖音视频和小红书笔记。用户已经有链接或作品 ID 时，只查这一条详情。
---

# 极媒数据 · 内容搜索

用顾客自己的 API Key 取原始数据。先确认 `XMEDI_API_KEY` 已配置，需要时调用 `account_balance` 看余额（不扣费，单位是分）。

官网：https://www.xmedi.cn/skills/xmedi-social-search

## 什么时候用

- 用户要按关键词找公众号文章、抖音视频或小红书笔记。
- 用户已经给出一条作品链接、分享文案或作品 ID，只要这一条的详情。

不要用昵称去猜账号，那不是这个技能的任务。不要拉取评论。

## 工具

| 需求 | 工具 | 翻页 |
| --- | --- | --- |
| 公众号文章 | `wechat_search_articles` | 下一页把 `data.next_cursor` 放进 `cursor` |
| 抖音视频 | `douyin_search_videos` | 同上。`publish_time_type`：0 不限，1 一天，7 一周，180 半年。`sort_type`：0 综合，1 最多点赞，2 最新 |
| 小红书笔记 | `xhs_search_notes` | 同上 |
| 一条抖音的详情 | `douyin_video_detail` | 不翻页。`aweme_id`、`url`、`share_text` 只能填一个 |
| 一条小红书笔记的详情 | `xhs_note_detail` | 不翻页。`note_id`、`url`、`share_text` 只能填一个 |

公众号文章搜索的 `publish_time_type`：0 不限，1 一天，2 七天，3 半年。`sort_type`：0 相关性，1 最新，2 最热。

搜索结果不含互动数。用户明确要某一条的点赞或评论数时，再用对应的详情工具，而且只调一次。

## 已有链接或作品 ID

- 抖音短链、长链或分享文案直接交给 `douyin_video_detail`。小红书短链放进 `xhs_note_detail` 的 `share_text`。
- 已经是作品 ID 时只传 ID，不要再传链接。
- 解析或查询失败就停。不要改用关键词把标题搜一遍，不要去拉账号的作品列表。
- 同一条内容只调一个详情工具。这一版没有公众号文章详情工具；文章搜索已经返回标题和链接，不够时让用户看 https://www.xmedi.cn/docs 。

## 停止

- 响应 `ok` 为 false，或 `error_code` 为 `INSUFFICIENT_BALANCE`：停。请用户到 https://www.xmedi.cn 充值。不要换工具重试。
- 用户没有说「下一页」时，即使 `has_more` 为 true 也不要继续翻。
- 每次把 `_meta.cost_fen` 和 `_meta.request_id` 告诉用户。费用单位是分。
- 只交结构化字段。不要写标题、舆情结论或报告。
