---
name: yzy-Davinci
description: >-
  当用户要求使用「yzy-Davinci」、或通过 DaVinci Resolve（达芬奇）MCP 执行项目素材整理、口播精剪、B-Roll 与动效铺画时启用本技能。
  封装了用户的个人剪辑工作流与核心审美规则：按产品段落分箱与色彩空间打标、基于波形能量与亲耳听审的高紧凑口播精剪、严格按拍摄先后顺序顺排空镜与动效、所有换镜与人像进出严格踩准口播剪辑点并实现全片零裸露人物跳切。
---

# yzy-Davinci — 达芬奇自媒体口播精剪与顺拍铺画工作流

本技能用于通过 `davinci_resolve` MCP 工具，在 DaVinci Resolve Studio 中端到端完成**素材整理 → 口播精剪 → B-Roll / 动效铺画 → 全量帧级质检**。

---

## 一、核心剪辑铁律（必须严格遵守）

1. **绝不修改原始素材文件名与磁盘文件**：所有分箱、打标、元数据写入均在达芬奇媒体池内完成，保护回批与代理链接。
2. **紧凑口播节奏 + 必须亲耳听审（禁止仅靠 Whisper 文本盲剪）**：
   - Whisper 会把说话人的半句重说、口误、卡壳自动润色吞掉（常表现为单字时长 `> 0.55s` 或低语速 `< 3.6 字/秒`）。
   - 必须结合原始音频 `.wav` 波形能量切分，并用原生 `read_file` **亲耳听审可疑段及分章音频**，彻底切除隐藏重复、口误与尾端残字。
   - 默认高紧凑节奏：**`≥ 0.22s`** 静音全部下刀；普通切点入点留 `0.03s`、出点留 `0.04s`（句间气口约 `0.07s` / 4 帧），仅在大章节转折处留约 `0.13s` 呼吸气口。
3. **铁律：严格按拍摄先后顺序对应文稿顺序铺画**：
   - 室内实拍 B-Roll 通常是照着口播文稿从头到尾顺拍的（如 `C0657 → C0701`），动效也按文稿顺序编号（如 `1.mp4 → 5.mp4`）。
   - 铺画时**优先按拍摄编号与时间戳顺流推进**，严禁随意打乱编号顺序；单独集中补拍的户外/补充素材组，按对应“出门/户外/补充”段落精准穿插。
4. **铁律：踩准 V1 口播剪辑点 + 全片零裸露人物跳切（Zero Exposed Jump Cuts）**：
   - **所有进出人像（A-Roll）的边界必须 100% 踩在 `V1` 口播剪辑点上**；空镜之间的切换也优先对齐 `V1` 剪辑点（仅在单句包含两个不同实物动作或对齐定长动效开头时允许句内切镜）。
   - **彻底消灭人物跳帧**：凡是安排博主露脸（无空镜覆盖）的区间，必须严格落在**单条完整无剪辑的 `V1` 口播段内部**；其余所有 `V1` 内部剪辑点必须被空镜跨越覆盖或作为空镜的切入/切出点，最终审计要求 **`exposed_jump_cuts == 0`**。
5. **多轨无损结构**：
   - `V1_A-Roll` + `A1_Voice`：精剪口播（原样保留，绝不被空镜删切破坏）
   - `V2_B-Roll`：实拍空镜，**仅落视频轨（`mediaType: 1`）**，不带入杂乱环境音
   - `V3_Motion_FX` + `A2_Motion_SFX`：动效素材放 `V3`，若自带有效音效则独立放 `A2` 便于一键静音开关

---

## 二、标准执行流程

### Step 1：连接达芬奇与全量盘点
1. 调用 `davinci_resolve` 的 `get_resolve_status` 确认运行状态（未运行时调用 `launch_resolve`）。
2. 用 `run_script` 读取当前项目名、工程设置（分辨率、帧率、色彩模式）、时间线列表、媒体池全部素材属性（文件名、磁盘路径、分辨率、帧率、时长、编码、音轨数、拍摄日期）。
3. 扫描素材所在本地目录，查找参考文稿（`.docx` / `.txt` / `.md`）以及已有的转写缓存（`*_transcript.json`、`*_audio.wav` 等）。

### Step 2：视觉看片与媒体池整理
1. **批量看片委派子代理**：严禁在主会话连续加载几十张缩略图。定义只读视觉子代理（`EnableMCPTools: true`, `EnableWriteTools: false`），分 2 组并行调用 `get_thumbnails(source="media_pool_clip", clip_name=..., count=4, max_dimension=960)`，返回纯文本 JSON（分类、细分主题、画面描述、画质/空景/反光备注）。
2. **创建按内容结构的分箱体系**（`Master` 下，幂等检查避免重名）：
   - `01_A-Roll_主口播`
   - `02_B-Roll_开场与通用`
   - `03_B-Roll_<产品或大段落>`（素材较多时按子卖点建二级子箱）
   - `06_动画与动效素材`（如有动效/录屏）
   - `99_Timelines_时间线`（预留放置时间线）
3. **按拍摄设备/色彩空间设置 Clip Color**（调色一眼辨别）：
   - `Blue`：A-Roll 主口播（相机 Log 灰片）
   - `Green`：B-Roll 相机空镜（相机 Log 灰片）
   - `Orange`：B-Roll 手机拍摄（Rec.709 直出，无需还原）
   - `Purple`：动画与动效素材
4. **写入 6 项元数据**：`Scene`、`Shot`、`Description`、`Keywords`、`Comments`、`Camera #`（均支持通过 `\uXXXX` 写入中文），移动素材使 `Master` 根目录清空并保存项目。

### Step 3：高紧凑口播精剪（波形 + 亲耳听审）
1. **准备转写与音频**：优先复用工程缓存中的词级转写 JSON 与 16kHz 单声道 WAV；若无则先用 `ffmpeg` 抽音频并做词级转写。
2. **语义初筛**：逐句对照参考文稿，剔除整句重拍、明显口误与卡壳，始终保留最后一次完整流畅的 take。
3. **隐藏口吃全量听审（关键步骤）**：
   - 扫描所有保留段中单字时长 `> 0.55s` 或语速 `< 3.6 字/秒` 的异常段，导出短 `.wav` 用 `read_file` 亲耳核听；
   - 按章节导出初剪音频，逐章用 `read_file` 从头到尾亲耳听审一遍，捕获全部 Whisper 漏报的重复词、半句卡壳及尾端残字。
4. **波形寻谷与紧致切分**：
   - 按 10ms RMS dBFS 曲线计算真实语音块，阈值 `-40 dBFS`（底噪典型 `-60 dBFS` 左右），`split_silence = 0.22s`，普通段 `head_pad = 0.03s`、`tail_pad = 0.04s`，章节末尾 `tail_pad = 0.10s`。
   - 对紧邻 NG 句的入/出点按 40ms 步长打印能量分布，手动对齐到真实静音谷底，并对最紧的句内拼接切点导出拼接试听 `.wav` 亲耳验收。
5. **创建时间线与章节标记**：
   - 切换到 `99_Timelines_时间线` 分箱，创建 `01_口播精剪_A-Roll`（与工程分辨率/帧率一致），批量 `AppendToTimeline` 写入精剪 `V1_A-Roll` + `A1_Voice`。
   - 基于实际落位帧（`item.GetStart() - tl.GetStartFrame()`）为每个章节打上彩色 Marker，校验 `gaps == 0`、`av_mismatch == 0` 并保存。

### Step 4：黄金选点与顺拍铺画（零跳切落位）
1. **映射精确时间线坐标**：生成当前时间线全部 `V1` 片段的起止帧号（`0-based` 相对帧）与对应文本表。
2. **8 帧网格精选黄金区间**：派视觉子代理对计划使用的实拍空镜与动效调用 `get_thumbnails(..., count=8, max_dimension=1100)`：
   - 实拍空镜：挑出构图最稳、主体动作最清晰、避开首尾空景/手臂遮挡/虚焦/屏幕反光的黄金起止帧。
   - 动效素材：确认核心动画与末尾结论文字完整呈现的帧范围，绝不提前截断动效结论；用 `ffmpeg volumedetect` 检测是否含有效音效决定是否铺 `A2_Motion_SFX`。
3. **编排铺画表**：
   - 严格按室内顺拍编号（如 `C0658 → C0701`）与动效编号（`1 → 2 → 3 → 4 → 5`）对应文稿推进，户外补拍按场景穿插。
   - 规划人像呼吸窗口（整体空镜+动效覆盖率约 **70%–80%**，开场、大品类转场、主观感受/痛点句、结尾三连留出完整单段 `V1` 人像出镜）。
   - 确保**所有 100% 的人像进出点对齐 `V1` 剪辑点**，且**无任何相邻两段 `V1` 同时露脸**。
4. **多轨装配**：
   - 添加并命名轨道：`V2_B-Roll`、`V3_Motion_FX`、`A2_Motion_SFX`。
   - 逐条调用 `AppendToTimeline([info])`，按 `recordFrame = tl.GetStartFrame() + rel_frame` 落位，并做好 `60fps/30fps → 59.94fps` 帧率换算补偿（详见 [resolve_audit_patterns.md](./references/resolve_audit_patterns.md)）。

### Step 5：四项清零终检与保存
运行达芬奇审计脚本（模板见 [resolve_audit_patterns.md](./references/resolve_audit_patterns.md)），必须全部满足以下四项零缺陷后保存项目并切至 Edit 页面：
- `exposed_jump_cuts == []`（全片零裸露人物跳切）
- `misaligned_aroll_edges == []`（全部人像进出边界 100% 对齐 V1 剪辑点）
- `micro_gaps == []`（零 `1–15` 帧闪回微隙）
- `overlaps == []`（零轨间重叠冲突）

---

## 三、DaVinci Resolve MCP 关键避坑清单

1. **Windows `run_script` 编码红线**：传给 `davinci_resolve.run_script` 的 Python 源码（**包括所有注释和字符串**）必须 100% 为纯 ASCII；任何中文均须写成 `\uXXXX` 转义（可用本地 `json.dumps(..., ensure_ascii=True)` 生成），否则触发 `UnicodeEncodeError: surrogates not allowed`。
2. **`endFrame` 排他与跨帧率补偿**：`AppendToTimeline` 中 `endFrame` 为 exclusive（源帧时长 = `endFrame - startFrame`）；`60.0fps` 素材落入 `59.94fps` 时间线时，需在换算后的 `endFrame` 上 `+1` 帧补偿向下取整，避免末端出现 1 帧闪回微隙。
3. **`PyRemoteObject` 不可哈希**：Resolve 返回的 `Folder`、`MediaPoolItem` 等远程对象不能作为 Python `dict` 的 key，必须用字符串名作为键。
4. **Marker 坐标基准**：`Timeline.AddMarker(frameId, ...)` 接受相对时间线起点的 `0-based` 帧偏移（`item.GetStart() - tl.GetStartFrame()`），而 `AppendToTimeline` 的 `recordFrame` 接受绝对帧号（`tl.GetStartFrame() + rel_offset`）。
