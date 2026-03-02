# Code Wiki 记忆

## 项目信息

### NanoClaw
- 仓库地址: https://github.com/qwibitai/nanoclaw
- 本地路径: repos/nanoclaw
- 类型: AI 助手，使用容器隔离运行
- 技术栈: Node.js, TypeScript, SQLite
- 特性:
  - 支持多种消息渠道: WhatsApp, Telegram, Discord, Slack, Signal
  - 容器隔离 (Apple Container on macOS, Docker on macOS/Linux)
  - Agent Swarms 支持
  - 使用 Claude Code 动态定制

## 工作流程优化

### 下载开源项目的优化流程
当用户请求下载开源项目时：
1. 如果 GitHub URL 明确 - 直接克隆到 `repos/` 目录
2. 如果 GitHub URL 不确定 - 先搜索确认再克隆
3. 克隆后自动显示项目基本信息（README 摘要）
4. 检查项目结构
5. 减少确认环节，直接执行

### 项目分析标准流程
1. 读取 README.md 了解项目概述
2. 检查项目结构和主要文件
3. 识别技术栈和核心功能
4. 记录关键信息到 `notes/` 目录

## 目录结构
```
code-wiki/
├── repos/           # 所有克隆的项目仓库
├── notes/           # 分析笔记和项目文档
├── MEMORY.md        # 本文件 - 项目记忆
└── CLAUDE.md        # 项目使用指南
```

## 用户偏好
- 希望工作流程简洁，减少不必要的确认环节
- 下载项目后希望看到项目概览
- 使用 happy 进行远程分析（手机/电脑切换）
- 记忆文件应该在项目目录下，便于 git 管理
