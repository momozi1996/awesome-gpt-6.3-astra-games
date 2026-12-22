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
