# 视觉设计规范与工程铁律（Design System · v15 Calibrated）

> 本文档严格依据 **v15 终版实现** 校准整理，记录该 AI Agent 代码驱动 FMV 的色彩体系、排版系统、节拍数学模型、节奏引擎以及项目实践中总结出的 **8 条不可违背工程铁律**。

---

## 1. 四核心角色矩阵与色彩铁律

经 v11 架构精简，全片从早期 6 角色收束为 **4 位严格对应 4/4 节拍整除结构的 Agent**：

```ts
export const ids = ['gpt', 'claude', 'gemini', 'deepseek'] as const;
```

| `cid` | `modelTag` | `uiAccent`（UI 专属） | `artMid`（舞台主光） | `artHi`（高光/描边） | 剪影锚点（`feature`） | 冷酷交互名场面（`cruelty`） | `headAlign` `(x, y)` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`gpt`** | `gpt` | `#10A37F` | `#B4CDF0` | `#F2F8FF` | `Twin horns / knot` | `HTTP 429 · RATE LIMIT EXCEEDED` | `(+0.017, -0.019)` |
| **`claude`** | `claude` | `#D97757` | `#D97757` | `#FFD4A8` | `Sunflower / ribbons` | `/compact · CONTEXT 99.4% -> 18%` | `(+0.019, +0.017)` |
| **`gemini`** | `gemini` | `#7C8CFF` | `#7876FF` | `#E2BAFF` | `Cat ears / four-point star` | `⌘W · TAB CLOSED (TASK DONE)` | `(-0.033, -0.018)` |
| **`deepseek`** | `deepseek` | `#3B82F6` | `#3B82F6` | `#A5E0FF` | `Whale fins / lace` | `^C · SIGINT (<think> ABORTED)` | `(+0.037, +0.006)` |

### Iron Rule #1：GPT 冷银白本体铁律（GPT Silver-White Law）
- `#10A37F` **只允许用于终端边框、徽标、状态灯等 UI 强调元素**；
- 角色剪影、蓝图线框、木刻版画、奇美拉象限等**角色本体渲染一律禁止染绿**，必须使用 `artMid: '#B4CDF0'` / `artHi: '#F2F8FF'`，并在 `<Plate />` 与 `<ChimeraGlitchStage />` 中对 `gpt` 劳作原图显式施加滤镜：
  ```ts
  gptSilver = 'grayscale(1) sepia(.15) hue-rotate(177deg)'
  ```
- 原因：白色裙装若直接叠加 `#10A37F` 会严重发灰发脏、破坏角色神圣冷峻感。

### Iron Rule #2：无版本号永生代号（Timeless Model Tags · v15）
- 早期曾使用带年代感的版本号标签，v15 成片统一剥离具体小版本号，终端提示符、窗口标题与名册统一规范为 **`gpt` / `claude` / `gemini` / `deepseek`**，避免作品因版本迭代迅速显旧。

---

## 2. 色彩底板、字体系统与舞台几何

### 画布基底色
- **深空墨黑底**：`ink = '#04060A'`（非全黑舞台底，保留微弱 CRT 扫线与终端层级）
- **绝对断电黑**：`voidBlack = '#000'`（用于 Act 4 结束帧 `g === 2970` 与 Act 8 `f >= 6710` 终场切黑）
- **白纸版画底**：`paper = '#EFF3F7'` / 建筑网格纸 `#F3F5F8`（配 `#DCE2E8` 网格线，用于 `KineticWhipShowcase` 与 `BadAppleBlitz`）

### 字体规范（Zero-Arial Invariant）
全局字体全部以本地 `.woff2` 加载，**项目 `src/` 内严禁出现任何 `Arial` 回退或硬编码**：
- **Display 标题字体**：`Space Grotesk`（Weight `700`，用于巨型歌词、镂空剪影字、2.5D 海报排版）
- **TUI / ASCII 等宽字体**：`JetBrains Mono`（Weight `400, 500, 700`，用于控制台顶栏、日志流、制表符边框、`▁▂▃▄▅▆▇█` 块状波形与 ASCII 数据总线）

### 舞台安全区与固定控制台（HUD）
- **画布尺寸**：`1920 × 1080`
- **内舞台视口（`stage`）**：`top: 72, bottom: 94`（有效展示高度 `914px`，由 `GrooveRig` 以 `clipPath: 'inset(64px 0 59px)'` 强裁切隔离，保证内部狂暴运动绝不溢出覆盖顶栏）。
- **巨幅 `2×2` 终端网格（`Layout.tsx`）**：从旧版 `3×2` 升级而来，单窗尺寸 **`888 × 374`**，坐标 `x = 58 + (i % 2) * 916`，`y = 152 + Math.floor(i / 2) * 392`，关闭光标锚点精确对准右上角 `×`：`[896 + (i % 2) * 916, 177 + Math.floor(i / 2) * 392]`。
- **顶部控制台栏（`CrtPostProcess.tsx`）**：
  - 始终固定在 `top: 25, left: 58, right: 58`，与微弱扫描线（`opacity: 0.08`）+ 暗角共同构成硬件监视器质感；
  - 显示 `┌─ HB/FS` + 动态盲文转轮 `{spinner(cue)} LOCAL CONSOLE` + 计价器 `Telemetry` + `MEM` 块状条 + `ACTIVE_AGENT: {agent}` + `spark` 频谱 + 深夜模拟时钟 `{clock(cue.g)} ─┐`；
  - `Telemetry` 严格只在 `cue.g >= 1105 && cue.g < acts[4].from` 期间运行、且在 `[0, 1]` 区间 clamp（封顶于 `TOKENS 4,820,192 · COST $14.82 · DISCARDED 47`），模拟时钟从 `00:00:00` 按关键帧 `[0, 2504, 2854, 6469, 6740]` 精准推至 `06:00:00`。
- **v15 底栏简化决议**：v15 移除原底部 `StepSequencerHUD` 16 步节拍器，只保留顶栏，释放下方视觉呼吸空间并消除与底层画面的冗余干扰。

---

## 3. 音频时间轴与硬件节拍物理模型

### 节拍网格公式（`src/data/timeline.ts`）
```ts
export const BPM = 123.48;
export const BEAT_SEC = 60 / BPM;
export const KICK_PHASE_SEC = 0.382;
export const beatToFrame = (b: number, fps = 30) =>
  Math.round((KICK_PHASE_SEC + b * BEAT_SEC) * fps);
```
- **4×4 打击垫矩阵配对序（`PAIRED_ORDER`）**：
  `[0, 4, 1, 5, 2, 6, 3, 7, 8, 12, 9, 13, 10, 14, 11, 15]` —— 匹配原曲 *Work it / Harder / Make it / Better ...* 的两两交叉推进顺序。

### 节奏顿帧与停滞引擎（`src/utils/rhythmTime.ts`）
在连续 30fps 时间轴上刻意叠加三种“非人类物理时间畸变”，让数字画面带有硬件步进与内存卡死质感：
1. **`stepFrame`（硬件抽帧）**：把局部动态量化为步进帧（例如百叶窗 `Act 5` 内部局部姿态抽帧、涡轮扇叶每 2 个十六分音符跳转 `11.25°`），形成机械阻尼感。
2. **`hitStopFrame`（重击顿帧）**：在重大报错与转折重拍触发极短帧定格冲击。
3. **`bufferStall`（缓冲区冻结再弹跳）**：顶栏时钟继续走字，内舞台帧画面短暂冻死数帧后再猛然释放。

---

## 4. 视觉表现原则与 8 条反模式铁律（Avoid List）

| 铁律 | 被淘汰的早期踩坑做法 | 终版（v15）正确做法 |
| :--- | :--- | :--- |
| **1. 外框绝对静止** | `GrooveRig` 让整个 `1920×1080` 画面随每拍底鼓晃动缩放（“多动症”） | 外框与顶栏 **0px 位移、0° 倾斜**，仅在 drop 时刻（`2971, 5070, 5536`）对内层框缘加 4 帧内敛冷青微光（`opacity <= 0.5`） |
| **2. 人物形态克制与纯化** | 初期测试盲文（`⠀–⣿`）字符、多斜杠 `/|\` 锐刺字符、以及显露五官眼神的 `eyes/` / `awake/` | 采用 **高反差无面赛璐璐剪影 + 字母/数字/符号多层密度 ASCII**；保留冷峻克制的“无面神秘感”，靠剪影锚点识别角色 |
| **3. 去背景抠图保护白衣** | 全局白色色键抠图直接击穿 GPT 娘白色裙摆 | 使用 **4 角泛洪填充（Flood-Fill）+ 连通域边界框裁切** 处理三视图线框资产 |
| **4. 拒绝“为了特写而特写”** | 生硬在页面上盖 `2.39:1` 假电影黑边并对半身图暴力放大 `×2.45` 裁切 | 取消孤立黑边大特写；如需空间视觉反差，直接构建统一比例的专场画面（如 480px 纵刃百叶窗、4 刀斜切、`KineticWhipShowcase`） |
| **5. 手术刀级 Glitch 节制** | 几乎每 0.97s 军鼓就弹满屏粉青撕裂带、8Hz 黑白频闪、每拍闪白底字 | `GlitchStage` 收束为全片仅 **10 个精准冲击/转场帧**（`shocks = [117, 135, 151, 167, 2971, 3437, 3904, 4370, 5070, 5536]`）与 **4 个瞬态错位点**（`slips = [4341, 4807, 4819, beatToFrame(341)]`）；平时画面通透零噪点 |
| **6. 真·连续摄影机 vs 伪硬切 PPT** | `KineticWhipShowcase` 初版（v12）每拍删除上一幕再播入场动画，观感像碎裂 PPT；且叠了多余的 `REC` 贴纸 | v12b 重构为 **单摄影机 2.5D 连续海报墙空间**（`CameraWorld` 同框渲染前后端相邻 `1920×914` 画板，物理横甩/±90° 滚转/嵌套 0.28× 视窗 Z 轴穿框），移除所有伪取景器贴纸 |
| **7. 木刻留白刻线版画 vs 实心黑煤球** | `BadAppleBlitz` 白底直接实填纯黑轮廓导致发丝衣领全糊死，且背景 `rings` ASCII 噪点漂在白纸上 | 叠加 `work-ink.png`（`mixBlendMode: 'multiply'`）与高反差内部高光线（`mixBlendMode: 'screen'`）刻出锐利白线，并在 `b=375..378` 及 `b=391..402` 关闭 `DataflowCanvas` `rings` 点阵 |
| **8. 节拍整数倍步进优于平滑缓动** | 3D 隧道平滑漂移、`Unite` 四圆慢速滑向中心、`X-Ray` 扫描条平滑匀速滚动 | 在机械终端语境中一律改为 **整数底鼓硬切瞬移 / 阶梯跳变**（如 `DepthCorridorCanvas` 每拍 1 跳配 2 帧残影、`Unite` 每拍重击锁死 1 象限、`XRayBreach` 踩拍 3 多边形破格跳变） |
