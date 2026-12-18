# agent-config

个人 AI Agent 配置合集：skills、AGENTS.md、MCP、插件等，陆续往里加。

## 内容

| 路径 | 说明 |
|---|---|
| [`skills/glitch-art-style/`](skills/glitch-art-style/SKILL.md) | 「故障艺术风」分享 / 汇报单页 HTML 的 skill |

## 安装 glitch-art-style

### 一行装（skills.sh）

支持 Claude Code、Codex、Cursor 等几十个 agent：

```bash
npx skills add MrShadowalker/agent-config --skill glitch-art-style
```

### 手动放到 skills 目录

| Agent | 目录 |
|---|---|
| Claude Code | `~/.claude/skills/glitch-art-style/` |
| Codex | `~/.codex/skills/glitch-art-style/` 或 `~/.agents/skills/glitch-art-style/` |
| Antigravity | `~/.gemini/config/skills/glitch-art-style/` |

```bash
git clone https://github.com/MrShadowalker/agent-config.git /tmp/agent-config
cp -r /tmp/agent-config/skills/glitch-art-style ~/.claude/skills/
```

### 其他大模型

把整个 `skills/glitch-art-style/` 目录（`SKILL.md` 和 `assets/` 里的 `template.html`、`cindy-original.md`）发给它，说「按 SKILL.md 做一页故障艺术风分享页」。

## glitch-art-style 是什么

做「故障艺术风」的分享 / 汇报单页 HTML 时用：墨色（`#0f0e15`）与米色（`#f3ede2`）区块交替，主色红 `#f43d3f`，窄体大字，斜向字幕带，空心描边编号，红底评审区，折叠速查；动效是 glitch（切片错位、色散、扫描线、点击故障），全部挂在 `html.fx` 下，`prefers-reduced-motion` 和打印有兜底。文案按「背景 → 难点 → 做法 → 反思」的叙事写法，真截图不编数字。

版式和动效灵感来自 [cindy.cn](https://cindy.cn/)，原站变量与关键帧摘录见 [`skills/glitch-art-style/assets/cindy-original.md`](skills/glitch-art-style/assets/cindy-original.md)。模板 [`skills/glitch-art-style/assets/template.html`](skills/glitch-art-style/assets/template.html) 是自包含单文件，复制后替换占位内容即可。

## 许可

MIT
