# 极媒数据 Skills

三份官方技能，教智能体怎么使用极媒数据的 MCP 工具。安装 MCP 见 https://github.com/xmedi-data/xmedi-mcp ，说明页见 https://www.xmedi.cn/skills 。

把需要的目录复制到 Cursor 的技能目录（项目里的 `.cursor/skills/`，或本机用户技能目录）。每个目录里保留 `SKILL.md`。

| 目录 | 任务 |
| --- | --- |
| `xmedi-social-search` | 按关键词搜索公众号文章、抖音视频、小红书笔记；已有链接时查单条详情 |
| `xmedi-account-posts` | 已有主页链接或账号 ID 时，拉取抖音作品或小红书笔记 |
| `xmedi-comments` | 拉取抖音或小红书的一级评论；短链先解析 |

调用使用顾客自己的 `XMEDI_API_KEY`。成功才扣费。余额不足时停止。
