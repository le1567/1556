# 极境 · 私人影院与全息气象中枢

单页沉浸式前端概念稿：全息气象背景 + 私人影院播放界面。暗色玻璃拟态面板，香槟金 + 玫瑰金配色。

> 仓库现名 `1556`，建议改名为 `cinema-hub` 或 `jijing-hub`。

## 特性

- **动态背景**：Canvas 背景层 + CSS 极光水平漂移（18s 交替）+ 随指针移动的聚光（`--x` / `--y` 变量驱动径向渐变）
- **影院播放**：基于 hls.js，支持 HLS（m3u8）流地址播放
- **视觉体系**：`--gold` 香槟金、`--rose-gold` 玫瑰金、`--deep-blue` 深蓝、`--midnight` 午夜黑，玻璃面板用半透明底 + 细描边
- **字体**：Cormorant Garamond（衬线标题）+ Montserrat + Inter
- **过渡曲线**统一使用 `cubic-bezier(0.22, 1, 0.36, 1)`

## 运行

```bash
python3 -m http.server 8000
```

hls.js 与 Google Fonts 走 CDN，需要联网。

## 文件说明

- `index.html` — 主界面（约 61 KB，样式内联）
- `工具.html` — 附带的小工具页，与 `jizhang`、`kaifa` 仓库中的同名文件字节数一致（11295），应为同一份副本
- `docs/index.html` — 另一份页面，用途待确认
- `.trae/` — IDE 配置，属于本地产物，不应提交
