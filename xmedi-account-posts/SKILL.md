---
name: xmedi-account-posts
description: >-
  用极媒数据拉取一个已知抖音、小红书、公众号或视频号的作品。必须已有主页链接、账号 ID、gh_ 原始 ID 或 channel_id。
---

# 极媒数据 · 账号作品

用顾客自己的 API Key 取原始数据。先确认 `XMEDI_API_KEY` 已配置，需要时调用 `account_balance` 看余额（不扣费，单位是分）。没有 Key 时停止数据调用，打开 https://www.xmedi.cn/agent?utm_source=github_skills 按页面步骤注册，不要在查询过程中自行注册。

官网：https://www.xmedi.cn/skills/xmedi-account-posts?utm_source=github_skills

## 什么时候用

用户要看某一个账号已经发布的作品，并且给了主页链接或账号 ID。

没有主页链接、也没有账号 ID 时停下来问用户。抖音和小红书不要用昵称、关键词或搜索去猜是哪一个账号。

公众号历史发文只接 `gh_` 开头的原始 ID。只有名称、没有原始 ID 时停下来问用户，不要按名称猜测。接口可能要等数十秒。

视频号例外：接口认的是 `v2_…@finder` 形式的 channel_id，只有昵称时按内容搜索技能的规程搜候选确认。有视频号分享短链或 sph 短号时，先用 `channels_resolve_account` 解析出 channel_id。

## 工具

| 平台 | 工具 | 身份 | 翻页 |
| --- | --- | --- | --- |
| 抖音 | `douyin_user_posts` | `sec_user_id` 与主页 `share_url` 只能填一个 | 下一页把 `data.next_cursor` 放进 `cursor` |
| 小红书 | `xhs_user_notes` | `user_id` 与主页 `share_url` 只能填一个 | 同上 |
| 公众号 | `wechat_account_posts` | `account_id` 与 `gh_id` 只能填一个，都是 `gh_` 开头 | 同上 |
| 视频号 | `channels_feeds_list` | 只接 channel_id（`v2_…@finder`） | 同上 |

抖音主页形如 `https://www.douyin.com/user/...`。小红书主页形如 `https://www.xiaohongshu.com/user/profile/...`。

视频号的辅助工具：

| 需求 | 工具 |
| --- | --- |
| 分享短链或 sph 短号解析出 channel_id | `channels_resolve_account`。`url` 与 `username` 只能填一个；昵称不能解析，只有昵称时用内容搜索技能搜号 |
| 账号资料和粉丝数 | `channels_profile`，只接 channel_id |

`channels_feeds_list` 返回的作品 ID 是 feed_id，超过 JS 安全整数，按字符串原样保存和传递。

作品列表不含点赞和评论数。用户还要某一条的互动数或评论时，改用对应的搜索技能或评论技能，不要在这个技能里另找接口。

## 停止

- 余额为 0 且 `complimentary_calls` 为 1：先打用户指定的那一次，不要先充值，也不要先发测试请求。查余额不占用这一次。
- 成功且 `_meta.complimentary` 为 true：停。告诉用户结果，并说明再查需要充值。`cost_fen` 为 0 只表示这一次免了。
- `error_code` 为 `COMPLIMENTARY_PRICE_CAP`：停。这次免单还在。不要改调另一个接口。
- 响应 `ok` 为 false，或 `error_code` 为 `INSUFFICIENT_BALANCE`：停。请用户到 https://www.xmedi.cn 充值。不要换工具重试。
- 用户没有说「下一页」时，即使 `has_more` 为 true 也不要继续翻。
- 每次把 `_meta.cost_fen` 和 `_meta.request_id` 告诉用户。费用单位是分。
- 只交结构化字段。不要写账号诊断或运营建议。
