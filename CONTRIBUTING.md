
# 🤝 贡献指南

感谢你愿意为解忧杂货铺做贡献！

## 📋 开发流程

### 1. 创建分支
从 `main` 分支创建你的功能分支：

```bash
git checkout main
git pull origin main
git checkout -b feature/你的功能名
# 或者
git checkout -b fix/修复的问题
# 或者
git checkout -b docs/更新的文档
```

### 2. 开发规范

#### AI 编程规范
本项目支持使用 AI 工具（Claude Code、Cursor、Trae 等）辅助开发。请先阅读根目录的 `CLAUDE.md` 了解项目规范，并在你的AI工具中加载它。

#### 代码风格
- 优先使用原生JS，不盲目引入框架
- 保持代码简洁，遵循现有风格
- 注释用中文，变量名用英文
- UI 风格保持现有的紫色渐变主题

#### 提交信息规范
使用清晰的中文提交信息：

```
feat: 添加xxx功能
fix: 修复xxx问题
docs: 更新xxx文档
style: 调整xxx样式
refactor: 重构xxx模块
chore: 调整构建/工具配置
```

### 3. 提交前检查
- [ ] 本地测试功能正常
- [ ] 没有引入控制台错误
- [ ] 移动端显示正常
- [ ] 不破坏现有功能

### 4. 创建 PR
推送你的分支：
```bash
git push origin 你的分支名
```

然后在 GitHub 上创建 Pull Request，**必须填写 PR 模板**，并：
- 指定至少1位 Reviewer
- 关联相关 Issue（如有）
- 写清楚改了什么、怎么测

### 5. Code Review
- 收到 Review 意见后及时修改
- 有不同意见可以在评论区讨论
- Review 通过后由维护者合并

## 🎯 可以贡献什么？

- 🐛 Bug修复 - 发现问题直接提PR
- ✨ 新功能 - 建议先开Issue讨论再动手
- 📝 文档改进 - 任何文档优化都欢迎
- 🎨 UI/UX优化 - 界面美化、交互改进
- 🔧 Prompt优化 - 改进AI生成效果的提示词

## ⚠️ 注意事项

- 不要在代码中提交任何 API Key 或密钥
- 新增依赖请先在 Issue 中讨论
- 大的改动请先开 Issue 讨论方案，避免做无用功

有问题随时在 Issue 区提问！
