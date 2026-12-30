---
layout: post
title: Chapter3 Virtual Filesystem 学习笔记
tags: [DeepAgents-In-Action]
permalink: /ai_agent/ch03_study_notes.html
---

教程链接：[Chapter3-Virtual-Filesystem](https://datawhalechina.github.io/deepagents-in-action/chapters/ch03-virtual-filesystem/)

## 主要内容概括

1. 为什么用“文件系统”管理上下文？
2. 内置文件系统工具
   - 如果应用直接解析工具文本，需要更新快照和解析器
   - 更稳定的做法是优先消费结构化 Backend 结果（例如 JSON 格式），把面向模型的文本当作展示协议
   - `read_file` 可以传入 `offset` 和 `limit` 参数按偏移量和行数读取文件，避免一次性将整个文件塞进上下文
   - `read_file` 原生支持多模态（图片、视频、音频、pdf、ppt、pptx），“支持”指文件工具能够构造多模态内容块，此时的 `offset` 和 `limit` 就不是文本文件中的行数
3. 上下文自动管理：不只是存文件
   - 大结果自动卸载
   - 对话历史总结
4. 可插拔的存储后端：“虚拟文件系统”是一个抽象概念，具体的文件存到哪里，由后端（Backend）决定。
   - StateBackend：默认，临时存储
     - 适合场景：大多数情况下的默认选择，Agent 的“草稿纸”。
   - FilesystemBackend：本地磁盘存储
     - 适合场景：本地开发 CLI（编程助手）、CI/CD 流水线。
     - 安全提示：Agent 可以读取 root_dir 下所有文件，包括 .env、密钥等敏感文件。Web 服务或 API 场景中切勿使用此后端，应改用沙箱后端。建议配合 Human-in-the-Loop 使用。
   - LocalShellBackend：本地 Shell 执行，FilesystemBackend 的拓展，额外提供 execute 工具，可直接在宿主机运行 Shell 命令。
     - 适合场景：本地开发环境的编程助手、你完全信任 Agent 行为的个人开发机。
     - 极高风险警告：Agent 可执行任意 Shell 命令，包括删除文件、外传数据、消耗资源。绝对不要在生产环境或多用户系统中使用。 沙箱后端是生产环境的安全替代方案。
   - StoreBackend：跨会话持久化
     - 适合场景：长期记忆、跨会话的用户偏好、累积的知识库。
   - CompositeBackend：混合路由，最灵活的方案（不同路径走不同后端）
   - 沙箱后端：安全代码执行
   ![backend](/assets/ai_agent/deepagents-in-action/ch03-backend.png)
5. 后端选择指南
    | 场景 | 推荐后端 | 理由 |
    | --- | --- | --- |
    | 学习和实验 | StateBackend（默认） | 零配置，文件随线程状态管理 |
    | 本地编程助手 | FilesystemBackend | 直接操作项目文件 |
    | 需要跨会话记忆 | CompositeBackend | 混合临时 + 持久化 |
    | 需要执行代码 | 沙箱后端 | 安全隔离 |
    | 生产部署 | StoreBackend 或 CompositeBackend | 持久化 + 可伸缩 |
6. 自定义后端与安全策略
   - 声明式权限：FilesystemPermission
   - 利用 BackendProtocol 实现自定义后端接口（例如接入 S3 或 Postgres）
   - 安全策略：PolicyWrapper
     - 需要拦截策略（速率限制、审计日志、内容检查）的场景，可以通过继承或包装后端实现