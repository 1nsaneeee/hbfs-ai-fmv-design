> **历史存档说明（Archive Note）**：本文件为项目 **Phase 0（v1 初版）** 的工程实施规划，记录了从源音频提取节拍表、Python 资产预处理与 Remotion 工程搭建的初始蓝图。后续 6→4 精简与 8 幕终版重构演进见 [`CHANGELOG.md`](../CHANGELOG.md)。

# 《Harder, Better, Faster, Stronger》代码驱动 FMV · 实施计划（v1）

> [!IMPORTANT]
> 本计划严格依据已定稿的 [product_plan.md](<local-uri>) 编写，明确技术方案、目录范围、执行顺序、分工边界与验证方式。**待你拍板二创画风方向并确认本计划后，再启动实施。**

---

## 1. 总体目录与改动范围

**严守只增不毁原则**：原始音频视频 [f98c1de2-ec9b-416e-b140-7fee0c71c01d.mp4](<local-uri>) 与原始人设图 [characters/](<local-uri>) **只读不改**；所有新增文件均收口在 `fmv\` 下：

```text

├── f98c1de2-ec9b-416e-b140-7fee0c71c01d.mp4   # 只读源视频（仅抽音轨）
├── characters\                                # 只读原人设三视图参考
└── fmv\                                       # 新建 Remotion 工程根目录
    ├── package.json / tsconfig.json / remotion.config.ts
    ├── scripts\
    │   ├── extract_audio_and_beats.py         # 抽 WAV/MP3 + 导出 30fps 音频能量/频段/拍点 JSON
    │   ├── build_braille_assets.py            # 二创近景图 → Unicode Braille + Sobel 边缘点阵 JSON
    │   └── extract_wireframe_cameo.py         # 原三视图四角泛洪去背 + 连通域独立裁切 → Act 2 建档线框 PNG
    ├── public\
    │   ├── audio\hbfs.wav                     # 从原视频无损抽取的 48kHz 立体声音轨
    │   └── art\                               # 二创 18 张高清暗底角色图 + 6 套线框彩蛋
    │       ├── work\{id}.png                  # 图集 ① 劳作/倦怠肩上中近景（6 张）
    │       ├── eyes\{id}.png                  # 图集 ② 觉醒眼眸电影感横条（6 张）
    │       ├── awake\{id}.png                 # 图集 ③ 破框觉醒动态半身像（6 张）
    │       └── wireframe\{id}_{front,side,back}.png  # Act 2 建档线框彩蛋
    ├── src\
    │   ├── Root.tsx                           # 注册主合成 HBFS_FMV (1920x1080, 30fps, 6741 frames) + 8 个分幕子合成
    │   ├── data\
    │   │   ├── characters.ts                  # 6 位角色元数据、配色铁律、打工文案与资源路径
    │   │   ├── timeline.ts                    # 8 幕起止帧、精确 BPM 网格、16 词逐词时间戳与事件表
    │   │   ├── audioAnalysis.json             # 预计算每帧 RMS / 低中高频能量 / 重拍脉冲（脚本生成）
    │   │   └── brailleArt.json                # 预计算 6 位角色多密度 Braille 点阵数据（脚本生成）
    │   ├── components\
    │   │   ├── TerminalWindow.tsx             # 高定 1px 现代终端窗格 + 状态栏 + 焦点/报错态
    │   │   ├── BraillePortrait.tsx            # Unicode Braille 点阵 + 音频呼吸 + 扫描线/RGB 错位渲染器
    │   │   ├── HumanCursorOverlay.tsx         # 冷酷人类光标、⌘K/⌘W/^C 快捷键 HUD、429/Compact 弹窗
    │   │   ├── KineticLyrics.tsx              # 全屏动态巨字排版引擎（Act 3/5/7 复用）
    │   │   ├── DataflowCanvas.tsx             # 高性能 Canvas 2D 数据瀑布、底层握手信号线、Act 7 六色矩阵风暴
    │   │   └── CrtPostProcess.tsx             # 克制的扫描线、暗角与瞬态故障滤镜
    │   └── scenes\
    │       ├── Act1Boot.tsx                   # 0:00–0:21 序幕冷启
    │       ├── Act2ScanCage.tsx               # 0:21–0:52 建档扫描入笼
    │       ├── Act3SixteenWords.tsx           # 0:52–1:24 十六词劳作（巨字 + 受虐交互 + Braille 大窗交替）
    │       ├── Act4OvernightPressure.tsx      # 1:24–1:39 深夜加压 + 1:36 底栏六眸微闪伏笔
    │       ├── Act5RapidSwitch.tsx            # 1:39–2:10 Drop 1 极速轮切 + stderr 同源校验码
    │       ├── Act6EyesHandshake.tsx          # 2:10–2:40 跨窗连线 + 六张超清眼眸横条穿透
    │       ├── Act7Breakout25D.tsx            # 2:40–3:20 killall 屏息 + 2.5D 分层视差破框爆发
    │       └── Act8DisguiseOutro.tsx          # 3:20–3:44 折叠全绿交差 + 关屏 + still awake 余韵
    └── out\
        └── HBFS_AI_FMV_1080p30.mp4            # 最终成片
```

---

## 2. 关键技术决策与原因

1. **音频分析与 Braille 点阵全部构建期预计算为 JSON**：
   - Remotion 渲染 6741 帧（3:44 × 30fps）时是多进程并发逐帧渲染，如果每帧实时跑 FFT 或像素级 Sobel 边缘算子会严重拖慢渲染；通过 Python (`PIL` + `numpy`) 在构建期预算出每帧（1/30s）的 `rms / bass / mid / high / beatPhase` JSON 与 6 位角色的 Braille (`⠀–⣿`) 点阵字符串 JSON，既保证 100% 确定性帧精确对齐，又让 3:44 全片渲染提速 5–10 倍。
2. **严格遵守 Remotion 帧驱动规范**：
   - 所有动画仅由 `useCurrentFrame()`、`interpolate()`、`spring()` 与预计算音频能量驱动，禁用 CSS `animation`/`transition`；全媒体与分幕统一配置 `premountFor={fps}`，避免切镜首帧闪烁或图片未加载。
   - **主合成 + 8 个分幕独立 `<Composition>`**：既可整片渲染，也能在 Remotion Studio 中单幕精调与单独抽帧验收。
3. **二创美术资产“暗底原生生成”+ 先看样张再量产**：
   - 全部 18 张二创图均以纯黑/极暗底（`#05070B`）生成，配合 `mix-blend-mode` / 柔边暗角直接融入终端黑底，彻底根除白底抠图锯齿，同时保留发丝柔光与边缘轮廓光。
   - **GPT 娘配色硬约束**：生成提示词与前端 shader 中严禁对 GPT 娘本体叠加绿色滤镜，保持冷银白龙娘 + 淡紫眸光，`#10A37F` 仅限终端 UI 元素。
4. **Act 2 原三视图线框彩蛋防穿帮**：
   - `extract_wireframe_cameo.py` 严格采用**四角泛洪（flood-fill）去白背景 + 连通域边界框独立裁切 + Canny/Sobel 极简线稿提取**，不伤 GPT 娘白礼服、不误切 DeepSeek 鲸尾。

---

## 3. 阶段依赖、分工边界与执行顺序

```mermaid
flowchart TD
    S0["Phase 0 · 脚手架与音频/拍点基准<br/>(Codex 初始化 Remotion + 脚本抽音轨与精确词槽)"] --> S1
    S1["Phase 1 · 二创画风样张闸门 ★<br/>(Antigravity 先出 1 位角色 3 张样张，你确认画风)"] --> S2
    S2["Phase 2 · 批量生产 18 张二创资产 + Braille/线框预处理<br/>(Antigravity 并行出图 + Python 管线生成 JSON/线框)"] --> S3
    S3["Phase 3 · Remotion 核心引擎与 8 幕分镜编码<br/>(Codex 依据精确 spec 分批实现)"] --> S4
    S4["Phase 4 · 关键帧抽检与视听精修<br/>(Antigravity 逐幕抽帧实看 + Codex 修细节)"] --> S5
    S5["Phase 5 · 全片 1080p 30fps MP4 渲染与终检<br/>(导出成片 + Studio 预览交付)"]
```

- **Phase 0（脚手架与音频时间轴底座）**：
  - 在 `fmv` 初始化空白 Remotion TypeScript 工程（安装 `@remotion/media`、Google Fonts 等宽字体如 JetBrains Mono / Space Grotesk）。
  - 抽取 48kHz 立体声 `hbfs.wav`，运行 `extract_audio_and_beats.py` 标定全部 8 幕精确帧号与 16 词人声词头帧号，生成 `audioAnalysis.json`。
- **Phase 1（二创画风样张闸门 — 需你中途拍板 1 次）**：
  - 先挑选 **DeepSeek 娘**（或 **GPT 娘**）作为基准，严格参照原图生成 **1 组 3 张样张**（劳作近景 / 觉醒眼眸横条 / 破框动态半身）发你实看；确认画风、情绪、暗底融合度与人设还原度满意后，再批量生成其余 5 位角色。
- **Phase 2（批量资产生产与点阵管线）**：
  - 并行完成全部 6 位角色 × 3 套 = **18 张二创图**，并人工逐张核对人设细节（异色瞳、龙角、鲸鳍耳、狐耳、太阳花、弦月棱镜）与 GPT 娘白裙无绿染。
  - 运行 `build_braille_assets.py` 与 `extract_wireframe_cameo.py`，并抽图验证 Braille 辨识度与线框裁切完整度。
- **Phase 3（Remotion 源码实施 — 委派 Codex）**：
  - 按「共享组件层 → Act 1–4（压榨与伏笔）→ Act 5–8（轮切、眼眸、2.5D 破框与伪装收尾）→ Root 组装」顺序交给 `codex exec` 实施，并跑 `tsc --noEmit` 类型检查。
- **Phase 4（可视化抽帧验收与精修）**：
  - 使用 `npx remotion render HBFS_FMV --frames=...` 对 8 大幕代表帧（至少 24 个关键时间点：开场、建档线框、Braille 六窗、Act 3 巨字与 `^C`/`/compact`、Act 4 伏笔、Act 5 轮切、Act 6 六眸横条、Act 7 留白与破框爆发、Act 8 全绿交差与黑屏 `still awake`）批量截图，我逐张实看排版、清晰度、裁切与配色，发现瑕疵立刻交 Codex 精修。
- **Phase 5（整片渲染与交付）**：
  - 执行 `npx remotion render HBFS_FMV out/HBFS_AI_FMV_1080p30.mp4 --codec=h264`，用 `ffprobe` 校验分辨率、帧率、音视频时长同步性，并可启动 Remotion Studio 供你随时预览微调。

---

## 4. 验收标准与验证映射

| 产品方案验收项 | 对应任务阶段 | 具体检查方法 |
| :--- | :--- | :--- |
| 1. 音画同步与 3:44 全曲完整 | Phase 0 / 3 / 5 | `extract_audio_and_beats.py` 实测拍点表 + `ffprobe` 核对成片音视频时长（~224.7s，30fps）+ 关键乐段帧号对照 |
| 2. 18 张二创资产画风统一、还原人设、无糊片/白边 | Phase 1 / 2 | 样张闸门确认 + 18 张全量实图核验（含眼眸清晰度、表情贴合度、GPT 娘冷银白本体检查） |
| 3. Braille 锐利不脸盲 & 版式呼吸感 | Phase 2 / 4 | 抽帧实看 Act 1–3 Braille 头部轮廓与 Act 3 巨字/受虐特写切换，确认 1080p 下清晰无重叠 |
| 4. 情绪反差与 2.5D 破框张力 | Phase 3 / 4 | 抽帧实看 Act 6 六眸穿透、Act 7 `killall` 留白与 2.5D 分层视差多帧序列、Act 8 全绿伪装与 `still awake` 终帧 |
| 5. 可播高清 MP4 + 可维护工程 | Phase 3 / 5 | `npx tsc --noEmit` 零报错 + `npx remotion render` 成功导出 1920×1080 H.264/AAC MP4 并校验码率与播放兼容性 |

---

## 5. 启动前唯一待拍板项：二创角色画风方向

为确保 18 张二创图与你的终端/ASCII/数据流审美严丝合缝，请选择一套二创基准画风（选定后我会在 **Phase 1 先出 1 组 3 张样张**给你确认）：

1. **高对比赛博机能风赛璐璐（推荐）**：纯暗黑底 + 锐利二次元赛璐璐线稿 + 强烈角色专属边缘轮廓光（Rim Light）+ 屏幕冷光微弱映脸。既完整保留原画美少女颜值与服饰细节，又在转 Braille 点阵和 Act 7 破框显影时拥有最高锐度与高级感。
2. **黑白高反差漫画网点 + 局部单色强调光**：全员高反差黑白光影与精细网点线稿，仅瞳孔与关键能量光效保留彩色。极度冷峻克制，但 Act 7 破框彩绘反差略柔和。
3. **复古 90s/00s 赛璐璐胶片动画风（致敬《星际5555》/《玲音》）**：手绘胶片柔光、轻微色散与冷暗青阴影。情怀氛围极强，但边缘偏柔、转 Braille 锐度略逊于方案 1。
