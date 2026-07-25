
# 解忧杂货铺 - AI 编程规范

> 本文件供 Claude Code / Cursor / Trae 等AI工具读取，开发前请先阅读。

## 项目概述
- **项目名称**：解忧杂货铺 · Vibe Coding 助手
- **定位**：单页Web应用，帮助开发者规划Vibe Coding流程
- **技术栈**：原生 HTML + Tailwind CSS CDN + Vanilla JS + Marked.js
- **核心文件**：`index.html`（唯一的业务文件，所有代码在这里）

## 🔒 绝对禁止

1. **禁止引入新的构建工具或框架**（React/Vue/Webpack/Vite等），保持单文件开箱即用
2. **禁止提交任何 API Key** 到代码中（Key只在用户浏览器localStorage）
3. **禁止删除或重写现有的核心功能**（四模块输出、复制功能、API调用）
4. **禁止修改 .gitignore、CONTRIBUTING.md、PR模板等团队配置文件**除非明确要求

## 🎨 UI/UX 规范

- 主题色：紫色渐变 `linear-gradient(135deg, #667eea 0%, #764ba2 100%)`
- 使用 Tailwind CSS 进行样式，不要写大量自定义CSS
- 保持卡片式布局，hover效果和现有的 `card-hover` 风格一致
- 中文界面，字体使用 Noto Sans SC
- 响应式设计，必须兼容移动端
- 所有图标使用 Emoji 或 inline SVG，不引入图标库

## 💻 JavaScript 规范

- 使用 Vanilla JS，不引入 jQuery/React/Vue 等
- 函数用 `function` 声明，变量用 `const/let`，不使用 `var`
- 函数名用驼峰命名，语义清晰
- 错误必须处理并给用户toast提示
- 全局变量挂载到 `window` 对象上（如 `window._allContent`）
- 保持和现有代码风格一致

## 📦 目录结构

当前项目故意保持简单：
```
.
├── index.html          # 主应用（所有UI+逻辑都在这里）
├── README.md           # 项目说明
├── CONTRIBUTING.md     # 贡献指南
├── CLAUDE.md           # 本文件
├── LICENSE             # 开源协议
├── .gitignore
└── .github/
    ├── PULL_REQUEST_TEMPLATE.md
    └── ISSUE_TEMPLATE/
```

新增功能优先考虑直接在 `index.html` 中扩展，除非确实需要拆分文件才拆分。

## ✅ 完成定义（DoD）

一个功能算完成必须满足：
1. 代码写完无console错误
2. 在Chrome和Edge浏览器测试正常
3. 移动端布局正常
4. 不破坏现有功能
5. 可以正常构建/打开运行
