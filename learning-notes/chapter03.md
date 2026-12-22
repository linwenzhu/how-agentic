# Chapter 03 学习记录：Context Engineering（上下文工程）

> 学习项目：[Datawhale - How Agentic](https://github.com/datawhalechina/how-agentic)  
> 实践目录：`code/chapter03/travel_assistant`  
> 计划使用模型：DeepSeek Flash  
> 学习状态：学习中，实践记录待补充

## 学习心得（50 字以上）

通过第三章的学习，我理解了 Agent 上下文管理的重要性，掌握了 Context、Token、Context Window 和 Token Budget 等核心概念。通过阅读官方源码，进一步学习了 TaskState 的任务状态管理、Archive 的历史归档与恢复，以及 ContextBuilder 的上下文构建、消息筛选和压缩机制。我认识到，Agent 不应该每次都向模型发送完整历史，而应该根据当前任务和 Token 预算选择必要信息，在控制上下文开销的同时保留重要约束和历史依据。

## 本章核心收获

1. **上下文与完整历史不同。** 完整历史用于记录交互，而模型实际输入需要按当前任务和预算重新构建。
2. **任务状态管理。** `TaskState` 保存用户已确认的最新约束，避免新旧要求发生冲突。
3. **上下文预算。** `ContextBuilder` 估算消息和工具定义的 Token 消耗，为输出预留空间。
4. **历史裁剪与压缩。** 以完整对话轮次为单位选择历史，保留工具请求与返回结果的配对关系。
5. **归档与恢复。** `Archive` 将较长的历史工具结果保存到磁盘，通过归档标识和 `read_archive` 工具回读原文。

## 实践记录

- [x] 阅读并学习 `context.py` 核心实现。
- [ ] 学习剩余 Agent 集成代码及缓存机制。
- [ ] 运行 `practice.py input`、`state`、`budget`、`recover`。
- [ ] 完成模型调用与多轮约束更新实验。
- [ ] 补充实验结果与运行截图。

## 关键代码理解：ContextBuilder

```text
完整历史、系统提示与任务状态
            |
            v
检查必须保留的最新一轮及 Token 预算
            |
            v
从近到远选择历史轮次，压缩较长工具结果
            |
            v
构建实际模型输入
            |
            v
LLM / Agent Loop（需要时回读归档）
```

## 运行截图

> 待本地完成实验后补充真实运行截图。

---

这份记录为个人学习笔记初稿，将在完成本章源码及实践后继续更新，不修改课程原始示例代码。
