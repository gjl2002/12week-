# 人生头号玩家 OS · 12 周时间概览小组件

用于 Notion 首页顶部通栏的横版 12 周时间仪表盘（Paper Tactile 风格），默认适配 Notion 深色与浅色主题。

## 在线地址

- **横版顶部主组件（默认）**：`https://gjl2002.github.io/12week-/`
- **旧竖版（适合窄边栏 / 手机看板）**：`https://gjl2002.github.io/12week-/vertical.html`

## 常用 URL 参数（直接附在 Notion Embed 链接后）

```text
https://gjl2002.github.io/12week-/?start=2026-09-28&theme=dark&bg=notion&accent=2b36ff
```

- `start`：`YYYY-MM-DD`，12 周起始日期（自动对齐到当周周一）
- `theme`：`dark`（深曜石）或 `light`（温润纸感）
- `bg`：`notion`（原生同色）/ `paper-field`（浅色米灰纸感底）/ `transparent`（透明）
- `accent`：6 位十六进制强调色（不带 `#`，如 `2b36ff`、`2583f6`）
- `quote`：`1` 显示底部阶段短句 / `0` 隐藏
- `view`：`week` 默认以 7 天周历模式打开中间卡片（默认为 12 周柱状图）
