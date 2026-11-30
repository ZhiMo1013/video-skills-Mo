---
name: video-code
description: "代码动画视频引擎。没有素材、要纯代码画出画面时用：一个 render(t) 纯时间函数 + 共享时间轴 + Playwright 逐帧截图 + ffmpeg 合成，输出可重建的 MP4 与源码。含两套引擎（motion render(t) / vk Canvas seek(t)）、43 种视觉风格、合成配乐与音效库、40 个零依赖体检脚本、确定性渲染与九项技术验收、长片分段渲染。适用于知识短片、观点片、产品片、动效作品集、UI 动效、动态排版、Logo 片头。当你需要「用代码做一条片」「不要素材纯画出来」「动效/动态排版」「渲染一段动画」时使用。"
---

# video-code — 代码动画引擎

## 0. 核心约定（先读这条，违背它一切白搭）

**`render(t)` 是纯时间函数。同一秒渲染两次，必须得到像素完全一致的同一帧。**

这条约束不是洁癖，是**能用的前提**：

- 随时可以重渲任意区间、任意分辨率
- 改一句话不用重渲全片
- 出问题能精确复现到某一帧

### 因此绝对禁止

| 禁止 | 为什么 | 用什么代替 |
|---|---|---|
| `Math.random()` | 每次渲染不同 | `rng(seed)`（mulberry32，确定性伪随机） |
| `Date.now()` / `performance.now()` | 依赖真实时钟 | 只用传进来的 `t` |
| `requestAnimationFrame` | 回调时机不可控 | 由渲染器驱动 `render(t)` |
| CSS `transition` / `animation` | 浏览器自己推进时间 | 手算 `ease` 曲线 |
| 帧间保存状态（`let x += v`） | 帧序变了结果就变 | 全部从 `t` 重算 |
| 异步加载后再画 | 首帧可能还没加载完 | 全部 `await` 完再置 `READY = true` |

## 1. 五步工作流

```
0 环境自检   → node check-env.mjs
1 立题       → facts.md（每个数字都有出处）
2 找形象     → images.md（硬门槛，不过不进第 4 步）
3 分镜表     → storyboard.md（没有表不建工程）
4 建工程     → scaffold（复制 starter）
5 制作 → 6 声音 → 7 验收 → 8 导出
```

**三个停车点（等用户确认）**：4 建工程前 / 5 风格帧出图后 / 8 导出前。

## 2. 环境自检

```bash
node <skill>/scripts/check-env.mjs
```

六项必过：node 18+ / ffmpeg / ffprobe / headless 浏览器（Edge 或 Chromium）/ tone.js / WebGL。

**本机实测**（2026-11-30）：node 24.21.0、ffmpeg 9.0.2、**headless 158.0.4370.45 + WebGL ANGLE(NVIDIA RTX 5070 D3D11)**、tone.js ok。

**headless 浏览器**：本机没装 Chrome，只有 Edge。`scripts/lib/browser.mjs` 会自动找 Edge；如果报 `Chromium distribution 'chrome' is not found`，把 `channel: "chrome"` 改成 `channel: "msedge"`。

## 3. 建工程

```bash
# 方式 A（推荐）：用脚手架（自动拷模板 + 字体 + 建空目录）
node <skill>/scripts/new-film.mjs <目标目录>

# 方式 B：手动复制 assets/starter/ 到目标目录，再建：
#   assets/  audio/  out/  qa/  ref/  fonts/（软链到 skill 的字体）
```

**`assets/starter/` 里有什么**：

| 文件 | 作用 |
|---|---|
| `index.html` | 主页面：`window.render(t)` 入口 + canvas + 字体加载 |
| `motion.js` | **纯时间驱动工具库**（弹簧/缓动/相机/噪声/混色） |
| `timeline.js` | **唯一时间轴**：BPM / BEAT / BAR / DUR / SHOTS / CUES / DROPS |
| `score.mjs` | 配乐合成脚本 |
| `narration.js` | 旁白接口 |
| `preview.js` | 剪辑工作区预览 |
| `build.sh` | 一键构建（bash 用；Windows 用 npm scripts 等价命令） |

**坑：`assets/starter` 不自包含**——它依赖 skill 的 `fonts/` 目录。手动复制会漏字体，页面静默 404 然后 `render(t)` 抛 `A network error occurred`。**用 `new-film.mjs` 会帮你拷好。**

## 4. `motion.js` API（写镜头就用这套）

### 数学与插值
```
TAU / clamp / lerp / invlerp / remap / seg(t,a,b) / win(t,a,b,c)
```

### 缓动
`ease` 30 种：`inQuad / outQuad / inCubic / outCubic / inOutCubic / outQuart / inOutQuart / outQuint / inOutQuint / inExpo / outExpo / inOutExpo / inOutSine / outBack / inBack …`

三条常用曲线：
- **`snap`** — 硬起步长滑行（适合速度感）
- **`glide`** — ≈outExpo，到达与镜头落定（**默认用它**）
- **`whip`** — 甩镜硬切

### 弹簧
```js
spring(x, { freq, damp })     // 闭式弹簧，x 是归一化进度
```
四个预设：
| 场景 | freq | damp |
|---|---|---|
| UI 边缘 | 3.6 | 0.8 |
| 卡片 / 镜头 | 2.4 | 0.75 |
| 大字 / Logo | 1.6 | 0.95 |
| 俏皮 | 2.8 | 0.45 |

`springTo(t, keys, opts)` — 连续改目标不重启（适合跟随）。

### 编排
```
tween(t, keys, e)
stagger(i, n, span, {from:'start'|'center'|'end'})
stepped(t, fps)
pulse(t, times, decay, attack)
shake(t, times, amp, decay, seed)
```

### 随机（确定性）
```
rng(seed)      // mulberry32
hash(n, seed)
noise1 / noise2 / fbm
```

### 颜色
```
mix(a, b, k, alpha)   // OKLab 感知混色
rgba(...)
```

### 画布与相机
```
stageSize()            // 返回 {W, H, U}（U 是缩放基准）
setupCanvas()
camera(ctx, W, H, {x, y, zoom, rot})
camera3d({W,H,pitch,yaw,dist,focal,target,cx,cy})  +  drawBoxes(ctx, cam, boxes)  // 画家算法 2.5D
```

### 资源
```
loadFonts(specs)
loadImage(src)   // 返回 Promise，必须 await 完再 READY
```

## 5. 渲染器 CLI

```bash
node <skill>/scripts/render.mjs <工程目录 或 页面.html> [选项]
```

**⚠️ 页面是第一个位置参数，没有 `--page`**——写了 `--page x.html` 会被静默忽略，渲的是 `index.html`。

| 选项 | 作用 |
|---|---|
| `--out <path>` | 输出 MP4 路径 |
| `--size 1920x1080` | 分辨率 |
| `--fps 30` | 帧率 |
| `--workers N` | 并行数（**默认别超过 CPU 核数的一半**） |
| `--start <s>` / `--duration <s>` | 只渲区间 |
| `--audio <path>` | 混入音轨（**必须绝对路径**） |
| `--crf 18` | 编码质量（18 视觉无损 / 22 常用 / 26 小文件） |
| `--grain <N>` | ffmpeg 颗粒（**逐帧随机噪声，会毁掉确定性，慎用**） |
| `--still 1,3,6` | 出静帧（**本机实测不可靠，见第 7 节**） |
| `--sheet` | 出接触表 |
| `--determinism` | 确定性检查（同一时刻渲染两次比像素） |
| `--text-check --safe` | 文字越界检查 |

## 6. 声音：三档方案

| 档 | 用什么 | 适合 |
|---|---|---|
| **A 合成**（默认） | `score.mjs` + `synth.mjs` | 无人声、纯配乐 + 音效 |
| **B 用户曲** | 用户给的 BGM，做节拍分析与卡点 | 有现成曲子 |
| **C 旁白** | `narration.js` + TTS | 需要口播 |

### `synth.mjs` 的 S 会话（写配乐用）

```js
S.tempo(bpm, {offset, beatsPerBar})   // 定 BPM
S.beat(n) / S.bar(n)                  // 拍/小节 → 秒
S.steps('x..x..x.', step)             // 鼓点模式
S.swing(n, amt, grid) / S.humanize()  // 摇摆/人性化
S.duck(t, depth)                      // 侧链压缩登记
S.bus(name, {gain, pan, reverb, delay, duck, highpass, lowpass, width})
bus.add(snd, t, {gain, pan})          // 往总线加声音
S.load(file)                          // 载入音频（ffmpeg 解码）
S.space({room, damp, width})          // 空间感
S.midi/hz/chord(root, quality, inv)/scale(root, name)(degree)
```

**乐器**：`kick / snare / clap / hat / crash / tom / shaker / rim / cowbell / bass / sub / pad / keys / organ / vox / pluck / mallet(material) / lead / bell / riser / downlifter / whoosh / impact / boom / reverseCymbal / click / tick / pop / blip / swipe / glitch / shimmer / ambience(kind)`

**底层**：`osc / noise / adsr / expEnv / biquad / lowpass / highpass / bandpass / drive / crush / reverse / fade / mul / S.SR = 48000`

### `audio.mjs` CLI

```bash
node <skill>/scripts/audio.mjs build <工程>/score.mjs [--out audio/music.wav] [--dur 134] [--lufs -14] [--stems] [--raw]
node <skill>/scripts/audio.mjs beats <track> [--out] [--bpm] [--shift] [--engine auto|librosa|js]
node <skill>/scripts/audio.mjs check <wav|mp4> [--drops a,b] [--timeline <工程>/timeline.js]
node <skill>/scripts/audio.mjs mux <video> <audio>
```

### 换气口（重要，实测坑）

**`S.duck` 压不出真空**。源码语义：`env[i] = max(env[i], x*d)`，`x` 在 t 前 4ms 线性升到 1、t 后按 `exp(-(i-s)/SR/duckRelease)` 衰减，最终 `g = 1 - o.duck*env`。**它只是「按指数衰减压一下」。**

要真真空必须**直接改音频缓冲区**：

```js
function carveBreaths(buf, sr) {
  for (const hit of DROPS) {
    const s = Math.round((hit - GAP) * sr), e = Math.round(hit * sr);
    const ramp = Math.round(0.055 * sr), RET = Math.round(0.42 * sr);
    for (let i = s; i < e; i++) {
      const x = (i - s) / Math.max(1, e - s);
      const k = FLOOR + DUCK * (0.5 - 0.5 * Math.cos(Math.PI * x));  // 两端斜率为 0
      buf.L[i] *= k; buf.R[i] *= k;
    }
    ...
  }
}
```

**实测参数**：`FLOOR = 0.22`（−13 dB）、`ramp = 55ms`、`RET = 420ms`。

**为什么不用 `FLOOR = 0`**：挖到绝对 0 再弹回满增益，相邻两窗差 138 dB——那不是换气，是**一刀切断再接上**（实测会在每个段落交界处听到「断崖」）。`FLOOR=0.22` + cos 曲线两端斜率 0 后，全片断崖从 6 处降到 1 处（只剩开场静音到有声，正常）。

## 7. 验收：三道防线

### 第 1 道：确定性

```bash
node <skill>/scripts/render.mjs <工程> --determinism
```
同一时刻渲染两次，像素必须一致。**不一致 = 有的非纯函数残留**（随机数、时钟、加载时机）。

### 第 2 道：技术验收

```bash
node <skill>/scripts/inspect.mjs qa out/main.mp4 --expect-size 1920x1080 --expect-fps 30 --expect-duration 134.57 --audio required
```

九项检查：文件可解码 / 分辨率 / 帧率 / 时长 / 帧数 / 音轨 / 无黑帧 / 响度 / 真峰值。

**没传的项会列 `NOT CHECKED`，不算通过。**

**已知问题**：`inspect.mjs qa` 生成 `main-sheet.png` 时必报 `Fontconfig error: Cannot load default config file`（非致命）。改用 ffmpeg 自拼：
```bash
ffmpeg -y -i out/main.mp4 -vf "select='not(mod(n\,151))',scale=480:-1,tile=6x5" qa/overview.png
```

### 第 3 道：画面实测

```bash
node <skill>/scripts/inspect.mjs sheet out/main.mp4      # 接触表
node <skill>/scripts/inspect.mjs phone out/main.mp4      # 手机上看
node <skill>/tools/noise-floor.mjs --in audio/music.wav  # 噪底分析
node <skill>/tools/measure-motion.mjs out/main.mp4       # 运动量
```

**⚠️ `render.mjs --still` 在本机不可靠**（实测恒出全黑，而同一 render.mjs 的视频路径正常）。**验证画面一律用「渲 MP4 后 `ffmpeg -ss` 抽帧」**：
```bash
ffmpeg -y -ss 30 -i out/main.mp4 -frames:v 1 qa/t30.png
```

## 8. 两套引擎

| 引擎 | 入口 | 特点 | 何时用 |
|---|---|---|---|
| **motion（主）** | `assets/starter/index.html` + `motion.js` | `render(t)` 纯函数、43 种风格、弹簧库、2.5D 相机、三档配乐 | 大多数情况 |
| **vk（备选）** | `engine-vk/vk.js` + `seek(t)` | Canvas 组件库（`vk-kit.js`），组件化拼装更快 | 要快速拼装标准化图形 |

**两套的页面契约不同，不能混用**：
- motion：`window.render(t)`，`render(t)` 里自己画
- vk：`window.seek(t)`，组件对象 `kit.*` 自己管

## 9. 自评工具（Python）

| 脚本 | 量什么 |
|---|---|
| `tools/py/score.py` | 六项 100 分制（静得下来 / 内容运动 / 动静对比 / 切点密度 / 空间利用 / 技术合规） |
| `tools/py/perseg_density.py` | 按段量 4×10 网格占用格子与中央占比 |
| `tools/py/dead.py` | 找长静止段（判据 `mean < 0.02` 连续 ≥0.6s） |
| `tools/py/rhythm.py` | 每 5 秒一块的活动量分布 |
| `tools/py/pick.py` | 素材挑选：量 motion/black/meanY/p99/flicker/sharp/freeze，打分 0–100 |
| `tools/py/compare.py` | 两版成片逐帧对比 |

## 10. 三条反直觉的硬规矩（踩过才知道）

### 规矩一：画面在动 ≠ 内容在动

**任何让整幅画面持续变化的层都是噪声，不是运动。运动只能来自画面里的内容。**

实测：加 58 颗漂浮光点 + 横扫光带 + 移动网格，把中位运动从 0.28 拉到 0.75——但抽帧一看，**整片在抖**。

**正解：给环境层加「时间开关」**——段首 0.85 秒、段尾 1.15 秒完全静止，中间全开。这才是「动得起来又静得下来」。

### 规矩二：指标好看 ≠ 画面好看

**指标能告诉你「变没变」，不能告诉你「好不好」。**

实测：加两道明亮扫掠弧线，P99 从 3 涨到 12（指标飞跃），但抽帧一看——**像随手画的几根绿线浮在空画面里**，还压过文字。撤回。

**只让数字好看却让画面变脏的改动不该进片子——宁可分数低。**

### 规矩三：调参解决不了「相机在动」

如果画面一直在缩放漂移，**不是参数问题，是相机本身不该动**。

实测：`zoom = 1 + 0.030*ease(progress) + 0.0009*sin(t*0.53)` 这一行让整片每秒都在缩放。改成 `ctx.scale(1, 1)` 后，最静 1 秒从 0.2748 降到 **0.0000**。

**判据：最静 1 秒滚动中位数**。参考片 0.0000–0.0013，说明好片**能完全静止**。

## 11. 常见坑（实测 24 条，摘要）

| 坑 | 症状 | 修法 |
|---|---|---|
| `render.mjs` 的 `--audio`/`--out` 按 cwd 解析 | `audio not found` | 传绝对路径 |
| `--still` 恒出全黑 | 静帧全黑 | 改用渲 MP4 后 `ffmpeg -ss` 抽帧 |
| `--page` 不存在 | 静默渲了 index.html | 页面是第一位置参数 |
| `--grain` 逐帧随机噪声 | 抖动 + 体积爆炸 | 不用，或 crf 22 + grain 0 |
| `--workers` 超过核数 | 卡死/内存爆 | 不超过核数一半 |
| 模板字符串里的反引号没转义 | `SyntaxError: Unexpected identifier` | 写 `\`` |
| `txt()` 内部自己 set globalAlpha | 外层 `ctx.globalAlpha` 压不住 | 把系数乘进 `a` 参数 |
| 改了传送带速度没重算相位 | 动作与节拍错位 | 重算所有依赖速度的常量 |
| 段内淡出写死拍数 | 段落末尾黑屏 | 用 `tt()` 统一管 `fout` |
| 两层淡出相乘 | 每个交界黑 0.7–1.5 秒 | 段内不淡出，交给外层 |
| 每段开头第 2 拍才出东西 | 先黑一下再冒出来 | 压到 0.02–0.15 拍 |
| 字体是假的（系统字体改名） | 字重没变化 | 用 woff2 可变字体分片（`fonts/cjk/`） |
| `format('woff2-variations')` | 字体不生效 | 改 `format('woff2')` |
| 中文文件用 PowerShell `-Raw` 回写 | 编码事故，引号被吞 | 用 write/edit 工具，或 `-Encoding UTF8` |
| `-Encoding UTF8NoBOM` | PowerShell 5.1 不认 | `[System.IO.File]::WriteAllText($p,$s,(New-Object System.Text.UTF8Encoding $false))` |

完整 24 条见 `references/本机适配.md`。

## 12. 内容片（观点/科普短片）的叙事层

本引擎最常见的使用场景是**观点/科普短片**这条内容线。它的选题标准、六段叙事骨架（quote/proof/compare/admit/prod/ruler/end）、八步制作流程、三条反直觉硬规矩、24 条踩坑清单，全在 `references/选题与六段骨架.md`。

工程模板在 `assets/starter-content/`（七个 `scene.*` + 绘图原语 + timeline.js + score.mjs + cover.html）。

```bash
node <skill>/scripts/new-film.mjs <工程>
# 然后用 assets/starter-content/ 里的文件覆盖
```

---

## 13. 参考文件

**引擎与通用方法**
- `references/stack.md` — 技术栈与渲染原理（含竖屏实测基线）
- `references/craft.md` — 惊艳手法库（变化密度 / 运动质感 / 签名时刻 / 音画同步）
- `references/content-design-vk.md` — 讲解设计（找形象的方法，38KB）
- `references/script-vk.md` — 脚本写法
- `references/visual-grammar-vk.md` — 视觉语法
- `references/sound.md` — 声音设计全章
- `references/long-form.md` — 长片（>3 分钟）分段渲染
- `references/formats.md` — 各种交付格式
- `references/styles/` — **45 种视觉风格**，每种一份规则
- `references/本机适配.md` — 环境事实与踩坑（本机固定路径、网络、ASR 方案）
- `tools/` — 40 个零依赖体检脚本（Node）
- `tools/py/` — 6 个自评工具（`score.py` 六维评分 / `perseg_density.py` 逐秒密度 / `dead.py` 静止段扫描 / `pick.py` 抽帧 / `rhythm.py` 节奏 / `compare.py` 版本对比）
- `assets/starter/` — 通用工程模板
- `engine-vk/` — vk 引擎（备选）

**外部风格与参考资产（别人的东西，备查）**
- `references/风格库/lemo-opuscar-99/` — 101 个风格的视觉语言描述
- `references/风格库/mg-styles-15/` — 15 个 motion design 风格 prompt
- `references/风格库/andyhuo-45/` — 45 个风格目录（STYLE.md + still.jpg 样例）
- `references/参考-skill/` — ConardLi 另外 5 个 skill 原文（含 26 个 style-recipes）
- `references/参考-demo工程/` — 5 个可逐帧读的成品工程
- `references/参考资产-来源说明.md` — 以上这些的来源、许可、为什么没直接用

**内容片叙事线**
- `references/选题与六段骨架.md` — 选题标准 / 六段骨架 / 八步流程 / 三条硬规矩 / 24 条坑
- `references/参考片拆解-比特新语10条.md` — 10 条横屏参考片的逐帧拆解与实测数据
- `references/参考片-抖音竖屏复刻.md` — 竖屏形态实测（画幅/字号/节奏分配/过程即内容）
- `references/迭代日志-实测数据.md` — v34→v74 的完整迭代记录
- `assets/starter-content/` — 内容片工程模板

**隔壁工具（同类不同路，先看清楚再选）**
- `references/插件实测-EAC与DrawAI.md` — 两个 DSH 视频插件实测：EAC（时间线剪辑 + 152 套设计体系）与 DrawAI（14 种整片风格 + Remotion/three.js）。含「先做定调画面」「最多两轮调整」「不照搬参考构图」三条可搬纪律
- `references/_src-DrawAI-14风格/DrawAI-样片展示页-全文.txt` — DrawAI 14 种风格的完整施工要点与创作提示词原文（109KB，含 spring/zoom 参考实现）
- `references/_src-DrawAI-14风格/01-装环境与通用模板.txt` — 装环境提示词 + 通用制作模板（填空式）

---

## 识别标记 `Mo`

本 skill 从某项目 74 版成片迭代、10 条参考片逐帧拆解、DrawAI 14 风格 + lemo 101 风格 + mg-styles 15 风格、2 个 DSH 插件实测中提炼而成。

- 代号后缀：`Mo`
- `video-code` · `Mo` · SKILL.md 375 行 / 11,566 字符
- 核心是三句血换来的规矩：画面在动≠内容在动、指标好看≠画面好看、调参解决不了相机在动
- `references/风格库/` 与 `_src-DrawAI-14风格/` 是外部风格包备份，方法论主体在 SKILL.md 与 `references/` 顶层
