# 两个 DSH 视频插件实测（EAC design world / DrawAI）

> 来源：`BV19Rn26CExe`（Nefert-zx，61s，19.8 万播）+ `BV1cwyhzEE55`（fourzkw，178s，2.15 万播）
> 讲的是「让大肥鱼自己剪片子」的两条路。**两者都是 DSH 插件，不是 skill。**
> 核对日期：2026-11-30。

## 一、EAC design world（`Ebony-Vinyl/EAC-design-world`）

**定位**：DeepSeek Harness 官方生态的**本地视频制作插件** —— 多轨剪辑 + 设计体系 + 原生右侧画布 + 真实文件导出。
**版本**：视频录制时是 0.1 版（作者说「目前最新为 0.4」），仓库 423★ / AGPL-3.0 / JavaScript / 278.9MB。
**本机前置条件全满足**：node v24.21.0、npm 11.19.0、ffmpeg/ffprobe 9.0.2、Edge 156 可被自动发现。

**核心能力**
- 152 套设计体系 + 517 个 OpenDesign 模板 + Shotcraft 150 个镜头
- Edge 网页录制 / Windows 桌面录制
- 多轨时间线
- Pexels / Pixabay / Wikimedia 素材 + Jamendo 配乐
- 参数化调色（曲线 / HSL / 色相曲线 / 蒙版 / LUT，可导 `.cube`）
- `beats` 卡点变速 + 数字运镜
- 导出剪映草稿 / Premiere·达芬奇 FCP7 XML / SRT / LUT
- 本地语音转录 + SRT + ASS 烧录
- Windows SAPI 旁白 + 本地确定性器乐
- H.264 输出 + 技术检查

**独立 MCP 入口**，AI 侧工具：`library_list` / `library_read` / `project_create` / `timeline_update` / `job_submit` / `job_status` / `design_project_create` / `design_artifact_save`（Harness 内带 `eac_` 前缀）。

**安装三种方式**
1. 发布包：`npm ci --omit=dev` → `npm run doctor` → `node scripts/install-harness.mjs`
2. 独立工作台：`npm start` → `http://127.0.0.1:4173`（`EAC_PORT` 可改）
3. 源码：`npm ci && npm run build`

**下载受阻（本机实测，别再试）**
- `github.com` 443 直连不通
- `api.github.com` release asset 端点 HEAD 200 可以，但实际下 20MB 后 `TimeoutError`
- `codeload.github.com` 大 zip 必超时
- **`127.0.0.1:7897` 代理曾可用、现已失效**

## 二、DrawAI（`fourzkw/dsh-drawai`）

**定位**：另一个 DSH 插件，做**代码动画整片**（Remotion + three.js 渲染），有 **14 种整片风格**，每种带「施工包」（配色/造型/动效节奏/引擎要求）+ 样片 + 现成提示词。

**14 种风格（`fourzkw.github.io/dsh-drawai/styles/` 实测）**
| slug | 名字 |
|---|---|
| 01-flat-vector | 扁平矢量·一点成城 |
| 02-line-art | 一笔画·金线 |
| 03-isometric | 等轴 2.5D·浮岛城市 |
| 05-cel-boil | 逐帧手绘·线条沸腾 |
| 06-collage | 拼贴剪贴·撕纸印刷 |
| 07-liquid | 液态流动·棚拍稠液 |
| 08-morph | 一形万象·形变 |
| 09-bauhaus | 几何构成·包豪斯 |
| 10-synthwave | 复古霓虹·合成器浪潮 |
| 12-aurora-glass | 弥散渐变·玻璃拟态 |
| （综艺花字） | 综艺花字 |
| （粗描边贴纸） | 粗描边贴纸科普 |
| 20-pixel | 像素 8-bit·横版卷轴 |
| 22-hud | 赛博 HUD·FUI |
| 23-ink-wash | 水墨写意 |

**装环境（约 260MB + 110MB + 145MB + 40MB）**
- 视频运行时（Remotion + three）约 260MB —— 第 01 步
- 本机已有就直接用，否则约 110MB
- 动效字体与素材库约 145MB —— 第 01 步提前下；漏了会在建工程时补
- 整片风格参考帧约 40MB —— 同上；读某个风格时也会补
- 本机 Chrome / Edge：装好即可，不用另外下

**核心工作流（从页面提示词反推）**
1. `motion_setup status` 看缺什么 → `prepare` 装齐
2. 在工作区**新建独立画布**，加「视频节点」+「指定风格节点」并连接（不要覆盖已有作品）
3. 用 `mg_style` 读风格施工包和必要源码，理解配色/造型/动效节奏/引擎要求
4. 设计分镜 → 建视频工程 → **先做定调画面**
5. 预览覆盖开头/关键动作/高潮/转场/结尾的多个时间点 → 自行修正
6. 渲染完整样片，等任务真的完成，回填到画布上独立的样片节点

**它写进提示词里的三条纪律（可直接搬进我们的 skill）**
- **参考帧只用于理解风格，不照搬上游的故事/构图/角色/镜头顺序/品牌**
- **不要运行上游演示或从中截取参考帧，也不要为此下载演示专用素材**
- **没实听就说没实听**（「仅凭素材名称或频谱不能证明主观听感」）
- **对同一个审美细节，最多两轮有明确目标的调整**；仍不行就保留当前版本并在报告里说明差距；但编译失败/黑帧/缺字这类「阻止正常播放或理解」的问题要继续修

**用户实测反馈（视频作者原话）**
- DrawAI 对**画面、故事内容的排布能力有限**，想要更好效果要**给更丰富和详细的提示词**
- 如果某一步卡很久，**先检查网络环境**，大概率卡在配置环境和下载素材
- 刚装完先让大肥鱼「检查一下环境和素材」再开始制作

## 三、对我们（video-code）的意义

**这两条都是「代码动画」路线的成品化封装**，与 `video-code` 的 `render(t)` 纯函数路线同源。差别：
- 我们：自己写 `index.html` + `render(t)`，用 Playwright 逐帧截图 + ffmpeg 合成，**完全可控、零外部依赖**
- EAC：走时间线剪辑思路，靠 152 套设计体系 + 517 模板，**适合有素材要剪的活儿**
- DrawAI：走 14 种现成整片风格，**适合「不想设计、只想快速出片」的活儿**

**可搬的三样**
1. **「先做定调画面」** —— 和我们「第 5 步 风格帧停车点」是同一件事，但 DrawAI 明确要求「先做定调画面再铺全片」
2. **「最多两轮调整」** 的止损纪律
3. **「不照搬参考作品的构图/品牌/故事」** 的原创边界
