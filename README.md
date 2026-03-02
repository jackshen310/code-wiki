# Code Wiki

📚 一个用于分析、学习和研究开源项目的知识库。

## 简介

这个项目用于：
- 克隆和管理感兴趣的开源项目
- 深入分析和学习项目代码
- 记录学习笔记和心得体会
- 研究项目架构和实现思路

## 使用方式

本项目集成了 [Happy](https://github.com/slopus/happy) 工具，支持：
- 📱 通过手机远程控制和监控
- 💻 电脑端操作，手机端查看进度
- 🔄 无缝切换工作设备

详见 [CLAUDE.md](./CLAUDE.md) 获取完整使用指南。

## 目录结构

```
code-wiki/
├── repos/      # 项目仓库（开源项目 + 内部项目）
├── notes/      # 分析笔记和文档
└── log/        # 日志文件
```

## 开始使用

1. 安装 happy：
   ```bash
   npm install -g happy-coder
   ```

2. 克隆一个项目到 repos/ 目录：
   ```bash
   cd repos
   git clone <项目地址>
   ```

3. 使用 happy 开始分析：
   ```bash
   happy
   ```

4. 告诉 Claude 你想分析的项目即可

## 笔记示例

每个项目的分析笔记会保存在 `notes/<项目名>/` 下，包含：
- 项目概述和架构分析
- 核心代码解读
- 学习要点和待解决问题
- 有价值的代码片段

## License

MIT
