# 贡献指南

欢迎提 Issue 和 PR。**绝大多数贡献只需要改一个 JSON 文件**，不用懂前端、不用装环境。

## 三条路径

| 你想做的事 | 去哪里 |
|---|---|
| 加一个新关卡 / 新场景 | 改当期 `games/0N-xxx/levels/` → 见下方「提关卡」 |
| 发现题目有误、游戏有 bug | [报 bug 模板](.github/ISSUE_TEMPLATE/bug.yml) |
| 想看下一期做什么 | [想法模板](.github/ISSUE_TEMPLATE/idea.yml) |
| 想上手但不知道改啥 | [good first issue 清单](docs/GOOD-FIRST-ISSUES.md)（含第 01–16 期十六个区） |

**先选当期目录**，十六期格式不一样：

| 期 | 游戏目录 | 关卡字段 | 提示词 | 教程 |
|---|---|---|---|---|
| 01 | `games/01-word-quest/` | `rounds[]`：`prompt` / `options` / `answer` / `fix` / `note` | [01-生成关卡.md](prompts/01-生成关卡.md) | [01-教程.md](docs/01-教程.md) |
| 02 | `games/02-sentence-scramble/` | `sentences[]`：`sentence` / `tokens` / `note` | [02-批量造排序题.md](prompts/02-批量造排序题.md) | [02-教程.md](docs/02-教程.md) |
| 03 | `games/03-audio-choice/` | `sentences[]`：`sentence` / `options` / `answer` / `note` | [03-生成听音选句关卡.md](prompts/03-生成听音选句关卡.md) | [03-教程.md](docs/03-教程.md) |
| 04 | `games/04-dictation-fill/` | `sentences[]`：`sentence` / `blank` / `note` | [04-生成听写挖空题.md](prompts/04-生成听写挖空题.md) | [04-教程.md](docs/04-教程.md) |
| 05 | `games/05-dialogue-quiz/` | `items[]`：`dialogue[]` / `question` / `options` / `answer` / `note` | [05-生成情景问答对话.md](prompts/05-生成情景问答对话.md) | [05-教程.md](docs/05-教程.md) |
| 06 | `games/06-timed-challenge/` | `items[]`：`dialogue[]` / `seconds` / `question` / `options` / `answer` / `note` | [06-生成计时闯关题.md](prompts/06-生成计时闯关题.md) | [06-教程.md](docs/06-教程.md) |
| 07 | `games/07-wrong-book/` | `items[]`：`dialogue[]` / `seconds` / `question` / `options` / `answer` / `note` / `trap` | [07-生成错题辨析题.md](prompts/07-生成错题辨析题.md) | [07-教程.md](docs/07-教程.md) |
| 08 | `games/08-practice-summary/` | `items[]`：`prompt` / `options` / `answer` / `note` / `tag` | [08-生成练习小结题.md](prompts/08-生成练习小结题.md) | [08-教程.md](docs/08-教程.md) |
| 09 | `games/09-level-workshop/` | `items[]`：`prompt` / `options` / `answer` / `tag` / `note`（同 08，带长度上限校验） | [09-生成关卡草稿.md](prompts/09-生成关卡草稿.md) | [09-教程.md](docs/09-教程.md) |
| 10 | `games/10-record-mover/` | 无关卡 JSON：备份信封 `app` / `format` / `exportedAt` / `data`，`data` 里是 `ogol*` 本机记录 | [10-生成坏备份测试用例.md](prompts/10-生成坏备份测试用例.md) | [10-教程.md](docs/10-教程.md) |
| 11 | `games/11-badge-wall/` | 无关卡 JSON：题库 `BANK[]`（`tag`/`prompt`/`options`/`answer`/`note`）+ 徽章表 `BADGES[]`（`id`/`name`/`desc`/`goal`/`prog`） | [11-生成徽章规则.md](prompts/11-生成徽章规则.md) | [11-教程.md](docs/11-教程.md) |
| 12 | `games/12-daily-question/` | 无关卡 JSON：题池 `POOL[]`（`id`/`tag`/`prompt`/`options`/`answer`/`note`）+ 本机打卡本 `ogol12.log`（日期 → `{qid,pick,ok,at}`） | [12-生成每日一题.md](prompts/12-生成每日一题.md) | [12-教程.md](docs/12-教程.md) |
| 13 | `games/13-pair-match/` | 无关卡 JSON：三关题库 `LEVELS[]`（`name` + `pairs[]` 8 对 `[英文, 中文]`）+ 本机最佳 `ogol13.best`（关卡号 → `{sec, miss}`） | [13-生成配对题.md](prompts/13-生成配对题.md) | [13-教程.md](docs/13-教程.md) |
| 14 | `games/14-sentence-queue/` | 无关卡 JSON：三关 `LEVELS[]`（`id`/`title`/`scene` + `lines[]` 6 句 `{id,link,role,en,zh,why}`）+ 本机最佳 `ogol14.best`（关卡号 → `{sec, miss}`） | [14-生成对话排队题.md](prompts/14-生成对话排队题.md) | [14-教程.md](docs/14-教程.md) |
| 15 | `games/15-dialogue-relay/` | 无关卡 JSON：三场景 `SCENES[]`（`name`/`start`/`turns[]` 5 轮，每轮 `ask`/`options[]`/`answer`/`why`/`reasons[]`）+ 本机最佳 `ogol15.best`（场景号 → `{sec, miss, bestStreak}`） | [15-生成对话接龙.md](prompts/15-生成对话接龙.md) | [15-教程.md](docs/15-教程.md) |
| 16 | `games/16-scene-deck/` | 无关卡 JSON：四副卡组 `DECKS[]`（`id`/`name`/`desc` + `cards[]` 6 张 `{q, options[4], answer, note}`）+ 单键日志 `ogol16.log`（`deck`/`lastIdx`/`stats` 按组存 `{right, wrong, draws}`） | [16-生成场景卡组.md](prompts/16-生成场景卡组.md) | [16-教程.md](docs/16-教程.md) |

## 提关卡（最常见的 PR）

1. Fork 本仓库，切一个分支：`git checkout -b level/04-smalltalk`
2. 复制当期 `levels/01-coffee.json`，改名成 `levels/04-你的主题.json`（**只用小写英文、数字、连字符**）
3. 改里面的 `id` / `title` / `scene` 和题目数据，或者复制当期 `prompts/` 里的提示词原文让 AI 生成（见对应教程第 2 步）
4. 在当期 `levels/index.json` 的 `files` 数组里**加一行你的文件名**
5. 双击当期 `index.html` 验证能加载、能通关（想看完整关卡用 `python3 -m http.server`）
6. 提 PR，标题写 `level: 新增 xxx 场景`，描述里贴一句「我为什么选这个场景」

### 关卡 JSON 格式（第 01 期 · 四选一）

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

- `answer` 是**从 0 开始**的正确选项下标；`options` 固定 4 个，其中 3 个应是「中国人真实会说错的英语」。
- `fix` 遵守「每轮只改一处」；`note` 一句话讲透，不写教科书式语法术语。一关建议 4–6 轮。

### 关卡 JSON 格式（第 02 期 · 句子排序）

```json
{
  "id": "04",
  "title": "机场值机",
  "scene": "赶早班机，在值机柜台办托运",
  "sentences": [
    {
      "sentence": "Can I get an aisle seat?",
      "tokens": ["Can", "I", "get", "an", "aisle", "seat", "?"],
      "note": "想要靠走道的座位，aisle seat 是柜台一听就懂的说法。"
    }
  ]
}
```

- `tokens` 是**按正确顺序**排列的词块，标点单独成一块；按空格拼回来、去掉标点前空格后必须完全等于 `sentence`。
- 每句 5–10 个词块，`note` 用中文大白话、不超过 40 字。一关建议 8 句，用 [02 号提示词](prompts/02-批量造排序题.md)一次生成。

### 关卡 JSON 格式（第 03 期 · 听音选句）

```json
{
  "id": "04",
  "title": "机场值机",
  "scene": "赶早班机，在值机柜台办托运",
  "sentences": [
    {
      "sentence": "Could I get a window seat, please?",
      "options": [
        "Could I get an aisle seat, please?",
        "Could I get a window seat, please?",
        "Could I get a window seat now?",
        "Could I get the exit row, please?"
      ],
      "answer": 1,
      "note": "window 和 aisle 读音不近，但连读快时容易漏听，先把座位词抓住。"
    }
  ]
}
```

- `sentence` 既是正确句子，也是浏览器朗读的文本；`options` 固定 4 个，其中一个必须与 `sentence` 逐字完全一致，另 3 个是只差 1–2 个词的听辨陷阱。
- `answer` 是**从 0 开始**的正确选项下标；`note` 用中文大白话、不超过 40 字。一关建议 8 句，用 [03 号提示词](prompts/03-生成听音选句关卡.md)一次生成，检查 `options[answer]` 与 `sentence` 一致。

### 关卡 JSON 格式（第 04 期 · 听写填空）

```json
{
  "id": "04",
  "title": "机场值机",
  "scene": "赶早班机，在值机柜台办托运",
  "sentences": [
    {
      "sentence": "Could I get a window seat, please?",
      "blank": "window",
      "note": "window 和 aisle 快读时容易漏听，先把座位词抓住。"
    }
  ]
}
```

- `blank` 必须是 `sentence` 里**真实出现的单个词，大小写完全一致，且整句只出现一次**；`sentence.count(blank) == 1` 是硬约束，否则 `makeCloze()` 只替换第一处，会出现两个答案。
- 只挖「必须听清才有」的词（数字、序数、星期、方向、形容词等），不要挖 `the` / `a` / `to` 这类功能词；`note` 用中文大白话、不超过 40 字。
- 一关建议 8 句，用 [04 号提示词](prompts/04-生成听写挖空题.md)一次生成，检查 8 个 `blank` 互不重复。

### 关卡 JSON 格式（第 05 期 · 情景问答）

```json
{
  "id": "05",
  "title": "机场值机",
  "scene": "赶早班机，在值机柜台办托运",
  "items": [
    {
      "dialogue": [
        {"who": "Clerk", "text": "May I see your passport?"},
        {"who": "Passenger", "text": "Here you are. I have one bag to check in."},
        {"who": "Clerk", "text": "Does it have a battery inside?"},
        {"who": "Passenger", "text": "Yes, but I'll take it out and put it in my carry-on."}
      ],
      "question": "What will the passenger do with the battery?",
      "options": ["Check it in", "Leave it at home", "Move it to the carry-on", "Give it to the clerk"],
      "answer": 2,
      "note": "先说包里有电池，最后一句 take it out + carry-on 才是最终处理。"
    }
  ]
}
```

- 每题 `dialogue` 4 句、两人交替，`who` 只做左右气泡标签、`text` 才是朗读内容；`options` 4 个互不重复，`answer` 为 0–3 的下标。
- **答案不能只靠某一句选出来**：每题安排一次「改口 / 补充 / 限制」，3 个干扰项必须来自对话里的中途信息，不能凭空编。
- `note` 用中文大白话、不超过 50 字，点明前后哪两句连起来看才对；用 [05 号提示词](prompts/05-生成情景问答对话.md) 生成。

### 关卡 JSON 格式（第 06 期 · 计时闯关）

```json
{
  "id": "06",
  "title": "机场值机",
  "scene": "赶早班机，在值机柜台办托运",
  "items": [
    {
      "seconds": 18,
      "dialogue": [
        {"who": "Clerk", "text": "May I see your passport?"},
        {"who": "Passenger", "text": "Here you are. One bag to check in."},
        {"who": "Clerk", "text": "Any battery inside?"},
        {"who": "Passenger", "text": "Yes. I'll take it out and keep it with me."}
      ],
      "question": "What will the passenger do with the battery?",
      "options": ["Check it in", "Leave it at home", "Keep it with them", "Give it to the clerk"],
      "answer": 2,
      "note": "先说包里可能有电池，最后一句 take it out + keep it with me 才定下来。"
    }
  ]
}
```

- 在第 05 期 `items[]` 基础上给每题加 `seconds`（18 或 20 秒），其余字段不变；**句子要短，每句 5–10 个词、每题 3–4 句**，保证倒计时内读得完。
- 每题仍安排一次「改口 / 补充 / 限制」，3 个干扰项来自对话里的中途信息；`options` 4 个互不重复，`answer` 为 0–3 的下标，`note` ≤50 字。
- 用 [06 号提示词](prompts/06-生成计时闯关题.md) 一次生成 4 题，再逐题核对；最高分由引擎按 `ogol06.best.<level.id>` 存在本机 `localStorage`，关卡 JSON 不需要写分数字段。

### 关卡 JSON 格式（第 07 期 · 错题本）

```json
{
  "id": "07",
  "title": "图书馆借还",
  "scene": "借书、续借、还书改预约，先听到的那句常不是结论",
  "items": [
    {
      "seconds": 18,
      "dialogue": [
        {"who": "Student", "text": "Can I borrow this book for two weeks?"},
        {"who": "Librarian", "text": "It's on hold, so three days only."},
        {"who": "Librarian", "text": "Actually, your account allows a week. Take it."}
      ],
      "question": "How long can the student keep the book?",
      "options": ["Two weeks", "Three days", "One week", "One day"],
      "answer": 2,
      "note": "先说两周，被告知只借三天，最后账户权限改为一周。",
      "trap": "three days 是中途限制，Actually 之后的一周才是定论。"
    }
  ]
}
```

- 在第 06 期 `items[]` 基础上给每题加 `trap`（中文，点明最容易抢答哪条中途信息、为什么错，≤40 字），其余字段与含义不变。
- `answer` 是**从 0 开始**的正确选项下标；`options` 固定 4 个互不重复，3 个干扰项必须来自对话里真实出现过的中途信息（旧时间、旧地点、旧要求）。
- **答案不能在第一句里**：每题安排一次「先说 A 后改 B」，用 Actually / Sorry / Instead / But 等自然说法；`note` ≤50 字、`trap` ≤40 字。
- 用 [07 号提示词](prompts/07-生成错题辨析题.md) 一次生成 4 题，再逐题核对；错题本由引擎按 `ogol07.wrong` 存在本机 `localStorage`，题号取自「`level.id` + 题号」，关卡 JSON 不需要写任何错题字段；**新关卡请追加在 `levels/index.json` 的 `files` 末尾**，避免老读者的错题记录错位。

### 关卡 JSON 格式（第 08 期 · 练习小结）

```json
{
  "id": "08",
  "title": "图书馆借还",
  "scene": "借书、续借、改预约时间，前台会怎么说",
  "items": [
    {
      "prompt": "想问这本书能借多久",
      "options": [
        "How long can I keep this book?",
        "How long I can borrow this book?",
        "How many time can I borrow this book?",
        "How long is this book borrow?"
      ],
      "answer": 0,
      "tag": "借书",
      "note": "How long can I keep…? 最自然；borrow 不能连用两次。"
    }
  ]
}
```

- 在第 08 期题型里没有对话和朗读：`prompt` 是一句中文需求（≤24 字），`options` 是 4 个互不重复的英文句子，只有 1 个是母语者会自然说出的，另 3 个是常见中式直译错误；`answer` 为 0–3 的下标，4 题下标尽量打散。
- `note` 用中文大白话点出「地道说法是什么、错的那个错在哪」，不出现语法术语，≤40 字；`tag` 固定 2 个字（如 借书 / 续借 / 改约 / 确认），本周小结按它统计「最该补的」薄弱项，4 题至少覆盖 2 个 tag。
- 用 [08 号提示词](prompts/08-生成练习小结题.md) 一次生成 4 题；练习记录由引擎按 `ogol08.log` 存在本机 `localStorage`，关卡 JSON 不需要写任何统计字段。

### 关卡 JSON 格式（第 09 期 · 关卡工坊）

```json
{
  "id": "04",
  "title": "咖啡店改单",
  "scene": "点单后改杯型和座位",
  "items": [
    {
      "prompt": "想改口说：刚才那杯换成小杯",
      "options": [
        "Actually, can I make that a small?",
        "Actually, I change it to small size.",
        "Sorry, I will make it small now.",
        "Can you make small for me?"
      ],
      "answer": 0,
      "tag": "改单",
      "note": "Actually 开头那句最自然；will make it small 像下命令。"
    }
  ]
}
```

- 第 09 期沿用第 08 期的六字段（`prompt` / `options` / `answer` / `tag` / `note`），由关卡工坊负责校验、试玩与导出；一关 1–6 题，建议 4 题。
- 长度上限：`title` ≤10 字、`scene` ≤18 字、`prompt` ≤40 字、单个选项 ≤60 字符、`tag` 1–4 字、`note` ≤50 字；`options` 4 个互不重复，`answer` 为 0–3 的下标且 4 题尽量打散。
- 用 [09 号提示词](prompts/09-生成关卡草稿.md) 出草稿 → 贴进工坊「从 JSON 导入」→ 顶部校验计数全过 → 试玩一遍 → 导出 `0X-关卡名.json` 放进 `games/09-level-workshop/levels/`，并在 `levels/index.json` 的 `files` 末尾登记。
- 草稿自动存在本机 `ogol09.draft`；关卡 JSON 不需要写任何草稿或统计字段。

### 备份信封格式（第 10 期 · 记录搬家）

```json
{
  "app": "one-game-one-lesson",
  "format": 1,
  "exportedAt": "2026-12-19T09:30:00.000Z",
  "data": {
    "ogol07.wrong": ["01/2", "02/1"],
    "ogol08.log": {
      "2026-12-18": { "total": 6, "right": 5, "tags": { "进度": { "total": 6, "right": 5 } } }
    }
  }
}
```

- 顶层四个字段缺一不可：`app` 固定 `one-game-one-lesson`；`format` 为整数版本号（当前 `1`，更高版本会被拒绝）；`exportedAt` 为 ISO 时间；`data` 是非空对象。
- `data` 里只认 4 类 key：`ogol06.best.<关卡id>` / `ogol07.best.<关卡id>`（`{score, streak, at}`）、`ogol07.wrong`（字符串数组，形如 `"01/2"`）、`ogol08.log`（日期 → `{total, right, tags}`，且 `right ≤ total`）、`ogol09.draft`（`{id, title, scene, items[]}`，1–6 题、每题 5 字段）。别的 key 一律报「不认识的记录」。
- 导入是**合并恢复**：新增 / 覆盖 / 相同（跳过）/ 保留本机（备份里没有的不删）；`errors` 非空时一项都不写。
- 要加一种新记录：在 `RULES` 里加一行 `{ test, label, check }`，再在 `sourceOf()` / `describe()` 补人话，不用改 `validateBackup()` / `applyBackup()` 主体。
- 用 [10 号提示词](prompts/10-生成坏备份测试用例.md) 让 AI 出 5 份坏备份 + 1 份好备份，逐份贴进页面「检查备份」验证拦截。

### 成就规则与题库格式（第 11 期 · 成就墙）

```json
{
  "id": "right12",
  "name": "熟能生巧",
  "desc": "累计答对 12 题",
  "goal": 12,
  "rule": "totalRight"
}
```

- 徽章只由「一个统计字段达到一个阈值」判定：`met(b, s)` 即 `b.prog(s) >= b.goal`。可用字段只有 7 个：`totalRight`（累计答对）、`bestStreak`（单局最高连对）、`fastest`（答对一题最短秒数，未答对为 `null`）、`maxComeback`（答错后连对最高题数）、`rounds`（打完的局数）、`perfectRounds`（满分次数）、`wrong`（本局答错数）。
- 加一枚徽章：在 `BADGES` 里加一条 `{ id, name, icon, desc, goal, prog }`，`prog` 从快照 `s` 取上面某个字段（如 `s => s.bestStreak`）；需要特殊进度文案再加可选 `fmt: s => "最快 " + s.fastest.toFixed(1) + "s"`。不用碰界面。
- 换一道题：改 `BANK` 里一条 `{ tag, prompt, options, answer, note }`——`tag` 2 字左右、`prompt` ≤24 字、`options` 4 个互不重复的英文整句、`answer` 0–3 打散、`note` ≤50 字。仍然 6 题一局。
- 本机只存解锁名单 `ogol11.badges`（id 数组）；读回来会过滤不认识的 id、重复项与非字符串，坏 JSON 当空。不要往里存进度。
- 用 [11 号提示词](prompts/11-生成徽章规则.md) 让 AI 按 7 个字段出 8 枚徽章草稿，把每条的 `rule` / `goal` 翻成 `prog` / `goal` 填进 `BADGES`，再打开页面逐枚试亮。

### 每日一题与打卡格式（第 12 期 · 每日一题）

```json
{"id":"d13","tag":"时态","prompt":"I ____ here since 2021.","options":["live","lived","have lived","am living"],"answer":2,"note":"since + 过去时间点，用现在完成时 have lived。"}
```

- 一道题六个字段：`id`（`d01` 起不重复）、`tag`（只能 时态 / 介词 / 搭配 / 词义 / 口语）、`prompt`（英文整句、正好一处 `____`、≤14 词）、`options`（4 个互不重复的选项）、`answer`（0–3）、`note`（≤26 个汉字）。
- 「今天哪一题」由日期算：`POOL[dayNum(今天) % POOL.length]`，同一天任何设备同一题、12 天轮一圈；加题只往 `POOL` 里 push 或 concat，别改 `pickFor()` / `commit()`。
- 本机打卡本 `ogol12.log`：键 `YYYY-MM-DD`，值 `{ qid, pick, ok, at }`（`ok` 为 1 / 0，`pick` 0–3）。当天已有一格就锁题，`commit()` 返回 `fresh: false`——不覆盖、不累加。
- 答完会顺手并入 08 的周报 `ogol08.log`（当天 `total` / `right` / `tags[tag]` 各 +1），答对再把 `"first"` 记进 11 的 `ogol11.badges`；两处都是「读旧值 → 加一笔 → 写回」，写不上只提示、不影响打卡。
- 用 [12 号提示词](prompts/12-生成每日一题.md) 让 AI 再出 8 题：只准用那 5 个 `tag`、`____` 只挖一处、答案 0–3 各出现两次；核对 `id` 不与现有重名再 `POOL = POOL.concat(...)`。
- 10 的备份规则表还没认 `ogol12.log`（拿去校验会报「不认识的记录」）——这是第 12 期最想收的一个 PR。

### 配对题库与最佳格式（第 13 期 · 配对消消）

```json
{"name":"出行问路","pairs":[["How do I get to the station?","去车站怎么走？"],["Is this seat taken?","这个座位有人吗？"]]}
```

- 一关一个对象：`name`（页签上的中文名，2–4 个汉字）+ `pairs`（恰好 8 对，一对一条 `[英文, 中文]`）。
- 一对两条：英文是日常口语整句（≤32 字符，可带问号/句号），中文是自然译法（≤14 个汉字、收尾用全角标点）；两对之间不能换着配也通顺（「要等多久」和「几点退房」别放进同一关），同一个开头句式最多 2 对。
- 编号不用手写：`buildDeck()` 按数组下标自动生成 `pair`，页面上写成 `data-pair`；判定只比这个编号。换一对题只动 `pairs` 里那一项，洗牌、点选、判定、最佳一行都不用碰。
- 加一关：在 `LEVELS` 末尾追加 `{ name: "酒店入住", pairs: [...] }`，页签、进度总数、结算都会跟着变；关卡号就是数组下标（0 起），`ogol13.best` 按这个号存——想插在中间，记得提醒老记录里后面几关的最佳会错位。
- 本机最佳 `ogol13.best`：`{ "0": { "sec": 23.4, "miss": 1 } }`。`sec` 是清台秒数（0–3600，保留一位小数），`miss` 是失误次数（非负整数）；只先比 `miss` 少、再比 `sec` 短才会刷新。读回来逐条校验，坏 JSON / 非对象 / 超范围一律当空。
- 用 [13 号提示词](prompts/13-生成配对题.md) 让 AI 出一关 8 对：只输出二维数组，每对 `[英文, 中文]`；拿回来核对有没有两句英文开头一模一样、有没有一对中文能配两句英文，再整段贴进 `pairs`。

### 对话句表与最佳格式（第 14 期 · 句子排队）

```json
{"id":"a","link":"Hi","role":"开场","en":"Hi, I'd like to move my appointment to Thursday.","zh":"你好，我想把预约改到周四。","why":"开场先说目的：改期"}
```

- 一关 6 句，`lines[]` 本身就是正确顺序，字段六个：`id`（`a`–`f` 不重复）、`link`（`en` 开头 1–3 个词，必须与 `en` 逐字一致）、`role`（开场/转折/因果/步骤/补充/引出/回应/收尾）、`en`（≤16 词、标点完整）、`zh`（自然中文）、`why`（≤26 汉字，不复述整句、不写「第 N 句」）。
- `deal()` 只洗副本，原 `li.lines` 不动；洗完若恰好等于原顺序再洗一次。玩家队列只在 `state.queue`，`checkOrder()` 逐位比 `id` 得到 `flags`，答错只加 `miss`、标红错位并展开 `why`，不清空队列。
- 本机最佳 `ogol14.best`：键 `01`–`09`，值 `{sec, miss}`（`sec` 0–36000、`miss` 0–999 整数）；先比失误、失误一样再比用时；读回逐条校验，坏数据当空。
- 用 [14 号提示词](prompts/14-生成对话排队题.md) 让 AI 再出一关，核对 `link` 前缀与 `en` 一致、六句之间没有换着站也通顺的歧义位置，再在 `LEVELS` 里加一个 `{ id, title, scene, lines }`。

### 对话接龙题库与最佳格式（第 15 期 · 对话接龙）

```json
{"name":"咖啡店加单","start":"Hi, could I get a large black coffee, please?","turns":[{"ask":"Hi, could I get a large black coffee, please?","options":["Sure. Would you like it for here or to go?","Yes, I am.","No, I don't like coffee.","It costs five dollars."],"answer":0,"why":"先接住点单，再问堂食还是外带","reasons":["","上一句不是一般疑问句，不能用 Yes, I am 接","顾客刚点了咖啡，这句自相矛盾","还没确认堂食外带就报价格，顺序跳了"]}]}
```

- 一个场景一个对象：`name`（页签中文名，2–5 字）+ `start`（开场第一句）+ `turns`（恰好 5 轮）。每轮 6 个字段：`ask`（上一句）、`options`（4 个候选）、`answer`（正确下标 0–3）、`why`（正确理由，≤30 字）、`reasons`（4 条错因，正确那条留空字符串）。
- 4 个候选必须语法全对；3 个错项各用不同错法（答非所问、自相矛盾、跳步、重复提问、语气不合场合），不许拿语法错凑数。把 4 个候选分别接在 `ask` 后面读一遍，只能有 `answer` 那一句自然。
- 加一关：在 `SCENES` 末尾追加 `{ name, start, turns: [...] }`，页签、轮次总数、结算都会跟着变；场景号就是数组下标（0 起），`ogol15.best` 按这个号存——想插在中间，记得提醒老记录里后面几关的最佳会错位。
- 本机最佳 `ogol15.best`：`{ "0": { "sec": 23.4, "miss": 1, "bestStreak": 4 } }`。`sec` 0–3600 保留一位小数，`miss`/`bestStreak` 非负整数；先比 `miss` 少，再比 `sec` 短。读回来逐条校验，坏 JSON / 非对象 / 越界键 / 超范围值一律当空。
- 用 [15 号提示词](prompts/15-生成对话接龙.md) 让 AI 出一整个新场景：把主题换成你的，输出严格合法的 JSON 对象；拿回来核对 `turns` 是否 5 轮、`reasons` 是否和 `options` 一一对上，再整段贴进 `SCENES` 末尾。

### 句子门诊格式（第 18 期 · 句子门诊）

```json
{"id":"clinic","name":"门诊","topic":"主谓一致 · 单复数 · 冠词","items":[{"segs":["My brother","go","to the gym","every morning."],"bad":1,"fix":["going","goes","went"],"answer":1,"why":"主语第三人称单数，一般现在时用 goes"}]}
```

- 一关一个对象：`id`（小写英文 2–12 字符、无空格）+ `name`（2–4 字）+ `topic`（≤16 字）+ `items`（恰好 5 例）。
- 一例五个字段：`segs`（恰好 4 段，按顺序用空格拼回去就是原句，标点跟着所在段走）、`bad`（病灶段下标 0–3）、`fix`（3 个只用于替换 `bad` 段的改法）、`answer`（正确改法下标 0–2）、`why`（≤40 字中文讲评）。
- 原句只错一段：除 `bad` 段以外三段必须完全正确；三个 `fix` 候选代回原句读，只有 `answer` 通顺，另两个要是学生真会写出的错改法；5 例的 `bad` 覆盖至少 3 个位置、`answer` 覆盖至少 2 个位置。
- 加一关：在 `CASES` 末尾追加 `{ id, name, topic, items: [...] }`，页签、关卡数、`ogol18.best` 的键都会跟着变；关卡号就是数组下标（0 起）。
- 本机最佳 `ogol18.best`：`{ "0": { "miss": 2, "sec": 18.6 } }`。`miss` 非负整数 ≤99，`sec` 0–3600 保留一位小数；先比 `miss` 少，再比 `sec` 短。读回逐条校验，坏 JSON / 非对象 / 越界键 / 超范围值一律当空。
- 用 [18 号提示词](prompts/18-生成句子门诊病例.md) 让 AI 出一关新病例：把主题换成你的，输出严格合法的 JSON 对象；拿回来把 `segs` 拼回原句、把 `fix` 三个候选逐个代回原句读一遍，再整段贴进 `CASES` 末尾。

### 拼词补全句子格式（第 20 期 · 拼词补全）

```json
{"en":"I look forward to seeing you again.","zh":"期待再次见到你","note":"look forward to 里的 to 是介词，后面接 doing","blanks":[4]}
```

- 一句四个字段：`en`（8–11 个词、句末带标点的完整英文句）、`zh`（≤20 字中文）、`note`（≤30 字中文规则讲评）、`blanks`（长度为 1 的整数数组，是要挖空那个词的 0 起下标）。
- `blanks` 指向的词长度 4–9 个字母，只保留首字母、其余全挖；按空格切词后下标从 0 数起，不得越界；挖空后总槽数 3–10。每关 `items` 恰好 4 句，3 关共 12 句。
- 只改 `LEVELS` 的句子或追加新关（`id` 改成 `l4`，`name` / `topic` 跟着改），页签、关卡数、最佳记录键自动跟随；`buildSentence()` / `typeLetter()` / `finishLevel()` / 存档校验不用碰。
- 本机最佳 `ogol20.best`：`{ "0": { "miss": 2, "sec": 18.6 } }`。`miss` 非负整数 ≤99，`sec` 0–3600 数字；先比 `miss` 少，再比 `sec` 短；读回逐条校验，坏 JSON / 数组外壳 / 越界键 / 小数错字 / 非数字用时一律当空。
- 用 [20 号提示词](prompts/20-生成拼词补全句.md) 让 AI 出一关新句：输出严格合法的 JSON 数组；拿回来按空格数一遍 `blanks` 下标、确认 `zh` 与 `note` 无误，再整关贴进 `LEVELS` 末尾。

### 复习日历排期格式（第 19 期 · 复习日历）

```json
{"id":"c1","key":"look forward to","tag":"固定搭配","front":"look forward to ___","zh":"to 后面接 doing：期待做某事","eg":"I look forward to seeing you again."}
```

- 一张卡六个字段：`id`（`c1`–`c8`，8 张依次编号）、`key`（短名字，≤16 字符、不带 `___`、8 个互不重复，用于「已毕业」和预览列表）、`tag`（考点 2–4 字，至少 4 种、同一个 tag 最多 2 张）、`front`（正面，**恰好一处** `___`）、`zh`（中文答案 + 规则，带冒号，≤28 字）、`eg`（完整例句，≤12 词，句末带标点）。
- 排期状态 `ogol19.sched`：`{ "base": "2026-12-27", "cards": { "c1": { "step": 1, "left": 1 }, … } }`。`base` 是写盘那天（`YYYY-MM-DD`）；`step` 只能是 0–3 的整数（3 = 毕业），`left` 只能是 0–90 的整数（还需几天到期）。`step 0` 和 `step 3` 的 `left` 一律按 0 处理；打开页面时 `left = max(0, left - 经过天数)`，跨天改写立刻按今天重存。坏 JSON / 数组外壳 / 坏 `base` / 非对象卡片 / `step` 或 `left` 越界或非整数，该卡一律回落到 `{ step: 0, left: 0 }`；陌生 id 忽略。
- 只改 `CARDS` 的 `front` / `zh` / `eg` / `key` / `tag` 就行，排期逻辑、跨天结算、存盘校验都不用碰：`STEP_WAIT = [0, 1, 3]` 决定升档后的等待天数，毕业是 `step >= GRAD`。
- 用 [19 号提示词](prompts/19-生成复习卡组.md) 让 AI 出一套 8 张新卡：把主题换成你的，输出严格合法的 JSON 数组；拿回来把 `zh` 的答案填回 `front` 的 `___` 读一遍、对照 `eg` 确认用法一致，再整组替换 `CARDS`。

### 自建卡组格式（第 17 期 · 自定义卡组）

```json
{"name":"我常犯的 6 个错","desc":"从自己错题里挑出来的六句","cards":[{"q":"Could I ___ a large black coffee, please?","options":["having","have","had","to have"],"answer":1,"why":"could 后接动词原形"}]}
```

- 一个卡组：`name`（1–12 字）+ `desc`（≤40 字）+ `cards`（2–20 张）。每张卡 5 个字段：`q`（题干）、`options`（恰好 4 个非空且互不重复的选项）、`answer`（正确下标 0–3）、`why`（解析 1–40 字）。
- 导出走信封格式（与第 10 课备份同一口径）：`{"app":"one-game-one-lesson","format":1,"kind":"deck","exportedAt":"...","data":{卡组}}`；导入时也接受裸卡组，容错 ` ```json ` 围栏，**总是发新 id** 不覆盖本机已有卡组。
- 自建卡组只存本机 `ogol17.decks`（数组，最多 20 副，id 形如 `d` + 4–20 位小写字母数字）。读回逐副 `clean()` → 校验 → 去重，坏卡丢弃；`saveDecks()` 包 `try/catch`，存不了时提示导出 JSON 带走。
- 校验在保存、导出、试玩前都会跑 `validate()`：卡组名/说明长度、卡片数量、题干非空、4 选项不空不重复、`answer` 0–3、解析 1–40 字。任何一条不过，按钮禁用并逐条列出。
- 用 [17 号提示词](prompts/17-生成自建卡组.md) 让 AI 出一整副卡组：输出严格合法的 JSON，6 张卡覆盖选词填空、情景问答、错题辨析各 2 张；拿回来整段粘进导入框点「导入并校验」，过了就能直接抽着练。

### 场景卡组与日志格式（第 16 期 · 场景卡组）

```json
{"id":"transit","name":"出行问路","desc":"问路、乘车、换乘","cards":[{"q":"想问地铁站怎么走，哪句最自然？","options":["…","…","…","…"],"answer":2,"note":"…"}]}
```

- 一副卡组一个对象：`id`（小写英文 2–12 字符、无空格）+ `name`（2–5 字）+ `desc`（≤12 字）+ `cards`（恰好 6 张）。
- 一张卡四个字段：`q`（中文场景提问 ≤30 字）、`options`（4 个互不重复的英文整句）、`answer`（0–3）、`note`（≤40 字讲评）。错项各自错在不同地方：词序、可数不可数（less / fewer）、漏冠词、多介词、固定搭配；同组不能有两张考同一个点。
- 卡的编号是「组 id + 下标」（如 `transit-0`），不随洗牌变；一组 6 张的 `answer` 下标要打散并覆盖至少 3 个位置。
- 加一副卡组：在 `DECKS` 末尾追加 `{ id, name, desc, cards: [...] }`，页签、进度总数、统计都会跟着变；组号就是数组下标，`stats` 与 `ogol16.log` 按这个号存——想插在中间，记得提醒老记录里后面几组会错位。
- 本机日志 `ogol16.log`：`{ "deck": 0, "lastIdx": 2, "stats": { "0": { "right": 5, "wrong": 1, "draws": 6 } } }`。`deck` 在 `0..DECKS.length-1`、`lastIdx` 在 `-1..5`、三个统计为非负整数（≤9999）；读回逐项校验，坏 JSON / 数组 / 越界键 / 负数或小数一律当空。
- 用 [16 号提示词](prompts/16-生成场景卡组.md) 让 AI 出一副卡组：输出严格合法的 JSON 对象；拿回来核对 `cards` 是否 6 张、`answer` 是否打散、`note` 是否说的就是那道题的错点，再整段贴进 `DECKS` 末尾。

### 打字成绩与错词格式（第 21 期 · 打字提速）

```json
{"ogol21.best":{"l1":{"wpm":42,"acc":100,"sec":18}},"ogol21.wrong":["forward","morning"]}
```

- 句子表 `LEVELS` 每句只有 `id`、`zh`、`en`；`clean()` 统一转小写、剥掉句末标点，题面只给中文与词数，不给英文全文。
- 逐词状态三个等长数组：`typedWords`（已拼对）、`badWords`（错词时用户打的内容，未错为 `null`）、`firstOk`（该词是否一次打对）。
- `checkWord()` 只找第一个 `typedWords[i] === ""` 的词；错词把 `firstOk[pos]` 置 `false` 并清空 `typedWords[pos]`，必须打对才前进。
- 计时从第一次敲击开始；准确率 = 一次打对词数 ÷ 本句总词数，每分钟词数 = 完成词数 ÷ 用时分钟；最佳按关比 `wpm` 优先，再比 `acc`、用时。
- `ogol21.best` 按关卡 id 分键，逐关校验 `wpm` 0–300、`acc` 0–100、`sec` 0–3600 均为整数，陌生 id 忽略；`ogol21.wrong` 只收 `ALL_WORDS` 内单词、去重、封顶 40 个；写入包 `try/catch`。
- 用 [21 号提示词](prompts/21-生成打字练习句.md) 出 9 句（3 关各 3 句），核对每句 7–12 词、只含独立英文单词与句末标点、词长逐关递增。

### 意群块与节奏分格式（第 22 期 · 段落节奏）

```json
{"ogol22.best":{"l1":{"score":100,"miss":0,"sec":21}},"ogol22.wrong":["i usually read english"]}
```

- 句子表 `LEVELS` 每关 2 段，每段 `{id, zh, blocks}`，每块 `{text, zh, target, pause}`：`target` 等于 `text` 按空格切出的词数，`pause` 是块末停顿提示（≤8 字）；标点只放块末。
- `clean()` 转小写、剥掉标点、合并连续空格；`ALL_BLOCKS` 收全部 `clean()` 后的块文本，用于校验错句清单。
- 两个时间戳：`startAt` 管整段用时，`blockStart` 管当前块用时，都只在第一次敲击时启动，答对一块后 `blockStart` 归 0。
- `checkBlock()` 只在敲对分支里 `bi++`；错块标红、失误 +1、把正确块记进 `ogol22.wrong`，补对才前进。
- 合拍 = 该块实耗秒数 ≤ `target + 1`；节奏分 = 合拍块数 ÷ 本段块数 × 100；最佳按「分高 → 失误少 → 用时短」更新。
- `ogol22.best` 按关卡 id 分键，逐关校验 `score` 0–100、`miss` 0–99、`sec` 0–3600 均为整数，陌生 id 忽略；`ogol22.wrong` 只收 `ALL_BLOCKS` 内文本、去重、封顶 40 条；写入包 `try/catch`。
- 用 [22 号提示词](prompts/22-生成意群节奏段.md) 出 6 段（3 关各 2 段），逐块核对 `target` 等于词数、3 块拼起来是完整英文长句。

### 内容底线

- 场景要具体（「酒店入住」优于「日常对话」），句子要真能用。
- 不出现品牌、政治、成人、医疗建议类内容。
- 不要改 `index.html` 来加关卡，除非你同时在改引擎——那种 PR 请先在 Issue 里讨论。

## 本地验证清单

- [ ] `python3 -m json.tool levels/你的文件.json` 能通过（JSON 合法）
- [ ] 当期 `levels/index.json` 里登记了文件名
- [ ] 02 期额外：逐句把 `tokens` 拼回去比对 `sentence`；03 期额外：逐句确认 `options[answer]` 与 `sentence` 逐字一致；04 期额外：逐句确认 `sentence.count(blank) == 1`、8 个 `blank` 不重复；05 期额外：逐题确认 `dialogue` 4 句、`options` 4 个互不重复、`answer` 在 0–3 之间，且确有改口或补充；06 期额外：逐题确认 `seconds` 为 18 或 20、`dialogue` 3–4 句且每句 5–10 词、`options` 4 个互不重复、`answer` 在 0–3 之间，且确有改口或补充；07 期额外：逐题确认 `seconds` 为 18 或 20、`dialogue` 3–4 句、`options` 4 个互不重复、`answer` 在 0–3 之间，且答案不在第一句里、确有「先说后改」、`trap` ≤40 字；08 期额外：逐题确认 `prompt` ≤24 字、`options` 4 个互不重复、`answer` 在 0–3 之间并打散、`note` ≤40 字、`tag` 只有 2 个字且至少覆盖 2 个；09 期额外：用关卡工坊打开导出的 JSON 校验计数全过（示例 16 / 16、4 题 28 / 28），`title` ≤10 字、`scene` ≤18 字、`prompt` ≤40 字、选项互不重复且 ≤60 字符、`tag` ≤4 字、`note` ≤50 字，并点「试玩这关」答一遍；11 期额外：新徽章只用 7 个统计字段之一 + 一个整数 `goal`，`id` 不重复，`name` 2–4 字、`desc` ≤14 字；改完打开页面确认能亮、刷新还在、顶部计数跟着变；换题则 4 个选项互不重复、`answer` 0–3 且 `note` ≤50 字；12 期额外：`prompt` 正好一处 `____` 且 ≤14 词、`tag` 在那 5 个里、`options` 4 个互不重复、`answer` 0–3、`note` ≤26 字；改完打开页面确认今天已锁、刷新还在、`ogol12.log` 只有今天一格、08 周报今天多 1 题；14 期额外：`link` 与 `en` 开头逐字一致、`why` ≤26 汉字且不含「第 N 句」、`role` 在 8 类里、六句无歧义可互换；改完打开页面确认待排池 6 句、能入队微调、排错标红讲理由、排对写进 `ogol14.best`；13 期额外：`pairs` 恰好 8 对、每对 `[英文, 中文]` 两条非空字符串、英文 ≤32 字符且是整句、中文 ≤14 汉字、同关没有两对能互换、同一开头句式 ≤2 对；改完打开页面确认 8 对都能配、清台结算出现、重开能重新洗牌、`ogol13.best` 记下 `{sec, miss}`；15 期额外：`turns` 恰好 5 轮、`options` 恰好 4 个且都是语法正确的英文整句、`answer` 0–3、`reasons` 恰好 4 条且只有 `answer` 那条为空、每句 ≤70 字符、只有 `answer` 能自然接上 `ask`；改完打开页面确认答错不推进且给出 `reasons[k]`、答对才追加进 `chat`、通关结算出现、`ogol15.best` 记下 `{sec, miss, bestStreak}`；17 期额外：`name` 1–12 字、`desc` ≤40 字、`cards` 2–20 张、每张 `options` 恰好 4 个且互不重复、`answer` 0–3、`why` 1–40 字；改完打开页面确认校验条通过、能保存到 `ogol17.decks`、导出信封含 `kind:"deck"`、粘回导入框能恢复成新卡组、试玩答错标红可重挑、答对记一笔、抽完出结算；16 期额外：`cards` 恰好 6 张、每张 `options` 恰好 4 个互不重复的英文整句、`answer` 0–3 且一组内覆盖至少 3 个位置、`note` ≤40 字、同组没有两张考同一个点；改完打开页面确认抽满 6 张不重复、答完才多一笔 `draws`、答错给 `note` 讲评、小结出现、重洗不清累计、`ogol16.log` 里 `stats` 记在对应组号下；18 期额外：`items` 恰好 5 例、每例 `segs` 恰好 4 段且拼回原句只错 `bad` 那一段、`fix` 恰好 3 个且只有 `answer` 代回通顺、`answer` 0–2、`why` ≤40 字、5 例的 `bad` 覆盖至少 3 个位置且 `answer` 覆盖至少 2 个位置；改完打开页面确认点错段会封存、误诊 +1、点中病灶出 3 个改法、答对显示整句与讲评、5 例治完出小结、`ogol18.best` 先比误诊再比用时；19 期额外：`CARDS` 恰好 8 张、`id` 为 `c1`–`c8`、`key` 互不重复且 ≤16 字符、`tag` 至少 4 种且同 tag ≤2 张、`front` 恰好一处 `___`、`zh` 带冒号且含规则（≤28 字）、`eg` ≤12 词且句末带标点；排期只认 `step` 0–3 与 `left` 0–90 的整数，脏数据逐张回落成新卡；改完打开页面确认今天 8 张、翻面才有自评按钮、点「想起来了」升档排到明天格、点「忘了」归零回队尾并再次出现、8 张过完出今日小结、刷新后今天剩余 0、把 `base` 改成昨天刷新后到期的卡回到今天、日历「重排」两段确认 3 秒自动取消；20 期额外：`en` 8–11 词且句末带标点、`zh` ≤20 字、`note` ≤30 字、`blanks` 长度 1 且下标不越界、指向词长 4–9 字母、总槽数 3–10、每关恰好 4 句；改完打开页面确认首字母与下划线数对得上、敲错当场标红且游标不动、敲对覆盖红字、已拼对字母不能退格、退格只清错槽、4 句走完出小结、`ogol20.best` 先比错字再比用时、刷新后最佳还在
- [ ] 双击 `index.html`，关卡出现在列表里，能选、能答、能看结算
- [ ] 01 期：四个选项没有重复，答案下标没写错；02 期：词块没有重复、标点没漏；03 期：4 个选项互不重复、答案下标打散；04 期：`blank` 大小写一致、整句只出现一次、不是功能词；05 期：`note` ≤50 字、答案下标打散、干扰项来自对话中途信息；06 期：`note` ≤50 字、答案下标打散、倒计时内读得完；07 期：`note` ≤50 字、`trap` ≤40 字、答案下标打散、3 个干扰项均来自中途信息；08 期：`note` ≤40 字、`tag` 2 字、答案下标打散、选项互不重复；09 期：`note` ≤50 字、`tag` ≤4 字、答案下标打散、选项互不重复、导出前试玩一遍；11 期：`goal` 1–12、`prog` 只读快照不改数据、解锁后刷新仍亮、脏名单只留合法 id、清空要连点两下

## PR 会被怎么处理

每周六集中看一次。小关卡 PR 一般直接合并，较大的改动会在 Issue 里回一句讨论。合并后的关卡会出现在下一期公众号文章里，并署上你的 GitHub ID。

首次贡献请顺手在 PR 描述里留一句「怎么找到这个仓库的」，帮我们判断哪篇文章带来了人。

## 行为准则

正常讨论、就事论事即可。灌水、广告、与项目无关的 PR 会直接关闭。

代码与内容均以 [MIT](LICENSE) 发布，你提交的贡献同样按 MIT 授权。
