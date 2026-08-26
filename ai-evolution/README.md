# AI 的发展：HTML 交互演示

一份纯前端、无构建依赖的 19 页 HTML 演示，主题涵盖：

- AI 发展时间线：规则系统、深度学习、Transformer、Chat、Agent、AI Client
- 大语言模型的概率生成机制与 Temperature 交互实验
- Token、上下文窗口、推理流程和能力来源
- AI 智能体的组成、执行循环、成熟度与安全边界
- WorkBuddy、Codex 的典型使用方式与组合工作流
- 日常办公和软件开发中的 AI 使用方法

## 在线地址

https://huabei210.github.io/maccut-support/ai-evolution/

## 操作

- `←` / `→`、空格、滚轮：翻页
- `O`：总览
- `N`：讲者提示
- `F`：全屏
- `Home` / `End`：首页 / 末页
- 手机端：左右滑动翻页；内容较长的页面可上下滚动

## 本地运行

直接打开 `index.html`，或在当前目录运行：

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000/`。

## 文件结构

- `index.html`：页面内容
- `styles.css`：视觉、3D 和响应式样式
- `app.js`：翻页、总览、讲者提示、概率实验和粒子动画

资料来源已列在演示第 19 页。内容更新时间：2026-08。

> GitHub Pages 部署目录使用 gzip + Base64 分片，共 7 个载荷文件；浏览器加载后还原为单文件演示。
