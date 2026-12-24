# 极媒数据 Skills

三份官方技能，教智能体怎么使用极媒数据的 MCP 工具。安装 MCP 见 https://github.com/xmedi-data/xmedi-mcp ，说明页见 https://www.xmedi.cn/skills?utm_source=github_skills 。

Cursor：把需要的目录复制到技能目录（项目里的 `.cursor/skills/`，或本机用户技能目录）。

Codex：把需要的目录复制到项目里的 `.agents/skills/`。每个目录里保留 `SKILL.md`。

| 目录 | 任务 |
| --- | --- |
| `xmedi-social-search` | 按关键词搜索公众号文章、抖音视频、小红书笔记；已有链接时查单条详情或公众号正文 |
| `xmedi-account-posts` | 已有主页链接、账号 ID 或 gh_ 原始 ID 时，拉取抖音作品、小红书笔记或公众号历史发文 |
| `xmedi-comments` | 拉取抖音或小红书的一级评论；短链先解析 |

调用使用顾客自己的 `XMEDI_API_KEY`。成功才扣费。余额不足时停止。智能体新账号有一次成功调用不扣费，只覆盖标价不超过 75 分的接口。余额为 0 且 `complimentary_calls` 为 1 时不要停，先打用户指定的那一次，不要先充值。成功且 `complimentary` 为真时停止。`cost_fen` 为 0 只表示这一次免了。`COMPLIMENTARY_PRICE_CAP` 也停止，不要换工具。充值后未用的免单作废。没有 Key 时停止数据调用，打开 https://www.xmedi.cn/agent?utm_source=github_skills 注册，不要在查询过程中自行注册。MCP 没有的接口，用同一把 Key 直接调 REST。
