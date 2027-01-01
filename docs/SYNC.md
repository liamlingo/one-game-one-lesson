# 四件套同步契约

> 一期内容 = 代码 + 步骤 + 提示词 + 公众号文章。**同源、同编号、同术语**。
> 改一处，其余三处必须同步改；不允许「文章先发、仓库后补」。

## 为什么

读者是沿着「文章看到 → 点开试玩 → 照教程做 → 复制提示词 → 提 PR」这条路径走的。任何一处对不上（文章里的代码是旧版、步骤少了一步、提示词字段和 JSON 格式不一致、链接指向上一期），信任就断在这一环，后面的关注与贡献也就没了。

## 四件套与目录

| 资产 | 位置 | 唯一职责 |
|---|---|---|
| 代码 | `games/0N-xxx/index.html`、`levels/` | 可运行、零构建；关卡数据的格式由此定义 |
| 步骤 | `docs/0N-教程.md` | 五步拆解、关键代码逐行、动手任务、常见坑 |
| 提示词 | `prompts/0N-用途.md` | 读者整段复制的提示词原文（**唯一来源**） |
| 文章 | `articles/0N-公众号文章.html` | 公众号推文，学习类版式，含引导三件套 |

公众号文章也可放在本地 Claw 工作区（`<前缀>_公众号文章.html`）；放哪里都要在当期状态表里登记路径。

## 编号规则

- 每期一个 `0N`：`games/0N-xxx/`、`docs/0N-教程.md`、`prompts/0N-*.md`、`articles/0N-*.html`。
- 加一期只加编号，不改仓库定位；README 首行固定「一个游戏，一节课，一份能带走的源码」。
- 关卡文件用小写英文＋连字符（`04-airport.json`），并登记进 `levels/index.json`。

## 同步硬规则

1. 文章里的**代码区必须是 mdnice 编辑器结构的 `<pre data-tool="mdnice编辑器">` + `<code>` 代码块**，内容来自当期 `index.html` 或 `levels/*.json` 的对应行，由 `make-code-window.js` 按 `code_windows.json` 的 start/end 标记从源码逐字抽取生成，不能手改得更「好看」。左上角 mac 三圆点是 mdnice 公共 SVG 背景图（`mmbiz_svg`），One Dark `#282c34`/`#abb2bf`，`<pre>` 带 `box-shadow`，换行 `<br/>`、缩进 `&nbsp;`。**为什么是 `<pre><code>`**：微信编辑器把它当代码块处理，复制/换行/缩进才正常；`section/p/span` 拼的普通段落只是看起来像，后台实测「还是不行」。2026-12-24 探针草稿 `draft/add` → `draft/get` 实测完整保留 `<pre>`/`<code>`/`data-tool`/`background-image`/`box-shadow`/`<br/>`/`&nbsp;`。**禁止把代码做成图片**（不能选中复制、不能搜索、无法与源码同步）。参考实现：`https://mp.weixin.qq.com/s/q9UjF53OG0rQVQu92UOKlQ`。
2. 文章步骤数 = 教程步骤数，编号与标题一致（STEP 01…0N）。
3. 文章展示的提示词全文 = `prompts/0N-*.md` 原文；教程**不复制第二份**，只引用该文件。
4. 提示词里描述的字段（`id` / `title` / `scene` / `rounds` / `answer` 0-based / `options` 4 个 / `fix` 只改一处 / `note` 白话）必须与代码实际读取的格式、关卡 JSON 一致。
5. 场景名、文件名、链接、Issue 清单条目、下期预告主题，四份资产里写法一致。
6. 代码改了 → 按「教程对应行 → 提示词字段说明 → 文章代码区」顺序回查一遍（重跑 `make-code-window.js` 即同步）。

## 学习类文章版式（固定顺序）

课程报头（第N课/目标/耗时/成果）→ 先看成果（试玩地址）→ STEP 步骤卡（含 mdnice mac 窗口代码块＋验收）→ 提示词卡 → 动手任务 → 常见坑 → 本期 good first issue → 下期预告 → **引导三件套** → 商品推荐区块（带广告标识）→ 免责。

版式骨架：`/Users/qin/WorkBuddy/Claw/学习类文章版式模板.html`（内联样式，微信兼容，含 mdnice `<pre><code>` 样板）。配图仍按项目规则：封面单独生图＋5 张中文信息卡，信息卡须绑定具体步骤／代码／提示词，做成可照抄的学习卡；代码区为 `<pre><code>` 真实 HTML（不占图片名额、圆点走 SVG 背景图），由 `make-code-window.js` 生成并以 `CODE-BEGIN/END` 包裹，发布脚本提交前剥掉标记；IMAGES 只登记 6 张配图。

## 引导三件套（文末固定，顺序不变）

1. **点赞 / 在看**：「省了你一点时间，点个赞／在看，让我知道这类教程值得继续做。」
2. **关注后续**：给明确的下一课主题，不空喊求关注。
3. **提交自己的页面到 GitHub**：仓库地址 + `CONTRIBUTING.md` + `GOOD-FIRST-ISSUES.md` 三个入口，写清「改一个 JSON 就能提 PR」「被合并会署上 GitHub ID」。

**禁止**：关注后回复关键词领源码、转发截图换资源、关注才给链接等诱导行为。源码与仓库地址始终直接公开；GitHub 链接作为正文信息给出，不做交易外链、不放二维码诱导。

## 发布前 Checklist

- [ ] 四件套编号一致、术语一致、链接指向当期
- [ ] 代码区为 `<pre><code>`、每行由当期源码逐字抽取、1 个 SVG 圆点背景／窗口；步骤数 = 教程步骤数；图片总数 = 发布脚本 IMAGES 数（6）；发布内容无 CODE-BEGIN/END 标记
- [ ] 提示词全文 = `prompts/0N-*.md`
- [ ] 试玩页能加载全部关卡（用 http server 或 Pages 实测，不是只看本地双击的 fallback）
- [ ] 引用参考文时：`<a href="https://mp.weixin.qq.com/s/短链">` ＋ 明文短链各一份，区块写清「参考了什么」（微信会自动转 `wechat_redirect` 规范内链）
- [ ] 引导三件套齐全，无诱导关注/分享表述
- [ ] 商品推荐区块＋广告标识在位
- [ ] 6 张中文信息卡绑定具体步骤，封面单独生成；mac 代码块有 SVG 三圆点背景＋底部源码路径，且是真实 HTML 文字（非图片）
- [ ] 摘要 ≤120 字，推草稿后按标题＋media_id 双重验证，**只推草稿不群发**
- [ ] 下方「当期状态表」更新

## 当期状态表

| 期 | 代码 | 步骤 | 提示词 | 文章 | 状态 |
|---|---|---|---|---|---|
| 01 | `games/01-word-quest/` | `docs/01-教程.md` | `prompts/01-生成关卡.md` | `articles/01-公众号文章.html`（Claw 主文件 `开源游戏第01课_公众号文章.html`） | **已同步**：3 个 mdnice `<pre><code>` 代码块、27 行代码逐字核对源码 0 处不一致、提示词全文一致、STEP 5 步＝教程 5 步；已推微信草稿（NO. 061，media_id 尾 `wnSrNJw35lENd`，6 图），配图副本在 `articles/images/` |
| 02 | `games/02-sentence-scramble/` | `docs/02-教程.md` | `prompts/02-批量造排序题.md` | `articles/02-公众号文章.html`（Claw 主文件 `开源游戏第02课_公众号文章.html`） | **已同步**：3 个 mdnice `<pre><code>` 代码块、29 行代码逐字核对源码 0 处不一致、提示词全文（524 字）一致、STEP 5 步＝教程 5 步；文中「做法参考」引用 mdnice 实例文章（微信自动转规范内链）；已推微信草稿（NO. 062，media_id 尾 `LAVUvWMdr72gPTUE`，6 图），`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务 |
| 03 | `games/03-audio-choice/` | `docs/03-教程.md` | `prompts/03-生成听音选句关卡.md` | `articles/03-公众号文章.html`（Claw 主文件 `开源游戏第03课_公众号文章.html`） | **已同步**：3 关 12 句听辨题，3 个 mdnice `<pre><code>` 代码块（47 行逐字核对源码 0 处不一致）、提示词全文（651 字）一致、STEP 5 步＝教程 5 步；封面 v2 竖版＋5 张中文信息卡（深墨蓝＋琥珀橙）；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 实测播放/调速/答错重选/下一句 0 报错；已推微信草稿（NO. 063，media_id 尾 `SC087vrWkF`，6 图；摘要 102 字），商品卡待后台手动插卡后群发 |
| 04 | `games/04-dictation-fill/` | `docs/04-教程.md` | `prompts/04-生成听写挖空题.md` | `articles/04-公众号文章.html`（Claw 主文件 `开源游戏第04课_公众号文章.html`） | **已同步**：3 关 12 句听写题，3 个 mdnice `<pre><code>` 代码块（51 行逐字核对源码 0 处不一致）、提示词全文（650 字）一致、STEP 5 步＝教程 5 步；封面 v2 竖版＋5 张中文信息卡（深靛蓝＋珊瑚橙＋青绿）；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 实测挖空/大小写标点抹平/答错重填/调速连点 0 报错；已推微信草稿（NO. 064，media_id 尾 `RPkFoTugM`，6 图；摘要 109 字），商品卡待后台手动插卡后群发 |
| 05 | `games/05-dialogue-quiz/` | `docs/05-教程.md` | `prompts/05-生成情景问答对话.md` | `articles/05-公众号文章.html`（Claw 主文件 `开源游戏第05课_公众号文章.html`） | **已同步**：3 关 12 道对话理解题，3 个 mdnice `<pre><code>` 代码块（70 行逐字核对源码 0 处不一致）、提示词全文（778 字）一致、STEP 5 步＝教程 5 步；封面 v2 竖版＋5 张中文信息卡（深墨绿＋奶白气泡＋珊瑚橙）；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 实测 onend 逐句朗读/seqToken 防串台/调速/答错禁用/结算 0 报错；已推微信草稿（NO. 065，media_id 尾 `VzE7s`，6 图；摘要 104 字），商品卡待后台手动插卡后群发 |
| 06 | `games/06-timed-challenge/` | `docs/06-教程.md` | `prompts/06-生成计时闯关题.md` | `articles/06-公众号文章.html`（Claw 主文件 `开源游戏第06课_公众号文章.html`） | **已同步（草稿待推：出口 IP 110.169.230.128 未加白名单）**：3 关 12 道计时题，3 个 mdnice `<pre><code>` 代码块（61 行逐字核对源码 0 处不一致）、提示词全文（862 字）一致、STEP 5 步＝教程 5 步；封面 v2 竖版＋5 张中文信息卡（深海军蓝＋琥珀金＋冰青）；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 实测 3 关加载/手动开始与倒计时/连对加成/超时判错并归零/localStorage 最高分/再来一局 0 报错；已提交 `76ca65b`，Pages `games/06-timed-challenge/` 实测 200；Claw 侧四件套＋可复制正文txt 齐全，`publish-open-game-lesson06.js` 已备好，待白名单放行后推草稿 |
| 07 | `games/07-wrong-book/` | `docs/07-教程.md` | `prompts/07-生成错题辨析题.md` | `articles/07-公众号文章.html`（Claw 主文件 `开源游戏第07课_公众号文章.html`） | **已同步（草稿待推）**：3 关 12 道错题辨析题（每题带 `trap`），3 个 mdnice `<pre><code>` 代码块（63 行逐字核对源码 0 处不一致）、提示词全文（1016 字）一致、STEP 5 步＝教程 5 步；封面 v2 竖版（深酒红＋珊瑚红＋薄荷绿，错题本与卡片隐喻）＋5 张中文信息卡；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 实测 3 关加载/答错入库/超时入库/稳定 key `level.id/题号`/刷新持久/只练错题队列/答对移出/清零与按钮禁用 0 报错；`publish-open-game-lesson07.js` 已备好，未调用发布接口；已提交 `85948e9`、`81ad996` 并推送 main；Pages `games/07-wrong-book/` 实测 200 |

| 08 | `games/08-practice-summary/` | `docs/08-教程.md` | `prompts/08-生成练习小结题.md` | `articles/08-公众号文章.html`（Claw 主文件 `开源游戏第08课_公众号文章.html`） | **已同步**：3 关 12 道练习小结题（`prompt`/`options`/`answer`/`note`/`tag`），3 个 mdnice `<pre><code>` 代码块（逐字核对源码 0 处不一致）、提示词全文一致、STEP 5 步＝教程 5 步；封面 v2 竖版（深墨紫＋暖黄＋天青，7 根柱子与打卡周报隐喻）＋5 张中文信息卡；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 实测 3 关加载/答题自动记 `ogol08.log`/本周题数与正确率/打卡 1/7/连续打卡/薄弱 tag/清空归零/双击回退内置一关 0 报错；提交 `d626fb4` 并推送 main；Pages `games/08-practice-summary/` 实测 200 |
| 09 | `games/09-level-workshop/` | `docs/09-教程.md` | `prompts/09-生成关卡草稿.md` | `articles/09-公众号文章.html`（Claw 主文件 `开源游戏第09课_公众号文章.html`） | **已同步（未推草稿）**：关卡工坊（表单实时校验 / 当场试玩 / 容错导入 / 导出 JSON，示例关 `levels/04-coffee.json` 2 题），3 个 mdnice `<pre><code>` 代码块（38+42+27＝107 行逐字核对源码 0 处不一致）、提示词全文（700 字）一致、STEP 5 步＝教程 5 步；封面 v2 竖版（深墨绿＋琥珀金＋薄荷，玻璃表单卡＋核对勾印章＋打印机）＋5 张中文信息卡；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 实测初始 16/16、超长禁用、加删题、重复选项、切答案高亮、试玩答对/答错/结算/再玩、复制与下载、围栏 JSON 导入、坏 JSON 不炸、草稿持久、清空重来 0 报错；`publish-open-game-lesson09.js` 已备好，未调用发布接口；已提交 `e2e9d0f` 并推送 main，Pages `games/09-level-workshop/` 实测 200 |
| 10 | `games/10-record-mover/` | `docs/10-教程.md` | `prompts/10-生成坏备份测试用例.md` | `articles/10-公众号文章.html`（Claw 主文件 `开源游戏第10课_公众号文章.html`） | **已同步（未推草稿）**：记录搬家（本机 `ogol*` 清单 / 下载或复制备份信封 / 校验预览 / 合并恢复 / 两段式清空），3 个 mdnice `<pre><code>` 代码块（22+23+17＝62 行逐字核对源码 0 处不一致）、提示词全文（953 字）一致、STEP 5 步＝教程 5 步；封面 v2 竖版（深棕牛皮纸＋橙＋天青，搬家纸箱与卡片信封）＋5 张中文信息卡；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 实测空态/列表/下载/两段清空/示例校验恢复/相同跳过/坏 JSON/错 app/未来版本/坏周报/未知 key 拦截/覆盖恢复/文件导入 0 报错；未调用任何发布接口；已提交 `cf1c47b` 并推送 main，Pages `games/10-record-mover/` 实测 200 |
| 11 | `games/11-badge-wall/` | `docs/11-教程.md` | `prompts/11-生成徽章规则.md` | `articles/11-公众号文章.html`（Claw 主文件 `开源游戏第11课_公众号文章.html`） | **已同步（未推草稿）**：成就墙（6 题一局 / 8 枚徽章规则表 / 每答一题统一判定 / 只存解锁名单 `ogol11.badges` / 徽章墙亮灰与进度条），4 个 mdnice `<pre><code>` 代码块（21+23+15+13＝72 行逐字核对源码 0 处不一致）、提示词全文（751 字）一致、STEP 5 步＝教程 5 步；封面 v2 竖版（暖炭黑＋黄铜金＋玫粉，奖牌墙与发光奖章）＋5 张中文信息卡；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 实测初始 0/8、答错不解锁、Q2 解锁「开张大吉+光速作答」、Q4 解锁「三连对+逆风翻盘」、结算 5/8、刷新保持、脏名单只认合法项、坏 JSON/非数组当空、三局全对 7/8、重开本局、清空连点两下、逆风翻盘单测 0 报错；`publish-open-game-lesson11.js` 已备好，未调用发布接口；已提交 `d7f6428` 并推送 main，Pages `games/11-badge-wall/` 实测 200 |
| 12 | `games/12-daily-question/` | `docs/12-教程.md` | `prompts/12-生成每日一题.md` | `articles/12-公众号文章.html`（Claw 主文件 `开源游戏第12课_公众号文章.html`） | **已同步（未推草稿）**：每日一题（`POOL` 12 题按日期取模 / 当天锁题 / 桥接 08 周报与 11 徽章 / 打卡日历与连签 / 补 5 天示例 / 两段清空），4 个 mdnice `<pre><code>` 代码块（19+10+27+21＝77 行逐字核对源码 0 处不一致）、提示词全文（767 字）一致、STEP 5 步＝教程 5 步；封面 v2 竖版（深青墨＋琥珀＋薄荷，台灯下的线圈日历＋印章＋连排打卡格）＋5 张中文信息卡；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 实测空态/答错锁题/重复 commit 不累加/桥接并入 08 周报（保留旧标签）/答对点亮 11「开张大吉」/08 与 11 页面读回正常/补 5 天示例/两段清空与超时取消/脏数据与坏 JSON 过滤/坏周报与坏徽章存储降级 0 报错；`publish-open-game-lesson12.js` 已备好，未调用发布接口；已提交 `cd8847e` 并推送 main，Pages `games/12-daily-question/` 实测 200 |
| 13 | `games/13-pair-match/` | `docs/13-教程.md` | `prompts/13-生成配对题.md` | `articles/13-公众号文章.html`（Claw 主文件 `开源游戏第13课_公众号文章.html`） | **已同步（未推草稿）**：配对消消（三关各 8 对 / 左右分栏 Fisher–Yates 各洗各的 / 同栏换选、同张取消、跨栏才判定 / 点错锁 0.65 秒 / `ogol13.best` 存 `{sec, miss}`，先比失误再比用时），4 个 mdnice `<pre><code>` 代码块（17+24+21+26＝88 行逐字核对源码 0 处不一致）、提示词全文（523 字）一致、STEP 5 步＝教程 5 步；封面 v2 竖版（深墨蓝灰＋柠檬黄＋青绿，两栏玻璃卡一对金色配对连光丝）＋5 张中文信息卡；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 55 项全过 0 报错（初始 0/8、同栏换选/同张取消、跨栏点错红 0.65 秒锁定、配对 ✓、首清台 `miss:1`、重开清零不动最佳、零失误新纪录、未超最佳不写盘、切关/下一关、脏数据 5 组、setItem 抛异常照常结算、390px 无横向溢出）；`publish-open-game-lesson13.js` 已备好，未调用发布接口；已提交 `b6d1563` 并推送 main，Pages `games/13-pair-match/` 实测 200 |
| 14 | `games/14-sentence-queue/` | `docs/14-教程.md` | `prompts/14-生成对话排队题.md` | `articles/14-公众号文章.html`（Claw 主文件 `开源游戏第14课_公众号文章.html`） | **已同步（未推草稿）**：句子排队（3 关 18 句有序句表 / 只洗副本 / 入队微调 / 逐位比 id / 答错标红讲 why / 提示只给 role+link / `ogol14.best {sec,miss}` 先比失误再比用时），4 个 mdnice `<pre><code>` 代码块（9+14+26+49＝98 行逐字核对源码 0 处不一致）、提示词正文（729 字）一致、STEP 5 步＝教程 5 步；封面 v2 竖版（深靛紫＋蜜桃珊瑚＋冰蓝，六张纸条排成队列与发光衔接箭头）＋5 张中文信息卡；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 实测提示/故意排错/清空重排/上下微调/答对停表记最佳/换关独立最佳/脏数据与坏 JSON 过滤/看正确顺序 0 报错、420px 无横向溢出；`publish-open-game-lesson14.js` 已备好，未调用发布接口；已提交 `1dcdbe8` 并推送 main，Pages `games/14-sentence-queue/` 实测 200 |
| 15 | `games/15-dialogue-relay/` | `docs/15-教程.md` | `prompts/15-生成对话接龙.md` | `articles/15-公众号文章.html`（Claw 主文件 `开源游戏第15课_公众号文章.html`） | **已同步（未推草稿）**：对话接龙（3 场景各 5 轮 / 4 个语法全对的候选 / 错因逐条 reasons / 答错不推进、允许重挑 / 只 push 答对那句进 chat / `ogol15.best` 存 `{sec, miss, bestStreak}`，先比失误再比用时，读回逐条校验），4 个 mdnice `<pre><code>` 代码块（16+9+24+31＝80 行逐字核对源码 0 处不一致）、提示词全文（1140 字）一致、STEP 5 步＝教程 5 步；封面 v2 竖版（深松绿＋杏黄＋珊瑚，四条分岔气泡一条金色连通）＋5 张中文信息卡；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 35 项全过 0 报错（答错讲理由可重挑、推进不清标记、脏存储 5 组、写盘异常照常通关、清空二次确认与 3 秒自动取消、390px 无横向溢出）；头条第 15 课粘贴页（`toutiao/2026-12-27-open-game-15-dialogue-relay/头条粘贴页.html`，3 图 4 按钮、正文 1315 字、微头条 596 字）已备好；`publish-open-game-lesson15.js` 已备好，未调用发布接口；已提交 `39da15e` 并推送 main，Pages `games/15-dialogue-relay/` 实测 200 |
| 16 | `games/16-scene-deck/` | `docs/16-教程.md` | `prompts/16-生成场景卡组.md` | `articles/16-头条文章.html`（头条单文件粘贴页，源在 `wechat_app/toutiao/2026-12-27-open-game-16-scene-deck/`） | **已同步（未发布）**：场景卡组（4 副卡组各 6 张共 24 题 / shuffle 只洗副本、抽完重洗避开 lastIdx / 抽卡不记数、答完才 record / `ogol16.log` 单键日志读回逐项校验 / 清空两段确认），4 个 mdnice `<pre><code>` 代码窗（8+39+12+28＝87 行逐字抽自源码）、教程 5 步＝文章、提示词全文 1147 字一致；封面 v2 竖版（深石板蓝 #18232e＋薄荷 #63d6b5＋珊瑚 #f2745c，四摞卡组一张发光卡飘起）＋5 张中文信息卡；头条粘贴页 3 图 4 按钮、正文 1441 字、微头条 599 字；`docs/GOOD-FIRST-ISSUES.md` 第 16 期 12 个任务；Playwright 39 项全过 0 报错（四页签/初始 0·6/抽卡先作答/答错标红给 note/6 张不重复/小结/重洗/换组/刷新持久/脏存储 4 组/setItem 抛异常/清空两段确认与 3 秒取消/390px 无溢出）；已提交 `5f0e337` 并推送 main，Pages `games/16-scene-deck/` 实测 200。 |
| 17 | `games/17-deck-studio/` | `docs/17-教程.md` | `prompts/17-生成自建卡组.md` | `articles/17-公众号文章.html`（Claw 主文件 `开源游戏第17课_公众号文章.html`） | **已同步（未推草稿）**：自定义卡组（左栏编辑/右栏导入与试玩 / 同一份数据两处用 / `validate()` 实时校验把错误挡在保存前 / `ogol17.decks` 逐副校验读回 / 信封导出与容错导入、总发新 id / 沿用 Fisher–Yates 抽卡引擎），5 个 mdnice `<pre><code>` 代码块（逐字核对源码 0 处不一致）、提示词全文一致、STEP 5 步＝教程 5 步；封面 v2 竖版（深靛青＋亮柠黄＋珊瑚橘，空白答题卡滑出＋三张写好的卡＋金色导入箭头）＋5 张中文信息卡；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 27 项全过 0 报错（示例卡组校验全过、空名/重复选项报错且保存禁用、试玩答错标红可重挑、答对标绿、6 张抽完结算、新建保存、导出信封、导入成功、坏 JSON 不炸、刷新持久、脏存储过滤、390px 无横向溢出）；`publish-open-game-lesson17.js` 已备好，未调用发布接口；已提交 `3031b97` 并推送 main，Pages `games/17-deck-studio/` 实测 200 |
| 18 | `games/18-sentence-clinic/` | `docs/18-教程.md` | `prompts/18-生成句子门诊病例.md` | `articles/18-头条文章.html`（头条单文件粘贴页，源在 `wechat_app/toutiao/2026-12-27-open-game-18-sentence-clinic/`） | **已同步（未发布）**：句子门诊（3 关各 5 例共 15 例 / 一句切 4 段、`bad` 只指一段 / 点错段进 `wrongSegs` 封存并记误诊、封存满 3 段提示只剩一段 / `fix` 3 个候选只有 `answer` 代回通顺 / 答对 `curedSentence()` 只替 `bad` 段并显示整句＋`why` / `ogol18.best` 按关记 `{miss, sec}`，先比误诊再比用时、读回逐项校验），教程 4 段源码片段＝`games/18-sentence-clinic/index.html` 逐字一致、教程 5 步＝文章 5 步、提示词全文 1113 字一致；本期发今日头条，未生成 mdnice 代码窗与公众号文章；封面 v2 竖版（深墨蓝 #12263a＋亮蓝 #7fb8ff＋珊瑚 #ff8a70，四张撕边空白纸条第三张发红＋蓝笔，右上听诊器）＋5 张中文信息卡；头条粘贴页 3 图 4 按钮、正文 2080 字符、微头条 489 字；`docs/GOOD-FIRST-ISSUES.md` 第 18 期 12 个任务；Playwright 46 项全过 0 报错（初始 病例 1/5·4 段/点错段误诊 +1 且封存禁用/点中病灶出 3 改法/错处方标红禁用/答对显示缝合整句与讲评/5 例出小结 5·5/`ogol18.best["0"]` 写入/更差成绩不覆盖/切关独立/刷新持久/脏数据全过滤/坏 JSON 不炸/390px 无横向溢出）；已提交 `67f50d8` 并推送 main，Pages 实测 200（`games/18-sentence-clinic/`、`docs/18-教程.md`、`articles/18-头条文章.html`） |
| 19 | `games/19-review-calendar/` | `docs/19-教程.md` | `prompts/19-生成复习卡组.md` | `articles/19-头条文章.html`（头条单文件粘贴页，源在 `wechat_app/toutiao/2026-12-27-open-game-19-review-calendar/`） | **已同步（未发布）**：复习日历（8 张卡 `CARDS[]{id,key,tag,front,zh,eg}` / 排期 `ogol19.sched = { base, cards: { c: { step, left } } }` / `STEP_WAIT = [0,1,3]` 今天→明天+1天→第 4 天+3天→毕业 / `dueIdsAt(n)` 只认 `step<3 && left===n`，今天到期 0 张队列为空 / 翻面自评：`answer(true)` 升档、`answer(false)` 归零并 `queue.push(id)` 排回今天队尾 / 跨天 `elapsed = dayDiff(base, today)`，`left` 减经过天数、跨天改写立刻重存、读回逐项校验 / 「重排」两段确认 3 秒自动取消），教程 5 段源码片段＝`games/19-review-calendar/index.html` 逐字一致、教程 5 步＝文章 5 步、提示词全文 960 字一致；本期发今日头条，未生成 mdnice 代码窗与公众号文章；封面 v2 竖版（深松绿 #173a32＋金 #e8b04b＋珊瑚 #ff9a72，绿绒桌上一本空白台历＋三档木卡托 1/2/多张空白卡＋金笔回形针，左侧暗区）＋5 张中文信息卡；头条粘贴页 3 图 4 按钮、正文 1713 字（纯文字）、微头条 559 字符；`docs/GOOD-FIRST-ISSUES.md` 第 19 期 12 个任务；Playwright 99 项全过 0 报错；已提交 `817fef5` 并推送 main，Pages 实测 200（`games/19-review-calendar/`、`docs/19-教程.md`、`articles/19-头条文章.html`） |
| 20 | `games/20-spell-completion/` | `docs/20-教程.md` | `prompts/20-生成拼词补全句.md` | `articles/20-头条文章.html`（头条单文件粘贴页，源在 `wechat_app/toutiao/2026-12-28-open-game-20-spell-completion/`） | **已同步（未发布）**：拼词补全（3 关各 4 句共 12 句 `LEVELS[].items[]{en,zh,note,blanks}` / `buildSentence()` 把 `blanks` 展开成扁平槽表 `slots{wi,ci,ch,val,ok,bad}` / `typeLetter()` 逐字母比对：对则 `ok=true,cur++`、错则 `bad=true,miss++,cur` 不动，下一次按键直接覆盖红字 / `backspace()` 只清当前错槽、已拼对字母不可退格 / 浏览器原生 `speechSynthesis` 朗读原句 / `ogol20.best` 按关记 `{miss,sec}`，先比错字再比用时、读回逐项校验），教程 6 段源码片段＝`games/20-spell-completion/index.html` 逐字一致、教程 5 步＝文章 5 步、提示词全文 373 字一致；本期发今日头条，未生成 mdnice 代码窗与公众号文章；**配图改为真实摄影质感底图叠加中文结论层**（深紫棕 `#2a1e2b`＋杏橙 `#ffb86b`＋冰青 `#7ce0d3`，封面 NO. 080 实拍木桌空白本＋金笔咖啡杯，3 张正文实拍照片卡 `render-photo-cards.js` ＋ `photo_cards.json`）；头条粘贴页 3 图 4 按钮、正文 2113 字纯文字、微头条 590 字；`docs/GOOD-FIRST-ISSUES.md` 第 20 期 12 个任务；Playwright 46 项全过 0 报错；已提交 `1ec2243` 并推送 main，Pages 实测 200（`games/20-spell-completion/`、`docs/20-教程.md`、`articles/20-头条文章.html`） |

| 21 | `games/21-typing-speed/` | `docs/21-教程.md` | `prompts/21-生成打字练习句.md` | `articles/21-公众号文章.html`（Claw 主文件 `开源游戏第21课_公众号文章.html`） | **已同步（未推草稿）**：打字提速（逐词计时 / 错词标红不跳过 / 首次打对准确率 / 分关最佳校验），5 个 mdnice `<pre><code>` 代码块逐字抽源码、提示词全文一致、STEP 5 步＝教程 5 步；封面 v2 竖版＋5 张中文信息卡（其中 2 张写实摄影＋中文结论条）；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 19 项全过 0 报错；`publish-open-game-lesson21.js` 已备好，未调用发布接口；已提交 `114b18e` 并推送 main，Pages `games/21-typing-speed/` 实测 200 |
| 22 | `games/22-phrase-rhythm/` | `docs/22-教程.md` | `prompts/22-生成意群节奏段.md` | `articles/22-公众号文章.html`（Claw 主文件 `开源游戏第22课_公众号文章.html`） | **已同步（未推草稿）**：段落节奏（意群分块 / 段与块双计时 / 合拍与偏慢判定 / 停顿提示 / 节奏分与分关校验），5 个 mdnice `<pre><code>` 代码块逐字抽源码、提示词全文一致、STEP 5 步＝教程 5 步；写实摄影封面＋2 张摄影结论卡＋3 张中文信息卡；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 29 项全过 0 报错；`publish-open-game-lesson22.js` 已备好，未调用发布接口；已提交 `ce520b9` 并推送 main，Pages `games/22-phrase-rhythm/` 实测 200 |
| 24 | `games/24-shadow-tape/` | `docs/24-教程.md` | `prompts/24-生成跟读意群.md` | `articles/24-公众号文章.html`（Claw 主文件 `开源游戏第24课_公众号文章.html`） | **已同步（未推草稿）**：跟读对比（意群题表 / speechSynthesis 分块与整句朗读 / MediaRecorder 录音与 Blob URL 回放 / 三档自评不代判 / 按关存档与跟读分），5 个 mdnice `<pre><code>` 代码块逐字抽源码、提示词全文一致、STEP 5 步＝教程 5 步；写实摄影封面＋2 张摄影结论卡＋3 张中文信息卡；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 46 项全过 0 报错；`publish-open-game-lesson24.js` 已备好，未调用发布接口；Claw 粘贴版 6 图（因第 23 课占用 NO. 083，封面期号改 NO. 084；出口 IP 125.71.212.77 未入白名单，封面以 base64 内嵌，其余 5 图 mmbiz 10 处）＋mdnice 5 个＋复制栏在位，实测复制标题/正文/纯文字 0 报错；已提交 `8f8a2fe` 并推送 main，Pages `games/24-shadow-tape/`、`docs/24-教程.md` 实测 200 |
| 25 | `games/25-intonation-tone/` | `docs/25-教程.md` | `prompts/25-生成语调判断句.md` | `articles/25-公众号文章.html`（Claw 主文件 `开源游戏第25课_公众号文章.html`） | **已同步（未推草稿）**：语调起伏（3 关 9 句无标点题表 / 句末标点驱动 speechSynthesis 朗读与三档语速 / Web Audio OscillatorNode 合成尾音滑音 / 选错不跳过与一次听对才计分 / 按关存档与错句清单校验），5 个 mdnice `<pre><code>` 代码块逐字抽源码、提示词全文一致、STEP 5 步＝教程 5 步；写实摄影封面 NO. 085＋2 张摄影结论卡＋3 张中文信息卡（深靛蓝 `#141d33`＋琥珀金 `#ffc978`＋天青 `#8fd8e8`）；`docs/GOOD-FIRST-ISSUES.md` 新增 12 个任务；Playwright 29 项全过 0 报错；`publish-open-game-lesson25.js` 已备好，未调用发布接口；Claw 粘贴版 6 图 mmbiz 11 处、mdnice 5 个、复制栏在位，实测复制标题/正文/纯文字 0 报错；已提交 `c430e71` 并推送 main，Pages `games/25-intonation-tone/`、`docs/25-教程.md`、`articles/25-公众号文章.html` 实测 200 |
每加一期，在本表追加一行；状态改为「已同步」前，先跑完上面的 Checklist。
