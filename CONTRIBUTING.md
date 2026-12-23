# 贡献指南

欢迎提 Issue 和 PR。**绝大多数贡献只需要改一个 JSON 文件**，不用懂前端、不用装环境。

## 三条路径

| 你想做的事 | 去哪里 |
|---|---|
| 加一个新关卡 / 新场景 | 改 `games/01-word-quest/levels/` → 见下方「提关卡」 |
| 发现题目有误、游戏有 bug | [报 bug 模板](.github/ISSUE_TEMPLATE/bug.yml) |
| 想看下一期做什么 | [想法模板](.github/ISSUE_TEMPLATE/idea.yml) |
| 想上手但不知道改啥 | [good first issue 清单](docs/GOOD-FIRST-ISSUES.md) |

## 提关卡（最常见的 PR）

1. Fork 本仓库，切一个分支：`git checkout -b level/04-smalltalk`
2. 复制 `levels/01-coffee.json`，改名成 `levels/04-你的主题.json`（**只用小写英文、数字、连字符**）
3. 改里面的 `id` / `title` / `scene` / `rounds`，或者复制 [提示词原文](prompts/01-生成关卡.md) 让 AI 生成（[教程第 2 步](docs/01-教程.md)）
4. 在 `levels/index.json` 的 `files` 数组里**加一行你的文件名**
5. 双击 `games/01-word-quest/index.html` 验证能加载、能通关
6. 提 PR，标题写 `level: 新增 xxx 场景`，描述里贴一句「我为什么选这个场景」

### 关卡 JSON 格式

```json
{
  "id": "04",
  "title": "闲聊",
  "scene": "电梯里遇到外国同事，只有 30 秒。",
  "rounds": [
    {
      "prompt": "最自然的开场是？",
      "options": ["四个选项，其中一个是自然的表达"],
      "answer": 1,
      "fix": "只改一处的提示（答错时显示）",
      "note": "答对后显示的一句解释，讲清为什么"
    }
  ]
}
```

字段说明：
- `answer` 是**从 0 开始**的正确选项下标。
- `options` 固定 4 个，其中 3 个应是「中国人真实会说错的英语」，不要凑无意义的干扰项。
- `fix` 遵守「每轮只改一处」：只指出最关键的一个改动，不要列一串语法点。
- `note` 一句话讲透，不写教科书式语法术语。
- 一关建议 4–6 轮，太多会劝退。

### 内容底线

- 场景要具体（「酒店入住」优于「日常对话」），句子要真能用。
- 不出现品牌、政治、成人、医疗建议类内容。
- 不要改 `index.html` 来加关卡，除非你同时在改引擎——那种 PR 请先在 Issue 里讨论。

## 本地验证清单

- [ ] `python3 -m json.tool levels/你的文件.json` 能通过（JSON 合法）
- [ ] `levels/index.json` 里登记了文件名
- [ ] 双击 `index.html`，关卡出现在列表里，能选、能答、能看结算
- [ ] 四个选项没有重复，答案下标没写错

## PR 会被怎么处理

每周六集中看一次。小关卡 PR 一般直接合并，较大的改动会在 Issue 里回一句讨论。合并后的关卡会出现在下一期公众号文章里，并署上你的 GitHub ID。

首次贡献请顺手在 PR 描述里留一句「怎么找到这个仓库的」，帮我们判断哪篇文章带来了人。

## 行为准则

正常讨论、就事论事即可。灌水、广告、与项目无关的 PR 会直接关闭。

代码与内容均以 [MIT](LICENSE) 发布，你提交的贡献同样按 MIT 授权。
