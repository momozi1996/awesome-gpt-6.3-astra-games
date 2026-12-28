# GPT-Ada：公开游戏链接与提示词研究

> 独立模型专属记录，不继承其他模型的作品归属。首次收集：2026-12-22。


<a id="refresh-2026-12-22"></a>
## 2026-12-22 刷新（首次收录）

- 实际写入：2026-12-22T12:09:45+08:00；原帖发布时间另列，收录不等于当天首次制作。
- 最新和热门分别读取；X错误/空结果/滚动上限如实记录，不能承诺X全量无遗漏。
- 只纳入原作者/制作方明确型号且有真实入口的项目；协作、旧作改造、源码、下载和介绍页分别注明。
- HTTP可访问不等于已试玩；未安装游戏、未登录后台、未发评论或索取私密Prompt。
- `url`是实际项目入口，`source`/`link_source`是公开证据；Prompt的`game_url`未找到时为null，绝不拿X链接代替。

- **可用性**：官方Voyager面向获批企业/研究机构；研究预览下载不等于公众能直接调用GPT-Ada。不把“GPT Ada? not yet”的Astra案例算成Ada。
- 官方游戏两平台下载合并为每作品一条，Mac/Windows分别核验响应头，未下载约1.8GB文件。

**本轮收录2款官方游戏研究预览的下载入口**（CRITTERZ、Bite Size Town）；不是浏览器即时试玩，也不是四个平台各算一款。

### 2026-12-21 · 2个新增入口

| id | 项目 | 类别 / 标签 | 原帖时间（北京时间） | 真实入口 | 访问状态 | 作者原帖 | 公开Prompt |
|---|---|---|---|---|---|---|---|
| c1-001 | [CRITTERZ（电影世界研究预览）](#c1-001) | 下载（非即时试玩） / 研究预览、下载、Unreal | 2026-12-21T22:08:08+08:00 | [真实入口](https://cdn.openai.com/ctf-cdn/17bce258-4161-41af-982f-6ce1a4db4be9/CRITTERZ-Mac.zip)；[Windows下载](https://cdn.openai.com/ctf-cdn/4bcd248e-1cd1-484b-89e8-189a00488009/CRITTERZ-Windows.zip) | 下载响应头可访问（未下载/执行） | [OpenAI（制作方）](https://x.com/OpenAI/status/2135014459173445999) | 未取得原文 |
| c1-002 | [Bite Size Town（订书机吞噬城市）](#c1-002) | 下载（非即时试玩） / 研究预览、下载、Unreal | 2026-12-21T22:08:08+08:00 | [真实入口](https://cdn.openai.com/ctf-cdn/4a172efc-478c-48d4-ba3b-7f69664f7ba0/Bite-Size-Town-Mac.zip)；[Windows下载](https://cdn.openai.com/ctf-cdn/dec81af5-763b-489e-a0b1-2c1c7947c407/Bite-Size-Town-Windows.zip) | 下载响应头可访问（未下载/执行） | [OpenAI（制作方）](https://x.com/OpenAI/status/2135014459173445999) | 未取得原文 |

### 待核验 / 型号隔离（不计入确认数量）

| 线索 | 候选入口 | 公开来源 | 原因 |
|---|---|---|---|
| Dead Tide · Kasumi Run（不是Ada） | [候选入口](https://dead-tide-kasumi-run.vercel.app/) | [来源](https://x.com/AmirMushich/status/2135098699131068844) | 原帖明确“GPT Ada? not yet, but Astra 6.3”；这是负向证据，已归入Astra，绝不计入Ada。 |

### 有演示/原文但未找到真实游戏入口

- [木鸭/头盔资产与编辑工具](https://openai.com/index/next-generation-game-development/)：官方公开开发演示，但没有独立角色工具或资产的下载/即时试玩入口；不从视频反推未公开生产Prompt。

### 新增metadata

<a id="c1-001"></a>
#### c1-001 · CRITTERZ（电影世界研究预览）
```yaml
- id: c1-001
  collection: 1
  model: GPT-Ada
  title: CRITTERZ（电影世界研究预览）
  url: https://cdn.openai.com/ctf-cdn/17bce258-4161-41af-982f-6ce1a4db4be9/CRITTERZ-Mac.zip
  alternate_urls:
  - platform: Windows
    url: https://cdn.openai.com/ctf-cdn/4bcd248e-1cd1-484b-89e8-189a00488009/CRITTERZ-Windows.zip
    status: 下载响应头可访问（未下载/执行）
    http_status: 200
    checked_at_utc: '2026-12-22T03:56:16.159208+00:00'
  tags:
  - 研究预览
  - 下载
  - Unreal
  kind: download
  status: 下载响应头可访问（未下载/执行）
  added: '2026-12-22'
  note: 官方与Native Foreign/Amersia合作，输入电影片段和概念图，用GPT-Ada在Unreal中实现角色/环境/任务；研究预览约1.8GB，不保证所有设备运行。本轮只核验下载链接，未下载或执行。
    两平台是同一作品，计一个作品入口。
  author: OpenAI（制作方）
  source: https://x.com/OpenAI/status/2135014459173445999
  link_source: https://openai.com/index/next-generation-game-development/
  x_discovery: https://x.com/robina33jp/status/2135210327331807294
  model_verification: 官方制作方文章明确声明，非转载者归属
  model_evidence: 'We used GPT-Ada to build two games in two weeks.


    With Native Foreign and Amersia, we turned their upcoming film CRITTERZ into a playable 3D world.


    We built a game called Bite Size Town from scratch in Unreal Engine, drawing on what we learned from Epic Games.'
  published_utc: '2026-12-21T14:08:08+00:00'
  published_beijing: '2026-12-21T22:08:08+08:00'
  date_group: '2026-12-21'
  time_basis: OpenAI官方X分享帖时间；官网文章标注2026-12-21，未披露时区
  url_evidence: 官方Download按钮实体，Mac和Windows分别列出
  captured_at: '2026-12-22T03:18:39.830920+00:00'
  content_source: https://openai.com/index/next-generation-game-development/
  original_url: https://cdn.openai.com/ctf-cdn/17bce258-4161-41af-982f-6ce1a4db4be9/CRITTERZ-Mac.zip
  http_status: 200
  landing_title: 下载文件（仅检查响应头，未下载/执行）
  checked_at_utc: '2026-12-22T03:43:52.057343+00:00'
  checked_at_beijing: '2026-12-22T11:43:52+08:00'
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  prompt_ids: []
```

<a id="c1-002"></a>
#### c1-002 · Bite Size Town（订书机吞噬城市）
```yaml
- id: c1-002
  collection: 1
  model: GPT-Ada
  title: Bite Size Town（订书机吞噬城市）
  url: https://cdn.openai.com/ctf-cdn/4a172efc-478c-48d4-ba3b-7f69664f7ba0/Bite-Size-Town-Mac.zip
  alternate_urls:
  - platform: Windows
    url: https://cdn.openai.com/ctf-cdn/dec81af5-763b-489e-a0b1-2c1c7947c407/Bite-Size-Town-Windows.zip
    status: 下载响应头可访问（未下载/执行）
    http_status: 200
    checked_at_utc: '2026-12-22T03:56:16.221954+00:00'
  tags:
  - 研究预览
  - 下载
  - Unreal
  kind: download
  status: 下载响应头可访问（未下载/执行）
  added: '2026-12-22'
  note: 官方使用GPT-Ada+Unreal5.9迭代原型；概念图来自ChatGPTImages2.6，木鸭破坏属于资产工作流。研究预览，Windows11/macOS14+为官方预期，未安装/试玩。 两平台是同一作品，计一个作品入口。
  author: OpenAI（制作方）
  source: https://x.com/OpenAI/status/2135014459173445999
  link_source: https://openai.com/index/next-generation-game-development/
  x_discovery: https://x.com/robina33jp/status/2135210327331807294
  model_verification: 官方制作方文章明确声明，非转载者归属
  model_evidence: 'We used GPT-Ada to build two games in two weeks.


    With Native Foreign and Amersia, we turned their upcoming film CRITTERZ into a playable 3D world.


    We built a game called Bite Size Town from scratch in Unreal Engine, drawing on what we learned from Epic Games.'
  published_utc: '2026-12-21T14:08:08+00:00'
  published_beijing: '2026-12-21T22:08:08+08:00'
  date_group: '2026-12-21'
  time_basis: OpenAI官方X分享帖时间；官网文章标注2026-12-21，未披露时区
  url_evidence: 官方Download按钮实体，Mac和Windows分别列出
  captured_at: '2026-12-22T03:18:39.830920+00:00'
  content_source: https://openai.com/index/next-generation-game-development/
  original_url: https://cdn.openai.com/ctf-cdn/4a172efc-478c-48d4-ba3b-7f69664f7ba0/Bite-Size-Town-Mac.zip
  http_status: 200
  landing_title: 下载文件（仅检查响应头，未下载/执行）
  checked_at_utc: '2026-12-22T03:43:52.362913+00:00'
  checked_at_beijing: '2026-12-22T11:43:52+08:00'
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  prompt_ids: []
```

<a id="search-log-2026-12-22"></a>
### 最新 / 热门检索矩阵与限制

- 本模型9次检索尝试，5次取得帖子（包括中途报错的部分结果）；失败、空结果与滚动上限均列下。
- 三模型共用的线程/归档列表见 [工作区核验记录](../multimodel-x-research-2026-12-22/research-report.md)；每条metadata的found_in/source保留具体来源。
- X出现请重新加载错误，部分长式检索未完成；随后用短式查询/公开作者页补查。仅查到的结果属于已取得，不将失败查询宣称为完整覆盖。
- 最新/热门不是完整官方排行榜，隐藏评论、折叠回复和截止后新增仍可能漏掉。
- 未访问私信/Cookie/凭据；未发送索取评论、调用付费抓取或执行下载游戏。

| 检索名 | 排序 | 查询 | 帖数 | 快照/上限 | 结束UTC | 终止原因 |
|---|---|---|---|---|---|---|
| ada-all-live | live | ("GPT-Ada" OR "GPT Ada" OR GPTAda) (game OR games OR playable OR gameplay OR 游戏 OR 遊戲 OR ゲーム OR 게임 OR juego OR jogo OR jeu OR spiel OR игра OR oyun OR permainan OR بازی) since:2026-12-01 until:2026-12-23 | 0 | 4/22 | 2026-12-22T03:18:21.572Z | X-error |
| ada-final-bite-live | live | Ada "Bite Size Town" | 36 | 14/14 | 2026-12-22T03:55:00.933Z | scroll-limit |
| ada-final-bite-top | top | Ada "Bite Size Town" | 29 | 14/14 | 2026-12-22T03:55:31.639Z | scroll-limit |
| ada-final-critterz-live | live | Ada CRITTERZ | 36 | 14/14 | 2026-12-22T03:56:02.182Z | scroll-limit |
| ada-final-critterz-top | top | Ada CRITTERZ | 28 | 14/14 | 2026-12-22T03:56:33.014Z | scroll-limit |
| ada-name | live | "GPT-Ada" | 74 | 16/16 | 2026-12-22T03:14:07.453Z | scroll-limit |
| ada-recover-name-top | top | "GPT-Ada" | 0 | 3/24 | 2026-12-22T03:34:04.129Z | X-error |
| ada-short-game-live | live | "GPT-Ada" game | 0 | 4/22 | 2026-12-22T03:28:10.077Z | X-error |
| ada-supp-games-live | live | "GPT Ada" | 0 | 2/14 | 2026-12-22T03:42:12.534Z | X-error |
### Sources

- [公开来源](https://x.com/OpenAI/status/2135014459173445999)
- [GPT-Ada / Voyager可用性](https://openai.com/index/voyager/)
- [官方两款游戏与Prompt原文](https://openai.com/index/next-generation-game-development/)

<a id="refresh-2026-12-28"></a>
## 12月22—28日增量更新（GPT-Ada）

- 本轮恢复写入时间：2026-12-28T10:51:14+08:00；检索从上次截止 2026-12-22T11:56:33+08:00 后开始，已保存25日结果继续使用原始抓取时间。
- 原帖发布时间与本次added=2026-12-28分开；新增收录不等于今天才开始制作。
- 最新、热门、多语种、类型/引擎/域名与作者评论均独立记录；不保证隐藏/折叠评论及搜索滚动上限之后无遗漏。
- 型号核实以原作者/制作方公开声明为准，不是提供商后台审计。协作、旧作改造、源码/下载/预告/可玩类型分别标注。
- URL为真实入口；source/link_source为公开证据。Prompt未取得真实游戏URL时game_url=null，不拿X链接顶替，不从演示反推输入。
- 页面可访问≠已试玩。没有注册、授权第三方账号、进入后台、付费抓取、发送索取评论或安装执行游戏。

**本轮新增0个确认入口**（0游戏/可玩原型＋0相关入口），0项同作更新另列；累计2个确认入口。

- 本轮没有建立新的“原作者GPT-Ada声明＋独立真实游戏入口”双证据。现有2款官方研究预览不重复计数，不能把采访/转载算新作品。
- 官方页复查UTC：2026-12-28T02:18:27.478703+00:00；仍为3个原文Prompt块，内容与22日收录逐字一致。

### 同作更新（不增加新作品数量）

| 更新ID | 旧记录 | 内容 | 原帖时间 | 新入口 | 来源 |
|---|---|---|---|---|---|

### 归属不足 / 非新增候选（不计入确认数量）

| 线索 | 候选网址 | 来源 | 原因 |
|---|---|---|---|
| Frontline（第三方Ada宣传） | [候选网址](https://frontline.hydralabs.ai) | [公开来源](https://x.com/akashkhan74040/status/2137211107999920368) | 目前只有分享者转述HydraLabs的开发/型号与API宣传；游戏及模型文档请求均403防护页，未取得制作方原始声明或官方Ada授权/路由证据。与Voyager邀请制分开标注，不强算Ada确认作品。 |
| CRITTERZ / Bite Size Town转载 | [候选网址](https://openai.com/index/next-generation-game-development/) | [公开来源](https://x.com/BeyondHypeHQ/status/2136267932468695086) | 官方原2作品已经22日收录；新转载不计新游戏，官方3条Prompt复查逐字不变。 |

### 未取得真实入口的线索

- [模型使用权与新作品](https://openai.com/index/voyager/)：模型开放权仍是获批机构；免费/无审查促销站不是官方游戏作品，不访问领取或传播承诺。

### 本轮新增及更新metadata

<a id="search-log-2026-12-28"></a>
### 检索矩阵与限制

- 本模型26次最新/热门搜索尝试，24次取得帖子（含中途报错的部分结果）。已保存25日结果不重抓，后续补查26—28日。
- 检索含型号别名、多语种游戏/Prompt、🎮/链接/评论线索、类型、引擎、部署域名和作者线程；无法见到的隐藏/折叠评论、滚动上限之后及本轮截止后的记录仍可能遗漏。
- X报错/登录限制不当作没有新作品；公开HTTP200也可能只是X空壳。本轮主要证据来自已登录可见页面、作者公开全文和真实链接实体。
- 核验记录：[三模型增量报告](../multimodel-x-increment-2026-12-25/research-report-28.md)。

| 检索名 | 排序 | 查询 | 帖数 | 快照/上限 | 结束UTC | 终止原因 |
|---|---|---|---|---|---|---|
| ada-28-26-live | live | "GPT-Ada" (game OR games OR playable OR 游戏 OR 遊戲 OR ゲーム OR 게임 OR juego OR jogo OR jeu OR spiel OR игра OR oyun OR permainan OR بازی) since:2026-12-25_16:00:00_UTC until:2026-12-26_16:00:00_UTC | 48 | 18/18 | 2026-12-28T02:27:55.100Z | scroll-limit |
| ada-28-26-top | top | "GPT-Ada" (game OR games OR playable OR 游戏 OR 遊戲 OR ゲーム OR 게임 OR juego OR jogo OR jeu OR spiel OR игра OR oyun OR permainan OR بازی) since:2026-12-25_16:00:00_UTC until:2026-12-26_16:00:00_UTC | 49 | 18/18 | 2026-12-28T02:28:43.571Z | scroll-limit |
| ada-28-27-live | live | "GPT-Ada" (game OR games OR playable OR 游戏 OR 遊戲 OR ゲーム OR 게임 OR juego OR jogo OR jeu OR spiel OR игра OR oyun OR permainan OR بازی) since:2026-12-26_16:00:00_UTC until:2026-12-27_16:00:00_UTC | 40 | 18/18 | 2026-12-28T02:29:36.735Z | scroll-limit |
| ada-28-27-top | top | "GPT-Ada" (game OR games OR playable OR 游戏 OR 遊戲 OR ゲーム OR 게임 OR juego OR jogo OR jeu OR spiel OR игра OR oyun OR permainan OR بازی) since:2026-12-26_16:00:00_UTC until:2026-12-27_16:00:00_UTC | 37 | 18/18 | 2026-12-28T02:30:29.920Z | scroll-limit |
| ada-28-28-live | live | "GPT-Ada" (game OR games OR playable OR 游戏 OR 遊戲 OR ゲーム OR 게임 OR juego OR jogo OR jeu OR spiel OR игра OR oyun OR permainan OR بازی) since:2026-12-27_16:00:00_UTC until:2026-12-28_16:00:00_UTC | 45 | 18/18 | 2026-12-28T02:31:28.089Z | scroll-limit |
| ada-28-28-top | top | "GPT-Ada" (game OR games OR playable OR 游戏 OR 遊戲 OR ゲーム OR 게임 OR juego OR jogo OR jeu OR spiel OR игра OR oyun OR permainan OR بازی) since:2026-12-27_16:00:00_UTC until:2026-12-28_16:00:00_UTC | 45 | 18/18 | 2026-12-28T02:32:15.917Z | scroll-limit |
| ada-28-links-live | live | "GPT-Ada" (🎮 OR "play here" OR "in replies" OR "in comments" OR 试玩 OR 链接 OR リンク) since:2026-12-25_10:40:00_UTC until:2026-12-28_16:00:00_UTC | 40 | 16/16 | 2026-12-28T02:34:35.788Z | scroll-limit |
| ada-28-links-top | top | "GPT-Ada" (🎮 OR "play here" OR "in replies" OR "in comments" OR 试玩 OR 链接 OR リンク) since:2026-12-25_10:40:00_UTC until:2026-12-28_16:00:00_UTC | 33 | 16/16 | 2026-12-28T02:35:17.788Z | scroll-limit |
| ada-28-prompt-live | live | "GPT-Ada" (prompt OR 提示词 OR 提示詞 OR プロンプト OR 프롬프트) since:2026-12-25_10:40:00_UTC until:2026-12-28_16:00:00_UTC | 40 | 18/18 | 2026-12-28T02:33:04.358Z | scroll-limit |
| ada-28-prompt-top | top | "GPT-Ada" (prompt OR 提示词 OR 提示詞 OR プロンプト OR 프롬프트) since:2026-12-25_10:40:00_UTC until:2026-12-28_16:00:00_UTC | 35 | 18/18 | 2026-12-28T02:33:51.785Z | scroll-limit |
| ada-28-recent-live | live | "GPT-Ada" (game OR games OR playable OR 游戏 OR 遊戲 OR ゲーム OR 게임 OR juego OR jogo OR jeu OR spiel OR игра OR oyun OR permainan OR بازی) since:2026-12-25_10:40:00_UTC until:2026-12-28_16:00:00_UTC | 7 | 6/22 | 2026-12-28T02:26:48.471Z | no-new-after-5-scrolls |
| ada-28-recent-top | top | "GPT-Ada" (game OR games OR playable OR 游戏 OR 遊戲 OR ゲーム OR 게임 OR juego OR jogo OR jeu OR spiel OR игра OR oyun OR permainan OR بازی) since:2026-12-25_10:40:00_UTC until:2026-12-28_16:00:00_UTC | 3 | 6/22 | 2026-12-28T02:27:08.322Z | no-new-after-5-scrolls |
| ada-28-types-live | live | "GPT-Ada" (FPS OR RPG OR racing OR shooter OR horror OR sandbox OR simulator OR 赛车 OR 跑酷 OR 塔防) since:2026-12-25_10:40:00_UTC until:2026-12-28_16:00:00_UTC | 28 | 16/16 | 2026-12-28T02:36:01.236Z | scroll-limit |
| ada-28-types-top | top | "GPT-Ada" (FPS OR RPG OR racing OR shooter OR horror OR sandbox OR simulator OR 赛车 OR 跑酷 OR 塔防) since:2026-12-25_10:40:00_UTC until:2026-12-28_16:00:00_UTC | 0 | 2/16 | 2026-12-28T02:36:12.172Z | X-error |
| ada-late-aliases-live | live | ("GPT-Ada" OR "GPT Ada" OR GPTAda) (game OR games OR 游戏 OR ゲーム OR prompt) since:2026-12-25 | 46 | 16/16 | 2026-12-28T02:35:30.752Z | scroll-limit |
| ada-late-aliases-top | top | ("GPT-Ada" OR "GPT Ada" OR GPTAda) (game OR games OR 游戏 OR ゲーム OR prompt) since:2026-12-25 | 22 | 13/16 | 2026-12-28T02:36:07.069Z | X-error |
| ada-latest-live | live | "GPT-Ada" (game OR games OR playable OR gameplay OR 游戏 OR 遊戲 OR ゲーム OR 게임 OR juego OR jogo OR jeu OR spiel OR игра OR oyun OR permainan OR بازی) since:2026-12-22_03:56:33_UTC until:2026-12-25_16:00:00_UTC | 0 | 2/24 | 2026-12-25T10:40:24.696Z | X-error |
| ada-short-games-live | live | "GPT Ada" game since:2026-12-22 until:2026-12-26 | 40 | 16/18 | 2026-12-25T10:40:18.826Z | X-error |
| ada-simple-3d-live | live | "GPT-Ada" (Blender OR Unreal OR physics) since:2026-12-22 | 39 | 14/14 | 2026-12-25T10:53:13.577Z | scroll-limit |
| ada-simple-3d-top | top | "GPT-Ada" (Blender OR Unreal OR physics) since:2026-12-22 | 22 | 14/14 | 2026-12-25T10:53:45.665Z | scroll-limit |
| ada-simple-all-live | live | "GPT-Ada" game since:2026-12-22 | 42 | 14/14 | 2026-12-25T10:51:01.982Z | scroll-limit |
| ada-simple-all-top | top | "GPT-Ada" game since:2026-12-22 | 28 | 14/14 | 2026-12-25T10:51:34.997Z | scroll-limit |
| ada-simple-prompt-live | live | "GPT-Ada" prompt since:2026-12-22 | 34 | 14/14 | 2026-12-25T10:52:08.482Z | scroll-limit |
| ada-simple-prompt-top | top | "GPT-Ada" prompt since:2026-12-22 | 20 | 14/14 | 2026-12-25T10:52:41.264Z | scroll-limit |
| ada-simple-zh-live | live | "GPT-Ada" (游戏 OR ゲーム OR 게임) since:2026-12-22 | 40 | 14/14 | 2026-12-25T10:54:17.584Z | scroll-limit |
| ada-simple-zh-top | top | "GPT-Ada" (游戏 OR ゲーム OR 게임) since:2026-12-22 | 27 | 14/14 | 2026-12-25T10:54:49.694Z | scroll-limit |
### Sources

- [官方旧Prompt块复查（逐字不变）](https://openai.com/index/next-generation-game-development/)
