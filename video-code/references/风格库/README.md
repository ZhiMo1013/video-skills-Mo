# 风格库（外部开源风格包）

这两份都是**别人的提示词风格包**，用来给 `video-code` 的 `render(t)` 引擎当「设计说明书」看。
每个文件讲的是「这个风格长什么样、用什么材质、怎么动」，**不是代码**。

## lemo-opuscar-99（`lemomo-ai/lemo-opuscar`，2.3 万★）

- 来源：https://github.com/lemomo-ai/lemo-opuscar
- 上游许可：**NOASSERTION**（仓库未声明标准许可证）
- 本目录只收了 **101 个 STYLE.md**（风格说明书），**没有收 DEMO.md 和 demo/ 代码**
- 上游每个风格 = `STYLE.md`（提示词）+ `DEMO.md`（参考实现说明）+ `demo/`（可跑的 React 代码）
- **只下载到 101/200 个文件**（GitHub API 未登录限额 60 次/小时，跑两轮都 403 限流）
- 拿全的办法：`git clone` 或 `codeload.github.com/.../tar.gz`（本机 codeload 直连可用，约 6.4MB tarball）

## mg-styles-15（`Vincentwei1021/mg-styles-15`，4207★）

- 来源：https://github.com/Vincentwei1021/mg-styles-15
- 上游许可：**MIT**
- 本目录收了 15 个 prompt（`01-flat-vector.md` … `22-hud.md`），每份 7–8KB
- 上游完整仓库 569MB（含 demos 视频与素材），**只收了 prompts 目录**

## 怎么用

1. **别整份抄**。这些文件是「风格说明」，读它理解视觉语言（配色/材质/运动规律），然后用 `motion.js` 写出来。
2. **配 `references/styles/` 一起看** —— 那里 45 份是我自己整理的风格规则，讲的是「用我们的引擎怎么实现」。这两份讲的是「它应该长什么样」。
3. **版权边界**：这些是别人的设计语言描述。风格本身不受版权保护，但**具体作品的构图/角色/品牌不能复用**。

## 和 DrawAI 14 风格的关系

三个来源有重叠（flat-vector / line-art / isometric / cel-boil / bauhaus / synthwave / pixel / hud 都在），但**写法不同**：

| 来源 | 写法 | 适合 |
|---|---|---|
| `references/styles/`（45 份） | 我们引擎的实现规则 | 直接照着写 `render(t)` |
| `风格库/mg-styles-15/` | 上游 prompt 原文 | 看别人怎么描述风格 |
| `风格库/lemo-opuscar-99/` | 更细的「本质/材质/运动」三段式 | 深挖某个风格的视觉语言 |
| `_src-DrawAI-14风格/` | DrawAI 的施工包 + 完整创作提示词样例 | 看一条完整片子的提示词长什么样 |
