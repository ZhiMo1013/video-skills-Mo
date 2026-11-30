# 来源清单（SOURCES）

本仓库的每一份内容都能追溯到具体出处。**首页只写概述，详细来源全部在这里。**

分四类：① 视频（逐帧拆解）② 开源仓库  ③ 文档 / 手册  ④ 自有项目。

---

## 一、视频（B 站，逐帧拆解）

### 1.1 参考片（形态与节奏基线）

| BV | 标题 | UP 主 | 时长 | 用了什么 |
|---|---|---|---|---|
| `BV12DHQ61EhT` | 银牌的眼泪 | 比特新语 | 161.0s | 跨媒介纪录片式：4:3 画幅 + 桌面录屏 + 聊天界面；运动极低靠信息密度撑时长 |
| `BV1Fbpt6qEPq` | 光遗传学 | 比特新语 | 161.0s | 显微视野 + 神经元网络；环绕注释的组织方式 |
| `BV1WkJk6VEqA` | 剃刀 | 比特新语 | 159.0s | 状态条 + 时间码 + 环绕标签 + 大数字的五层结构；概率树的画法 |
| `BV1Trx76bEVX` | 学鸟 | 比特新语 | 161.5s | 手稿 + 风线 + 图解式对比的叙事节奏 |
| `BV1u1p56EEDW` | 熵增 | 比特新语 | 171.0s | 密度曲线基准 |
| `BV1zVpJ6yEk6` | 两个一模一样的地方之间是不会起风的 | 比特新语 | 162.0s | 密度曲线基准 |
| `BV14dnL6kEav` | 脑内擂台 | 比特新语 | 131.0s | 密度曲线基准 |
| `BV1NDnR6JEAX` | 那一秒宇宙只排一次 | 比特新语 | 157.5s | 密度曲线基准 |
| `BV1nZxJ6xESS` | 终成眷属的算法 | 比特新语 | 161.0s | 密度曲线基准 |
| `BV1mAn168EXL` | （长片基准） | 比特新语 | 341.3s | 长片密度对比 |

**产出**：`video-code/references/参考片拆解-比特新语10条.md`
量测口径：`ffmpeg fps=12,scale=320x180,format=gray` → numpy 算帧差/亮区/网格占用。
**全部数字是本机实测，可复算。**

### 1.2 提示词方法论

| BV | 标题 | UP 主 | 时长 | 用了什么 |
|---|---|---|---|---|
| `BV1qcNo6qE6V` | （提示词公式课） | 学习标兵马克程 | 1360s | 黄金提示词公式：摄像部门 + 技术部门 + 声音 + 约束 + 多镜头时序 |
| `BV1K5ak61ERk` | （鸣潮 AI 二创全流程） | 评荐als | — | 换发型对话式编辑的原文写法 |
| `BV1WbMn6pEmB` | （豆包 + 即梦 + 剪映） | — | — | 四段式模板原文 |
| `BV1ZDtN6DEa2` | 9 分钟告诉你 AI 生视频到底是怎么回事 | Ksr桑 | 581s | 黑话翻译：平台=餐厅 / 大模型=食材 / Agent=厨师 / Skill=菜谱 |
| `BV1uGYE6XEB4` | 0 基础，教你如何做出电影级 AI 视频 | Ksr桑 | 814s | 参考图规格、五段式、四宫格 QUALITY/AVOID |
| `BV1hgdgBQECs` | （updream 平台实操） | 高坂大芥末 | 225s | updream 界面全部参数行、审核规则 |
| `BV1yMH76jECP` | 用 seedance 2.5 做 AI 短片 | 阿进的 studio | 450s | seedance 2.5 的六步工作流、资产挂法 |
| `BV1aY9YB7Eot` | （updream 三天做出异环二创） | 折腾5号 | 1814s | 23 步工作流、C 改 V 多抽 |
| `BV19K8F6PEzN` | MiniMax H3 百科全书 | 黎黎原上咩 | 2313s | H3 的 4 种输入、量化档位、帧数对齐公式 |
| `BV1qJ7C6cEfS` | （图片资产工作流） | Mx-Shell | 1545s | 资产库=画布节点、图间引用、返工率 |
| `BV1e1RLBuErN` | （踩坑清单） | — | 300s | 六个烧死字幕卡 |
| `BV1Tnum6qEB5` | AI 演技喂饭级教程 | Foyege 弗曳哥 | 442s | 八维表演公式、AU/FACS、Emotional Arc |
| `BV1j8aS6UEty` | Opus 5.5 提示词直出视频 | 来真的 | 2207s | 九层技术栈、九条提示词技巧、修改纪律 |
| `BV1Gv7V6BEjL` | 如何做出属于自己的 Skill | 大梁Max | 730s | 五句填空公式、迭代闭环「把新的修改更新到 skill」 |
| `BV16vnH6nEQM` | 炮轰 AI 科普乱象 | 喵车王 CartLord | 348s | 反讽形态的五步结构、硬错的找法 |
| `BV18cxc6QEes` | （色彩构成） | 虚拟惯量 | 244s | 四把尺子：明度/纯度/面积/平衡；7:2:1；五套色卡 |

### 1.3 KSR 体系（4 条，UP 主 Ksr桑）

| BV | 标题 | 时长 | 用了什么 |
|---|---|---|---|
| `BV12oWi6VEzP` | 新人入坑必看！原来 AI 视频还能这样做？ | 1640s | 「建立推进转」的分镜调度法 |
| `BV1KByZzBEHx` | 怒烧 10 万实测！大佬们到底在用什么 AI 工具？ | 1069s | 六个画布平台实测对比与成本表 |
| `BV1D91HzyEF3` | 0 基础，教你「弯道超车」做出电影感 AI 视频 | 798s | 参考权威四律的 A/B 轮实测 |
| `BV1JT1tz3Ewq` | 代码动画及自动剪辑实测横评 | 592s | HyperFrames / video-shotcraft / ffmpeg-skill 三选一横评 |

**产出**：`video-prompt/references/_src-四个KSR视频完整转录.md`（87KB 全文转录）

### 1.4 手书 / MAD 形态

| BV | 标题 | UP 主 | 时长 | 用了什么 |
|---|---|---|---|---|
| `BV1FQWA6BEWo` | 蜘蛛侠乙女｜我向蜘蛛侠举报了一个互联网跟踪狂 | Krain__ | 182s | 界面叙事：4:3 + macOS 桌面 + iMessage |
| `BV1phySz3Etq` | 她留短发淡的妆~ | wink_ink | 14s | 图形字卡：白底线稿 + 巨大粗黑字块 |
| `BV1T81tzxEtz` | 千早爱妹好暧昧！ | 真真夜夜 | 305s | Live2D 演绎：立绘 + 真实场景 + 摄像机运动 |
| `BV1UN14zXEqR` | 小波奇你又在熬夜刷手机哦 | 末时亦 | 61s | 描改手书：照原 PV 逐格描改 |

**产出**：`video-cut/references/05-手书形式谱系.md`

### 1.5 插件 / 工具实测

| BV | 标题 | UP 主 | 时长 | 用了什么 |
|---|---|---|---|---|
| `BV19Rn26CExe` | 大肥鱼全自动剪辑时代的来临！【dsh 插件 EAC design world】 | Nefert-zx | 61s | EAC 插件的能力边界与安装方式 |
| `BV1cwyhzEE55` | 如何轻松让大肥鱼制作堪比 opus5.5 的视频？ | fourzkw | 178s | DrawAI 插件：14 种整片风格、装环境提示词、通用制作模板 |

**产出**：`video-code/references/插件实测-EAC与DrawAI.md`

### 1.6 竖屏形态

| BV | 标题 | UP 主 | 时长 | 用了什么 |
|---|---|---|---|---|
| （抖音）`7707239108699049231` | 我用 Ai 复刻了这个爆火视频 | 守拙 Shouzhuo | 68.4s | 竖屏是重排不是缩放；「有人出题」开局；把制作过程做成一段 |

**产出**：`video-code/references/参考片-抖音竖屏复刻.md`

---

## 二、开源仓库

| 仓库 | 作者 | ★ | 许可 | 用了什么 | 本仓库位置 |
|---|---|---|---|---|---|
| [garden-skills · motion-showreel](https://github.com/ConardLi/garden-skills) | ConardLi | — | **MIT** | `render.mjs` / `audio.mjs` / `inspect.mjs` / `scripts/lib/*` / `motion.js` / `preview.js` —— **逐字节原样** | `video-code/scripts/`、`video-code/assets/starter/` |
| [lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | lemomo-ai | 22,975 | NOASSERTION | 101 个风格的 STYLE.md（风格视觉语言描述） | `video-code/references/风格库/lemo-opuscar-99/` |
| [mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15) | Vincentwei1021 | 4,207 | **MIT** | 15 个 motion design 风格的 prompt | `video-code/references/风格库/mg-styles-15/` |
| [vibe-knowledge-film](https://github.com/HeyChengC/vibe-knowledge-film) | HeyChengC | 958 | **MIT** | 内容设计思路（找形象 / 分镜表 / 逐句演出来） | `video-code/references/content-design-vk.md` |
| [vibe-knowledge-video-skill](https://github.com/LuZhong-Li/vibe-knowledge-video-skill) | LuZhong-Li | 44 | **MIT** | 体检脚本思路（越界 / 碰撞 / 可读性）→ 40 个零依赖脚本 | `video-code/tools/` |
| [vibe-knowledge-video](https://github.com/xiazhuo123456789/vibe-knowledge-video) | xiazhuo | 159 | **MIT** | 节拍网格与六维质量门 | `video-cut/references/01-MAD基线表.md` |
| stickman-video-director / reelmimic | kaomei / edenfunf | 9,189 / 2,000 | **MIT** | 仅作方法论参考，未取代码 | — |

**MIT 代码约 239 KB，逐文件对应关系见 [`LICENSE-MIT.txt`](LICENSE-MIT.txt)。**

---

## 三、文档 / 手册

| 来源 | 形式 | 作者 | 用了什么 |
|---|---|---|---|
| Seedance 2.5 实战教程 | PDF 45.8MB | — | 平台参数、执行模型、常见错误 |
| 提示词导演手册 | 开源 HTML 16,779 字 / 13 章 | @益生菌洗手液 | 六段式结构、镜头组写法 |
| AI 电影镜头提示词万能手册 | Markdown 102.5KB | — | 镜头语言、景别、运镜的完整词表 |
| KSR 六件套 | 6 个 skill 包 | Ksr桑 | ksrsdv7（字面执行模型 / V8 五段式）、ksrmj（MJ 五段论）、ksr-director-plus（35 条镜头原则） |
| Agent 冷启动手册 / 验收单 | Markdown 15.2KB | — | Agent 工作流与验收清单 |
| mj P 值 | 文本 | — | MJ 参数 `--p` 的两个风格码 |
| 四宫格无脑转绘 / 场景优化 / 完整示例 | 文本 | — | 角色四宫格、场景提示词模板 |

**上游原文备份在 `video-prompt/references/_src-*`，逐字节保留以便追溯，未作改写。**

---

## 四、自有项目

### 4.1 一个观点短片项目（内部项目，未公开）

- 134.57 秒 / 1920×1080 / 30fps / 4037 帧
- 74 版迭代

**产出**：`video-code/references/迭代日志-实测数据.md`

**这份日志里有全部量测口径与实测数据**：最静 1 秒滚动中位、活动量中位、切点密度、爆发帧占比、空间占用格子、闪白次数、字幕带帧差。

三条血换来的规矩也来自这里：

1. **画面在动 ≠ 内容在动**（加全屏粒子/漂移≠有运动，运动只能来自画面里的内容）
2. **指标好看 ≠ 画面好看**（曾把着墨率从 2.9% 提到 11.6%，被直接否）
3. **调参解决不了「相机在动」**（±22% 段内缩放、±1.1% 漂移、切点冲击三层叠加，只能全删）

### 4.2 内容线方法论

- `video-code/references/选题与六段骨架.md` —— 选题标准 / 六段骨架 / 八步流程 / 24 条坑
- `video-code/assets/starter-content/` —— 七个 `scene.*` 工程模板（台标已占位化）

### 4.3 MAD 项目

- `video-cut/references/01-MAD基线表.md` —— 26 条 B 站 MAD 实测基线
- `video-cut/references/_src-灯祥MAD节奏数据.md` —— 切点密度与镜头时长分布原始数据
- 上游 `vibe-skill` 源码归档在 `_历史归档/`（不在本仓库）

---

## 五、字体

| 字体 | 许可 | 来源 |
|---|---|---|
| Noto Serif SC Variable | **SIL OFL 1.1** | `@fontsource-variable/noto-serif-sc`，101 个 unicode-range 分片 |
| Noto Sans SC Variable | **SIL OFL 1.1** | `@fontsource-variable/noto-sans-sc`，101 个 unicode-range 分片 |
| Cormorant Garamond / Lora / JetBrains Mono / Courier Prime | SIL OFL 1.1 | `@fontsource-variable/*` 对应包 |

OFL 要求：可自由使用与分发，**不得单独售卖字体文件本身**，保留原许可声明（见 `video-code/fonts/OFL.txt`）。

---

## 六、本仓库没有的东西

**样例 BGM、封面缩略图、引用原声都没有随仓库分发** —— 它们是第三方版权内容，只用于本地演示。

`video-code/assets/starter-content/ref/README.md` 说明怎么放自己的。

---

**最后一句话**：上面每一条都能点开原视频或原仓库核对。如果发现有出处标错或遗漏，欢迎开 issue。
