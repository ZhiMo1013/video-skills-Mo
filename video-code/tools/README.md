# tools/ · 41 个体检脚本（从 `vibe-knowledge-video-skill` / LuZhong-Li 44★ 搬来）

零第三方依赖，只要 Node 18+、本机 Edge/Chrome、`ffmpeg`/`ffprobe` 在 PATH。

## 两类脚本：独立能跑 / 需要量测钩子

### A. 独立能跑（对任意文件，可直接用）

| 脚本 | 用法 | 查什么 |
|---|---|---|
| `noise-floor.mjs` | `node noise-floor.mjs <音频文件>` | 分频段噪底：安静段 P10 / 帧中位 / 密集段 P90 有没有底噪漏出来 |
| `pixel-probe.mjs` | `node pixel-probe.mjs <图片>` | 直接量像素颜色，不看 DOM 声明 |
| `imgscan.mjs` | `node imgscan.mjs <图片>` | 扫描一张图里的色块/文字区域 |
| `levels.mjs` | `node levels.mjs <图片或视频帧>` | 直方图与色阶 |
| `ink-bands.mjs` | `node ink-bands.mjs <图片>` | 墨色纵向分布（判断版式重心） |
| `measure-motion.mjs` | `node measure-motion.mjs <视频>` | 逐段运动量，找「空拍」 |
| `audio-render.mjs` | `node audio-render.mjs --html <x.html> …` | 从页面 WebAudio 离线渲音轨 |
| `cdp.mjs` / `serve.mjs` | 库 / 静态服务器 | 其余脚本的公共底座 |

### B. 需要「量测钩子」（05 的页面契约）

这批脚本靠页面暴露的一组全局函数读状态，**motion-showreel 的页面契约里没有这些**，所以直接拿去跑会报
`SyntaxError: "undefined" is not valid JSON`（`JSON.parse(undefined)`）。它们要求页面提供：

```js
window.__seek(t)         // 把画面定位到 t
window.__state()         // { total, screen, … }
window.__canvas          // 主 canvas
window.__screens()       // 分屏表
window.__pieces()        // 文字分片
window.__items()         // 图形件
window.__light()         // 光源关键帧
window.__narrative()     // 时序/光影声明
window.__structStarts()  // 版式结构起点
window.__audioEvents()   // 音效事件表
```

并且文字元素要带 `class="piece"`，结构元素带 `data-lv` / `data-screen` / `data-lf` 三个量测属性。

**两种用法：**

1. **用 05 的模板开工**（`vibe-skill/05-LuZhong-Li-star44/templates/shot-template.html`，它已经把上面这套写好了）——这时 B 类脚本全部可用，是最省事的路。
2. **用 motion-showreel 的 `render(t)` 引擎开工**——这时的「体检」改用 `scripts/render.mjs --text-check` 与
   `scripts/inspect.mjs qa/sheet/phone/strip/motion`，A 类脚本照常可用；B 类只在你愿意给页面补上上面那组钩子时才有意义。

> 一句话：**`render.mjs --text-check` + `inspect.mjs qa` 是这套融合引擎的官方体检；`tools/` 的 B 类是另一套契约的体检，别混用。**

## 换项目时要改的常量

这几个脚本里写死了原项目的值，换项目必须替换：

- `coverage.mjs` —— 原稿清单（逐句核对覆盖率的基准）
- `playback-check.mjs` —— 末屏断言与屏号
- `film-check.mjs` —— `STRUCT_FEATURES`（版式签名）
- `serve.mjs` —— 默认入口文件
- `cover-*.mjs` —— 封面版面表

## 常用组合（A 类，任何项目都能跑）

```bash
# 成片出来之后
node tools/noise-floor.mjs   out/audio.wav        # 噪底
node tools/measure-motion.mjs out/final.mp4       # 每段运动量，找空拍
node tools/levels.mjs        qa/stills/t_003.00.png

# 静帧阶段
node tools/pixel-probe.mjs   qa/stills/t_003.00.png   # 量真实颜色（不看代码里的色值）
node tools/ink-bands.mjs     qa/stills/t_003.00.png   # 版式重心
```
