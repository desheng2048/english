# AGENTS.md

## 项目概览
英语学习助手 - 单文件 HTML 应用，包含三大功能模块：
1. **单词资源库** - 分类词汇浏览、搜索、统计
2. **单词闯关** - 简单/进阶两种模式，四选一答题
3. **精品英文作文** - 分级范文阅读，重点词汇标注

## 技术栈
- 纯 HTML/CSS/JS 单文件应用
- 无外部依赖（仅 Google Fonts CDN）
- Python SimpleHTTPServer 静态服务

## 构建与运行
- 开发: `python -m http.server ${DEPLOY_RUN_PORT} --bind 0.0.0.0`
- 无构建步骤，修改 index.html 后刷新即可

## 文件结构
- `index.html` - 唯一源码文件，包含所有 HTML/CSS/JS 和数据
- `.coze` - 沙箱配置（勿修改）
- `DESIGN.md` - 设计规范

## 代码规范
- 所有数据在 JS 顶部的 WORD_DATA / ESSAYS 数组中维护
- CSS 使用 CSS 变量管理主题色
- 响应式布局，支持移动端侧边栏折叠
