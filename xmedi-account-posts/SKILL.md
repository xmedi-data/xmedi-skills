---
name: xmedi-account-posts
description: >-
  用极媒数据拉取一个已知抖音账号或小红书账号的作品。必须已有主页链接或账号 ID。
---

# 极媒数据 · 账号作品

用顾客自己的 API Key 取原始数据。先确认 `XMEDI_API_KEY` 已配置，需要时调用 `account_balance` 看余额（不扣费，单位是分）。

官网：https://www.xmedi.cn/skills/xmedi-account-posts

## 什么时候用

用户要看某一个账号已经发布的作品，并且给了主页链接或账号 ID。

没有主页链接、也没有账号 ID 时停下来问用户。不要用昵称、关键词或搜索去猜是哪一个账号。

这一版不拉取微信公众号的历史发文，也不拉取视频号作品。

## 工具

| 平台 | 工具 | 身份 | 翻页 |
| --- | --- | --- | --- |
| 抖音 | `douyin_user_posts` | `sec_user_id` 与主页 `share_url` 只能填一个 | 下一页把 `data.next_cursor` 放进 `cursor` |
| 小红书 | `xhs_user_notes` | `user_id` 与主页 `share_url` 只能填一个 | 同上 |

抖音主页形如 `https://www.douyin.com/user/...`。小红书主页形如 `https://www.xiaohongshu.com/user/profile/...`。

作品列表不含点赞和评论数。用户还要某一条的互动数或评论时，改用对应的搜索技能或评论技能，不要在这个技能里另找接口。

## 停止

- 响应 `ok` 为 false，或 `error_code` 为 `INSUFFICIENT_BALANCE`：停。请用户到 https://www.xmedi.cn 充值。不要换工具重试。
- 用户没有说「下一页」时，即使 `has_more` 为 true 也不要继续翻。
- 每次把 `_meta.cost_fen` 和 `_meta.request_id` 告诉用户。费用单位是分。
- 只交结构化字段。不要写账号诊断或运营建议。
