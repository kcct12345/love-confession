# love-confession

一个单文件、零依赖的移动端表白互动页面：认真地问出“我和你表白，请问你是否同意”，而“否”按钮一碰就会在屏幕里躲开。

## 功能特点

- **是**：点击后显示温暖祝福，并以信笺卡片呈现结果，页面仍可正常查看。
- **否**：初始可见，触碰瞬间随机跳到可视区域内的其他位置；保留 20px 边距并适配刘海屏安全区，尺寸和可见性保持不变。
- **单文件交付**：HTML、CSS、JavaScript 全部内联在 `index.html`，不依赖框架、外部字体、图片或网络请求。
- **移动端兼容**：适配 iOS Safari、iOS 微信内置浏览器、Android Chrome 与 Android 微信内置浏览器。
- **触摸交互**：同时兼容 `touchstart` 与 `pointerdown`，使用 `{ passive: false }` 和 `preventDefault()` 阻止误触；不使用 `localStorage`、原生 `<button>`、可选链或空值合并等语法。
- **视觉与动效**：暖色信笺风格，支持 `prefers-reduced-motion`，祝福区域通过 `display` 控制显隐。

## 在线体验

https://kcct12345.github.io/love-confession/

## 本地使用

1. 下载或克隆本仓库。
2. 直接双击打开 `index.html`，或用手机浏览器打开。
3. 如需在微信内直接访问，可将页面部署到支持 HTTPS 的静态托管服务。

## 目录结构

```text
love-confession/
├── index.html   # 单文件表白页面
└── README.md    # 项目说明
```

## 交互说明

- 点击“是”：显示成功祝福，页面保持可查看。
- 触碰“否”：按钮立即跳转到屏幕内随机位置，不会触发拒绝逻辑。
- 页面只使用原生 JavaScript，适合直接作为静态页面部署。

## 部署

仓库已通过 GitHub Pages 发布，发布源为 `main` 分支的 `/ (root)` 目录。更新 `index.html` 后，GitHub Pages 会自动重新构建。
