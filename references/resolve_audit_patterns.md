# DaVinci Resolve MCP 常用算法与审计脚本模板

> **提醒**：以下脚本在传给 `davinci_resolve.run_script` 时，请确保脚本源码（含注释与字符串）全部为纯 ASCII，中文名统一用 `\uXXXX` 转义。

## 1. 跨帧率源出点计算（防 1–2 帧闪回微隙）

在 `59.94 fps` (`60000/1001`) 时间线上铺 `59.94fps` / `60.0fps` / `30.0fps` 素材时，按以下公式计算源素材 `endFrame`：

```python
TL_FPS = 60000.0 / 1001.0

def calc_ef(src_fps, sf, tl_dur_frames):
    if abs(src_fps - 59.94) < 0.05:
        return sf + tl_dur_frames
    elif abs(src_fps - 60.0) < 0.05:
        # 60fps in 59.94 timeline: +1 compensates floor rounding to prevent 1-frame flash gap
        return sf + int(round(tl_dur_frames * 60.0 / TL_FPS)) + 1
    else:
        return sf + int(round(tl_dur_frames * src_fps / TL_FPS))
```

## 2. 四项零缺陷终检脚本（铺画后必跑）

验证：
1. `exposed_jump_cuts == []`（零裸露人物跳切）
2. `misaligned_aroll_edges == []`（所有人像进出边界对齐 V1 剪辑点）
3. `micro_gaps == []`（零 1–15 帧闪回微隙）
4. `overlaps == []`（零轨间重叠）

```python
tl = project.GetCurrentTimeline()
tl_start = tl.GetStartFrame()
v1 = tl.GetItemListInTrack("video", 1) or []
v2 = tl.GetItemListInTrack("video", 2) or []
v3 = tl.GetItemListInTrack("video", 3) or []

v1_bounds = [(it.GetStart() - tl_start, it.GetEnd() - tl_start) for it in v1]
all_ov = []
for it in v2:
    all_ov.append(("V2", it.GetName(), it.GetStart() - tl_start, it.GetEnd() - tl_start))
for it in v3:
    all_ov.append(("V3", it.GetName(), it.GetStart() - tl_start, it.GetEnd() - tl_start))
all_ov.sort(key=lambda x: x[2])

micro_gaps, overlaps = [], []
for i in range(1, len(all_ov)):
    gap = all_ov[i][2] - all_ov[i - 1][3]
    if 0 < gap <= 15:
        micro_gaps.append((all_ov[i - 1][1], all_ov[i - 1][3], all_ov[i][1], all_ov[i][2], gap))
    elif gap < 0:
        overlaps.append((all_ov[i - 1][1], all_ov[i - 1][3], all_ov[i][1], all_ov[i][2], gap))

def is_covered(f_rel):
    return any(s <= f_rel < e for _, _, s, e in all_ov)

exposed_jump_cuts = [
    (i - 1, i, v1_bounds[i][0])
    for i in range(1, len(v1_bounds))
    if (not is_covered(v1_bounds[i][0] - 1)) and (not is_covered(v1_bounds[i][0]))
]

v1_cut_set = set([0, tl.GetEndFrame() - tl_start] + [b[0] for b in v1_bounds])
merged = []
for _, _, s, e in all_ov:
    if merged and s <= merged[-1][1]:
        merged[-1] = (merged[-1][0], max(merged[-1][1], e))
    else:
        merged.append((s, e))

misaligned_aroll_edges = [
    (s, e) for s, e in merged if (s not in v1_cut_set) or (e not in v1_cut_set)
]

result = {
    "v1": len(v1),
    "v2": len(v2),
    "v3": len(v3),
    "micro_gaps": micro_gaps,
    "overlaps": overlaps,
    "exposed_jump_cuts": exposed_jump_cuts,
    "misaligned_aroll_edges": misaligned_aroll_edges,
}
```

## 3. 音频紧凑口播精剪推荐参数（16kHz Mono WAV）

- **静音判定阈值**：`-40.0 dBFS`（实测室内口播底噪约 `-60 ~ -64 dBFS`）
- **静音切分阈值（`split_silence`）**：`0.22s`（凡 `>= 0.22s` 空白一律剪除）
- **前导/尾部缓冲**：
  - 普通句切点：`head_pad = 0.03s`、`tail_pad = 0.04s`（句间衔接约 `0.07s` / 4 帧）
  - 章节转折切点：`tail_pad = 0.10s`（章节呼吸感约 `0.13s`）
- **隐藏口吃触发预警**：单字时长 `>= 0.55s` 或单段语速 `< 3.6 字/秒` → 必导 `.wav` 亲耳核听。
