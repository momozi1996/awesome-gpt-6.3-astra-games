# Claude Opus 5.6：公开提示词原文与完整性记录


<a id="refresh-2026-12-22"></a>
## 2026-12-22 刷新（首次收录）

- 实际写入：2026-12-22T12:09:45+08:00；原帖发布时间另列，收录不等于当天首次制作。
- 最新和热门分别读取；X错误/空结果/滚动上限如实记录，不能承诺X全量无遗漏。
- 只纳入原作者/制作方明确型号且有真实入口的项目；协作、旧作改造、源码、下载和介绍页分别注明。
- HTTP可访问不等于已试玩；未安装游戏、未登录后台、未发评论或索取私密Prompt。
- `url`是实际项目入口，`source`/`link_source`是公开证据；Prompt的`game_url`未找到时为null，绝不拿X链接代替。

- **型号边界**：仅Claude Opus 5.6；Sonnet5.6、旧Opus、Astra对照版不混入。公开作者声明不是后台路由日志。
- 官方发布资料：[Opus 5.6 / Sonnet 5.6发布页](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)。

**本轮新增4个公开指令单元，累计4个**。不是同等数量的游戏。
- 公开原文、作者描述节选、同题对照与资产指令分开标注；只复制已公开文字，不从视频反推未公开输入。

### 2026-12-22 · 4个公开指令

| id | 主题 | 公开Prompt原文（不截断） | 类别 | 语言 / 完整性 | 原帖时间（北京时间） | 真实游戏入口 | 公开来源 |
|---|---|---|---|---|---|---|---|
| p1-001 | [Perigee · 十分钟自由制作](#p1-001) | <code>You have 10 minutes of real-world time.<br><br>Create whatever game you personally want to create.<br><br>You have complete creative freedom.<br><br>There are no requirements regarding genre, theme, art direction, mechanics, narrative, complexity, or technology.<br><br>Do not ask me any questions.<br>Do not ask for my preferences.<br>Do not try to predict what I would like.<br>Do not base your creative decisions on previous conversations or information about me.<br><br>Make your own decisions.<br><br>The only requirements are that the game must be playable on my Mac and completed within 10 minutes.<br>Work independently, without subagents or other generative AI services.<br>Use the available time however you see fit.<br>Do not reveal what you are making until you have finished.<br><br>When finished, tell me how to launch the game.<br>Then explain why you chose to create this particular game.<br><br>Your time starts now.</code> | 游戏制作 | en / 公开原文（同题对照） | 2026-12-22T07:55:39+08:00 | [游戏入口](https://tempura-code.github.io/perigee/) | [公开原文](https://x.com/iwueysixbsbxmjs/status/2135162313712005286) |
| p1-002 | [Healing Spell Arena · 三种治疗魔法](#p1-002) | <code>Build a three js game for me.<br>I want to prototype a fantasy character you control that does awesome<br>Magic healing spells.<br>Just give me 3 spells to choose from and a gray box arena to test controls in. It should be mobile friendly let me walk, sprint, jump, and use 3 different spells.<br>I want the spells to feel impactful and have cool effects like glows and shockwaves or magic trails and sparkles etc.<br>Go for a high fidelity model humanoid wizard type character. Ask me questions as needed</code> | 游戏制作 | en / 公开原文 | 2026-12-22T06:04:51+08:00 | null / 未找到 | [公开原文](https://x.com/wisefool/status/2135134427617575365) |
| p1-003 | [Mario Kart对照 · 作者描述输入](#p1-003) | <code>build a playable 3D Mario Kart game in one HTML file, zero follow-ups.</code> | 游戏制作 | en / 作者描述的公开节选 | 2026-12-22T05:27:34+08:00 | null / 未找到 | [公开原文](https://x.com/FrontierAndy/status/2135125048394744005) |
| p1-004 | [Phantom Blade Zero风格 · 游戏演出需求](#p1-004) | <code>Build a Phantom Blade Zero style game sequence. Collect as many resources as possible and show me the demo once done.</code> | 游戏风格演出/视频 | en / 公开引述节选 | 2026-12-22T09:27:02+08:00 | null / 未找到 | [公开原文](https://x.com/Motion_Viz/status/2135185311508656608) |

### Prompt metadata与可复制原文

<a id="p1-001"></a>
#### p1-001 · Perigee · 十分钟自由制作
```yaml
- id: p1-001
  collection: 1
  model: Claude Opus 5.6
  title: Perigee · 十分钟自由制作
  url: https://x.com/iwueysixbsbxmjs/status/2135162313712005286
  tags:
  - 游戏制作
  - Claude Opus 5.6
  status: 公开原文（同题对照）
  added: '2026-12-22'
  note: 作者明确同一输入分别用于Astra与Opus，模型与游戏URL逐一对应；十分钟是约束，未独立复算执行时间。无子代理的要求只作为收集文本，未在本轮执行。
  author: Xdontbanme
  source: https://x.com/iwueysixbsbxmjs/status/2135162313712005286
  prompt_text: 'You have 10 minutes of real-world time.


    Create whatever game you personally want to create.


    You have complete creative freedom.


    There are no requirements regarding genre, theme, art direction, mechanics, narrative, complexity, or technology.


    Do not ask me any questions.

    Do not ask for my preferences.

    Do not try to predict what I would like.

    Do not base your creative decisions on previous conversations or information about me.


    Make your own decisions.


    The only requirements are that the game must be playable on my Mac and completed within 10 minutes.

    Work independently, without subagents or other generative AI services.

    Use the available time however you see fit.

    Do not reveal what you are making until you have finished.


    When finished, tell me how to launch the game.

    Then explain why you chose to create this particular game.


    Your time starts now.'
  language: en
  prompt_completeness: 公开原文（同题对照）
  kind: 游戏制作
  game_url: https://tempura-code.github.io/perigee/
  published_utc: '2026-12-21T23:55:39+00:00'
  published_beijing: '2026-12-22T07:55:39+08:00'
  date_group: '2026-12-22'
  captured_at: '2026-12-22T03:33:04.383Z'
  content_source: https://x.com/iwueysixbsbxmjs/status/2135162313712005286
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  related_game_id: c1-001
```

```text
You have 10 minutes of real-world time.

Create whatever game you personally want to create.

You have complete creative freedom.

There are no requirements regarding genre, theme, art direction, mechanics, narrative, complexity, or technology.

Do not ask me any questions.
Do not ask for my preferences.
Do not try to predict what I would like.
Do not base your creative decisions on previous conversations or information about me.

Make your own decisions.

The only requirements are that the game must be playable on my Mac and completed within 10 minutes.
Work independently, without subagents or other generative AI services.
Use the available time however you see fit.
Do not reveal what you are making until you have finished.

When finished, tell me how to launch the game.
Then explain why you chose to create this particular game.

Your time starts now.
```

<a id="p1-002"></a>
#### p1-002 · Healing Spell Arena · 三种治疗魔法
```yaml
- id: p1-002
  collection: 1
  model: Claude Opus 5.6
  title: Healing Spell Arena · 三种治疗魔法
  url: https://x.com/wisefool/status/2135134427617575365
  tags:
  - 游戏制作
  - Claude Opus 5.6
  status: 公开原文
  added: '2026-12-22'
  note: 作者公开Exact prompt全文与实机录屏，未找到游戏部署URL，game_url为null；移动/三魔法/高精角色是要求，不是本轮质量验收。
  author: trae.com
  source: https://x.com/wisefool/status/2135134427617575365
  prompt_text: 'Build a three js game for me.

    I want to prototype a fantasy character you control that does awesome

    Magic healing spells.

    Just give me 3 spells to choose from and a gray box arena to test controls in. It should be mobile friendly
    let me walk, sprint, jump, and use 3 different spells.

    I want the spells to feel impactful and have cool effects like glows and shockwaves or magic trails and sparkles
    etc.

    Go for a high fidelity model humanoid wizard type character. Ask me questions as needed'
  language: en
  prompt_completeness: 公开原文
  kind: 游戏制作
  game_url: null
  published_utc: '2026-12-21T22:04:51+00:00'
  published_beijing: '2026-12-22T06:04:51+08:00'
  date_group: '2026-12-22'
  captured_at: '2026-12-22T03:43:42.060Z'
  content_source: https://x.com/wisefool/status/2135134427617575365
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  related_game_id: null
```

```text
Build a three js game for me.
I want to prototype a fantasy character you control that does awesome
Magic healing spells.
Just give me 3 spells to choose from and a gray box arena to test controls in. It should be mobile friendly let me walk, sprint, jump, and use 3 different spells.
I want the spells to feel impactful and have cool effects like glows and shockwaves or magic trails and sparkles etc.
Go for a high fidelity model humanoid wizard type character. Ask me questions as needed
```

<a id="p1-003"></a>
#### p1-003 · Mario Kart对照 · 作者描述输入
```yaml
- id: p1-003
  collection: 1
  model: Claude Opus 5.6
  title: Mario Kart对照 · 作者描述输入
  url: https://x.com/FrontierAndy/status/2135125048394744005
  tags:
  - 游戏制作
  - Claude Opus 5.6
  status: 作者描述的公开节选
  added: '2026-12-22'
  note: 原帖叙述中给出的输入概述，非逐字完整原始会话；没有公开游戏入口，game_url为null，不能反推视频内内容。
  author: Andy
  source: https://x.com/FrontierAndy/status/2135125048394744005
  prompt_text: build a playable 3D Mario Kart game in one HTML file, zero follow-ups.
  language: en
  prompt_completeness: 作者描述的公开节选
  kind: 游戏制作
  game_url: null
  published_utc: '2026-12-21T21:27:34+00:00'
  published_beijing: '2026-12-22T05:27:34+08:00'
  date_group: '2026-12-22'
  captured_at: '2026-12-22T03:33:00.010Z'
  content_source: https://x.com/FrontierAndy/status/2135125048394744005
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  related_game_id: null
```

```text
build a playable 3D Mario Kart game in one HTML file, zero follow-ups.
```

<a id="p1-004"></a>
#### p1-004 · Phantom Blade Zero风格 · 游戏演出需求
```yaml
- id: p1-004
  collection: 1
  model: Claude Opus 5.6
  title: Phantom Blade Zero风格 · 游戏演出需求
  url: https://x.com/Motion_Viz/status/2135185311508656608
  tags:
  - 游戏风格演出/视频
  - Claude Opus 5.6
  status: 公开引述节选
  added: '2026-12-22'
  note: 作者把同一句用于两模型；明确game sequence演出要求，不宣称可玩游戏或完整会话，未由视频补写细节。
  author: MotionViz
  source: https://x.com/Motion_Viz/status/2135185311508656608
  prompt_text: Build a Phantom Blade Zero style game sequence. Collect as many resources as possible and show me
    the demo once done.
  language: en
  prompt_completeness: 公开引述节选
  kind: 游戏风格演出/视频
  game_url: null
  published_utc: '2026-12-22T01:27:02+00:00'
  published_beijing: '2026-12-22T09:27:02+08:00'
  date_group: '2026-12-22'
  captured_at: '2026-12-22T03:32:08.908Z'
  content_source: https://x.com/Motion_Viz/status/2135185311508656608
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  related_game_id: null
```

```text
Build a Phantom Blade Zero style game sequence. Collect as many resources as possible and show me the demo once done.
```

### 未公开全文的边界

- one-shot、两条Prompt或长时间持续开发的说法，不等于作者公布了每条输入；没有从演示视频猜写未公开Prompt。
- 对照试验的相同文本可在两个模型文件中分别收录，但game_url严格按作者指定的版本分开。
- 原文完整性以每条标签为准；作者概述/引述节选不冒充完整生产会话。
- HARROW主帖公开技术说明与入口，未公开原始长Prompt；本文没有用说明替代Prompt。

### 检索记录

[本模型最新/热门矩阵与故障边界](01-Opus-5.6-游戏链接.md#search-log-2026-12-22)。

### Sources

- [公开来源](https://x.com/iwueysixbsbxmjs/status/2135162313712005286)
- [公开来源](https://x.com/quimedesu/status/2135150686715465897)
- [公开来源](https://x.com/TheGameSlop/status/2135123322694512871)
- [公开来源](https://x.com/MythThrazz/status/2135157555840106696)
- [公开来源](https://x.com/rolandalong/status/2135176949358272789)
- [公开来源](https://x.com/YourGuyForAi/status/2135214062170747390)
- [公开来源](https://x.com/TokenGremlin/status/2135207447035854885)
- [公开来源](https://x.com/vijc__/status/2135208369958932979)
- [公开来源](https://x.com/hexawow/status/2135137572406063528)
- [公开来源](https://x.com/wisefool/status/2135134427617575365)
- [公开来源](https://x.com/FrontierAndy/status/2135125048394744005)
- [公开来源](https://x.com/Motion_Viz/status/2135185311508656608)
- [官方发布页](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)

<a id="refresh-2026-12-28"></a>
## 12月22—28日增量更新（Claude Opus 5.6）

- 本轮恢复写入时间：2026-12-28T10:51:14+08:00；检索从上次截止 2026-12-22T11:58:11+08:00 后开始，已保存25日结果继续使用原始抓取时间。
- 原帖发布时间与本次added=2026-12-28分开；新增收录不等于今天才开始制作。
- 最新、热门、多语种、类型/引擎/域名与作者评论均独立记录；不保证隐藏/折叠评论及搜索滚动上限之后无遗漏。
- 型号核实以原作者/制作方公开声明为准，不是提供商后台审计。协作、旧作改造、源码/下载/预告/可玩类型分别标注。
- URL为真实入口；source/link_source为公开证据。Prompt未取得真实游戏URL时game_url=null，不拿X链接顶替，不从演示反推输入。
- 页面可访问≠已试玩。没有注册、授权第三方账号、进入后台、付费抓取、发送索取评论或安装执行游戏。

**本轮新增3个公开指令单元**，累计7个；原文、作者节选、复用示例和非可玩演出分开，不是同等数量的新游戏。

### 2026-12-23 · 0个指令

| id | 主题 | 公开Prompt（不截断） | 类型 | 语言 / 完整性 | 发布时间（北京时间） | 真实游戏入口 | 公开来源 |
|---|---|---|---|---|---|---|---|

### 2026-12-24 · 1个指令

| id | 主题 | 公开Prompt（不截断） | 类型 | 语言 / 完整性 | 发布时间（北京时间） | 真实游戏入口 | 公开来源 |
|---|---|---|---|---|---|---|---|
| p1-005 | [圣诞夜红色跑车 · 20秒演出概述](#p1-005) | <code>a red supercar driving home on christmas night. three.js, 20 seconds</code> | 游戏风格演出/视频（非可玩） | en / 作者公开描述节选 | 2026-12-24T06:08:17+08:00 | null / 未找到 | [原文](https://x.com/0chob/status/2135860070126653730) |

### 2026-12-25 · 0个指令

| id | 主题 | 公开Prompt（不截断） | 类型 | 语言 / 完整性 | 发布时间（北京时间） | 真实游戏入口 | 公开来源 |
|---|---|---|---|---|---|---|---|

### 2026-12-27 · 1个指令

| id | 主题 | 公开Prompt（不截断） | 类型 | 语言 / 完整性 | 发布时间（北京时间） | 真实游戏入口 | 公开来源 |
|---|---|---|---|---|---|---|---|
| p1-006 | [Saltlight · 同题自由开发输入](#p1-006) | <code>make the most super detailed best browser game and host it . dont ask me anything just build yourself</code> | 游戏制作 | en / 作者公开引述的同题输入 | 2026-12-27T09:17:32+08:00 | [真实入口](https://saltlight.veltor.space) | [原文](https://x.com/F1nn_2010/status/2136994858925482376) |

### 2026-12-28 · 1个指令

| id | 主题 | 公开Prompt（不截断） | 类型 | 语言 / 完整性 | 发布时间（北京时间） | 真实游戏入口 | 公开来源 |
|---|---|---|---|---|---|---|---|
| p1-007 | [算术跳跃 · 公开题目节选](#p1-007) | <code>式が正しければジャンプ</code> | 游戏制作 | ja / 作者公开题目节选 | 2026-12-28T08:40:03+08:00 | [真实入口](https://ambivra.net/games/opus-56/) | [原文](https://x.com/nananaoto_Ambvr/status/2137347812694294709) |

### 本轮Prompt metadata与可复制原文

<a id="p1-005"></a>
#### p1-005 · 圣诞夜红色跑车 · 20秒演出概述
```yaml
- id: p1-005
  collection: 1
  model: Claude Opus 5.6
  title: 圣诞夜红色跑车 · 20秒演出概述
  url: https://x.com/0chob/status/2135860070126653730
  tags:
  - 游戏风格演出/视频（非可玩）
  - Claude Opus 5.6
  status: 作者公开描述节选
  added: '2026-12-28'
  note: 原帖描述20秒Three.js演出同题对照，不是逐字完整输入；没有公开真实游戏入口，game_url为null。
  author: Ochob
  source: https://x.com/0chob/status/2135860070126653730
  prompt_text: a red supercar driving home on christmas night. three.js, 20 seconds
  language: en
  prompt_completeness: 作者公开描述节选
  kind: 游戏风格演出/视频（非可玩）
  game_url: null
  published_utc: '2026-12-23T22:08:17+00:00'
  published_beijing: '2026-12-24T06:08:17+08:00'
  date_group: '2026-12-24'
  captured_at: '2026-12-25T10:32:01.393Z'
  written_at_utc: '2026-12-28T02:51:14.595188+00:00'
  written_at_beijing: '2026-12-28T10:51:14+08:00'
  related_game_id: null
```

```text
a red supercar driving home on christmas night. three.js, 20 seconds
```

<a id="p1-006"></a>
#### p1-006 · Saltlight · 同题自由开发输入
```yaml
- id: p1-006
  collection: 1
  model: Claude Opus 5.6
  title: Saltlight · 同题自由开发输入
  url: https://x.com/F1nn_2010/status/2136994858925482376
  tags:
  - 游戏制作
  - Claude Opus 5.6
  status: 作者公开引述的同题输入
  added: '2026-12-28'
  note: 作者引号内的同一句输入，两版网址明确区分；不将模型执行工具/时间或后续商业服务推广当成Prompt文本。
  author: Finn
  source: https://x.com/F1nn_2010/status/2136994858925482376
  prompt_text: make the most super detailed best browser game and host it . dont ask me anything just build yourself
  language: en
  prompt_completeness: 作者公开引述的同题输入
  kind: 游戏制作
  game_url: https://saltlight.veltor.space
  published_utc: '2026-12-27T01:17:32+00:00'
  published_beijing: '2026-12-27T09:17:32+08:00'
  date_group: '2026-12-27'
  captured_at: '2026-12-28T02:27:48.303Z'
  written_at_utc: '2026-12-28T02:51:14.595188+00:00'
  written_at_beijing: '2026-12-28T10:51:14+08:00'
  related_game_id: c1-018
```

```text
make the most super detailed best browser game and host it . dont ask me anything just build yourself
```

<a id="p1-007"></a>
#### p1-007 · 算术跳跃 · 公开题目节选
```yaml
- id: p1-007
  collection: 1
  model: Claude Opus 5.6
  title: 算术跳跃 · 公开题目节选
  url: https://x.com/nananaoto_Ambvr/status/2137347812694294709
  tags:
  - 游戏制作
  - Claude Opus 5.6
  status: 作者公开题目节选
  added: '2026-12-28'
  note: 原作者引述的主题，非完整制作Prompt；制作方页面型号链接分别对应，不误归Fable版。
  author: nananaoto｜Ambivra・NowNext開発中
  source: https://x.com/nananaoto_Ambvr/status/2137347812694294709
  prompt_text: 式が正しければジャンプ
  language: ja
  prompt_completeness: 作者公开题目节选
  kind: 游戏制作
  game_url: https://ambivra.net/games/opus-56/
  published_utc: '2026-12-28T00:40:03+00:00'
  published_beijing: '2026-12-28T08:40:03+08:00'
  date_group: '2026-12-28'
  captured_at: '2026-12-28T02:34:02.974Z'
  written_at_utc: '2026-12-28T02:51:14.595188+00:00'
  written_at_beijing: '2026-12-28T10:51:14+08:00'
  related_game_id: c1-019
```

```text
式が正しければジャンプ
```

### 原文完整性边界

- 原作者说one-shot、两条或single prompt，不等于已经公开所有输入；本轮不从演示反推。
- 相同对照指令可以分别收录到两个模型，但game_url严格对应作者指定型号；未找到真实游戏地址时保留null。
- 作者概述、引述节选、复用示例与非可玩演出都标注，不把模板当已实际执行的生产会话。

### 检索记录

[本模型最新/热门完整查询矩阵与故障边界](01-Opus-5.6-游戏链接.md#search-log-2026-12-28)。

### Sources

- [公开来源](https://x.com/niclasvestlund/status/2136383808857411667)
- [公开来源](https://x.com/SestinaTW/status/2136302820014039460)
- [公开来源](https://x.com/q_yeon_gyu_kim/status/2135530031732715714)
- [公开来源](https://x.com/lee76joseph/status/2136406737095913962)
- [公开来源](https://x.com/itsak1to/status/2136221746223075797)
- [公开来源](https://x.com/vik_phx/status/2136303134100083165)
- [公开来源](https://x.com/laurgrowth/status/2135405034997506299)
- [公开来源](https://x.com/EloryAI/status/2135909561336733975)
- [公开来源](https://x.com/F1nn_2010/status/2136994858925482376)
- [公开来源](https://x.com/nananaoto_Ambvr/status/2137347812694294709)
- [公开来源](https://x.com/0chob/status/2135860070126653730)
