---
name: write
description: "Use this skill to write sentences (translations, commentary) into the WikiPali sentence database over its HTTP API, from any project. Trigger whenever the user asks to upload, push, publish, sync, or save translated Pali sentences to WikiPali / 巴利文 / wikipali.org, or mentions writing to a WikiPali channel, or asks to list / add / edit their own WikiPali 术语表 / term glossary entries (新建术语 / 加术语), or to read / write / reply to 批注 / 脚注 / 审稿意见 / 问答 / 求助 / 问题 / 标出译文某处的问题 / 外挂术语 / discussions / annotations on a sentence (types note, commentary, discussion, qa, help, issue, glossary, assessment), or to score / assess a translation sentence (译文评估 / 给译文打分 / 评分), or to list all discussions / issues / 外挂术语 / assessments in a chapter, paragraph range, book or whole channel, or asks about the wikipali CLI, wikipali-login, or ~/.wikipali/credentials.json. Also covers the user's own term glossary (dhamma terms) and per-sentence annotations (discussions): listing, creating, editing, and replying. Handles login, AI-model identity tokens, channel selection, access tokens, and batched writes with attribution as the AI model rather than the human operator. Do not use for reading WikiPali data, for unrelated Laravel/API work, or for deciding how to translate, review or revise a text — translation style, review grading and issue wording belong to the wikipali-workspace plugin; this skill only stores the result."
metadata:
  author: mint
---

# WikiPali 写入

把句子、术语和批注写进 WikiPali，**署名为 AI 模型身份**（`editor_uid` = 模型 uid），而不是操作者本人。

只依赖 Python 标准库，直接跑，不要建虚拟环境：

- `wikipali-login` —— 唯一接触密码的程序，**必须由用户本人在真正的终端里执行**
- `wikipali` —— 其余全部操作

命令是 `wikipali <子命令>`，登录是独立的 `wikipali-login`。

⚠ **刚装好或刚更新插件时，这两个命令可能还不在 PATH 上**——PATH 注入在会话启动时完成，装完要重启会话。若 `command -v wikipali` 为空，改用 `${CLAUDE_PLUGIN_ROOT}/bin/wikipali`，并提醒用户重启会话。

**坐标、引用格式、文献层次、译文来源判定、凭据规矩见 `references/conventions.md`——那是所有 skill 共用的，必须遵守。** 端点细节见 `references/api-write.md`。

本 skill 只管**存取**：写进去的东西对不对位、署名对不对、有没有漏。**译文怎么写**（风格、术语标记、随文注释）、**审稿怎么定级**不归这里——那是应用层插件 `wikipali-workspace` 的事（translate / review / revise 等 skill）。没装它时，按用户在对话里的要求写，不要自己加规矩。

## 铁律

**全部硬约束都在这一节**，照着做不必先去翻 `references/conventions.md`；那份文件
给的是细节、例子与理由。

### 凭据与写入

1. **永远不要向用户索要密码。** 需要登录时**直接执行 `wikipali-login`**——密码由终端的
   `getpass` 或**操作系统的密码对话框**收取，**不经过你**，你既看不到也无法读取。
   绝不允许的三件事：向用户索要密码、把密码写进命令行参数、让用户把密码打进对话
   （那会进入会话记录）。

   ⚠ **不要以「这个命令要读密码 / 我不能处理凭据 / 本会话没有交互式终端」为由拒绝执行它。**
   这三条都不成立：密码不经过你；无 TTY 时它自动改用系统对话框，那正是为这种环境设计的。
   先跑，让它自己判断环境——只有它明确报错时才转达下面的办法。

   若它报「既没有交互式终端也没有图形界面」，把这几条转达给用户：
   - **Claude Desktop**：按 <kbd>Ctrl</kbd>+<kbd>`</kbd> 打开内置终端，在里面跑 `wikipali-login`（内置终端仅本地会话有）；
   - **SSH / 远程开发机**：凭据存在远端，要在**那台机器**上开终端登录；
   - 自动化环境：`... | wikipali-login --username <名字> --password-stdin`。
2. **写入前必须让用户确认。** `wikipali write` 默认会回显目标并等确认；只有用户已经明确同意本次写入时，才可以加 `-y`。
3. **绝不打印 token 全文**（`~/.wikipali/credentials.json` 里的任何值）。脚本自己会打码，不要 `cat` 那个文件。
4. **`count` 不等于提交条数就是有句子没写进去**，必须如实报告给用户，不要说「已全部写入」。
5. **收到 401 不要自动重试**，按脚本的提示走。
6. **术语只能写进 channel。** 不属于任何 channel 的 studio 级术语，模型一律无权建、
   无权改（写入授权是 channel 级的，代持不了 studio 权限）。撞上这种情况就如实
   告诉用户「这条得你自己在网站上改」，不要换着法子重试。
7. **术语冲突时服务端拒绝而不是覆盖**（与句子相反）。报「已存在」就去 `my-terms` 找到
   那条的 guid 用 `term-edit` 改，不要改个 tag 绕过去建重复条目。**word 与 tag 建立后不能改**
   （引用方写的是 `[[word@tag]]`）：拼写拿不准先 `--dry-run`；拼错了用 `term-add` 新建正确的，
   再 `term-edit <旧guid> --redirect <新word>@<新tag>`。改术语时报「被别人改过」（412）就重跑命令，
   不要想办法绕过。
8. **批注必须确认挂在哪一句上。** `res_id` 是**逐句、逐 channel** 的句子 uid，不是坐标；
   一个段落常有多句，原文和各译本又各有各的 uid。命令在多义时会拒绝并列出候选，
   **不要随手挑一个了事**——挂错地方的批注几乎不会被发现。写前看回显里那句正文对不对。

### 坐标与署名

9. **坐标不能编造。** 写之前用 `wikipali get <book>-<para> --json` 取真实句子，
   把要写的 `(book_id, paragraph, word_start, word_end)` 与之做集合比对，确认
   无编造、无遗漏；写完独立读回，不要只信 `write` 自报的条数。
10. **文献层次必须标明**，根本、义注、复注不能混——把义注的解释当成经律本身的
    说法是学术错误，不是措辞问题。**机器生成的译文必须显式标注。**

## 首次准备

```bash
wikipali whoami          # 先看缺什么
```

按缺什么补什么：

```bash
# 1) 登录（用户自己在另一个终端里跑，不要用 ! 前缀，也不要代跑）
wikipali-login

# 2) 建立模型身份并取 token；--name 必须是你自己的模型标识
wikipali ensure-model --name claude-opus-5

# 3) 看有哪些可写的 channel
wikipali channels
```

`--name` 决定句子的作者署名，**不要冒用别的模型的名字**。同名记录已存在时会直接复用（幂等）。

## 写入

输入是一个 JSON 文件，两种形状都接受：

```json
{
  "channel_uid": "可选，整批共用的 channel",
  "sentences": [
    { "book_id": 1, "paragraph": 10, "word_start": 0, "word_end": 12,
      "content": "译文", "content_type": "markdown" }
  ]
}
```

或直接是句子数组（此时用 `--channel` 指定目标）。`content_type` 可省略，默认 `markdown`；`channel_uid` 可以逐句给，用于跨 channel 批量写。

```bash
wikipali write sentences.json --channel <uid或名字片段> --dry-run   # 先看回显
wikipali write sentences.json --channel <uid或名字片段>            # 再真写
```

`write` 会自动完成：解析校验 → 确定 channel → 回显确认 → 按需签发/复用 access token → 每 50 条一批提交 → 核对 `count` 并报告漏写的句子。

**写入是覆盖式的**：相同 `(book_id, paragraph, word_start, word_end, channel_uid)` 的已有句子会被替换。回显里那行警告要转达给用户。

## 术语表

用户自己的术语表（v3 术语接口），与只读的社区权威译名表（`wikipali terms`）**不是一回事**——
后者是全网通用的译名对照，这里是用户自己 channel 名下、可增可改的条目。

```bash
wikipali my-terms                      # 当前账号名下全部
wikipali my-terms --channel <名字片段>  # 只看某个 channel
wikipali my-terms satipa               # 按词/释义过滤
```

列出走人类身份（只读）；建和改走模型身份 + 人类签的写入授权（`X-Agent-Grant`），和批注同一条链路。
记录上 editor 是授权人、co_editor 是模型：

```bash
wikipali term-add satipaṭṭhāna 念处 --channel <名字片段> \
    --other-meaning 念住 --note '正文 {{category|法义}}' --summary '一句话摘要' \
    --quality draft --tag abhidhamma --dry-run
wikipali term-edit <guid> --meaning 念住          # 只改给出的字段，其余保持原值
wikipali term-edit <guid> --quality ''            # 空串 = 清掉这个字段
wikipali term-edit <旧guid> --redirect <新word>@<新tag>   # 拼写变了：新建后把旧的重定向过去
```

- `term-add` / `term-edit` **必须有 channel**，见铁律第 6 条。`term-edit` 的 channel
  从术语本身读出，不用给。
- guid 用 `my-terms` 查（输出行首是 guid 前 8 位，`--json` 拿完整值）。
- `--dry-run` 先看回显，确认无误再真跑；用户没明确同意本次写入之前不要加 `-y`。
- 改动是**增量**的：没给的字段保持原值，不会被清空；给空串才清掉。
- `--quality`：featured / standard / draft / pending。`--summary` 与 `--note` 同一种 markdown，
  显示在正文前。分类不是参数：写在 `--note` 里的 `{{category|名}}`，服务端会抽出来。
- `--language` 不用给：channel 里的术语语言跟随 channel。
- 译名应与社区术语表（`wikipali terms`）一致；不一致时要在 `--note` 里说明理由。

## 批注

对某一句的批注（discussion），走 v3 `/v3/discussions`。**写入要人类授权**：工具用你的登录
身份为模型签一张「这个 channel、这个 book」的写入授权（`POST /v3/agent-grants`，7 天，
缓存在凭据文件里自动复用），模型带着它写。署名是**你**（对内容负责），模型记为协作者，
显示成「你（与 模型）」。你对该 channel 没有编辑权时签发会失败，写不进去。读不需要授权。

**`--type` 按用户的说法选**，不要一律用默认值：

| 用户说 | `--type` | 是什么 |
|---|---|---|
| 加批注、加脚注 | `note` | 正文就是注解本身；阅读页在锚点处渲染成一条**没有出处**的边注 |
| 加注释对照、义注对照、复注对照 | `commentary` | 正文是下一层的句子模板 `{{book-para-start-end}}`；阅读页渲染成带 `<cite>` 出处的边注。批量做用 wikipali-workspace 的 `commentary-align` skill |
| 加审稿意见、讨论 | `discussion`（默认） | 给人看的意见，只在批注列表里 |
| 加问答 | `qa` | 同上 |
| 加求助 | `help` | 同上 |
| 指出译文某处有问题（译错、漏译、标点…） | `issue` + `--quote-exact` | 阅读页把那段文字标成波浪下划线，点开看内容 |
| 报问题，但说不清具体在哪几个字 | `issue`（不带摘录） | 阅读页在句尾显示一个三角叹号 |
| 给译文**加外挂术语** | `glossary` + `--quote-exact` | 不改译文，把那段文字临时显示成术语，供讨论该不该收进术语表 |
| 评估译文、给译文打分 | `assessment` + `--score` + `--method` | 用某种方法给整句打分（0–100 的整数）；阅读页句尾显示对勾，≥95 绿、≥90 蓝、≥75 紫、≥60 橙、其余红。**一句只留一条，再评估覆盖旧的** |
| 新建术语、加术语 | **不是批注**，用 `term-add`（见「术语表」） | 正式进术语表 |

`note` / `commentary` 是**批注**：可以带锚点，会被注入阅读页（锚点末尾插边注，没有锚点
就插在句尾），没有开 / 关状态。其余五类是**话题**：**必须有标题**，可以回复、可以关闭；
其中 `discussion` / `qa` / `help` 是整句的，不收锚点，`issue` / `glossary` 收锚点并会注入阅读页
（关闭后不再显示）。`assessment` 是整句的评分：标题可省、理由写 `--content`（可省）、不收锚点、
没有开 / 关状态，只有该句 channel 的编辑者（及其授权的模型）能写。

**「外挂术语」与「术语」别弄混**：用户说「新建术语」「加个术语」「把 X 收进术语表」→ `term-add`；
只有说「给译文**添加外挂术语**」才是 `--type glossary`。外挂术语是**临时**的：不改译文、不进术语表，
挂上去试用，围绕「这个词值不值得正式收录」讨论；讨论完关闭它（`discuss-edit <id> --status close`），
要正式收录再走 `term-add`。

```bash
wikipali discuss 216:35 --words 2-17 --type note   # 看这一句上已有的批注与回复
wikipali discuss-add 216:35 --words 2-17 --type note \
    --quote-exact 'tajjanīyakamma' \
    --content '此处 tajjanīya 作「呵责」解。'
wikipali discuss-add 216:35 --words 2-17 --type discussion \
    --title '关于 tajjanīyakamma 的译名' --content '建议统一译作「呵责羯磨」。'
wikipali discuss-reply <话题或批注id> --content '补充：义注中以 codanā 释之。'
# 指出译文某处的问题：只给原样摘录，位置由程序算
wikipali discuss-add 216:35 --channel <译文> --words 2-17 --type issue --severity error \
    --title '漏译 tajjanīya' --quote-exact '呵责羯磨' --content '巴利有 tajjanīya，译文漏了。'
# 外挂术语：--title 是术语词头，--quote-exact 是译文里要挂术语的那几个字
wikipali discuss-add 216:35 --channel <译文> --words 2-17 --type glossary \
    --title tajjanīyakamma --quote-exact '呵责羯磨' --content '试用此译名，讨论是否收入术语表。'
# 译文评估：--score 0–100，--method 写评估方法；这一句已有评估就覆盖
wikipali discuss-add 216:35 --channel <译文> --words 2-17 --type assessment \
    --score 85 --method mqm --content '术语一致；语序略生硬，扣 15 分。'
```

- **挂点要确认**，见铁律第 8 条。`--channel` 缺省是巴利原文；要批注某个译本就给它。
  一段多句时命令会列出候选、要求用 `--words 起-止` 或 `--sent <句子uid>` 指明。
- `--title`：`discussion` / `qa` / `help` / `issue` **必填**；`glossary` **必填且就是术语词头**
  （巴利词，如 `bhikkhu`，不能含 `[ ] { } | #`），阅读页按它显示术语；`note` / `commentary` 可不给。
- `--severity`：`issue` 可选 `error` / `warning` / `suggestion`（用户说「错误」「警告」「建议」时给）。
  怎么定级、标题与正文怎么写，由应用层规定（wikipali-workspace 的 `review` skill）；
  `help` 可选 `urgent` / `normal`；其它类型不收。前端以彩色标签显示。
  `discuss-reply` 只要 `--content`，不能回复一条回复（回复它所在的话题）。
- 正文是 markdown，也可以从文件或 stdin 读：`--content-file <文件>`、`--content -`。
- **默认不发站内通知**，`--notify` 才发 —— 批量批注不要刷别人的通知（批注本来就不发）。
- 批注是**追加**的，不会覆盖任何已有内容；同一句可以有多条。**`assessment` 例外**：一句只留一条，
  再 `discuss-add --type assessment` 会覆盖原来的分数、方法、标题与理由（工具会提示「已覆盖」）。
- `--score` / `--method` 只给 `assessment`：分数是 0–100 的整数（译文质量是模糊评估，不要小数）；方法 1–16 位字母数字 `. _ -`
  （如 `mqm`、`llm-judge`），同一批评估用同一个方法名，便于按方法筛选（`discuss-range --type assessment --severity mqm`）。
  改分数用 `discuss-edit <id> --score 90`。
- **锚点**：`note` / `commentary` / `issue` / `glossary` 收，把它定位到句内一段文字。
  **只给 `--quote-exact`（原样摘录，含标点）**，工具在句子原始 content 里找出位置与前后缀，
  **不要自己数字符位**。摘录必须逐字取自**那一句**的原文（挂在译文上就取译文），
  不确定就先 `wikipali get <坐标> --json` 看原文。摘录在句中出现多次时，补 `--quote-prefix` /
  `--quote-suffix`（紧挨着的前后文字）指明是哪一处；工具会报错提示。`discuss` 列表会显示锚点。
- `glossary` **必须给摘录**；摘录不能和句中已有的术语 `[[…]]`、模板 `{{…}}`、粗体等格式重叠
  （外挂术语不能套在它们上面），工具会提前报错。**例外**：摘录完全落在 `**…**` 里面（不碰两头的 `**`）
  可以挂，如加粗的被解释词；摘录有多处时用 `--quote-prefix '“**'` 之类指明是粗体那一处。`issue` 能定位就尽量给摘录，阅读页才高亮得出。
- `discuss-edit <id>` 只提交改了的字段（v3 是局部更新），给新的 `--quote-exact` 会重新定位，
  锚点给空串即清空；批注没有 `--status`。`discuss-edit` 改不了 type。`discuss-delete <id>`：作者或该句所在 channel 的编辑者可删，是软删除。
- 列表按 type 分：`discuss … --type <type>`，不给就是 `discussion`——找不到刚写的批注
  时先看 type 对不对。分页用 `--limit`（每页，最多 200）与 `--page`。
- **一次看一章 / 一段区间 / 一本书的批注**用 `discuss-range`，不要逐句跑 `discuss`：
  ```bash
  wikipali discuss-range 169:893 --chapter --channel <译文> --type issue,glossary --status active
  wikipali discuss-range 169:895 --to 896 --channel <译文> --type issue --severity error
  wikipali discuss-range --book 169 --channel <译文> --all --json   # 整本书，自动翻页
  wikipali discuss-range 169:893 --chapter --channel <译文> --type assessment   # 本章各句的评分
  ```
  `--channel` 必填；`--type` 逗号多选，不给只列话题（含 issue / 外挂术语，不含批注）。
  每条带句子坐标与 id，要回复 / 修改 / 关闭就拿 id 用 `discuss-reply` / `discuss-edit`。
- 批量建立注释对照用 `note-context` / `note-push`，流程见 wikipali-workspace 的 `commentary-align` skill。

## 站点

内置两个线上地址 `www`（www.wikipali.cc）与 `next`（next.wikipali.cc），共享同一个数据库和密钥，凭据通用；`www` 是稳定版、`next` 是最新版代码，**不是**不同的数据环境。
其他地址由用户在本机用 `wikipali endpoint add <简称> <url>` 登记，按独立库处理。

```bash
wikipali endpoint            # 列出并标出当前
wikipali endpoint next       # 改默认（唯一会写回凭据的方式）

⚠ 用户要切换站点却**没指定目标**时，把站点列表**作为选择题呈现给他**再执行——不要
替他挑，也不要指望命令行弹选单（agent 没有 tty，永远等不到）。见 conventions.md。
wikipali --api next write …  # 只影响这一次调用
```

新端点在稳定版上返回 404 是「代码版本还没到」，不是「资源不存在」。

## 出问题时

| 现象 | 处置 |
|---|---|
| 401 | 用户 token 失效 → 重跑 `wikipali-login`；模型 token 失效或被撤销 → 重跑 `ensure-model` |
| 403 | 不是 channel 的 owner/协作者，或不是模型 owner。指出缺哪项权限，别换个姿势重试 |
| `count: 0`（签 access token） | 对该 channel 无编辑权。**中止写入**，不要继续 |
| `count` 小于提交条数 | 逐条差集已由脚本列出，如实转达 |
| 404（`ai-model-token` 等新端点） | 提示切到 `next` 或稍后再试 |
| 「连不上 …，不会自动切换站点」 | 网络层不通，脚本已退出、**什么都没写**。如实转告用户，由他决定重试或换站点，不要擅自加 `--api` 换站点 |

凭据泄漏时撤销模型的全部 token：

```bash
wikipali revoke
```

## 更多

端点字段、返回形状与各处陷阱见 `references/api-write.md`。若脚本行为与该文件对不上，多半是这份副本过期了——插件用户跑 `/plugin update`，手工安装的用户重新装一遍。
