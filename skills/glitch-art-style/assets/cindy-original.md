# cindy.cn 原站样式摘录（2026-12-18 抓取）

从 https://cindy.cn/ 的 Next.js CSS 中摘出的原始变量和故障关键帧，用来对照「故障艺术风」的来源。完整原站样式不要照抄，只借这一套 token 和故障效果的做法。

## 变量（原站 `:root`）

```css
--red:#f43d3f; --red-deep:#cf2b30;
--ink:#0f0e15; --ink-2:#16151e; --ink-3:#201f2a;
--cream:#f3ede2; --cream-2:#eae2d2; --paper:#faf6ee;
--blue:#a9c6e8;                      /* 色散里的冷色层，本页用字面量 #a9c6e8 */
--fg-ink:#f3ede2; --muted-ink:#918f9e;
--fg-cream:#14131b; --muted-cream:#5d5b66;
--line-ink:#f3ede224; --line-cream:#14131b29;
--display: Anton（窄体大字）; --cjk-heavy: PingFang SC / Microsoft YaHei / Noto Sans SC
```

本页参考实现用 `DIN Condensed, Avenir Next Condensed, Impact, Arial Narrow` 代替 Anton（macOS 自带，不加载字体文件）。

## 标题的周期性 glitch（每 7 秒一次，0.3 秒）

```css
.glitch{animation:7s step-end infinite glitchJitter;display:inline-block;position:relative}
.glitch:before,.glitch:after{content:attr(data-text);opacity:0;pointer-events:none;position:absolute;inset:0}
.glitch:before{color:var(--blue);animation:7s step-end infinite glitchLayerA}
.glitch:after{color:var(--red);animation:7s step-end infinite glitchLayerB}
@keyframes glitchJitter{0%,91%,95.5%,to{transform:none}92%{transform:translate(-3px,1px)}93.5%{transform:translate(3px,-1px)}94.5%{transform:translate(-1px,2px)}}
@keyframes glitchLayerA{0%,91%,95.5%,to{opacity:0}92%{opacity:.75;clip-path:inset(8% 0 58%);transform:translate(-7px,2px)}93.5%{opacity:.75;clip-path:inset(52% 0 12%);transform:translate(5px,-2px)}94.5%{opacity:.6;clip-path:inset(30% 0 34%);transform:translate(-4px)}}
@keyframes glitchLayerB{0%,91%,95.5%,to{opacity:0}92%{opacity:.75;clip-path:inset(58% 0 8%);transform:translate(6px,-2px)}93.5%{opacity:.75;clip-path:inset(10% 0 60%);transform:translate(-5px,2px)}94.5%{opacity:.6;clip-path:inset(40% 0 22%);transform:translate(4px,1px)}}
```

本页参考实现改名 `gJ` / `gA` / `gB`。与原站对照：

- `gJ` = `glitchJitter`，数值一致；`gA` = `glitchLayerA`，关键帧数值一致。
- 颜色对调：原站 `:before` 是蓝 `var(--blue)`、`:after` 是红 `var(--red)`；本页 `.logo::before` 用红、`.logo::after` 用 `#a9c6e8`（冷色层写成字面量，没定义 `--blue` 变量）。
- 加了 2.4s 延迟：原站三条 animation 都没有 delay（`7s step-end infinite`），本页是 `7s step-end 2.4s infinite`。
- `gB` 不只是「略有调整」：时间点改成 91.5/92.5/94/95/96%，透明度和 `clip-path` 的 inset 值、位移也都与 `glitchLayerB` 不同（原站 91/92/93.5/94.5/95.5%）。
- 作用对象不同：原站是任意 `.glitch` 元素，本页只挂在首屏 `.logo` 上。

变量沿用关系：本页 `:root` 改名沿用 `--red-d`（原 `--red-deep`）、`--ink2` / `--ink3`（原 `--ink-2` / `--ink-3`）、`--fgi`（原 `--fg-ink`）、`--fgc`（原 `--fg-cream`）、`--mc`（原 `--muted-cream`）、`--li`（原 `--line-ink`）、`--lc`（原 `--line-cream`）；`--mi` 值改为 `#9a98a6`（原 `--muted-ink` 是 `#918f9e`）；`--cream-2` 没有用到；`--blue` 未定义成变量（冷色层直接用 `#a9c6e8`）。

## 点击头像的故障（0.7 秒，JS 加 `.glitching` 类）

```css
.chara-stage{cursor:pointer;outline:none;animation:7.5s ease-in-out infinite charaFloat;position:relative}
.chara-stage:focus-visible{outline:2px solid var(--red);outline-offset:4px}
.chara-stage.glitching .chara-img{animation:.7s step-end both charaSwapGlitch}
.chara-stage.glitching:after{content:"";z-index:3;pointer-events:none;mix-blend-mode:screen;background:repeating-linear-gradient(0deg,#f43d3f38 0 2px,#0000 2px 6px),repeating-linear-gradient(90deg,#a9c6e81a 0 1px,#0000 1px 7px);animation:.7s steps(9,end) both glitchNoise;position:absolute;inset:0}
@keyframes glitchNoise{0%{opacity:0;transform:none}12%{opacity:1;transform:translateY(-6px)}30%{opacity:.35;transform:translateY(8px)}46%{opacity:1;transform:translateY(-3px)scaleY(1.04)}64%{opacity:.5;transform:translateY(5px)}82%{opacity:.9;transform:none}to{opacity:0;transform:none}}
@keyframes charaSwapGlitch{0%{filter:none;clip-path:none;transform:none}
  8%{clip-path:inset(4% 0 62%);filter:hue-rotate(-60deg) saturate(2.2);transform:translate(-9px,3px)}
  16%{clip-path:inset(55% 0 10%);filter:hue-rotate(35deg) contrast(1.6);transform:translate(7px,-2px)}
  24%{clip-path:inset(28% 0 33%);filter:invert(.85) hue-rotate(140deg);transform:translate(-4px,6px)}
  32%{clip-path:none;filter:saturate(.2) brightness(1.7);transform:translate(10px,-5px)}
  40%{clip-path:inset(12% 0 44%);filter:hue-rotate(-120deg) saturate(3);transform:translate(-12px)}
  48%{clip-path:inset(66% 0 4%);filter:invert() hue-rotate(180deg);transform:translate(5px,4px)}
  56%{clip-path:none;filter:contrast(2.2) brightness(.7);transform:translate(-6px,-7px)}
  66%{clip-path:inset(20% 0 52%);filter:hue-rotate(90deg) saturate(1.8);transform:translate(8px,2px)}
  76%{clip-path:inset(46% 0 18%);filter:brightness(1.4);transform:translate(-3px,1px)}
  86%{clip-path:none;filter:hue-rotate(-20deg);transform:translate(2px,-1px)}
  to{clip-path:none;filter:none;transform:none}}
```

本页参考实现里改名 `glitchFx`、`glitchNoise`，逐值一致；`.chara-stage:focus-visible` 换成 `tabIndex` + Enter/Space。

## 扫描线

```css
.chara-scanline{opacity:0;pointer-events:none;background:linear-gradient(90deg,#0000,#f43d3fd9,#a9c6e880,#0000);height:2px;animation:6s linear infinite scanSweep;position:absolute;top:8%;left:8%;right:8%}
@keyframes scanSweep{0%{opacity:0;top:8%}5%{opacity:.9}42%{opacity:.8;top:84%}48%{opacity:0;top:86%}to{opacity:0;top:86%}}
```

本页参考实现用 `.term::after` 的 `scan` 做同样的扫光，但几何不同：原站是 2px 高、左右各留 8%、靠 `top` 从 8% 走到 84% 的细线（`6s linear infinite`，无延迟）；本页是 46px 高的红渐变带，靠 `translateY(0 → 230px → 240px)` 扫过终端窗，`6s linear 2.2s infinite`。
