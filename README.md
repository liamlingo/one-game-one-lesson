# one-game-one-lesson

**一个游戏，一节课，一份能带走的源码。**

每期做一个能玩的小游戏，配一篇能照着做的教程。源码全部公开、**单文件、零构建、双击就能玩**；关卡数据独立成 JSON，改一行就能提交 PR。

这个仓库是公众号「憧憬致me」的内容实验：把「读完就走」变成「玩一下 → 拿走代码 → 改一关 → 下期回来」。

## 先玩再说

- 在线试玩 01：https://liamlingo.github.io/one-game-one-lesson/games/01-word-quest/
- 在线试玩 02：https://liamlingo.github.io/one-game-one-lesson/games/02-sentence-scramble/
- 在线试玩 03：https://liamlingo.github.io/one-game-one-lesson/games/03-audio-choice/
- 在线试玩 04：https://liamlingo.github.io/one-game-one-lesson/games/04-dictation-fill/
- 在线试玩 05：https://liamlingo.github.io/one-game-one-lesson/games/05-dialogue-quiz/
  （GitHub Pages 已开启，main / root）
- 本地运行：

```bash
git clone https://github.com/liamlingo/one-game-one-lesson.git
cd one-game-one-lesson
open games/01-word-quest/index.html   # macOS；Windows 直接双击
# 或第 02 期：open games/02-sentence-scramble/index.html
# 或第 03 期：open games/03-audio-choice/index.html
# 或第 04 期：open games/04-dictation-fill/index.html
# 或第 05 期：open games/05-dialogue-quiz/index.html
```

不需要 npm、不需要构建、不需要联网（第 03、04、05 期朗读走浏览器自带语音合成，也不需要 API key）。

## 第一期：Word Quest · 英语场景闯关

把「用 AI 练英语」的五个动作做成了关卡：只演一个场景、每轮只改一处、存下错句明天重说。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/01-word-quest/index.html` |
| 关卡数据（PR 主要改这里） | `games/01-word-quest/levels/*.json` |
| 图文教程 | `docs/01-教程.md` |
| 可认领的小任务 | `docs/GOOD-FIRST-ISSUES.md` |

## 第二期：Sentence Scramble · 句子排序

把四选一换成拖拽拼句：词块打乱，桌面拖、手机点，拼回一句自然的英语。教程讲怎么用 AI 一次造 8 句、怎么把新玩法塞进同一个单文件结构。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/02-sentence-scramble/index.html` |
| 关卡数据（PR 主要改这里） | `games/02-sentence-scramble/levels/*.json` |
| 图文教程 | `docs/02-教程.md` |
| 批量造题提示词 | `prompts/02-批量造排序题.md` |
| 公众号文章 | `articles/02-公众号文章.html` |

## 第三期：Audio Choice · 听音选句

浏览器念一句，你从四个只差一两个词的选项里挑出听到的那句。朗读用 `speechSynthesis`，不联网、不调外部 API；关卡仍是 `sentences[]`，新增 `options` / `answer`。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/03-audio-choice/index.html` |
| 关卡数据（PR 主要改这里） | `games/03-audio-choice/levels/*.json` |
| 图文教程 | `docs/03-教程.md` |
| 批量造听辨题提示词 | `prompts/03-生成听音选句关卡.md` |
| 公众号文章 | `articles/03-公众号文章.html` |

五期关卡格式不同（`rounds[]` vs `sentences[]` + `tokens` vs `sentences[]` + `options`/`answer` vs `sentences[]` + `blank` vs `items[]` + `dialogue[]`），提 PR 前先看 [CONTRIBUTING.md](CONTRIBUTING.md) 的当期对照表。

## 第四期：Dictation Fill · 听写填空

浏览器念一句，句子里挖掉一个词，你把它敲回去。答案由前端 `norm()` 校验（抹平大小写、标点、空格），朗读仍是 `speechSynthesis`；关卡仍是 `sentences[]`，新增 `blank`。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/04-dictation-fill/index.html` |
| 关卡数据（PR 主要改这里） | `games/04-dictation-fill/levels/*.json` |
| 图文教程 | `docs/04-教程.md` |
| 批量造听写题提示词 | `prompts/04-生成听写挖空题.md` |
| 公众号文章 | `articles/04-公众号文章.html` |

## 第五期：Dialogue Quiz · 情景问答

读四句对话，再答一道必须连着前后句才能选对的理解题。朗读用 `u.onend` 逐句接力，`seqToken` 防止连点串台，答案由前端判定；关卡从 `sentences[]` 升级为 `items[]` + `dialogue[]` / `question` / `options` / `answer`。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/05-dialogue-quiz/index.html` |
| 关卡数据（PR 主要改这里） | `games/05-dialogue-quiz/levels/*.json` |
| 图文教程 | `docs/05-教程.md` |
| 多轮对话题提示词 | `prompts/05-生成情景问答对话.md` |
| 公众号文章 | `articles/05-公众号文章.html` |

## 第六期：Timed Challenge · 计时闯关

按下开始，倒计时与朗读一起走；答对连对加分，最高分只存在本机浏览器。倒计时用 `Date.now()` 算剩余避免后台节流，`localStorage` 读写包 `try/catch`，结算页一键「再来一局」，仍然零 API、单文件。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/06-timed-challenge/index.html` |
| 关卡数据（PR 主要改这里） | `games/06-timed-challenge/levels/*.json` |
| 图文教程 | `docs/06-教程.md` |
| 计时闯关题提示词 | `prompts/06-生成计时闯关题.md` |
| 公众号文章 | `articles/06-公众号文章.html` |

## 第七期：Wrong Book · 错题本与只练错题

答错（含超时）自动记进本机 `localStorage` 错题本，下次打开一键「只练错题」，在错题模式答对才移出。题号用「关卡 id + 题号」保证跨刷新稳定，错题本读写都包 `try/catch`，两种模式共用同一套播放引擎，仍然零 API、单文件。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/07-wrong-book/index.html` |
| 关卡数据（PR 主要改这里） | `games/07-wrong-book/levels/*.json` |
| 图文教程 | `docs/07-教程.md` |
| 错题辨析题提示词 | `prompts/07-生成错题辨析题.md` |
| 公众号文章 | `articles/07-公众号文章.html` |

## 第八期：Practice Summary · 练习小结与本周打卡

每答完一题自动记一笔「今天练了几题、对了几题、哪类题」，本周小结打开就能看：本周题数、正确率、打卡 N/7 天、连续打卡、7 根柱子和最该补的薄弱场景。日期按本机日历（周一算一周开始），记录只存本机 `localStorage`，仍然零 API、单文件。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/08-practice-summary/index.html` |
| 关卡数据（PR 主要改这里） | `games/08-practice-summary/levels/*.json` |
| 图文教程 | `docs/08-教程.md` |
| 练习小结题提示词 | `prompts/08-生成练习小结题.md` |
| 公众号文章 | `articles/08-公众号文章.html` |

## 第九期：Level Workshop · 关卡工坊

不会手写 JSON，也能给这系列加一关：在页面上填一关（1–6 题，建议 4 题），顶部实时显示「校验通过 N / N」，哪题哪格不合格用红字指出来，全部通过才能试玩和导出。贴进 AI 草稿会先剥围栏、找花括号、坏 JSON 不炸页面；导出的 JSON 直接放进 `levels/` 就能提 PR。仍然零 API、单文件，草稿只存本机 `localStorage`。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/09-level-workshop/index.html` |
| 示例关卡（PR 主要改这里） | `games/09-level-workshop/levels/*.json` |
| 图文教程 | `docs/09-教程.md` |
| 关卡草稿提示词 | `prompts/09-生成关卡草稿.md` |
| 公众号文章 | `articles/09-公众号文章.html` |

## 第十期：Record Mover · 记录搬家

把 06–09 课留在本机 `localStorage` 里的最高分、错题本、周报和关卡草稿，打包成一个带版本号（`app` / `format` / `exportedAt` / `data`）的 JSON 带走；换台设备贴回来，先整份校验、先预览「新增 / 覆盖 / 跳过 / 保留」，再确认恢复。导入是合并恢复，不删本机多出来的记录；坏文件挡在门外，写一半失败按快照回滚。仍然零 API、单文件。

| 内容 | 位置 |
|---|---|
| 工具本体（单文件） | `games/10-record-mover/index.html` |
| 图文教程 | `docs/10-教程.md` |
| 坏备份测试用例提示词 | `prompts/10-生成坏备份测试用例.md` |
| 公众号文章 | `articles/10-公众号文章.html` |

## 第十一期：Badge Wall · 成就墙

6 道日常口语题一局，8 枚徽章——开张大吉、三连对、光速作答、逆风翻盘、有始有终、满分通关、三局老手、熟能生巧。每枚徽章在 `BADGES` 表里就是一条规则（`goal` + `prog(s)`），每答一题统一判一遍，达标当场点亮；本机只存一份「已解锁 id 列表」（`ogol11.badges`），读回来先过滤不认识的与重复的。仍然零 API、单文件。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/11-badge-wall/index.html` |
| 图文教程 | `docs/11-教程.md` |
| 徽章规则提示词 | `prompts/11-生成徽章规则.md` |
| 公众号文章 | `articles/11-公众号文章.html` |

## 第十二期：Daily Question · 每日一题

题池 12 道，日期直接算题号（`POOL[dayNum(今天) % 12]`）：同一天在哪台设备打开都是同一题，答过当天就锁、刷新不能重来；答完顺手并进 08 的周报、答对点亮 11 的「开张大吉」，下面一张月历按打卡本画出深色格与连签。仍然零 API、单文件。

| 内容 | 位置 |
|---|---|
| 工具本体（单文件） | `games/12-daily-question/index.html` |
| 图文教程 | `docs/12-教程.md` |
| 每日一题提示词 | `prompts/12-生成每日一题.md` |
| 公众号文章 | `articles/12-公众号文章.html` |

## 第十三期：Pair Match · 配对消消

左栏 8 张英文、右栏 8 张中文各自打乱（Fisher–Yates 只洗副本），点一张英文再点它对应的中文，同编号就两张一起消掉；同栏换选、同张取消、跨栏才判定，点错红 0.65 秒期间锁住、不让第三张插进来；清台后先比失误再比用时，最佳只存在本机 `ogol13.best`。3 关 24 对（出行问路 / 餐厅点单 / 办公沟通）。仍然零 API、单文件。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/13-pair-match/index.html` |
| 图文教程 | `docs/13-教程.md` |
| 配对题提示词 | `prompts/13-生成配对题.md` |
| 公众号文章 | `articles/13-公众号文章.html` |

## 第十四期：Sentence Queue · 句子排队

三关 18 句短对话被打乱，靠句首衔接词（Actually / However / So / By the way）和「开场—转折—回应—收尾」的逻辑排回顺序。正确顺序只存在 `LEVELS[].lines`，洗牌只洗副本，玩家队列只动 `state.queue`；点句入队、↑↓ 微调、排满提交，排错标红并逐句讲出 `why`。仍然零 API、单文件。

| 内容 | 位置 |
|---|---|
| 工具本体（单文件） | `games/14-sentence-queue/index.html` |
| 图文教程 | `docs/14-教程.md` |
| 对话排队题提示词 | `prompts/14-生成对话排队题.md` |
| 公众号文章 | `articles/14-公众号文章.html` |

## 第十五期：Dialogue Relay · 对话接龙

3 个场景各 5 轮，只给上一句，从 4 个语法都对的候选里挑最得体的下一句；3 个干扰项分别是答非所问、自相矛盾、跳步。答错不推进对话、只标红并逐条讲清 `reasons[k]`，允许立刻重挑；答对才把那句 `push` 进 `chat`。最佳按场景存在 `ogol15.best`，先比失误再比用时，读回来逐条校验。仍然零 API、单文件。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/15-dialogue-relay/index.html` |
| 图文教程 | `docs/15-教程.md` |
| 对话接龙提示词 | `prompts/15-生成对话接龙.md` |
| 公众号文章 | `articles/15-公众号文章.html` |

## 第十六期：Scene Deck · 场景卡组

四副场景卡组（出行问路 / 咖啡点单 / 酒店入住 / 办公沟通）各 6 张，随机抽一张、答完记一笔；`shuffle()` 只洗副本，抽完自动重洗并避开上一张；答对答错都 `record` 一笔、答完给 `note` 讲评，答错不锁死；抽满 6 张出小结。记录只存一个 `ogol16.log`（`deck`/`lastIdx`/`stats` 按组存 `right`/`wrong`/`draws`），读回逐项校验。仍然零 API、单文件。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/16-scene-deck/index.html` |
| 图文教程 | `docs/16-教程.md` |
| 场景卡组提示词 | `prompts/16-生成场景卡组.md` |
| 头条文章 | `articles/16-头条文章.html`（本期发今日头条：单文件 4 个复制按钮） |

## 第十七期：Deck Studio · 自定义卡组

第 16 课是抽别人打包好的卡组，这一课自己出题：左栏填卡组名、题干、4 个选项、正确答案和一句解析，右栏导入与试玩。一份数据两处用（编辑器与试玩器读同一个对象）；`validate()` 实时校验、错误挡在保存之前；自建卡组只存本机 `ogol17.decks`，读回逐副校验；导出按第 10 课的信封格式（`app` / `format` / `kind:"deck"` / `data`），导入容错 ` ```json ` 围栏并总发新 id；试玩沿用第 16 课的 Fisher–Yates 抽卡引擎。仍然零 API、单文件。

| 内容 | 位置 |
|---|---|
| 工具本体（单文件） | `games/17-deck-studio/index.html` |
| 图文教程 | `docs/17-教程.md` |
| 自建卡组提示词 | `prompts/17-生成自建卡组.md` |
| 公众号文章 | `articles/17-公众号文章.html` |

## 第十八期：Sentence Clinic · 句子门诊

一句带错的英文切成 4 段，只错一段：先读整句、点出病灶段，再从 3 个改法里选一个把整句缝回去。点错段当场封存并记一次误诊（不锁死整题，封存满 3 段后提示只剩一段）；点中病灶进入处方阶段，`pickFix` 错选标红禁用、答对用 `curedSentence()` 只替换 `bad` 段并显示改好的整句＋`why` 讲评。三关各 5 例共 15 例；每关最佳只存 `ogol18.best`（`{ miss, sec }`，先比误诊再比用时），读回逐项筛脏。仍然零 API、单文件。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/18-sentence-clinic/index.html` |
| 图文教程 | `docs/18-教程.md` |
| 句子门诊提示词 | `prompts/18-生成句子门诊病例.md` |
| 头条文章 | `articles/18-头条文章.html`（本期发今日头条：单文件 4 个复制按钮） |

## 第十九期：Review Calendar · 复习日历

8 张卡来自第 18 课最容易再错的规则，每张只存两个整数：`step` 档位（连续想起到第几步）和 `left`（还有几天到期）。`STEP_WAIT = [0, 1, 3]`：第 0 步今天过完等 1 天（明天）、第 1 步等 3 天（第 4 天）、第 2 步过完 `step` 到 3 毕业不再排期。`dueIdsAt(n)` 只认 `step < 3 && left === 0`；今天到期为 0 时队列为空，不塞新卡凑数。卡面先回忆再翻面自评：`answer(true)` 升一档（`left` 取 `STEP_WAIT[nxt]`），`answer(false)` 打回 `{ step: 0, left: 0 }` 并 `queue.push(id)` 排回今天队尾、当天再答对一次才排到明天。隔几天再打开，`elapsed = dayDiff(base, today)`，`left` 减掉经过天数、小于 0 归 0，跨天改写立刻按今天重存；读回逐项校验 `step` / `left`，坏 JSON、数组外壳、越界档位、小数天数一律当新卡。排期只存本机 `ogol19.sched`（`{ base, cards: { c1: { step, left } } }`），7 天日历可预览未来到期卡，「重排」两段确认 3 秒自动取消。仍然零 API、单文件。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/19-review-calendar/index.html` |
| 图文教程 | `docs/19-教程.md` |
| 复习卡提示词 | `prompts/19-生成复习卡组.md` |
| 头条文章 | `articles/19-头条文章.html`（本期发今日头条：单文件 4 个复制按钮） |

## 第二十期：Spell Completion · 拼词补全

一句话只留首字母和空格数，按 blanks 下标把词里首字母之后的每个字母展开成扁平槽表 slots，逐字母敲回整句。typeLetter() 只接单个 a–z：拼对写入槽、ok=true、cur++；拼错写入槽、bad=true、miss++，但游标不前进，下一次直接敲对的覆盖红字，不用退格。backspace() 只清当前错槽，已拼对字母不可回退，避免删对重敲刷低统计；「朗读原句」调用浏览器原生 speechSynthesis，零 API。3 关各 4 句共 12 句（固定搭配 / 时态语态 / 从句连词）；每关最佳只存 ogol20.best（{ miss, sec }，先比错字再比用时），读回逐项校验。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/20-spell-completion/index.html` |
| 图文教程 | `docs/20-教程.md` |
| 拼词题提示词 | `prompts/20-生成拼词补全句.md` |
| 头条文章 | `articles/20-头条文章.html`（本期发今日头条：单文件 4 个复制按钮） |

## 第二十一期：Typing Speed · 打字提速

3 关 9 句，每句给中文、逐词计时打字，空格或回车提交一个词。`clean()` 统一转小写剥标点，逐词用 `===` 比对：拼错红标显示「你打了 X → 正确是 Y」，记进错词清单但**不跳过、不代填**，打对才前进；`startAt` 只在第一次敲击时启动，发呆不计入。另设 `firstOk` 记录每个词是否一次打对，准确率按「一次打对词数 ÷ 总词数」，每分钟词数按「完成词数 ÷ 用时分钟」。最佳成绩按关存 `ogol21.best`（`{l1:{wpm,acc,sec},…}`），错词存 `ogol21.wrong`；读回逐关逐字段校验，坏关卡丢弃、合法关卡保留，错词表只收词表内单词。「重排全部」两段确认 3 秒自动取消。仍然零 API、单文件。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/21-typing-speed/index.html` |
| 图文教程 | `docs/21-教程.md` |
| 打字练习句提示词 | `prompts/21-生成打字练习句.md` |
| 公众号文章 | `articles/21-公众号文章.html`（Claw 主文件 `开源游戏第21课_公众号文章.html`） |

## 第二十二期：Phrase Rhythm · 段落节奏

3 关 6 段，每段把长句按「意群」切成 3 块，每块给目标秒数（等于该块词数）与块末停顿提示。逐块整串输入、回车提交，`clean()` 剥标点合并空格后比对：敲对记该块实耗秒数，≤ `target + 1` 判「合拍」、否则「偏慢」，并提示下一处停顿；敲错标红显示「你打了 X → 正确是 Y」、记进错句清单但**不跳过、不代填**，补对才前进。段计时 `startAt` 与块计时 `blockStart` 分开，都只在第一次敲击时启动。节奏分＝合拍块数 ÷ 块数 × 100，按关存 `ogol22.best`（`{l1:{score,miss,sec},…}`），错句存 `ogol22.wrong`；读回逐关逐字段校验，错句按题内块文本过滤去重。附「听整句节奏」（原生 `speechSynthesis`），两段确认重排。仍然零 API、单文件。

| 内容 | 位置 |
|---|---|
| 游戏本体（单文件） | `games/22-phrase-rhythm/index.html` |
| 图文教程 | `docs/22-教程.md` |
| 意群节奏段提示词 | `prompts/22-生成意群节奏段.md` |
| 公众号文章 | `articles/22-公众号文章.html`（Claw 主文件 `开源游戏第22课_公众号文章.html`） |

## 目录结构

```
one-game-one-lesson/
├── README.md
├── LICENSE              # MIT，放心带走
├── CONTRIBUTING.md       # 怎么提 PR
├── .github/ISSUE_TEMPLATE/  # 新关卡 / bug / 想法
├── games/
│   ├── 01-word-quest/        # 第 01 期：四选一
│   ├── 02-sentence-scramble/ # 第 02 期：句子排序
│   ├── 03-audio-choice/      # 第 03 期：听音选句
│   ├── 04-dictation-fill/    # 第 04 期：听写填空
│   ├── 05-dialogue-quiz/     # 第 05 期：情景问答
│   ├── 06-timed-challenge/   # 第 06 期：计时闯关
│   ├── 07-wrong-book/        # 第 07 期：错题本与只练错题
│   ├── 08-practice-summary/  # 第 08 期：练习小结与本周打卡
│   │   ├── index.html        # 双击即玩
│   │   └── levels/           # 关卡 JSON + index.json 清单
│   ├── 09-level-workshop/    # 第 09 期：关卡工坊（填表校验导出 JSON）
│   │   ├── index.html        # 双击即用
│   │   └── levels/           # 示例关卡 + index.json 清单
│   ├── 10-record-mover/      # 第 10 期：记录搬家（备份导出 / 校验 / 恢复）
│   │   └── index.html        # 双击即用
│   ├── 11-badge-wall/        # 第 11 期：成就墙（规则表 / 自动点亮 / 只存名单）
│   │   └── index.html        # 双击即玩
│   ├── 12-daily-question/    # 第 12 期：每日一题（日期题号 / 当天锁题 / 打卡日历）
│   │   └── index.html        # 双击即玩
│   ├── 13-pair-match/        # 第 13 期：配对消消（左右两栏 / 同编号配对 / 锁定与最佳）
│   │   └── index.html        # 双击即玩
│   ├── 14-sentence-queue/    # 第 14 期：句子排队（衔接词 / 入队微调 / 逐句讲理由）
│   │   └── index.html        # 双击即玩
│   ├── 15-dialogue-relay/    # 第 15 期：对话接龙（语用干扰项 / 错因逐条 / 最佳校验）
│   │   └── index.html        # 双击即玩
│   ├── 17-deck-studio/       # 第 17 期：自定义卡组（表单校验 / 存本机 / 导入导出 / 试玩）
│   │   └── index.html        # 双击即用
│   ├── 18-sentence-clinic/   # 第 18 期：句子门诊（分段病灶 / 误诊封存 / 三选一处方 / 最佳校验）
│   │   └── index.html        # 双击即玩
│   ├── 19-review-calendar/   # 第 19 期：复习日历（档位 step / 倒计时 left / 到期才抽 / 跨天结算）
│   │   └── index.html        # 双击即玩
│   └── 20-spell-completion/  # 第 20 期：拼词补全（blanks 挖空 / 扁平槽表 / 逐字母判定 / 错字标红覆盖）
│       └── index.html        # 双击即玩
│   └── 21-typing-speed/     # 第 21 期：打字提速（逐词计时 / 错词标红不跳过 / 词分与准确率 / 分关最佳）
│       └── index.html        # 双击即玩
│   └── 22-phrase-rhythm/    # 第 22 期：段落节奏（意群分块 / 块计时 vs 目标秒数 / 停顿提示 / 节奏分）
│       └── index.html        # 双击即玩
│   └── 24-shadow-tape/      # 第 24 期：跟读对比（听原句 / 录音回放 / 三档自评 / 按关存档）
│       └── index.html        # 双击即玩
│   └── 25-intonation-tone/  # 第 25 期：语调起伏（升调疑问 / 降调断定 / 尾音滑音 / 一次听对才计分）
│       └── index.html        # 双击即玩
├── docs/
│   ├── 01-教程.md / 02-教程.md / 03-教程.md / 04-教程.md / 05-教程.md / 06-教程.md / 07-教程.md / 08-教程.md / 09-教程.md / 10-教程.md / 11-教程.md / 12-教程.md / 13-教程.md / 14-教程.md / 15-教程.md / 17-教程.md / 18-教程.md / 19-教程.md / 20-教程.md / 21-教程.md / 22-教程.md / 24-教程.md / 25-教程.md
│   ├── SYNC.md              # 四件套同步契约与发布清单
│   └── GOOD-FIRST-ISSUES.md
├── prompts/                 # 读者整段复制的提示词原文（各期一份）
└── articles/                # 各期公众号文章（学习类版式，配图在 images/）
```

每期四件套（**代码 / 步骤 / 提示词 / 文章**）同源同编号，改一处要同步其余三处，规则见 [docs/SYNC.md](docs/SYNC.md)。每加一期只加一个 `0N` 编号，仓库定位不用改。

## 怎么参与

1. **提关卡**：在**当期** `levels/` 加一个 JSON，并在当期 `levels/index.json` 登记一行 → 提 PR。不用碰 `index.html`（十六期格式不同，见 CONTRIBUTING）。
2. **报 bug / 提想法**：用 Issue 模板，[选一个 `good first issue`](docs/GOOD-FIRST-ISSUES.md) 也行。
3. 被合并的关卡会写进下一期文章，并署上你的 GitHub ID。

详细规则见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 节奏与指标

每周一期，固定周六集中处理 Issue 和 PR。看四件事：star、Issue/PR 数与合并数、教程页点击、关注转化。

## 许可证

[MIT](LICENSE) — 可以拿走、改、商用，保留版权声明即可。
