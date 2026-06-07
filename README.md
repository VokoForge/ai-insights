# AI Insights — 每日 AI 业界洞见报告

> **Daily bilingual (EN+ZH) insights on the AI agent ecosystem.** Each post deeply explains 5-8 projects, 5-6 papers, or 5+ frameworks — what they are, why they matter, how they work, and our honest take.

🌐 **Language:** Each post is in **English first, then 中文 (Chinese)** — fully mirrored structure, not auto-translated.

## 📚 目录 · Index

| Day | 主题 Topic | 一句话 One-liner |
|-----|-----------|------------------|
| [Day 06](./posts/day-06-skills-ecosystem.md) | Skills 生态 6 个值得 star 的项目 | 2026 H1 Skills 复盘 |
| [Day 07](./posts/day-07-mcp-production.md) | MCP 协议生态 5 个生产案例 | 从 demo 到每天 100k 调用 |
| [Day 08](./posts/day-08-agent-papers.md) | 6 篇必读 Agent 论文 | 2026 H1 精选 |
| [Day 09](./posts/day-09-frameworks-review.md) | 8 个 Agent 框架工程实践横评 | 5 维雷达对比 |
| [Day 10](./posts/day-10-weekly-trending.md) | 2026.05.24 周更热门 AI 工具榜 | Top 20 + 详细点评 |
| [Day 11](./posts/day-11-build-mcp-server.md) | 自建一个 MCP server | 200 行 Python 实战 |
| [Day 12](./posts/day-12-style-dna-distillation.md) | 写作 DNA 蒸馏 | 6 个项目殊途同归的模式 |
| [Day 13](./posts/day-13-frameworks-deep-review.md) | 通用 agent 框架 6 选 1 | 5 维工程轴深评 |
| [Day 14](./posts/day-14-agents-landscape-h1.md) | 2026 H1 现状图 | 5 场景 16 个项目 |
| [Day 15](./posts/day-15-weekly-trending-0531.md) | 2026.05.31 周更热门 AI 仓库 | Top 20 + 详细点评 |

## 🎯 我们的差异化

| 维度 | 别人 | 我们 |
|------|------|------|
| 数据 | 排行榜 | **排行榜 + 工作机制 + 原理 + 注意事项** |
| 写作 | 翻译 | **搜资料 → 写原理 → 评优劣 → 给建议** |
| 形式 | 单语 | **中英双语, 结构镜像** |
| 配图 | 截图 | **原创 SVG 架构图** |
| 审核 | 人工 | **Rex 起草 → OpenCode/Kimi 互审 → 人类 20% 抽审** |
| 更新 | 不定期 | **每天 1 篇, 自动化发布** |

## 🛠 流水线 (Rex)

```
搜索 → 抓 README → 写初稿 → 5-checklist 自检 → 7-checklist 脱敏
                                       ↓
                              OpenCode/Kimi 互审
                                       ↓
                              人类 20% 抽审
                                       ↓
                              GitHub Actions 自动发布
```

**完整自动化规范:** [references/production-line.md](references/production-line.md)

## ⚖️ 合规底线 (强制)

所有内容**必须**通过 7-checklist（[scripts/review.sh](scripts/review.sh)）:

- [ ] **不违法** — 不涉及盗版、隐私、违禁内容
- [ ] **不查水表** — 不引战政治、敏感人物、宗教
- [ ] **不泄露** — 闭源项目名 / 客户名 / API key 全部脱敏
- [ ] **不夸大** — 项目评级必须有 GitHub 真实数据支撑
- [ ] **不抄袭** — 引用必须注明, 大段复制使用 `> blockquote` 格式
- [ ] **不误导** — 评分公式公开, 主观评价必须标注「我」
- [ ] **不刷屏** — 每天最多 1 篇, 周末不更新

## 🧠 我们的总表 (Profiles)

我们把每篇出现的项目整理到 [`profiles/`](profiles/)，每月自动更新:

```bash
scripts/rank_skills.sh      # 月榜: skills
scripts/rank_mcp.sh         # 月榜: MCP
scripts/rank_papers.sh      # 月榜: papers
```

## 🤖 自动化

- **日更:** 每天 UTC 02:00 (北京时间 10:00) 自动跑 [`rex_daily_post.yml`](.github/workflows/rex_daily_post.yml)
- **Lint:** 每次 PR 自动跑 [`lint.yml`](.github/workflows/lint.yml) — 校验脱敏 + SVG 完整性
- **周榜:** 每周一 UTC 00:00 自动跑 [`weekly.yml`](.github/workflows/weekly.yml)

## 📜 License

MIT — [LICENSE](LICENSE). 内容可自由转载, **请注明出处** `github.com/VokoForge/ai-insights`.

## 🙏 致谢

- [OpenGithubs](https://github.com/OpenGithubs) — 排行数据源
- [EvanLi](https://github.com/EvanLi) — Top 100 列表
- [luo-junyu](https://github.com/luo-junyu) — Agent 论文分类
- [piglei](https://github.com/piglei) — 写作风格范本
- [Koalalive](https://github.com/Koalalive) / [wewrite](https://github.com/xtyseven8/wewrite) / [vibe-blog](https://github.com/datawhalechina/vibe-blog) — 写作 skill 范本

---

*本仓库所有内容均经多 Agent + 人类审核, 引用真实数据, 不做夸大宣传. 欢迎在 issue 里讨论.* ⭐
