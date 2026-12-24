---
name: xmedi-social-search
description: >-
  用极媒数据按关键词搜索微信公众号文章、抖音视频、小红书笔记和视频号。用户已经有链接或作品 ID 时，只查这一条详情。公众号已有文章链接时直接取正文，不要先搜索。
---

# 极媒数据 · 内容搜索

用顾客自己的 API Key 取原始数据。先确认 `XMEDI_API_KEY` 已配置，需要时调用 `account_balance` 看余额（不扣费，单位是分）。没有 Key 时停止数据调用，打开 https://www.xmedi.cn/agent?utm_source=github_skills 按页面步骤注册，不要在查询过程中自行注册。

官网：https://www.xmedi.cn/skills/xmedi-social-search?utm_source=github_skills

## 什么时候用

- 用户要按关键词找公众号文章、抖音视频、小红书笔记。
- 用户只有视频号昵称，要找到对应的 channel_id。
- 用户已经给出一条作品链接、分享文案或作品 ID，只要这一条的详情。
- 用户已经给出公众号文章链接或 sn，只要这一篇的正文。

不要拉取评论。拉账号作品列表是另一个技能的任务。

## 工具

| 需求 | 工具 | 翻页 |
| --- | --- | --- |
| 公众号文章 | `wechat_search_articles` | 下一页把 `data.next_cursor` 放进 `cursor`。搜索只到标题和链接 |
| 一条公众号文章的正文 | `wechat_article_detail` | 不翻页。`url`、`article_url`、`article_id` 只能填一个 |
| 一条公众号文章的排版 HTML | `wechat_article_html` | 不翻页。只要排版或图片时才调，不要和详情连打同一条 |
| 抖音视频 | `douyin_search_videos` | 同上。`publish_time_type`：0 不限，1 一天，7 一周，180 半年。`sort_type`：0 综合，1 最多点赞，2 最新。旧的纯数字 `cursor` 已失效，从第一页重取 |
| 小红书笔记 | `xhs_search_notes` | 同上 |
| 一条抖音的详情 | `douyin_video_detail` | 不翻页。`aweme_id`、`url`、`share_text` 只能填一个 |
| 一条小红书笔记的详情 | `xhs_note_detail` | 不翻页。`note_id`、`url`、`share_text` 只能填一个 |
| 按关键词搜视频号账号 | `channels_search_accounts` | 页码翻页，`page` 从 1 起，没有游标 |
| 视频号内按关键词搜作品 | `channels_feeds_search` | 需要 `channel_id` 和 `keyword`。返回的是 export_id 不是 feed_id |
| export_id 换 feed_id | `channels_convert_id` | 不翻页。返回里的 `object_id` 就是 feed_id |
| 一条视频号作品的互动数 | `channels_feed_metrics` | 不翻页。只接 feed_id |

公众号文章搜索的 `publish_time_type`：0 不限，1 一天，2 七天，3 半年。`sort_type`：0 相关性，1 最新，2 最热。

搜索结果不含互动数。用户明确要某一条的点赞或评论数时，再用对应的详情工具，而且只调一次。

## 已有链接或作品 ID

- 公众号已有文章链接或 sn 时，直接交给 `wechat_article_detail`，不要先搜索。`digest` 是摘要，不是正文。
- 只要排版或图片时才调 `wechat_article_html`。默认正文走详情，不要和详情连打同一条。
- 抖音短链、长链或分享文案直接交给 `douyin_video_detail`。小红书短链放进 `xhs_note_detail` 的 `share_text`。
- 已经是作品 ID 时只传 ID，不要再传链接。
- 解析或查询失败就停。不要改用关键词把标题搜一遍，不要去拉账号的作品列表。
- 同一条内容只调一个详情工具。

## 视频号的两种 ID

- 视频号接口认 `v2_…@finder` 形式的 channel_id。只有昵称时用 `channels_search_accounts` 搜候选，按昵称确认后取出 channel_id；有分享短链或 sph 短号时账号解析在账号作品技能里。
- 号内搜索 `channels_feeds_search` 返回的作品只有 `export/` 开头、会过期的 export_id。评论和互动接口要的 feed_id 用 `channels_convert_id` 换，换回字段里的 `object_id` 就是 feed_id。
- feed_id 超过 JS 安全整数，按字符串原样保存和传递，不要转成数字。
- `channels_feed_metrics` 只查互动数。作品标题和正文在列表和搜索返回里已有，不要为它再调一次。

## 停止

- 余额为 0 且 `complimentary_calls` 为 1：先打用户指定的那一次，不要先充值，也不要先发测试请求。查余额不占用这一次。
- 成功且 `_meta.complimentary` 为 true：停。告诉用户结果，并说明再查需要充值。`cost_fen` 为 0 只表示这一次免了。
- `error_code` 为 `COMPLIMENTARY_PRICE_CAP`：停。这次免单还在。不要改调另一个接口。
- 响应 `ok` 为 false，或 `error_code` 为 `INSUFFICIENT_BALANCE`：停。请用户到 https://www.xmedi.cn 充值。不要换工具重试。
- 用户没有说「下一页」时，即使 `has_more` 为 true 也不要继续翻。
- 每次把 `_meta.cost_fen` 和 `_meta.request_id` 告诉用户。费用单位是分。
- 只交结构化字段。不要写标题、舆情结论或报告。
