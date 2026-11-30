# video-skills · `Mo`

一套本地视频制作技能库：写提示词、剪片、代码动画。

三个 skill，各管一段，边界清晰：

| skill | 什么时候用 | 里面有什么 |
|---|---|---|
| **`video-prompt`** | 写提示词、做分镜、用 Seedance / 即梦 / updream 出片 | 六段式镜头组、参考图锚定九条、参考权威四律、表演五层描写法、台词与声音通道、密度预算、分镜调度（建立推进转）、六平台实测对比与成本表、MJ 出图五段论、角色四宫格、七类失败修复 |
| **`video-cut`** | 剪片子、做 MAD / 手书、落剪映工程、配乐调色、发布 | 26 条 MAD 实测基线、四种「情绪渐起」曲线、四条手书形式谱系、切点密度设计、ASS 字幕标定、剪映明文草稿全通路、代码动画工具三选一实测、响度标准化、四平台发布规格 |
| **`video-code`** | 没有素材、要纯代码画出画面 | `render(t)` 纯时间函数、两套引擎、45+43 种视觉风格、合成配乐与音效库、40 个零依赖体检脚本、确定性渲染与九项技术验收、长片分段渲染 |

## 为什么叫 `Mo`

`Mo` 是这套技能的代号，取「墨」的拼音。

**这三份不是从上游复制来的，是提炼的。** 来源包括：

- 40+ 条 B 站视频逐帧拆解
- 7 个开源仓库
- 1 份 45.8MB PDF 实战教程
- 1 份开源 HTML 手册
- 1 个项目的 74 版成片迭代

**每一条的具体出处、许可、用了哪一部分，全部写在 [`SOURCES.md`](SOURCES.md)。**

正文里凡是标了「**实测**」「**血案**」「**原话**」的，都是本机真跑过、逐帧量过或直接抄录的原句。没标的才是转述。

## 目录

```
video-prompt/
  SKILL.md
  references/                 方法论 + _src-* 原文备份
video-cut/
  SKILL.md
  references/                 方法论 + 原始量测数据
video-code/
  SKILL.md
  references/                 方法论 + styles/ + 风格库/
  assets/                     模板 + 音效
  scripts/                    渲染器 / 配乐引擎 / 体检脚本
  fonts/                      CJK woff2 分片 + Latin
```

## 安装

```bash
git clone https://github.com/ZhiMo1013/video-skills-Mo.git
```

把 `video-prompt` / `video-cut` / `video-code` 三个目录拷进你的 `~/.dsh/skills/`（或任何 agent 的 skills 目录）。

**`video-code` 需要额外一步**：

```bash
cd video-code/scripts && npm install
```

因为渲染器依赖 Playwright（逐帧截图）和 tone（配乐合成），这两个不走包管理的话跑不起来。

## 许可

- `SKILL.md` 与 `references/` 下的方法论正文：**CC BY-NC-SA 4.0** —— 可以改、可以教，不许卖。
- `scripts/` 下的渲染器与配乐引擎：**MIT**（上游原样），这部分不能改许可，MIT 不可撤回。
- `fonts/`：**SIL OFL 1.1**。
- `references/_src-*` 与 `references/风格库/` 是上游原文备份，各归其原作者，详见各文件头部的来源说明。

---

纸墨 · ZhiMo　　`Mo`
