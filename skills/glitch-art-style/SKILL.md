---
name: glitch-art-style
description: 做「故障艺术风」的分享 / 汇报单页 HTML 时使用。参考 cindy.cn 的版式和动效：墨色与米色区块交替、红 #f43d3f、窄体大字、斜向字幕带、空心描边编号、红底评审区、折叠速查，全部动效挂在 html.fx 下，reduced-motion 和打印有兜底，含点击触发的故障效果（切片错位 + 色相跳变 + 扫描线噪点）。用户说「故障艺术风」「故障风」「glitch 风」「cindy.cn 风格」「cindy 风格分享页」「像之前那个 cindy 的分享页」时触发；文案按「背景→难点→做法→反思」的叙事写法，真截图不编数字。
---

# 故障艺术风分享页

一份单页长滚动的 HTML，用来对同事做技术分享。风格来自 cindy.cn：墨色（`#0f0e15`）和米色（`#f3ede2`）区块交替，主色红 `#f43d3f`，窄体大字（DIN Condensed / Anton 类）配等宽小字，动效是 glitch（切片错位、色散、扫描线、色相跳变）。交互和动效都挂在 `html.fx` 下，未开动效时内容完整可读。

**做之前先看两样东西：**
- 骨架模板 `assets/template.html`：样式和脚本已就位，只有占位内容。直接复制它开写。
- 原站样式摘录 `assets/cindy-original.md`：cindy.cn 的变量和故障关键帧原文，对照用。

## 一、开写步骤

1. **确认目录和文件名**。分享页放 `<主题>-<日期>/index.html`，同目录建 `img/`。已有旧版文件不要覆盖，改前先问，或者另起文件名。
2. **复制模板**：`cp <skill 目录>/assets/template.html <目标>/index.html`。模板是自包含单文件（CSS 和 JS 都内联），截图放 `img/` 相对引用。
3. **先列事实清单**。每个数字、每段经历都要有出处（日志、提交、文件、会议记录）。没有的写「还没做好的」，不编。写稿前先看有没有现成的完整版、证据文件可引用。
4. **按下面的章节结构写正文**，文案规则见第四节。
5. **跑验证**（第五节），再交独立核对。

## 二、版式与组件

设计变量（`:root`）：

```
--red:#f43d3f  --red-d:#cf2b30
--ink:#0f0e15  --ink2:#16151e  --ink3:#201f2a
--cream:#f3ede2  --paper:#faf6ee
--fgi:#f3ede2（墨底正文）  --fgc:#14131b（米底正文）
--mi:#9a98a6（墨底次要字）  --mc:#5d5b66（米底次要字）
--li:#f3ede224（墨底细线）  --lc:#14131b29（米底细线）
--disp:"DIN Condensed","Avenir Next Condensed",Impact,"Arial Narrow",sans-serif
--mono:ui-monospace,"SF Mono",Menlo,monospace
--cjk:-apple-system,BlinkMacSystemFont,"PingFang SC","Hiragino Sans GB","Microsoft YaHei",sans-serif
```

页面骨架（顺序基本固定）：

| 块 | 类 | 说明 |
|---|---|---|
| 顶栏 | `header.nav` + `.brand` + `a.l` + `.btn.r` | 固定 58px，`backdrop-filter:blur(10px)` |
| 进度条 | `#prog` | 滚动进度，红色 2px |
| 右竖条 | `.rail` | `writing-mode:vertical-rl`，`mix-blend-mode:difference` |
| 首屏 | `section.hero#top > .w` | 左：`.eb` + `h1.logo` + `.slogan` + `.lead` + `.cta` + `.chips`；右：`.term` 终端示意；底部 `.cue` |
| 首屏数字 | `.w > .stats.rv.st > .stat` | 4 个数字，`.stat .n` 64px 窄体，进视口计数 |
| 斜字幕带 | `.marq > .t > span` | 红底 `rotate(-1.2deg)`，内容重复两遍才能无缝循环 |
| 正文节 | `section.sec.cream` / `section.sec.ink` | 交替底色，配 `.ghost` 空心大数字（01、02…） |
| 节头 | `.head.rv` 两栏 | 左 `.eb` + `h2`（红字用 `span.r`），右一段说明 |
| 卡片 | `.grid3.rv.st > .card.top` | `.no` 空心编号、`.k` 小标签、`h4`、`p.mu` |
| 列表 | `ul.list.rv.st > li` | 96px 空心编号 + 标题说明 |
| 角色泳道 | `.panel > .lanes > .lane[style="--i:0"]` | 每道一个角色，`--i` 决定点亮次序，`.lane.hl` 标主角色 |
| 代码块 | `.code > .lab + pre` | 复制按钮由脚本加；注释用 `span.c` |
| 提示框 | `.call.ok` / `.call.bad` / `.call.warn` | 左 3px 色条 + `.ct` 小标题 |
| 大数字 | `.big1 > .n + p` | 120px 红色窄体，配一句说明 |
| 红底评审区 | `section.redsec.rv` | `.big` 大字（第二行 `.o` 描边填色）+ `h2` + `.steps.rv.st > .step` |
| 时间线 | `ol.tl > li > .t + .x(.e)` | `li.hot` 红色关键点，`li.ok` 绿色 |
| 坑表 | `.pit.rv.st > .r > .d + .q + .a` | 日期 / 问题 / 改成，三列 |
| 折叠速查 | `details > summary(.k) + .in` | 细节全放这，`id` 可被锚点直接展开 |
| 页脚 | `footer.foot` + `.huge` | 红到透明的渐变填充大字，缓慢漂移 |
| 图片 | `figure > img + figcaption` | 脚本自动绑点击放大 `#lb` |

补充规则：
- 节内 `.eb` 写 `// 01` 加英文小标题；`h2` 拆成两行用 `<br>`，关键词包 `<span class="r">`。
- 进场用 `.rv`（IntersectionObserver 加 `.in`）；要让子元素依次进场，在父容器加 `.st`（子项最多 7 个，延迟 `.09s` 递增）。
- 数字计数只认 `.stat .n`、`.big1 .n` 里第一个文本节点是纯整数的情况（如 `40<small>分钟</small>`）。
- 悬停效果只在 `.fx` 下，基础样式（边框、颜色）两态都有。
- 响应式：`@media (max-width:1000px)` 两栏变一栏，`@media (max-width:640px)` 全部单列。390px 宽不能横向溢出。
- 页面头部带内联 SVG favicon（墨底 + 红/米/蓝三条错位切片），复制模板时保留，别删。

## 三、动效与故障效果

**硬规则：** 所有动画、悬停位移、`transition` 的位移效果都挂在 `.fx` 下。`<head>` 里那行脚本只在没开「减少动态效果」时给 `<html>` 加 `fx`。脚本里的动态交互（视差、计数、点击故障、键盘）都放在 `if(!root.classList.contains('fx'))return;` 之后。`@media (prefers-reduced-motion:reduce)` 和 `@media print` 都要有兜底：内容可见、`animation:none`、装饰隐藏。

模板里已有的动效（不用重造）：

| 名字 | 作用对象 | 说明 |
|---|---|---|
| `heroIn` | `.hi` | 首屏依次上浮，`--d` 控延迟 |
| `gA` / `gB` / `gJ` | `.logo::before/::after` + `.logo` | 标题每 7 秒一次 0.3 秒的 RGB 色散（红/蓝幽灵字） |
| `mq` | `.marq .t` | 斜字幕带 38 秒循环；悬停减速到 90s |
| `scan` | `.term::after` | 终端窗扫描光带，6 秒循环 |
| `flk` | `.tree>div`、`h2 .r`、`.big1 .n` | 步进闪烁进场（`steps(9,end)`） |
| `spin` / `wave` / `caret` | `.spin` / `.wave` / `.caret` | 转圈 / 波动 / 光标闪 |
| `lit` / `run` | `.lane` + `.lane::after` | 泳道每 8 秒依次点亮，底边红线扫过 |
| `bar` | `.card.top::before` | 卡片红顶线展开 |
| `pulse` | `.tl li.hot::before` | 时间线关键点脉冲 |
| `deny` | `.big1 .n` | 大数字偶尔闪一下 |
| `sheen` | `.btn.r::after` | 按钮扫光 |
| `drift` | `.foot .huge` | 页脚大字左右漂 |
| `cue` | `.cue i::after` | 首屏向下提示 |
| `nudge` | `.pit .r:hover .a::before` | 坑表悬停时箭头左右轻推（0.6s 往返） |
| 时间线竖线 | `.tl::before` | `.rv.in` 时 `scaleY(0→1)` 1.6s 展开（只在 `.fx` 下） |
| 视差 | `.ghost` 的 `--py` | 脚本按滚动位置写 |
| 鼠标视差 | `.hero` 的 `--mx` / `--my` | `@property` 注册的百分比，脚本 pointermove 写，径向红光跟着指针走（1.2s 过渡） |
| 计数 | `.stat .n`、`.big1 .n` | 进视口 1.3s 从 0 数到目标 |
| 扫光/抬起 | `.card:hover`、`.step:hover`、`.btn:hover` | 只在 `.fx` 下；折叠的 `summary::after` 旋转、字幕带减速也只在 `.fx` 下 |

**点击故障效果**（cindy.cn 头像点击的移植，本页挂在首屏的 `h1.logo` 和 `.term` 上）：
- 结构：目标元素加 `class="glitching"` 700ms；`.logo` 直接吃 `glitchFx`；`.term` 有 `clip-path` 切角，必须用内层 `.tglitch` 包住内容再吃动画，外层切角不能被覆盖；再加一个 `<span class="gx">` 叠层（`mix-blend-mode:screen` 的扫描线噪点，`glitchNoise`）。
- 关键帧 `glitchFx` 和 `glitchNoise` 在模板 CSS 里，逐值照搬原站 `charaSwapGlitch`、`glitchNoise`。
- `.logo.hi` 原有 `heroIn + gJ`，故障态用更高特异性 `.fx .logo.hi.glitching` 重写列表，**`heroIn` 的参数必须一字不差**（浏览器按名字匹配，不重播入场）；`gJ` 会被替换，结束后重新计时，可接受。
- 脚本：点击和 Enter/Space 触发，`glitching` 类存在时不重放；`tabIndex` 和 `title` 在 `.fx` 分支里加，别写死在 HTML（reduced-motion 下不能出现「有提示但点了没反应」）。
- `.logo{width:fit-content}` 让热区只覆盖文字宽度。

## 四、文案规则（叙事写法）

版式仿 cindy，**文案按下面这套写法**：

- 每节先交代背景「遇到什么 → 怎么做 → 复盘意识到什么」，敢写失败和没做好的。
- 正文每段 ≤2 句，短句平实，带具体数字和限定条件（日期、次数、口径）。
- 表格、代码块前先加一句引导语；细节（命令、配置、口径）全部折叠进 `details` 附录，正文只留结论。
- 数字必须能追到出处，口径写进附录的「数字口径」折叠。自述或厂商口径只借方法不作论据。
- 写老板/同事能感受到的结果，不写过程流水；「还没做好的」单独列，不混进成绩。
- 用真实截图（`figure > img` + `figcaption`，编号标注对应正文），不用占位图或虚构界面；涉及敏感信息打码。
- 每节 `h2` 是一个短结论（如「瓶颈，一直在移动。」「写和审，不能是同一个人。」），不写名词堆砌的标题。
- 不用「抛给领导」「抛砖引玉」这类元话语。

## 五、验证

改动完用无头 Chrome 检查（比如用 playwright 启动本机 Chrome，headless 加载 `file://`）：

1. 首屏/各节截图，人眼看一遍（大屏 + 390px 宽都要看，不能横向溢出）。
2. 点击 `.logo`、`.term` 后读 `getComputedStyle` 和 `getAnimations()`，确认 `glitchFx` 生效、700ms 后类移除；键盘 Enter/Space 同样。
3. 读 `document.documentElement.className`：正常有 `fx`；`reducedMotion:'reduce'` 的上下文里无 `fx`，`.rv` 内容可见，`tabIndex` 为 -1、无 `title`。
4. `emulateMedia({media:'print'})` 截图，确认 `.gx`、`.prog`、`.cue` 隐藏，进场元素 `opacity:1`。
5. 确认只改了目标文件，旧版文件 mtime 未变。
6. 交独立复核：让另一个没参与写作的 agent 只读核对一遍。
