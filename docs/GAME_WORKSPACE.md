# 游戏项目索引

本仓库的 `main` 是共用入口。本地从 `Show` 仓库根目录开始工作，原分支仍可用于追溯历史。

原来的三个目录已归并。历史工作树中与 `Show` 相同的副本已清理，13 份不同的文件版本集中保存在本机 `Show/.worktrees/archive-2026-12-03/`，其中的 `README.md` 记录了对应文件、来源分支和校验值。其他机器可以直接从下表的 GitHub 历史分支取回旧版本。

| 原目录 | 当前文件入口 | GitHub 历史 |
| --- | --- | --- |
| `itchio-launch-2026-11-02` | [发布素材目录](../launch/itchio-2026-11-02/) · [上架表单草稿](../launch/itchio-2026-11-02/LISTING_DRAFT.md) | `main` |
| `Show-new-games` | [Prism Route](../public/project-demos/prism-route/index.html) · [Orbit Courier](../public/project-demos/orbit-courier/index.html) | `codex/new-games-20261109` · [PR #6](https://github.com/Blues-berry/portfolio-hub/pull/6) |
| `Show-game-advanced` | [WITHERROOT Advanced](../public/project-demos/game0-advanced/index.html) · [STELLAR FORGE Advanced 源码](../games/stellar-forge-advanced/) · [中文演示](../public/project-demos/game1-advanced/index.html) · [英文演示](../public/project-demos/game1-advanced-en/index.html) | `codex/advanced-gameplay-pass` · [PR #5](https://github.com/Blues-berry/portfolio-hub/pull/5) |

| 要查找或更新 | 文件入口 |
| --- | --- |
| 网站的游戏目录与双语入口 | [目录卡片](../components/game-demos-hub.tsx) · [中文页面](../app/projects/game-demos/page.tsx) · [英文页面](../app/en/projects/game-demos/page.tsx) |
| 作品集登记与 GitHub 元数据同步 | [项目登记表](../lib/projects.ts) · [接入指南](PROJECT_ONBOARDING.md) |
| 游戏设计记录 | [Prism Route](PRISM_ROUTE.md) · [Orbit Courier](ORBIT_COURIER.md) · [进阶版设计](ADVANCED_GAME_DESIGN.md) |
| itch.io 历史发布资料 | [发布计划](GAME_LAUNCH_PLAN.md) · [Office Cringe 网页版](../public/games/office-cringe/index.html) · [Beyond the Rules 网页版](../public/games/beyond-the-rules/index.html) · [Protocol: Endgame 网页版](../public/project-demos/qifei/index.html) |

新增或迁移演示时，同步更新网站目录卡片和本索引。接入独立 GitHub 仓库时，更新作品集登记表。
