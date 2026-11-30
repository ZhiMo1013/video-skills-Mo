# `ref/` — 这个工程需要的引用素材

`starter-content` 的 `index.html` 会在开场（0–14s）与 03 段（74–94s）用到这些文件。

## 需要放什么

```
ref/
├─ covers/
│   ├─ BV16SHe6pEDJ.jpg   ← 开场封面卡 + 03 段收据卡
│   ├─ BV16LaV6HEJA.jpg
│   ├─ BV1fnp269E5P.jpg
│   └─ BV1v2Hx6pEeV.jpg
├─ voice/
│   ├─ quote_main.wav     ← 0.10s 那句原声（3.70s）
│   ├─ quote_formula.wav  ← b(28) 那句原声（2.85s）
│   └─ quote_self.wav
└─ bgm.m4a                ← 配乐（112.35 BPM）
```

## 为什么 skill 里不带你

**全部是版权素材**：
- 4 张封面是**邵艾伦Clips 的 B站封面**（引用可以，分发不行）
- 3 段 `voice/*.wav` 是**他本人的原声**
- `bgm.m4a` 是你给我的曲子

所以它们放在 `创作工作区\_参考资料\内容片-引用素材\`，用的时候手工拷进来。

## 不放会怎样

**不会崩，但会缺东西**：
- `IMG[k] = null` → 封面卡与收据卡**只显示文字**，没有缩略图（代码里有 `if (img)` 兜底）
- `audio.mjs build` 会报找不到 `bgm.m4a` → 没有配乐
- 原声缺失 → 开场没有「他说这话的时候」那句话

**只渲画面验证版式**时完全可以不放，只是 t=0–14s 与 74–94s 会显得空。

## 换成你自己的素材

改 `timeline.js` 的 `SOURCES` 与 `VOICE` 两处：

```js
export const SOURCES = {
  main: { bv: 'BV...', up: 'xxx', date: '2026-10-03',
          title: '...', cover: 'ref/covers/xxx.jpg' },
  ...
};
export const VOICE = [
  { t: 0.10,  src: 'ref/voice/xxx.wav', gain: 0.78, dur: 3.70, duck: 0.55 },
];
```

`cover` 与 `src` 都是**相对工程根目录**的路径。
