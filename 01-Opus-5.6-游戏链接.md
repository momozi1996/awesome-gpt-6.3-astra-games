# Claude Opus 5.6：公开游戏链接与提示词研究

> 独立模型专属记录，不继承其他模型的作品归属。首次收集：2026-12-22。


<a id="refresh-2026-12-22"></a>
## 2026-12-22 刷新（首次收录）

- 实际写入：2026-12-22T12:09:45+08:00；原帖发布时间另列，收录不等于当天首次制作。
- 最新和热门分别读取；X错误/空结果/滚动上限如实记录，不能承诺X全量无遗漏。
- 只纳入原作者/制作方明确型号且有真实入口的项目；协作、旧作改造、源码、下载和介绍页分别注明。
- HTTP可访问不等于已试玩；未安装游戏、未登录后台、未发评论或索取私密Prompt。
- `url`是实际项目入口，`source`/`link_source`是公开证据；Prompt的`game_url`未找到时为null，绝不拿X链接代替。

- **型号边界**：仅Claude Opus 5.6；Sonnet5.6、旧Opus、Astra对照版不混入。公开作者声明不是后台路由日志。
- 官方发布资料：[Opus 5.6 / Sonnet 5.6发布页](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)。

**本轮确认9个入口**：7个游戏/可玩原型、2个相关入口；累计9个确认入口。

### 2026-12-22 · 9个新增入口

| id | 项目 | 类别 / 标签 | 原帖时间（北京时间） | 真实入口 | 访问状态 | 作者原帖 | 公开Prompt |
|---|---|---|---|---|---|---|---|
| c1-001 | [Perigee（扮演月亮）](#c1-001) | 游戏/可玩原型 / 探索、模型对照 | 2026-12-22T07:55:39+08:00 | [真实入口](https://tempura-code.github.io/perigee/) | 页面可访问（未实际试玩） | [Xdontbanme](https://x.com/iwueysixbsbxmjs/status/2135162313712005286) | [p1-001](02-Opus-5.6-提示词.md#p1-001) |
| c1-002 | [Cookie Hunter / Tidebloom](#c1-002) | 游戏/可玩原型 / 休闲、浏览器 | 2026-12-22T07:09:27+08:00 | [真实入口](https://quimmedes.github.io/tidebloom/) | 页面可访问（未实际试玩） | [Ark](https://x.com/quimedesu/status/2135150686715465897) | 未取得原文 |
| c1-003 | [Retro 3D Maze（Opus对照样本）](#c1-003) | 游戏/可玩原型 / 迷宫、模型对照 | 2026-12-22T05:20:43+08:00 | [真实入口](https://gameslop.live/lab/retro-3d/claude-opus-5-6-maze-1/) | 页面可访问（未实际试玩） | [GameSlop](https://x.com/TheGameSlop/status/2135123322694512871) | 未取得原文 |
| c1-004 | [Chimera（旧作修复）](#c1-004) | 游戏/可玩原型 / 抽卡、旧作修复 | 2026-12-22T07:36:45+08:00 | [真实入口](https://chimera-game.marcindudek.dev/) | 页面可访问（未实际试玩） | [Marcin Dudek \| WordPress speed + AI](https://x.com/MythThrazz/status/2135157555840106696) | 未取得原文 |
| c1-005 | [Keep the Moon](#c1-005) | 游戏/可玩原型 / 休闲、月亮 | 2026-12-22T08:53:49+08:00 | [真实入口](https://yellowsunsystems.com/games/keep-the-moon/) | 页面可访问（未实际试玩） | [Roland Fernandez](https://x.com/rolandalong/status/2135176949358272789) | 未取得原文 |
| c1-006 | [Dye Trying（节奏平台·App Store）](#c1-006) | 商店链接（未安装） / 平台跳跃、节奏、iOS | 2026-12-22T11:21:17+08:00 | [真实入口](https://apps.apple.com/us/app/dye-trying-rhythm-platformer/id6849964677) | 跳转到非目标商店首页（未确认目标App/未安装） | [Perry](https://x.com/YourGuyForAi/status/2135214062170747390) | 未取得原文 |
| c1-007 | [HARROW（科幻生存恐怖）](#c1-007) | 游戏/可玩原型 / 恐怖、WebGPU、Blender | 2026-12-22T10:55:00+08:00 | [真实入口](https://opengame.io/g/z7fcke5zr5) | 页面可访问（未实际试玩） | [Token Gremlin](https://x.com/TokenGremlin/status/2135207447035854885) | 未取得原文 |
| c1-008 | [Skate City（Roblox）](#c1-008) | 游戏/可玩原型 / 滑板、Roblox | 2026-12-22T10:58:40+08:00 | [真实入口](https://roblox.com/games/138935927635820/Skate-City) | 地区跳转到Roblox首页（未确认游戏可访问） | [Vitor 🍃](https://x.com/vijc__/status/2135208369958932979) | 未取得原文 |
| c1-009 | [Flisk · Opus 5.6游戏筛选页](#c1-009) | 合集/门户入口 / 合集、模型筛选 | 2026-12-22T06:17:20+08:00 | [真实入口](https://websites.flisk.si/?made=claude-opus-5-6&kind=games) | 合集/门户页可访问（未逐项试玩） | [hexawow](https://x.com/hexawow/status/2135137572406063528) | 未取得原文 |

### 待核验 / 型号隔离（不计入确认数量）

| 线索 | 候选入口 | 公开来源 | 原因 |
|---|---|---|---|
| Gone Pirate · 双模型对照 | [候选入口](https://gonepirate.com/) | [来源](https://x.com/JaredOnAnIsland/status/2135212556931522726) | 同帖两种模型各做海盗资产，一个游戏URL未注明采用哪个版本，待归属核实。 |
| Flagstead · 仅在审计阶段 | [候选入口](https://flagstead.centminmod.com/) | [来源](https://x.com/George_SLiu/status/2135209175634563548) | 作者说Opus5.6正在完整审计，未证明已经完成修复或本作从零由5.6制作；不计新确认游戏。 |
| Claude分享游戏 · 地区限制 | 未找到 | [来源](https://x.com/mediaquery/status/2135210166291509421) | 公开短链只落到app-unavailable-in-region，未保留原始具体artifact地址；不把地区限制页当真实游戏。 |
| Rokumon Racing（不是Opus游戏） | [候选入口](https://rokumongames.com/game/rokumon-racing) | [来源](https://x.com/Sarut0biSasuke/status/2135160772926091541) | 原帖明确竞速游戏为Astra，新Opus汽车模型未加入；不能跨资产/游戏继承模型归属。 |

### 有演示/原文但未找到真实游戏入口

- [Healing Spell Arena](https://x.com/wisefool/status/2135134427617575365)：取得Exact prompt全文，未找到公开游戏URL，Prompt的game_url为null。
- [官方26字母赛跑 / 机器人点格棋](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)：官方/社区演示存在，但未取得独立真实游戏入口与完整原始指令；不由录像反推Prompt。
- [巨浪冲浪游戏](https://x.com/nikosolenne/status/2135162828592189906)：原作者明确Opus5.6一小时制作；独立读取公开评论线程后仍未找到真实游戏URL，没有按名称猜地址。

### 新增metadata

<a id="c1-001"></a>
#### c1-001 · Perigee（扮演月亮）
```yaml
- id: c1-001
  collection: 1
  model: Claude Opus 5.6
  title: Perigee（扮演月亮）
  url: https://tempura-code.github.io/perigee/
  tags:
  - 探索
  - 模型对照
  status: 页面可访问（未实际试玩）
  added: '2026-12-22'
  note: 作者明确这是ClaudeOpus5.6版本；Astra的Moonwake单独归档，两版共享公开Prompt但不同游戏URL。
  author: Xdontbanme
  source: https://x.com/iwueysixbsbxmjs/status/2135162313712005286
  link_source: https://x.com/iwueysixbsbxmjs/status/2135162313712005286
  model_verification: 原作者公开声明（非后台日志审计）
  model_evidence: 'You can actually play both sides of the story 🥹


    🌙 Be the moon — Claude Opus 5.6


    https://

    tempura-code.github.io/perigee/

    ⛵ Be the boat — GPT-6.3 Astra


    https://

    tempura-code.github.io/moonwake/


    I gave them 10 minutes each. Claude only needed about 5 😭

    Here''s the exact prompt I gave both models 👇


    ———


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


    Your time starts now.'
  url_evidence: 原作者公开帖子/同作回复的URL实体
  published_utc: '2026-12-21T23:55:39+00:00'
  published_beijing: '2026-12-22T07:55:39+08:00'
  link_published_utc: '2026-12-21T23:55:39+00:00'
  link_published_beijing: '2026-12-22T07:55:39+08:00'
  date_group: '2026-12-22'
  kind: game
  captured_at: '2026-12-22T03:33:04.383Z'
  found_in:
  - astra-short-fresh-live
  - both-moon-thread
  - full-primary
  link_in_author_reply: false
  original_url: https://tempura-code.github.io/perigee/
  http_status: 200
  landing_title: Perigee
  checked_at_utc: '2026-12-22T03:43:52.636796+00:00'
  checked_at_beijing: '2026-12-22T11:43:52+08:00'
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  prompt_ids:
  - p1-001
```

<a id="c1-002"></a>
#### c1-002 · Cookie Hunter / Tidebloom
```yaml
- id: c1-002
  collection: 1
  model: Claude Opus 5.6
  title: Cookie Hunter / Tidebloom
  url: https://quimmedes.github.io/tidebloom/
  tags:
  - 休闲
  - 浏览器
  status: 页面可访问（未实际试玩）
  added: '2026-12-22'
  note: 作者声明Opus5.6与纯JS制作，标题与URL不同按落地核验；First complete仅作者宣传，不独立确认首发。
  author: Ark
  source: https://x.com/quimedesu/status/2135150686715465897
  link_source: https://x.com/quimedesu/status/2135150686715465897
  model_verification: 原作者公开声明（非后台日志审计）
  model_evidence: "This is the First complete game made with Opus 5.6 \n\n it's called Cookie Hunter.\n\nNo game\
    \ engine only javascript code\n\nit's playable in the browser enjoy!\n\n\nhttps://\nquimmedes.github.io/tidebloom"
  url_evidence: 原作者公开帖子/同作回复的URL实体
  published_utc: '2026-12-21T23:09:27+00:00'
  published_beijing: '2026-12-22T07:09:27+08:00'
  link_published_utc: '2026-12-21T23:09:27+00:00'
  link_published_beijing: '2026-12-22T07:09:27+08:00'
  date_group: '2026-12-22'
  kind: game
  captured_at: '2026-12-22T03:44:17.008Z'
  found_in:
  - cookiehunter-thread
  - opus-short-game-top
  link_in_author_reply: false
  original_url: https://quimmedes.github.io/tidebloom/
  http_status: 200
  landing_title: Cookie Hunter
  checked_at_utc: '2026-12-22T03:43:52.862467+00:00'
  checked_at_beijing: '2026-12-22T11:43:52+08:00'
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  prompt_ids: []
```

<a id="c1-003"></a>
#### c1-003 · Retro 3D Maze（Opus对照样本）
```yaml
- id: c1-003
  collection: 1
  model: Claude Opus 5.6
  title: Retro 3D Maze（Opus对照样本）
  url: https://gameslop.live/lab/retro-3d/claude-opus-5-6-maze-1/
  tags:
  - 迷宫
  - 模型对照
  status: 页面可访问（未实际试玩）
  added: '2026-12-22'
  note: 发布方明确Opus5.6对照Astra；此URL标明Opus版本，不把该地址计入Astra。
  author: GameSlop
  source: https://x.com/TheGameSlop/status/2135123322694512871
  link_source: https://x.com/TheGameSlop/status/2135123322694512871
  model_verification: 原作者公开声明（非后台日志审计）
  model_evidence: "Just benchmarked Opus 5.6 vs Astra 6.3 for game creation. \n\nTeaser: Opus has better 3D but\
    \ Astra is cheaper.\n\n\nhttps://\ngameslop.live/lab/retro-3d/c\nlaude-opus-5-6-maze-1/\n…"
  url_evidence: 原作者公开帖子/同作回复的URL实体
  published_utc: '2026-12-21T21:20:43+00:00'
  published_beijing: '2026-12-22T05:20:43+08:00'
  link_published_utc: '2026-12-21T21:20:43+00:00'
  link_published_beijing: '2026-12-22T05:20:43+08:00'
  date_group: '2026-12-22'
  kind: game
  captured_at: '2026-12-22T03:29:47.344Z'
  found_in:
  - opus-short-game-top
  link_in_author_reply: false
  original_url: https://gameslop.live/lab/retro-3d/claude-opus-5-6-maze-1/
  http_status: 200
  landing_title: MAZE MUNCH 3D
  checked_at_utc: '2026-12-22T03:43:52.987160+00:00'
  checked_at_beijing: '2026-12-22T11:43:52+08:00'
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  prompt_ids: []
```

<a id="c1-004"></a>
#### c1-004 · Chimera（旧作修复）
```yaml
- id: c1-004
  collection: 1
  model: Claude Opus 5.6
  title: Chimera（旧作修复）
  url: https://chimera-game.marcindudek.dev/
  tags:
  - 抽卡
  - 旧作修复
  status: 页面可访问（未实际试玩）
  added: '2026-12-22'
  note: 作者明确Opus5.6修复此前Opus4.8作品；只证明参与修复，不能说整个游戏由5.6从零生成。
  author: Marcin Dudek | WordPress speed + AI
  source: https://x.com/MythThrazz/status/2135157555840106696
  link_source: https://x.com/MythThrazz/status/2135157555840106696
  model_verification: 原作者公开声明（非后台日志审计）
  model_evidence: "Another example, Opus 5.6 fixing the things made back by... Opus 4.8 \U0001F914 this time for\
    \ my previous \"Gacha\" game: \n\nhttps://\nchimera-game.marcindudek.dev"
  url_evidence: 原作者公开帖子/同作回复的URL实体
  published_utc: '2026-12-21T23:36:45+00:00'
  published_beijing: '2026-12-22T07:36:45+08:00'
  link_published_utc: '2026-12-21T23:36:45+00:00'
  link_published_beijing: '2026-12-22T07:36:45+08:00'
  date_group: '2026-12-22'
  kind: game
  captured_at: '2026-12-22T03:29:47.344Z'
  found_in:
  - opus-short-game-top
  link_in_author_reply: false
  original_url: https://chimera-game.marcindudek.dev/
  http_status: 200
  landing_title: Choose your starter — CHIMERA
  checked_at_utc: '2026-12-22T03:43:54.686206+00:00'
  checked_at_beijing: '2026-12-22T11:43:54+08:00'
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  prompt_ids: []
```

<a id="c1-005"></a>
#### c1-005 · Keep the Moon
```yaml
- id: c1-005
  collection: 1
  model: Claude Opus 5.6
  title: Keep the Moon
  url: https://yellowsunsystems.com/games/keep-the-moon/
  tags:
  - 休闲
  - 月亮
  status: 页面可访问（未实际试玩）
  added: '2026-12-22'
  note: 作者明确Opus5.6聊天界面数分钟制作；流畅性与制作时间为作者说法。
  author: Roland Fernandez
  source: https://x.com/rolandalong/status/2135176949358272789
  link_source: https://x.com/rolandalong/status/2135176949358272789
  model_verification: 原作者公开声明（非后台日志审计）
  model_evidence: "A game created in a just a few minutes from the Chat interface of Opus 5.6. \n\nGive it a try\
    \ here: \nhttps://\nyellowsunsystems.com/games/keep-the\n-moon/\n… (and note the animation smoothness)"
  url_evidence: 原作者公开帖子/同作回复的URL实体
  published_utc: '2026-12-22T00:53:49+00:00'
  published_beijing: '2026-12-22T08:53:49+08:00'
  link_published_utc: '2026-12-22T00:53:49+00:00'
  link_published_beijing: '2026-12-22T08:53:49+08:00'
  date_group: '2026-12-22'
  kind: game
  captured_at: '2026-12-22T03:44:22.945Z'
  found_in:
  - moonkeep-thread
  - opus-short-games-live
  - full-primary
  link_in_author_reply: false
  original_url: https://yellowsunsystems.com/games/keep-the-moon/
  http_status: 200
  landing_title: Keep the moon
  checked_at_utc: '2026-12-22T03:43:55.732217+00:00'
  checked_at_beijing: '2026-12-22T11:43:55+08:00'
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  prompt_ids: []
```

<a id="c1-006"></a>
#### c1-006 · Dye Trying（节奏平台·App Store）
```yaml
- id: c1-006
  collection: 1
  model: Claude Opus 5.6
  title: Dye Trying（节奏平台·App Store）
  url: https://apps.apple.com/us/app/dye-trying-rhythm-platformer/id6849964677
  tags:
  - 平台跳跃
  - 节奏
  - iOS
  status: 跳转到非目标商店首页（未确认目标App/未安装）
  added: '2026-12-22'
  note: 原作者说Opus5.6一Prompt制作并上架；这里是商店链接，本轮请求跳到通用Today页，未确认目标App上架，未安装或验证审核过程。
  author: Perry
  source: https://x.com/YourGuyForAi/status/2135214062170747390
  link_source: https://x.com/YourGuyForAi/status/2135214062170747390
  model_verification: 原作者公开声明（非后台日志审计）
  model_evidence: "Made this entire game with Opus 5.6 with one prompt and got it in the App Store. wtf \U0001F633\
    \ \n\n\nhttps://\napps.apple.com/us/app/dye-try\ning-rhythm-platformer/id6849964677\n…"
  url_evidence: 原作者可见的完整明文URL；没有按视频/名称猜写
  published_utc: '2026-12-22T03:21:17+00:00'
  published_beijing: '2026-12-22T11:21:17+08:00'
  link_published_utc: '2026-12-22T03:21:17+00:00'
  link_published_beijing: '2026-12-22T11:21:17+08:00'
  date_group: '2026-12-22'
  kind: store
  captured_at: '2026-12-22T03:34:37.037Z'
  found_in:
  - dye-trying-thread
  - opus-short-game-live
  - opus-short-prompt-live
  - opus-simple-live
  - full-primary
  link_in_author_reply: false
  original_url: https://apps.apple.com/us/app/dye-trying-rhythm-platformer/id6849964677
  http_status: 200
  landing_title: ‎iPhone 版“Today” - App Store
  checked_at_utc: '2026-12-22T03:43:56.344762+00:00'
  checked_at_beijing: '2026-12-22T11:43:56+08:00'
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  redirect_url: https://apps.apple.com/cn/iphone/today
  prompt_ids: []
```

<a id="c1-007"></a>
#### c1-007 · HARROW（科幻生存恐怖）
```yaml
- id: c1-007
  collection: 1
  model: Claude Opus 5.6
  title: HARROW（科幻生存恐怖）
  url: https://opengame.io/g/z7fcke5zr5
  tags:
  - 恐怖
  - WebGPU
  - Blender
  status: 页面可访问（未实际试玩）
  added: '2026-12-22'
  note: TokenGremlin本人声明Opus5.6 Max在Devin中开发，5.5小时、118.8MB及9专门助手是作者说法，不能视为本轮验证；真实入口在作者评论里。
  author: Token Gremlin
  source: https://x.com/TokenGremlin/status/2135207447035854885
  link_source: https://x.com/TokenGremlin/status/2135208128740241719
  model_verification: 原作者公开声明（非后台日志审计）
  model_evidence: 'I gave Opus 5.6 one ambitious prompt to build a third-person sci-fi survival horror game in Max
    effort mode with full autonomy on Devin. It spun up 9 specialist subagents in parallel, burned through my entire
    plan quota, worked for 5.5 hours, and handed me HARROW, the craziest result I''ve ever seen packed into a single
    HTML file.


    Not a single asset was downloaded or made with an AI 3D or audio generator. It sculpted everything from scratch
    in Blender with Python scripts and signed distance fields, and synthesized all the audio, music, and voices
    in JavaScript at load.


    What''s inside this one 118.8 MB HTML file:


    - 8 chapters, 3 creature types, limb-cutting combat, checkpoints, audio logs, and gamepad support

    - 173 3D assets (349 meshes) and 7.7 million triangles of unique geometry (the hero alone has 318k triangles
    and 63 bones)

    - Custom WebGPU deferred renderer written in WGSL with bounced light, soft shadows, reflections, volumetric
    fog, bloom, depth of field, and temporal upscaling

    - 28 GPU-generated materials (up to 2048px) and live procedural animation (inverse kinematics, planted feet,
    recoil, ragdolls)

    - 121 procedural sounds with 357 variations


    I''ll drop the playable link, technical report, and receipts right below.'
  url_evidence: 原作者公开帖子/同作回复的URL实体
  published_utc: '2026-12-22T02:55:00+00:00'
  published_beijing: '2026-12-22T10:55:00+08:00'
  link_published_utc: '2026-12-22T02:57:42+00:00'
  link_published_beijing: '2026-12-22T10:57:42+08:00'
  date_group: '2026-12-22'
  kind: game
  captured_at: '2026-12-22T03:43:36.208Z'
  found_in:
  - harrow-thread
  - opus-short-game-live
  - full-primary
  link_in_author_reply: true
  original_url: https://opengame.io/g/z7fcke5zr5
  http_status: 200
  landing_title: Harrow · OpenGame
  checked_at_utc: '2026-12-22T03:56:10.693146+00:00'
  checked_at_beijing: '2026-12-22T11:56:10+08:00'
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  prompt_ids: []
```

<a id="c1-008"></a>
#### c1-008 · Skate City（Roblox）
```yaml
- id: c1-008
  collection: 1
  model: Claude Opus 5.6
  title: Skate City（Roblox）
  url: https://roblox.com/games/138935927635820/Skate-City
  tags:
  - 滑板
  - Roblox
  status: 地区跳转到Roblox首页（未确认游戏可访问）
  added: '2026-12-22'
  note: 作者明确Opus5.6制作并给完整Roblox地址；本轮地区跳转到Roblox首页，不把首页当游戏或说已试玩；两条输入未公开全文。
  author: Vitor 🍃
  source: https://x.com/vijc__/status/2135208369958932979
  link_source: https://x.com/vijc__/status/2135208369958932979
  model_verification: 原作者公开声明（非后台日志审计）
  model_evidence: 'Claude Opus 5.6 just one-shotted a full Roblox game 🤯


    One prompt = a whole skate city with tricks, combos, a shop and missions. A second prompt for polish.


    I didn''t write a single line of code.


    Play it free 🛹👇


    https://

    roblox.com/games/13893592

    7635820/Skate-City

    …'
  url_evidence: 原作者可见的完整明文URL；没有按视频/名称猜写
  published_utc: '2026-12-22T02:58:40+00:00'
  published_beijing: '2026-12-22T10:58:40+08:00'
  link_published_utc: '2026-12-22T02:58:40+00:00'
  link_published_beijing: '2026-12-22T10:58:40+08:00'
  date_group: '2026-12-22'
  kind: game
  captured_at: '2026-12-22T03:44:43.380Z'
  found_in:
  - opus-short-game-live
  - opus-short-games-live
  - robloxskate-thread
  - full-primary
  link_in_author_reply: false
  original_url: https://roblox.com/games/138935927635820/Skate-City
  http_status: 404
  landing_title: 404 Not Found
  checked_at_utc: '2026-12-22T03:56:11.016484+00:00'
  checked_at_beijing: '2026-12-22T11:56:11+08:00'
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  redirect_url: https://www.roblox.cn/home
  prompt_ids: []
```

<a id="c1-009"></a>
#### c1-009 · Flisk · Opus 5.6游戏筛选页
```yaml
- id: c1-009
  collection: 1
  model: Claude Opus 5.6
  title: Flisk · Opus 5.6游戏筛选页
  url: https://websites.flisk.si/?made=claude-opus-5-6&kind=games
  tags:
  - 合集
  - 模型筛选
  status: 合集/门户页可访问（未逐项试玩）
  added: '2026-12-22'
  note: 公开整理者给出Opus5.6 games筛选参数；只计一个合集入口，没有逐项验证每款型号、作者或可玩性。
  author: hexawow
  source: https://x.com/hexawow/status/2135137572406063528
  link_source: https://x.com/hexawow/status/2135137572406063528
  model_verification: 原作者公开声明（非后台日志审计）
  model_evidence: "Opus 5.6 games \nhttps://\nwebsites.flisk.si/?made=claude-o\npus-5-6&kind=games\n…"
  url_evidence: 原作者公开帖子/同作回复的URL实体
  published_utc: '2026-12-21T22:17:20+00:00'
  published_beijing: '2026-12-22T06:17:20+08:00'
  link_published_utc: '2026-12-21T22:17:20+00:00'
  link_published_beijing: '2026-12-22T06:17:20+08:00'
  date_group: '2026-12-22'
  kind: collection
  captured_at: '2026-12-22T03:31:10.442Z'
  found_in:
  - opus-short-games-top
  link_in_author_reply: false
  original_url: https://websites.flisk.si/?made=claude-opus-5-6&kind=games
  http_status: 200
  landing_title: 'Websites: sites made with AI models, side by side'
  checked_at_utc: '2026-12-22T03:56:15.599217+00:00'
  checked_at_beijing: '2026-12-22T11:56:15+08:00'
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  prompt_ids: []
```

<a id="search-log-2026-12-22"></a>
### 最新 / 热门检索矩阵与限制

- 本模型11次检索尝试，8次取得帖子（包括中途报错的部分结果）；失败、空结果与滚动上限均列下。
- 三模型共用的线程/归档列表见 [工作区核验记录](../multimodel-x-research-2026-12-22/research-report.md)；每条metadata的found_in/source保留具体来源。
- X出现请重新加载错误，部分长式检索未完成；随后用短式查询/公开作者页补查。仅查到的结果属于已取得，不将失败查询宣称为完整覆盖。
- 最新/热门不是完整官方排行榜，隐藏评论、折叠回复和截止后新增仍可能漏掉。
- 未访问私信/Cookie/凭据；未发送索取评论、调用付费抓取或执行下载游戏。

| 检索名 | 排序 | 查询 | 帖数 | 快照/上限 | 结束UTC | 终止原因 |
|---|---|---|---|---|---|---|
| opus-all-live | live | ("Opus 5.6" OR "Opus5.6" OR "Opus-5.6" OR "claude-opus-5-6" OR Opus56) (game OR games OR playable OR gameplay OR 游戏 OR 遊戲 OR ゲーム OR 게임 OR juego OR jogo OR jeu OR spiel OR игра OR oyun OR permainan OR بازی) since:2026-12-01 until:2026-12-23 | 0 | 4/24 | 2026-12-22T03:18:21.678Z | X-error |
| opus-final-surf-live | live | "Opus 5.6" surf | 2 | 6/16 | 2026-12-22T03:57:56.816Z | no-new-after-5-scrolls |
| opus-final-surf-top | top | "Opus 5.6" surf | 2 | 6/16 | 2026-12-22T03:58:11.919Z | no-new-after-5-scrolls |
| opus-short-game-live | live | "Opus 5.6" game | 50 | 24/24 | 2026-12-22T03:28:58.901Z | scroll-limit |
| opus-short-game-top | top | "Opus 5.6" game | 40 | 24/24 | 2026-12-22T03:29:47.344Z | scroll-limit |
| opus-short-games-live | live | "Opus 5.6" games | 55 | 20/20 | 2026-12-22T03:30:28.820Z | scroll-limit |
| opus-short-games-top | top | "Opus 5.6" games | 39 | 20/20 | 2026-12-22T03:31:10.442Z | scroll-limit |
| opus-short-prompt-live | live | "Opus 5.6" prompt | 40 | 20/20 | 2026-12-22T03:31:55.009Z | scroll-limit |
| opus-short-prompt-top | top | "Opus 5.6" prompt | 0 | 4/20 | 2026-12-22T03:32:07.293Z | X-error |
| opus-simple-live | live | "Opus 5.6" game | 6 | 6/16 | 2026-12-22T03:25:01.138Z | no-new-after-5-scrolls |
| opus-supp-jp-live | live | "Opus 5.6" ゲーム | 0 | 2/14 | 2026-12-22T03:42:21.035Z | X-error |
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

**本轮新增10个确认入口**（9游戏/可玩原型＋1相关入口），0项同作更新另列；累计19个确认入口。

### 2026-12-23 · 2个入口

| id | 项目 | 类型 / 标签 | 原帖时间（北京时间） | 真实入口 | 访问核验 | 作者来源 | Prompt |
|---|---|---|---|---|---|---|---|
| c1-012 | [Cloudfall（Zelda风格）](#c1-012) | 游戏/可玩原型 / 冒险、协作 | 2026-12-23T08:16:50+08:00 | [真实入口](https://cloudfall.code-yeon-gyu.workers.dev) | 访问失败（不等于永久失效） | [Yeongyu Kim (Q)](https://x.com/q_yeon_gyu_kim/status/2135530031732715714) | 未取得公开原文 |
| c1-016 | [Night Cruise（夜间竞速）](#c1-016) | 游戏/可玩原型 / 竞速 | 2026-12-23T00:00:08+08:00 | [真实入口](https://aff.laurgrowth.com/night-cruise) | 访问失败（不等于永久失效） | [Laur](https://x.com/laurgrowth/status/2135405034997506299) | 未取得公开原文 |

### 2026-12-24 · 1个入口

| id | 项目 | 类型 / 标签 | 原帖时间（北京时间） | 真实入口 | 访问核验 | 作者来源 | Prompt |
|---|---|---|---|---|---|---|---|
| c1-017 | [Elory · 街头竞速预告](#c1-017) | 预告/介绍（非试玩） / 竞速、等待名单 | 2026-12-24T09:24:57+08:00 | [真实入口](https://elory.ai) | 项目介绍/预告页可访问（非即时试玩） | [Elory](https://x.com/EloryAI/status/2135909561336733975) | 未取得公开原文 |

### 2026-12-25 · 5个入口

| id | 项目 | 类型 / 标签 | 原帖时间（北京时间） | 真实入口 | 访问核验 | 作者来源 | Prompt |
|---|---|---|---|---|---|---|---|
| c1-010 | [Lill & Bell（旧作润色）](#c1-010) | 游戏/可玩原型 / 联机、儿童、协作 | 2026-12-25T16:49:26+08:00 | [真实入口](https://lillandbell.com) | 访问失败（不等于永久失效） | [Niclas Vestlund](https://x.com/niclasvestlund/status/2136383808857411667) | 未取得公开原文 |
| c1-011 | [Asunder（竞技场射击）](#c1-011) | 游戏/可玩原型 / 射击、竞技场、协作 | 2026-12-25T11:27:37+08:00 | [真实入口](https://play.asunder.workers.dev) | 访问失败（不等于永久失效） | [Sestina](https://x.com/SestinaTW/status/2136302820014039460) | 未取得公开原文 |
| c1-013 | [Demolition Crew 7（建筑破坏）](#c1-013) | 游戏/可玩原型 / 破坏、联机 | 2026-12-25T18:20:33+08:00 | [真实入口](https://demolitionteamno7.web.app) | 页面可访问（未实际试玩） | [Joseph Lee](https://x.com/lee76joseph/status/2136406737095913962) | 未取得公开原文 |
| c1-014 | [Verano Bay（直升机闯门）](#c1-014) | 游戏/可玩原型 / 飞行、Three.js | 2026-12-25T06:05:28+08:00 | [真实入口](https://lag1r.github.io/verano-bay/) | 页面可访问（未实际试玩） | [Akito](https://x.com/itsak1to/status/2136221746223075797) | 未取得公开原文 |
| c1-015 | [Cold Smoke（雪地摩托竞速）](#c1-015) | 游戏/可玩原型 / 竞速、雪地 | 2026-12-25T11:28:52+08:00 | [真实入口](https://cold-smoke-game.vercel.app) | 页面可访问（未实际试玩） | [AIPlay](https://x.com/vik_phx/status/2136303134100083165) | 未取得公开原文 |

### 2026-12-27 · 1个入口

| id | 项目 | 类型 / 标签 | 原帖时间（北京时间） | 真实入口 | 访问核验 | 作者来源 | Prompt |
|---|---|---|---|---|---|---|---|
| c1-018 | [Saltlight（Opus对照版）](#c1-018) | 游戏/可玩原型 / 探索、模型对照 | 2026-12-27T09:17:32+08:00 | [真实入口](https://saltlight.veltor.space) | 页面可访问（未实际试玩） | [Finn](https://x.com/F1nn_2010/status/2136994858925482376) | [p1-006](02-Opus-5.6-提示词.md#p1-006) |

### 2026-12-28 · 1个入口

| id | 项目 | 类型 / 标签 | 原帖时间（北京时间） | 真实入口 | 访问核验 | 作者来源 | Prompt |
|---|---|---|---|---|---|---|---|
| c1-019 | [ノハラノサウルス（恐龙成长·Opus版）](#c1-019) | 游戏/可玩原型 / 算术、平台跳跃、日文 | 2026-12-28T08:40:03+08:00 | [真实入口](https://ambivra.net/games/opus-56/) | 页面可访问（未实际试玩） | [nananaoto｜Ambivra・NowNext開発中](https://x.com/nananaoto_Ambvr/status/2137347812694294709) | [p1-007](02-Opus-5.6-提示词.md#p1-007) |

### 同作更新（不增加新作品数量）

| 更新ID | 旧记录 | 内容 | 原帖时间 | 新入口 | 来源 |
|---|---|---|---|---|---|

### 归属不足 / 非新增候选（不计入确认数量）

| 线索 | 候选网址 | 来源 | 原因 |
|---|---|---|---|
| Rustblock | [候选网址](https://stage3d.site.creght.cn/scenes/rustblock.html) | [公开来源](https://x.com/hi_bysir/status/2135659235925234093) | 有分享者的型号声明，未明确原作者身份；不按一次分享自动确认。 |
| Higgsfield 3v3 FPS | [候选网址](https://tordam.pages.dev/bu7cxgtbff4g/#Q7G8S9J) | [公开来源](https://x.com/sukyamii/status/2136388240567681466) | 帖子明确Higgsfield built it，当前分享者非制作方，未取得Higgsfield原始声明；保留fragment，不伪造试玩。 |
| Dune Run素材包 | [候选网址](https://lummox-dune-run.vercel.app) | [公开来源](https://x.com/Lummox_eth/status/2136104976166596803) | 是受限下载素材套件而非取得真实游戏，未绕过关注/时间窗口。 |
| Thin Air | [候选网址](https://thinair.hridya.tech/) | [公开来源](https://x.com/AlecInRealTime/status/2136847652625014892) | 转载者给出Astra/Opus协作，尚未取得制作人的模型分工。 |
| Windline | [候选网址](https://manxlab.com/games/windline/) | [公开来源](https://x.com/sikaozhifu1/status/2137367319584354343) | 转载according to creator，作者型号证据未补齐。 |

### 未取得真实入口的线索


### 本轮新增及更新metadata

<a id="c1-010"></a>
#### c1-010 · Lill & Bell（旧作润色）
```yaml
- id: c1-010
  collection: 1
  model: Claude Opus 5.6
  title: Lill & Bell（旧作润色）
  url: https://lillandbell.com
  tags:
  - 联机
  - 儿童
  - 协作
  status: 访问失败（不等于永久失效）
  added: '2026-12-28'
  note: 原作者明确Astra6.3制作、Opus5.6润色；Opus只是参与润色，不说独立从零制作。与Astra同一作品按模型各自贡献记录。
  author: Niclas Vestlund
  source: https://x.com/niclasvestlund/status/2136383808857411667
  link_source: https://x.com/niclasvestlund/status/2136383808857411667
  model_verification: 原作者/制作方公开型号声明（非后台日志审计）
  model_evidence: "For the past few weeks I've been building a game that just keeps growing \U0001F331\nIt's multiplayer,\
    \ made for playing with your kids \U0001F49B\nTrains, helicopters, a submarine, dinosaurs \U0001F995\nBuilt\
    \ with Astra 6.3, polished with Opus 5.6.\nLill & Bell \U0001F449 \nhttps://\nlillandbell.com"
  url_evidence: 原帖或同作者同作品评论的公开链接实体
  published_utc: '2026-12-25T08:49:26+00:00'
  published_beijing: '2026-12-25T16:49:26+08:00'
  link_published_utc: '2026-12-25T08:49:26+00:00'
  link_published_beijing: '2026-12-25T16:49:26+08:00'
  date_group: '2026-12-25'
  kind: game
  captured_at: '2026-12-25T10:41:21.861Z'
  found_in:
  - astra-day25-live
  - opus-recovery-game-top
  - full-primary
  link_in_author_reply: false
  original_url: https://lillandbell.com
  http_status: null
  landing_title: ''
  checked_at_utc: '2026-12-25T10:36:45.511421+00:00'
  checked_at_beijing: '2026-12-25T18:36:45+08:00'
  written_at_utc: '2026-12-28T02:51:14.595188+00:00'
  written_at_beijing: '2026-12-28T10:51:14+08:00'
  prompt_ids: []
```

<a id="c1-011"></a>
#### c1-011 · Asunder（竞技场射击）
```yaml
- id: c1-011
  collection: 1
  model: Claude Opus 5.6
  title: Asunder（竞技场射击）
  url: https://play.asunder.workers.dev
  tags:
  - 射击
  - 竞技场
  - 协作
  status: 访问失败（不等于永久失效）
  added: '2026-12-28'
  note: 原作者明确Opus5.6为创意/编程主导，Astra6.3用于美术与声音；同一作品跨模型按分工记，不跨作品借用型号。
  author: Sestina
  source: https://x.com/SestinaTW/status/2136302820014039460
  link_source: https://x.com/SestinaTW/status/2136302820014039460
  model_verification: 原作者/制作方公开型号声明（非后台日志审计）
  model_evidence: 'If you ever liked halo 2 or other arena shooters, check out my game!  Opus 5.6 as creative co-director
    programming lead with Astra 6.3 for art and sound.



    https://

    x.com/SestinaTW/stat

    us/2136302172220616966?Ow=VwpkanAvB4wSmfLxsZk&s=20

    …



    https://

    play.asunder.workers.dev'
  url_evidence: 原帖或同作者同作品评论的公开链接实体
  published_utc: '2026-12-25T03:27:37+00:00'
  published_beijing: '2026-12-25T11:27:37+08:00'
  link_published_utc: '2026-12-25T03:27:37+00:00'
  link_published_beijing: '2026-12-25T11:27:37+08:00'
  date_group: '2026-12-25'
  kind: game
  captured_at: '2026-12-25T10:41:15.850Z'
  found_in:
  - astra-latest-live
  - asunder-thread
  - full-primary
  link_in_author_reply: false
  original_url: https://play.asunder.workers.dev
  http_status: null
  landing_title: ''
  checked_at_utc: '2026-12-25T10:36:46.175764+00:00'
  checked_at_beijing: '2026-12-25T18:36:46+08:00'
  written_at_utc: '2026-12-28T02:51:14.595188+00:00'
  written_at_beijing: '2026-12-28T10:51:14+08:00'
  prompt_ids: []
```

<a id="c1-012"></a>
#### c1-012 · Cloudfall（Zelda风格）
```yaml
- id: c1-012
  collection: 1
  model: Claude Opus 5.6
  title: Cloudfall（Zelda风格）
  url: https://cloudfall.code-yeon-gyu.workers.dev
  tags:
  - 冒险
  - 协作
  status: 访问失败（不等于永久失效）
  added: '2026-12-28'
  note: 原作者明确通过omo.dev联合Opus5.6与Astra6.3开发；不是Opus5.6独立从零作品，不用omo.dev工具首页代替真实游戏。
  author: Yeongyu Kim (Q)
  source: https://x.com/q_yeon_gyu_kim/status/2135530031732715714
  link_source: https://x.com/q_yeon_gyu_kim/status/2135530031732715714
  model_verification: 原作者/制作方公开型号声明（非后台日志审计）
  model_evidence: "Opus 5.6 just dropped and it's insane at 3D graphics\n\nupdated to support opus 5.6 on \nhttps://\n\
    omo.dev today\nand ran a swarm of Opus 5.6 and Astra 6.3\n\nno game engine,\nno assets,\nno audio\n\nfor this\
    \ zelda like game\n\nyou can play here too\n\nhttps://\ncloudfall.code-yeon-gyu.workers.dev"
  url_evidence: 原帖或同作者同作品评论的公开链接实体
  published_utc: '2026-12-23T00:16:50+00:00'
  published_beijing: '2026-12-23T08:16:50+08:00'
  link_published_utc: '2026-12-23T00:16:50+00:00'
  link_published_beijing: '2026-12-23T08:16:50+08:00'
  date_group: '2026-12-23'
  kind: game
  captured_at: '2026-12-25T10:48:58.337Z'
  found_in:
  - cloudfall-thread
  - opus-recovery-game-top
  link_in_author_reply: false
  original_url: https://cloudfall.code-yeon-gyu.workers.dev
  http_status: null
  landing_title: ''
  checked_at_utc: '2026-12-28T02:32:40.678360+00:00'
  checked_at_beijing: '2026-12-28T10:32:40+08:00'
  written_at_utc: '2026-12-28T02:51:14.595188+00:00'
  written_at_beijing: '2026-12-28T10:51:14+08:00'
  prompt_ids: []
```

<a id="c1-013"></a>
#### c1-013 · Demolition Crew 7（建筑破坏）
```yaml
- id: c1-013
  collection: 1
  model: Claude Opus 5.6
  title: Demolition Crew 7（建筑破坏）
  url: https://demolitionteamno7.web.app
  tags:
  - 破坏
  - 联机
  status: 页面可访问（未实际试玩）
  added: '2026-12-28'
  note: 原作者明确ClaudeOpus5.6开发，灵感来自Aftershock；四场地/八玩家/免注册为作者说明，未多人试玩。
  author: Joseph Lee
  source: https://x.com/lee76joseph/status/2136406737095913962
  link_source: https://x.com/lee76joseph/status/2136406737095913962
  model_verification: 原作者/制作方公开型号声明（非后台日志审计）
  model_evidence: 'I made a game about knocking buildings down in a typhoon. Or in the snow, next to a snowman.


    Demolition Crew 7 runs in your browser. 4 sites, up to 8 players, no sign-up.


    Built with Claude Opus 5.6, inspired by Aftershock.


    https://

    demolitionteamno7.web.app

    #indiegame'
  url_evidence: 原帖或同作者同作品评论的公开链接实体
  published_utc: '2026-12-25T10:20:33+00:00'
  published_beijing: '2026-12-25T18:20:33+08:00'
  link_published_utc: '2026-12-25T10:20:33+00:00'
  link_published_beijing: '2026-12-25T18:20:33+08:00'
  date_group: '2026-12-25'
  kind: game
  captured_at: '2026-12-25T10:49:16.608Z'
  found_in:
  - demolition-thread
  - opus-short-games-live
  link_in_author_reply: false
  original_url: https://demolitionteamno7.web.app
  http_status: 200
  landing_title: 철거반 7호
  checked_at_utc: '2026-12-28T02:32:41.169879+00:00'
  checked_at_beijing: '2026-12-28T10:32:41+08:00'
  written_at_utc: '2026-12-28T02:51:14.595188+00:00'
  written_at_beijing: '2026-12-28T10:51:14+08:00'
  prompt_ids: []
```

<a id="c1-014"></a>
#### c1-014 · Verano Bay（直升机闯门）
```yaml
- id: c1-014
  collection: 1
  model: Claude Opus 5.6
  title: Verano Bay（直升机闯门）
  url: https://lag1r.github.io/verano-bay/
  tags:
  - 飞行
  - Three.js
  status: 页面可访问（未实际试玩）
  added: '2026-12-28'
  note: 公开帖子与制作方仓库互相链接：README明确Built with ClaudeOpus5.6并指向@itsak1to，九闸门和45.6秒为作者说明，不将No game engine误解为没有Three.js库。
  author: Akito
  source: https://x.com/itsak1to/status/2136221746223075797
  link_source: https://x.com/itsak1to/status/2136221746223075797
  model_verification: 原作者/制作方公开型号声明（非后台日志审计）
  model_evidence: "Opus 5.6 ships F*CKING 3D games on its own once you plug the right prompt and idea into it\n\n\
    no game engine, just code\na whole city, live traffic, land on any roof\n\n45.6 sec is the time to beat\n\n\
    code: \nhttps://\ngithub.com/lag1r/verano-b\nay\n…\nplay: \nhttps://\nlag1r.github.io/verano-bay/\n\nbookmark\
    \ and follow so you don't miss what's next"
  url_evidence: 原帖或同作者同作品评论的公开链接实体
  published_utc: '2026-12-24T22:05:28+00:00'
  published_beijing: '2026-12-25T06:05:28+08:00'
  link_published_utc: '2026-12-24T22:05:28+00:00'
  link_published_beijing: '2026-12-25T06:05:28+08:00'
  date_group: '2026-12-25'
  kind: game
  captured_at: '2026-12-25T10:49:51.769Z'
  found_in:
  - opus-recovery-game-top
  - verano-thread
  link_in_author_reply: false
  original_url: https://lag1r.github.io/verano-bay/
  http_status: 200
  landing_title: Verano Bay
  checked_at_utc: '2026-12-28T02:32:41.296888+00:00'
  checked_at_beijing: '2026-12-28T10:32:41+08:00'
  written_at_utc: '2026-12-28T02:51:14.595188+00:00'
  written_at_beijing: '2026-12-28T10:51:14+08:00'
  prompt_ids: []
```

<a id="c1-015"></a>
#### c1-015 · Cold Smoke（雪地摩托竞速）
```yaml
- id: c1-015
  collection: 1
  model: Claude Opus 5.6
  title: Cold Smoke（雪地摩托竞速）
  url: https://cold-smoke-game.vercel.app
  tags:
  - 竞速
  - 雪地
  status: 页面可访问（未实际试玩）
  added: '2026-12-28'
  note: 作者明确ClaudeCode中Opus5.6制作，怀俄明山地、七对手和熊来自作者说明，未验收真实地图和物理。
  author: AIPlay
  source: https://x.com/vik_phx/status/2136303134100083165
  link_source: https://x.com/vik_phx/status/2136303134100083165
  model_verification: 原作者/制作方公开型号声明（非后台日志审计）
  model_evidence: "#ClaudeCode  Opus 5.6 built this snowmobile racing game.\n\nReal Wyoming mountains, seven rivals,\
    \ one bad-tempered bear. \n\nPlay it free: \nhttps://\ncold-smoke-game.vercel.app"
  url_evidence: 原帖或同作者同作品评论的公开链接实体
  published_utc: '2026-12-25T03:28:52+00:00'
  published_beijing: '2026-12-25T11:28:52+08:00'
  link_published_utc: '2026-12-25T03:28:52+00:00'
  link_published_beijing: '2026-12-25T11:28:52+08:00'
  date_group: '2026-12-25'
  kind: game
  captured_at: '2026-12-28T02:19:33.993Z'
  found_in:
  - coldsmoke-thread
  - opus-simple-types-live
  link_in_author_reply: false
  original_url: https://cold-smoke-game.vercel.app
  http_status: 200
  landing_title: Cold Smoke
  checked_at_utc: '2026-12-28T02:32:42.301818+00:00'
  checked_at_beijing: '2026-12-28T10:32:42+08:00'
  written_at_utc: '2026-12-28T02:51:14.595188+00:00'
  written_at_beijing: '2026-12-28T10:51:14+08:00'
  prompt_ids: []
```

<a id="c1-016"></a>
#### c1-016 · Night Cruise（夜间竞速）
```yaml
- id: c1-016
  collection: 1
  model: Claude Opus 5.6
  title: Night Cruise（夜间竞速）
  url: https://aff.laurgrowth.com/night-cruise
  tags:
  - 竞速
  status: 访问失败（不等于永久失效）
  added: '2026-12-28'
  note: 作者明确自己用Opus5.6制作且提供项目URL；20分钟/onePrompt是作者说法，未后台复算；公开页面不是自动可信性能证明。
  author: Laur
  source: https://x.com/laurgrowth/status/2135405034997506299
  link_source: https://x.com/laurgrowth/status/2135405034997506299
  model_verification: 原作者/制作方公开型号声明（非后台日志审计）
  model_evidence: "Claude Opus 5.6 just F*CKED actual game developers.\n\nI just made this 3D NIGHTSCAPE style racing\
    \ game with ONE prompt\n\nopus 5.6 built this from scratch in 20 minutes whereas it would take game devs MONTHS\
    \ to code this\n\n- > \nhttp://\naff.laurgrowth.com/night-cruise\n\ndropping the link here + FULL PROMPT used\
    \ to make this for anyone that wants to give it a run (feedback in comments is welcome)"
  url_evidence: 原帖或同作者同作品评论的公开链接实体
  published_utc: '2026-12-22T16:00:08+00:00'
  published_beijing: '2026-12-23T00:00:08+08:00'
  link_published_utc: '2026-12-22T16:00:08+00:00'
  link_published_beijing: '2026-12-23T00:00:08+08:00'
  date_group: '2026-12-23'
  kind: game
  captured_at: '2026-12-28T02:20:02.630Z'
  found_in:
  - nightcruise-thread
  - opus-simple-types-top
  link_in_author_reply: false
  original_url: https://aff.laurgrowth.com/night-cruise
  http_status: null
  landing_title: ''
  checked_at_utc: '2026-12-28T02:32:44.014978+00:00'
  checked_at_beijing: '2026-12-28T10:32:44+08:00'
  written_at_utc: '2026-12-28T02:51:14.595188+00:00'
  written_at_beijing: '2026-12-28T10:51:14+08:00'
  prompt_ids: []
```

<a id="c1-017"></a>
#### c1-017 · Elory · 街头竞速预告
```yaml
- id: c1-017
  collection: 1
  model: Claude Opus 5.6
  title: Elory · 街头竞速预告
  url: https://elory.ai
  tags:
  - 竞速
  - 等待名单
  status: 项目介绍/预告页可访问（非即时试玩）
  added: '2026-12-28'
  note: 制作方明确Opus5.6开发12小时并说Soon可玩/重混；当前Elory站是等待名单而不是实际游戏客户端，未注册或订阅，不能称已试玩。
  author: Elory
  source: https://x.com/EloryAI/status/2135909561336733975
  link_source: https://x.com/EloryAI/status/2135909561336733975
  model_verification: 原作者/制作方公开型号声明（非后台日志审计）
  model_evidence: "Opus 5.6 built this street racing game in 12 hours.\n\nSoon you can play and remix it for free\
    \ on Elory.\n\nJoin the waitlist for early access:\n\n→ \nhttps://\nelory.ai"
  url_evidence: 原帖或同作者同作品评论的公开链接实体
  published_utc: '2026-12-24T01:24:57+00:00'
  published_beijing: '2026-12-24T09:24:57+08:00'
  link_published_utc: '2026-12-24T01:24:57+00:00'
  link_published_beijing: '2026-12-24T09:24:57+08:00'
  date_group: '2026-12-24'
  kind: intro
  captured_at: '2026-12-28T02:20:18.741Z'
  found_in:
  - elory-thread
  - opus-simple-types-top
  link_in_author_reply: false
  original_url: https://elory.ai
  http_status: 200
  landing_title: Elory
  checked_at_utc: '2026-12-28T02:32:44.427874+00:00'
  checked_at_beijing: '2026-12-28T10:32:44+08:00'
  written_at_utc: '2026-12-28T02:51:14.595188+00:00'
  written_at_beijing: '2026-12-28T10:51:14+08:00'
  prompt_ids: []
```

<a id="c1-018"></a>
#### c1-018 · Saltlight（Opus对照版）
```yaml
- id: c1-018
  collection: 1
  model: Claude Opus 5.6
  title: Saltlight（Opus对照版）
  url: https://saltlight.veltor.space
  tags:
  - 探索
  - 模型对照
  status: 页面可访问（未实际试玩）
  added: '2026-12-28'
  note: 同作者同题明确该URL为Opus5.6，turbo-coast为Astra6.3；不是同一模型两作品或混合标签。
  author: Finn
  source: https://x.com/F1nn_2010/status/2136994858925482376
  link_source: https://x.com/F1nn_2010/status/2136994858925482376
  model_verification: 原作者/制作方公开型号声明（非后台日志审计）
  model_evidence: "i gave opus 5.6 ultracode and gpt 6.3 astra ultra the same prompt:\n\n\"make the most super detailed\
    \ best browser game and host it . dont ask me anything just build yourself\"\n\n6.3 astra: \nhttps://\nturbo-coast.veltor.space\n\
    \nopus 5.6: \nhttps://\nsaltlight.veltor.space\n\ni'm building \n@Veltorcc\n so claude code, codex and cursor\
    \ keep working on your github repo with your laptop shut\n\nbring your own subscription. first 3 hours free,\
    \ no card, then from $4.50 a month\n\n\nhttps://\nveltor.cc"
  url_evidence: 原帖或同作者同作品评论的公开链接实体
  published_utc: '2026-12-27T01:17:32+00:00'
  published_beijing: '2026-12-27T09:17:32+08:00'
  link_published_utc: '2026-12-27T01:17:32+00:00'
  link_published_beijing: '2026-12-27T09:17:32+08:00'
  date_group: '2026-12-27'
  kind: game
  captured_at: '2026-12-28T02:27:48.303Z'
  found_in:
  - astra-28-27-top
  - finnduel-thread
  link_in_author_reply: false
  original_url: https://saltlight.veltor.space
  http_status: 200
  landing_title: Saltlight
  checked_at_utc: '2026-12-28T02:32:44.568613+00:00'
  checked_at_beijing: '2026-12-28T10:32:44+08:00'
  written_at_utc: '2026-12-28T02:51:14.595188+00:00'
  written_at_beijing: '2026-12-28T10:51:14+08:00'
  prompt_ids:
  - p1-006
```

<a id="c1-019"></a>
#### c1-019 · ノハラノサウルス（恐龙成长·Opus版）
```yaml
- id: c1-019
  collection: 1
  model: Claude Opus 5.6
  title: ノハラノサウルス（恐龙成长·Opus版）
  url: https://ambivra.net/games/opus-56/
  tags:
  - 算术
  - 平台跳跃
  - 日文
  status: 页面可访问（未实际试玩）
  added: '2026-12-28'
  note: X原帖给游戏广场与三模型分工，制作方页面明确Opus5.6改良版按钮；七阶段恐龙成长是制作方说明，未通关，不能拿Astra版或Fable版网址替代。
  author: nananaoto｜Ambivra・NowNext開発中
  source: https://x.com/nananaoto_Ambvr/status/2137347812694294709
  link_source: https://x.com/nananaoto_Ambvr/status/2137347812694294709
  model_verification: 原作者/制作方公开型号声明（非后台日志审计）
  model_evidence: '「式が正しければジャンプ」というお題で、3つのAIと算数ゲームを作ってみました。


    たまごから恐竜を育てるOpus 5.6、ドット絵の世界を旅するAstra 6.3、宇宙を走るFable 5.2。


    みなさんはどれが好きですか？🦖


    https://

    ambivra.net/games/'
  url_evidence: X作者公开游戏广场→制作方页面明确Opus 5.6改良版链接；只提取该型号按钮，排除Fable与Astra版。
  published_utc: '2026-12-28T00:40:03+00:00'
  published_beijing: '2026-12-28T08:40:03+08:00'
  link_published_utc: '2026-12-28T00:40:03+00:00'
  link_published_beijing: '2026-12-28T08:40:03+08:00'
  date_group: '2026-12-28'
  kind: game
  captured_at: '2026-12-28T02:34:02.974Z'
  found_in:
  - astra-late-ja-live
  link_in_author_reply: false
  original_url: https://ambivra.net/games/opus-56/
  http_status: 200
  landing_title: ノハラノサウルス（Opus 5.6 改良版） | Ambivra
  checked_at_utc: '2026-12-28T02:41:46.786834+00:00'
  checked_at_beijing: '2026-12-28T10:41:46+08:00'
  written_at_utc: '2026-12-28T02:51:14.595188+00:00'
  written_at_beijing: '2026-12-28T10:51:14+08:00'
  prompt_ids:
  - p1-007
```

<a id="search-log-2026-12-28"></a>
### 检索矩阵与限制

- 本模型12次最新/热门搜索尝试，8次取得帖子（含中途报错的部分结果）。已保存25日结果不重抓，后续补查26—28日。
- 检索含型号别名、多语种游戏/Prompt、🎮/链接/评论线索、类型、引擎、部署域名和作者线程；无法见到的隐藏/折叠评论、滚动上限之后及本轮截止后的记录仍可能遗漏。
- X报错/登录限制不当作没有新作品；公开HTTP200也可能只是X空壳。本轮主要证据来自已登录可见页面、作者公开全文和真实链接实体。
- 核验记录：[三模型增量报告](../multimodel-x-increment-2026-12-25/research-report-28.md)。

| 检索名 | 排序 | 查询 | 帖数 | 快照/上限 | 结束UTC | 终止原因 |
|---|---|---|---|---|---|---|
| opus-28-recent-live | live | "Opus 5.6" (game OR games OR playable OR 游戏 OR 遊戲 OR ゲーム OR 게임 OR juego OR jogo OR jeu OR spiel OR игра OR oyun OR permainan OR بازی) since:2026-12-25_10:40:00_UTC until:2026-12-28_16:00:00_UTC | 0 | 2/22 | 2026-12-28T02:36:22.248Z | X-error |
| opus-late-aliases-live | live | ("Opus 5.6" OR Opus5.6 OR "claude-opus-5-6") (game OR games OR 游戏 OR ゲーム OR playable) since:2026-12-25 | 0 | 2/18 | 2026-12-28T02:36:17.186Z | X-error |
| opus-latest-live | live | "Opus 5.6" (game OR games OR playable OR gameplay OR 游戏 OR 遊戲 OR ゲーム OR 게임 OR juego OR jogo OR jeu OR spiel OR игра OR oyun OR permainan OR بازی) since:2026-12-22_03:58:11_UTC until:2026-12-25_16:00:00_UTC | 0 | 2/24 | 2026-12-25T10:40:33.750Z | X-error |
| opus-recovery-game-top | top | "Opus 5.6" game since:2026-12-22 | 32 | 16/16 | 2026-12-25T10:44:41.008Z | scroll-limit |
| opus-short-games-live | live | "Opus 5.6" game since:2026-12-22 until:2026-12-26 | 40 | 18/18 | 2026-12-25T10:40:22.877Z | scroll-limit |
| opus-short-games-top | top | "Opus 5.6" game since:2026-12-22 until:2026-12-26 | 0 | 2/18 | 2026-12-25T10:40:31.837Z | X-error |
| opus-simple-engine-live | live | "Opus 5.6" (Three.js OR Blender OR Unreal) since:2026-12-22 | 32 | 14/14 | 2026-12-25T10:57:34.203Z | scroll-limit |
| opus-simple-engine-top | top | "Opus 5.6" (Three.js OR Blender OR Unreal) since:2026-12-22 | 10 | 6/14 | 2026-12-25T10:58:00.382Z | scroll-limit |
| opus-simple-prompt-live | live | "Opus 5.6" prompt since:2026-12-22 | 28 | 14/14 | 2026-12-25T10:55:21.877Z | scroll-limit |
| opus-simple-prompt-top | top | "Opus 5.6" prompt since:2026-12-22 | 27 | 14/14 | 2026-12-25T10:55:54.810Z | scroll-limit |
| opus-simple-types-live | live | "Opus 5.6" (FPS OR RPG OR racing OR horror) since:2026-12-22 | 32 | 14/14 | 2026-12-25T10:56:26.982Z | scroll-limit |
| opus-simple-types-top | top | "Opus 5.6" (FPS OR RPG OR racing OR horror) since:2026-12-22 | 27 | 14/14 | 2026-12-25T10:56:59.479Z | scroll-limit |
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
