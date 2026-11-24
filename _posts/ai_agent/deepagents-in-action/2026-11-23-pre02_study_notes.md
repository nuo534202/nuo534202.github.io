---
layout: post
title: Pre02-Skills-Configuration 学习笔记
tags: [DeepAgents-In-Action]
permalink: /ai_agent/pre02_study_notes.html
---

教程链接：[Pre02-Skills-Configuration](https://datawhalechina.github.io/deepagents-in-action/chapters/pre02-agentseek-skills/)

## 项目启动回顾

1. 上一个教程中给出的项目启动命令是 `agentseek dev`，并在一个新的终端中运行 `agentseek doctor --live` 检查两个服务

## `4. 使用 langchain-dev-guide` 遇到的问题

1. 第一个任务（第一段提示词）应该使用自己的编码助手去完成，而不是使用 `agentseek dev` 启动的 `127.0.0.1:5174` 去完成
2. 第二个任务（第二段提示词）的本质是基于现有研究 Agent，设计一个可插拔的功能增强层，并确保它不会破坏现有执行顺序或状态管理。

### 任务二 中的 Middleware

1. Middleware（中间件）是 LangChain Agent 的一种拓展机制，用于在 Agent 执行过程中插入自定义逻辑，而不需要修改 Agent 的核心代码。
2. 执行顺序：假设注册了三个中间件 `[A, B, C]`，他们的执行顺序是
   - `before_*`: `A -> B -> C`
   - `after_*`: `C -> B -> A`
   - `wrap_*`: `A(B(C(...)))`，即 A 包裹 B，B 包裹 C
   - 这个执行顺序是 LangChain Middleware 框架本身定义的执行规则
   - 为什么这么设计？
     - `before_*`：代表一系列执行前的处理步骤。
     - `after_*`：可以把它理解为程序执行结束后的反向收尾。
     - `wrap_*`：wrap 不仅能在调用前执行，还能控制真正的调用过程，并在返回后继续执行
3. Agent State 是怎么实现数据共享的？
   - 核心概念：Agent State 不是数据库，它是 LangGraph 管理的一份当前运行状态。
   - Middleware A 和 Middleware B 不需要直接互相传递数据。LangGraph 会管理 State，并把当前状态提供给对应的执行节点。
   - 这也不是简单地让所有 Middleware 持有同一个可随意修改的全局 Python 字典。正确的更新方式通常是返回更新内容，再由 LangGraph 根据字段的 Reducer 合并。
4. Agent State 一般存在哪里？
   - 取决于有没有配置持久化机制。

## 步骤 5

1. 使用 `uv tool install langchain-langsmith-cli` 命令安装 LangChain LangSmith CLI 工具

```bash
set -a         # 自动导出所有变量
source .env    # 加载环境变量
set +a         # 取消自动导出
```