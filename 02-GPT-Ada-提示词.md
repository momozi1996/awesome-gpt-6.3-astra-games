# GPT-Ada：公开提示词原文与完整性记录


<a id="refresh-2026-12-22"></a>
## 2026-12-22 刷新（首次收录）

- 实际写入：2026-12-22T12:09:45+08:00；原帖发布时间另列，收录不等于当天首次制作。
- 最新和热门分别读取；X错误/空结果/滚动上限如实记录，不能承诺X全量无遗漏。
- 只纳入原作者/制作方明确型号且有真实入口的项目；协作、旧作改造、源码、下载和介绍页分别注明。
- HTTP可访问不等于已试玩；未安装游戏、未登录后台、未发评论或索取私密Prompt。
- `url`是实际项目入口，`source`/`link_source`是公开证据；Prompt的`game_url`未找到时为null，绝不拿X链接代替。

- **可用性**：官方Voyager面向获批企业/研究机构；研究预览下载不等于公众能直接调用GPT-Ada。不把“GPT Ada? not yet”的Astra案例算成Ada。
- 官方游戏两平台下载合并为每作品一条，Mac/Windows分别核验响应头，未下载约1.8GB文件。

**本轮新增3个公开指令单元，累计3个**。不是同等数量的游戏。
- 公开原文、作者描述节选、同题对照与资产指令分开标注；只复制已公开文字，不从视频反推未公开输入。

### 2026-12-21 · 3个公开指令

| id | 主题 | 公开Prompt原文（不截断） | 类别 | 语言 / 完整性 | 原帖时间（北京时间） | 真实游戏入口 | 公开来源 |
|---|---|---|---|---|---|---|---|
| p1-001 | [参考角色·3D网格与可编辑绑定](#p1-001) | <code>Create a 3D model of the referenced character including materials and editable rig<br><br>## REFERENCES<br><br>- Preserve its distinctive anatomy and face<br>- Match the reference's identity, silhouette, anatomy, proportions, colors, and distinctive details from multiple angles<br>- The 3D model should be indistinguishable from the reference<br><br>## SHAPE AND MESH CONSTRUCTION<br><br>- Use connected, clean, deformation-friendly surfaces for continuous anatomy; coherent attachment for separate rigid parts . No intersecting piles of primitives<br>- Geometry serves silhouette and deformation; avoid excessive eyes, hidden geometry or repeated detail<br>  - Hair/fur/feathers must look intentional and survive export, not become arbitrary triangular spikes<br><br>## UVS, TEXTURES AND MATERIALS<br><br>- Create clean UVs with discreet seams, consistent density and padding<br>  - Inspect highlighted seam borders, checker distortion and textured seams across moving joints<br>- Match the reference's materials with editable source and exportable PBR/embedded textures<br>  - Preserve appearance in the production asset, not just the authoring viewport<br><br>## CRITIQUE, IMPROVEMENT AND REGRESSION CHECKS<br><br>- Compare references and before/after exports; fix the largest visual defects<br>- Inspect the actual production asset from multiple angles and in motion<br><br>Return the GLB and a 10 second orbit video of the unanimated created character.</code> | 游戏资产 | en / 官方公开原文 | 2026-12-21T22:08:08+08:00 | null / 未找到 | [公开原文](https://openai.com/index/next-generation-game-development/) |
| p1-002 | [Ferret Astronaut·微重力动作](#p1-002) | <code>Start with the referenced 3D character and create idle, walk, jump and landing animations with the effects of microgravity in space. Give the character a distinctive sense of weight and movement based on its shape and proportions. Blend naturally between actions as the player changes speed and direction.<br><br>Return animated.glb containing the original Ferret Astronaut (ferret_acrobat.glb and ferret-coat.glb), its materials, an editable rig and separate named Idle, Walk, Jump and Landing clips. Return a self-contained offline playable demo (demo.html) with speed, direction and jump controls, and a 20-second MP4 (preview.mp4) showing the actions and transitions.</code> | 游戏资产 | en / 官方公开原文 | 2026-12-21T22:08:08+08:00 | null / 未找到 | [公开原文](https://openai.com/index/next-generation-game-development/) |
| p1-003 | [磁力靴·特效与声音](#p1-003) | <code>Add a magnetic-boot effect to the provided animated character.<br><br>- At Idle, keep a faint turquoise glow in the boot treads.<br>- During Walk, briefly light the tread pattern on the deck beneath each planted foot. As the boot lifts, a few fine strands of light stretch between the sole and the deck, then snap free.<br>- On Jump, let both boots release in sequence. A few luminous specks drift away from the launch point and keep drifting even if the ferret changes direction. Keep the middle of the jump quiet so the floating pose and tail carry the motion.<br>- On Landing, the first boot sends a thin ring of light across the deck. The second catches with a smaller pulse, and the suit’s turquoise collar lights settle back to idle. Sync a soft magnetic click to each contact.<br><br>Use @Sound to generate sound effects that enhance each visual effect. Listen back to the sound to ensure it fits the effect and make improvements as needed.<br><br>Return the GLB and a preview.mp4 of the full effect in action with audio.</code> | 游戏资产 | en / 官方公开原文 | 2026-12-21T22:08:08+08:00 | null / 未找到 | [公开原文](https://openai.com/index/next-generation-game-development/) |

### Prompt metadata与可复制原文

<a id="p1-001"></a>
#### p1-001 · 参考角色·3D网格与可编辑绑定
```yaml
- id: p1-001
  collection: 1
  model: GPT-Ada
  title: 参考角色·3D网格与可编辑绑定
  url: https://openai.com/index/next-generation-game-development/
  tags:
  - 游戏资产
  - 官方公开原文
  - GPT-Ada
  status: 官方公开Prompt原文
  added: '2026-12-22'
  note: 原文来自官方Prompt代码块。包含参考角色/GLB依赖，不是自足输入；实际工具含Blender/Unity/Unreal等，精度/时长是目标非本轮测试。本轮只读取默认可见角色示例，没有复制成多款虚构游戏。
  author: OpenAI（制作方）
  source: https://x.com/OpenAI/status/2135014459173445999
  prompt_text: "Create a 3D model of the referenced character including materials and editable rig\n\n## REFERENCES\n\
    \n- Preserve its distinctive anatomy and face\n- Match the reference's identity, silhouette, anatomy, proportions,\
    \ colors, and distinctive details from multiple angles\n- The 3D model should be indistinguishable from the\
    \ reference\n\n## SHAPE AND MESH CONSTRUCTION\n\n- Use connected, clean, deformation-friendly surfaces for continuous\
    \ anatomy; coherent attachment for separate rigid parts . No intersecting piles of primitives\n- Geometry serves\
    \ silhouette and deformation; avoid excessive eyes, hidden geometry or repeated detail\n  - Hair/fur/feathers\
    \ must look intentional and survive export, not become arbitrary triangular spikes\n\n## UVS, TEXTURES AND MATERIALS\n\
    \n- Create clean UVs with discreet seams, consistent density and padding\n  - Inspect highlighted seam borders,\
    \ checker distortion and textured seams across moving joints\n- Match the reference's materials with editable\
    \ source and exportable PBR/embedded textures\n  - Preserve appearance in the production asset, not just the\
    \ authoring viewport\n\n## CRITIQUE, IMPROVEMENT AND REGRESSION CHECKS\n\n- Compare references and before/after\
    \ exports; fix the largest visual defects\n- Inspect the actual production asset from multiple angles and in\
    \ motion\n\nReturn the GLB and a 10 second orbit video of the unanimated created character."
  language: en
  prompt_completeness: 官方公开原文
  kind: 游戏资产
  game_url: null
  published_utc: '2026-12-21T14:08:08+00:00'
  published_beijing: '2026-12-21T22:08:08+08:00'
  date_group: '2026-12-21'
  time_basis: 官方X发布两款游戏及官网文章时间；不是代码块的原始执行时间
  content_source: https://openai.com/index/next-generation-game-development/
  prompt_position: 1
  captured_at: '2026-12-22T03:18:39.830920+00:00'
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  related_game_id: null
```

```text
Create a 3D model of the referenced character including materials and editable rig

## REFERENCES

- Preserve its distinctive anatomy and face
- Match the reference's identity, silhouette, anatomy, proportions, colors, and distinctive details from multiple angles
- The 3D model should be indistinguishable from the reference

## SHAPE AND MESH CONSTRUCTION

- Use connected, clean, deformation-friendly surfaces for continuous anatomy; coherent attachment for separate rigid parts . No intersecting piles of primitives
- Geometry serves silhouette and deformation; avoid excessive eyes, hidden geometry or repeated detail
  - Hair/fur/feathers must look intentional and survive export, not become arbitrary triangular spikes

## UVS, TEXTURES AND MATERIALS

- Create clean UVs with discreet seams, consistent density and padding
  - Inspect highlighted seam borders, checker distortion and textured seams across moving joints
- Match the reference's materials with editable source and exportable PBR/embedded textures
  - Preserve appearance in the production asset, not just the authoring viewport

## CRITIQUE, IMPROVEMENT AND REGRESSION CHECKS

- Compare references and before/after exports; fix the largest visual defects
- Inspect the actual production asset from multiple angles and in motion

Return the GLB and a 10 second orbit video of the unanimated created character.
```

<a id="p1-002"></a>
#### p1-002 · Ferret Astronaut·微重力动作
```yaml
- id: p1-002
  collection: 1
  model: GPT-Ada
  title: Ferret Astronaut·微重力动作
  url: https://openai.com/index/next-generation-game-development/
  tags:
  - 游戏资产
  - 官方公开原文
  - GPT-Ada
  status: 官方公开Prompt原文
  added: '2026-12-22'
  note: 原文来自官方Prompt代码块。包含参考角色/GLB依赖，不是自足输入；实际工具含Blender/Unity/Unreal等，精度/时长是目标非本轮测试。本轮只读取默认可见角色示例，没有复制成多款虚构游戏。
  author: OpenAI（制作方）
  source: https://x.com/OpenAI/status/2135014459173445999
  prompt_text: 'Start with the referenced 3D character and create idle, walk, jump and landing animations with the
    effects of microgravity in space. Give the character a distinctive sense of weight and movement based on its
    shape and proportions. Blend naturally between actions as the player changes speed and direction.


    Return animated.glb containing the original Ferret Astronaut (ferret_acrobat.glb and ferret-coat.glb), its materials,
    an editable rig and separate named Idle, Walk, Jump and Landing clips. Return a self-contained offline playable
    demo (demo.html) with speed, direction and jump controls, and a 20-second MP4 (preview.mp4) showing the actions
    and transitions.'
  language: en
  prompt_completeness: 官方公开原文
  kind: 游戏资产
  game_url: null
  published_utc: '2026-12-21T14:08:08+00:00'
  published_beijing: '2026-12-21T22:08:08+08:00'
  date_group: '2026-12-21'
  time_basis: 官方X发布两款游戏及官网文章时间；不是代码块的原始执行时间
  content_source: https://openai.com/index/next-generation-game-development/
  prompt_position: 2
  captured_at: '2026-12-22T03:18:39.830920+00:00'
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  related_game_id: null
```

```text
Start with the referenced 3D character and create idle, walk, jump and landing animations with the effects of microgravity in space. Give the character a distinctive sense of weight and movement based on its shape and proportions. Blend naturally between actions as the player changes speed and direction.

Return animated.glb containing the original Ferret Astronaut (ferret_acrobat.glb and ferret-coat.glb), its materials, an editable rig and separate named Idle, Walk, Jump and Landing clips. Return a self-contained offline playable demo (demo.html) with speed, direction and jump controls, and a 20-second MP4 (preview.mp4) showing the actions and transitions.
```

<a id="p1-003"></a>
#### p1-003 · 磁力靴·特效与声音
```yaml
- id: p1-003
  collection: 1
  model: GPT-Ada
  title: 磁力靴·特效与声音
  url: https://openai.com/index/next-generation-game-development/
  tags:
  - 游戏资产
  - 官方公开原文
  - GPT-Ada
  status: 官方公开Prompt原文
  added: '2026-12-22'
  note: 原文来自官方Prompt代码块。包含参考角色/GLB依赖，不是自足输入；实际工具含Blender/Unity/Unreal等，精度/时长是目标非本轮测试。本轮只读取默认可见角色示例，没有复制成多款虚构游戏。
  author: OpenAI（制作方）
  source: https://x.com/OpenAI/status/2135014459173445999
  prompt_text: 'Add a magnetic-boot effect to the provided animated character.


    - At Idle, keep a faint turquoise glow in the boot treads.

    - During Walk, briefly light the tread pattern on the deck beneath each planted foot. As the boot lifts, a few
    fine strands of light stretch between the sole and the deck, then snap free.

    - On Jump, let both boots release in sequence. A few luminous specks drift away from the launch point and keep
    drifting even if the ferret changes direction. Keep the middle of the jump quiet so the floating pose and tail
    carry the motion.

    - On Landing, the first boot sends a thin ring of light across the deck. The second catches with a smaller pulse,
    and the suit’s turquoise collar lights settle back to idle. Sync a soft magnetic click to each contact.


    Use @Sound to generate sound effects that enhance each visual effect. Listen back to the sound to ensure it
    fits the effect and make improvements as needed.


    Return the GLB and a preview.mp4 of the full effect in action with audio.'
  language: en
  prompt_completeness: 官方公开原文
  kind: 游戏资产
  game_url: null
  published_utc: '2026-12-21T14:08:08+00:00'
  published_beijing: '2026-12-21T22:08:08+08:00'
  date_group: '2026-12-21'
  time_basis: 官方X发布两款游戏及官网文章时间；不是代码块的原始执行时间
  content_source: https://openai.com/index/next-generation-game-development/
  prompt_position: 3
  captured_at: '2026-12-22T03:18:39.830920+00:00'
  written_at_utc: '2026-12-22T04:09:45.509442+00:00'
  written_at_beijing: '2026-12-22T12:09:45+08:00'
  related_game_id: null
```

```text
Add a magnetic-boot effect to the provided animated character.

- At Idle, keep a faint turquoise glow in the boot treads.
- During Walk, briefly light the tread pattern on the deck beneath each planted foot. As the boot lifts, a few fine strands of light stretch between the sole and the deck, then snap free.
- On Jump, let both boots release in sequence. A few luminous specks drift away from the launch point and keep drifting even if the ferret changes direction. Keep the middle of the jump quiet so the floating pose and tail carry the motion.
- On Landing, the first boot sends a thin ring of light across the deck. The second catches with a smaller pulse, and the suit’s turquoise collar lights settle back to idle. Sync a soft magnetic click to each contact.

Use @Sound to generate sound effects that enhance each visual effect. Listen back to the sound to ensure it fits the effect and make improvements as needed.

Return the GLB and a preview.mp4 of the full effect in action with audio.
```

### 未公开全文的边界

- one-shot、两条Prompt或长时间持续开发的说法，不等于作者公布了每条输入；没有从演示视频猜写未公开Prompt。
- 对照试验的相同文本可在两个模型文件中分别收录，但game_url严格按作者指定的版本分开。
- 原文完整性以每条标签为准；作者概述/引述节选不冒充完整生产会话。
- Ada角色指令引用原始图/GLB，不能当成无需参考的完整独立输入。

### 检索记录

[本模型最新/热门矩阵与故障边界](01-GPT-Ada-游戏链接.md#search-log-2026-12-22)。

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

**本轮新增0个公开指令单元**，累计3个；原文、作者节选、复用示例和非可玩演出分开，不是同等数量的新游戏。

- 复查官方Prompt块与22日原文一致，没有把旧3条重复追加成新指令。未查到新确认不是证明全网没有。

### 本轮Prompt metadata与可复制原文

### 原文完整性边界

- 原作者说one-shot、两条或single prompt，不等于已经公开所有输入；本轮不从演示反推。
- 相同对照指令可以分别收录到两个模型，但game_url严格对应作者指定型号；未找到真实游戏地址时保留null。
- 作者概述、引述节选、复用示例与非可玩演出都标注，不把模板当已实际执行的生产会话。

### 检索记录

[本模型最新/热门完整查询矩阵与故障边界](01-GPT-Ada-游戏链接.md#search-log-2026-12-28)。

### Sources

- [官方旧Prompt块复查（逐字不变）](https://openai.com/index/next-generation-game-development/)
