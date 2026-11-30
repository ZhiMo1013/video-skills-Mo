# 本机适配说明（Windows / DeepSeek Harness）

这份 skill 从 GitHub `HeyChengC/vibe-knowledge-film`（958★）装来，改了三处才能在本机跑。
原仓库的说明一律以 macOS/Linux 为准，本机请照这份来。

## 一、已改的三处

1. **`engine/render.py:44`**：`p.chromium.launch(channel="chrome", ...)` → `channel="msedge"`。
   本机没有装 Chrome（`C:\Program Files\Google\Chrome\...` 不存在，注册表 App Paths 也没有），
   playwright 实测 `channel="chrome"` 报 `Chromium distribution 'chrome' is not found`，
   而 `channel="msedge"` 正常（Edge 156.0.4314.58）。

2. **`engine/fonts/` 8 个字体换成本机字体**。原 `get_fonts.py` 从
   `raw.githubusercontent.com/google/fonts` 下载，本机该域名和 `cdn.jsdelivr.net` 全部
   被断连（`WinError 10054` / `curl: (35) Recv failure`），一个都下不到。
   已用 Python `fontTools` 从 `C:\Windows\Fonts` 转换/拷贝，文件名保持不变，
   `engine/index.html` 的 `@font-face` 不用改：

   | 原字体 | 本机替代 | 来源 |
   | --- | --- | --- |
   | NotoSerifSC-VF.ttf | 宋体 SimSun | `simsun.ttc` 第 0 个，TTCollection 拆出 |
   | NotoSansSC-VF.ttf | 微软雅黑 | `msyh.ttc` 第 0 个，TTCollection 拆出 |
   | CormorantGaramond.ttf / -Italic | Garamond | `gara.ttf` / `garait.ttf` |
   | Lora.ttf / -Italic | Constantia | `constan.ttf` / `constani.ttf` |
   | JetBrainsMono.ttf | Consolas | `consola.ttf` |
   | CourierPrime-Regular.ttf | Courier New | `cour.ttf` |

   注意：替代字体**不是可变字重**（variable font），原来 `font-weight:200 900` 的
   连续字重会退化成系统合成加粗。想要原版字重就把 `get_fonts.py` 里的字体手动下载
   放进 `engine/fonts/`（需要能访问 raw.githubusercontent 的网络环境）。

3. **不需要改**：`new_film.py`、`audio.py`、`vk.js`、`vk-kit.js` 全部原样可用。

## 二、本机环境事实

- Python：`C:\Users\ZhiMo\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe`（3.12.14）
  已装 playwright / numpy / scipy / Pillow / fontTools。
  系统 PATH 里的 `python`（3.13.9）**没有**这些包，不要用它跑引擎。
- 浏览器：只有 Edge（`C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe`）。
  playwright 自带的 chromium 缓存在 `%LOCALAPPDATA%\ms-playwright\chromium-1208\`，也能用
  （`executable_path` 指过去即可），但没必要，Edge 就行。
- ffmpeg / ffprobe：Winget Gyan 9.0.2 full build，已在 PATH。
- node：v24.21.0。
- 本机没有 git。

## 三、验证过的完整链路

在本机跑通过一遍 `examples/kit_gallery`（C 夜曲）和 `examples/pigeon_B`（B 寓言）：

```
python <skill>\scripts\new_film.py <工程> --world C
python <skill>\engine\render.py <工程> --sheet 4        # 拼图，几秒出
python <skill>\engine\render.py <工程> --clip 0 2 head  # 只渲 2 秒
python <skill>\engine\render.py <工程> --events         # 导出音效事件表
python <skill>\engine\audio.py  <工程>                  # 合成音轨 + 合片
```

产物实测：`head.mp4` = h264 / 1920×1080 / yuv420p / 30fps / 60 帧 / 2.000s；
`final.mp4` = 同上视频流 + AAC 48kHz 立体声。

**一个坑**：`audio.py` 合片时读的是 `renders/raw.mp4`（全片），
如果只渲了 `--clip`，要先把它复制成 `raw.mp4` 再跑 `audio.py`，否则报
`Error opening input file ...\renders\raw.mp4`。正常流程（先跑全片渲染再加音）不会遇到。

## 四、怎么用

DSH 已经识别到这个技能（技能目录里显示为 `vibe-knowledge-film`）。
下次说「做一条 vibe 知识大赏的视频」「用代码做一条没旁白的知识短片」就会触发。

工程目录建到 `创作工作区\` 下，不要建在 skill 目录里。
