# zyhuien造物

个人主页 · Apple 液态玻璃风格 · 纯静态，零外部依赖（不联网也能跑）

## 目录结构

```
index.html      页面结构与内容
css/style.css   样式：毛玻璃、排版、响应式、深浅色
js/main.js      Canvas 动态壁纸、SVG 折射滤镜、玻璃透镜跟随
```

## 本地预览

双击 `index.html` 即可，或在本目录执行 `npx serve .`。

## 发布到 GitHub Pages

1. 新建仓库，把本目录所有文件推到 `main` 分支根目录
2. 仓库 Settings → Pages → Source 选 `Deploy from a branch` → `main` / `(root)`
3. 访问 `https://<用户名>.github.io/<仓库名>/`

## 修改指引

- 文案：改 `index.html`
- 配色 / 字体 / 玻璃质感：改 `css/style.css` 顶部的变量
- 互动效果：改 `js/main.js`
