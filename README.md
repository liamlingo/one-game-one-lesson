# one-game-one-lesson

**一个游戏，一节课，一份能带走的源码。**

每期做一个能玩的小游戏，配一篇能照着做的教程。源码全部公开、**单文件、零构建、双击就能玩**；关卡数据独立成 JSON，改一行就能提交 PR。

这个仓库是公众号「憧憬致me」的内容实验：把「读完就走」变成「玩一下 → 拿走代码 → 改一关 → 下期回来」。

## 先玩再说

- 在线试玩：https://liamlingo.github.io/one-game-one-lesson/games/01-word-quest/ （GitHub Pages 已开启，main / root）
- 本地运行：

```bash
git clone https://github.com/liamlingo/one-game-one-lesson.git
cd one-game-one-lesson
open games/01-word-quest/index.html   # macOS；Windows 直接双击
```

不需要 npm、不需要构建、不需要联网。

## 第一期：Word Quest · 英语场景闯关

把「用 AI 练英语」的五个动作做成了关卡：只演一个场景、每轮只改一处、存下错句明天重说。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/01-word-quest/index.html` |
| 关卡数据（PR 主要改这里） | `games/01-word-quest/levels/*.json` |
| 图文教程 | `docs/01-教程.md` |
| 可认领的小任务 | `docs/GOOD-FIRST-ISSUES.md` |

## 目录结构

```
one-game-one-lesson/
├── README.md
├── LICENSE              # MIT，放心带走
├── CONTRIBUTING.md       # 怎么提 PR
├── .github/ISSUE_TEMPLATE/  # 新关卡 / bug / 想法
├── games/
│   └── 01-word-quest/
│       ├── index.html    # 双击即玩
│       └── levels/       # 关卡 JSON + index.json 清单
├── docs/
│   ├── 01-教程.md
│   ├── SYNC.md              # 四件套同步契约与发布清单
│   └── GOOD-FIRST-ISSUES.md
├── prompts/01-生成关卡.md    # 读者整段复制的提示词原文
└── articles/                # 各期公众号文章（学习类版式，配图在 images/）
```

每期四件套（**代码 / 步骤 / 提示词 / 文章**）同源同编号，改一处要同步其余三处，规则见 [docs/SYNC.md](docs/SYNC.md)。每加一期只加一个 `0N` 编号，仓库定位不用改。

## 怎么参与

1. **提关卡**：在 `levels/` 加一个 JSON，并在 `levels/index.json` 登记一行 → 提 PR。不用碰 `index.html`。
2. **报 bug / 提想法**：用 Issue 模板，[选一个 `good first issue`](docs/GOOD-FIRST-ISSUES.md) 也行。
3. 被合并的关卡会写进下一期文章，并署上你的 GitHub ID。

详细规则见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 节奏与指标

每周一期，固定周六集中处理 Issue 和 PR。看四件事：star、Issue/PR 数与合并数、教程页点击、关注转化。

## 许可证

[MIT](LICENSE) — 可以拿走、改、商用，保留版权声明即可。
