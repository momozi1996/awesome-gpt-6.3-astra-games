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
