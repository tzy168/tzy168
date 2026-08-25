## Agent

**_Model + Harness = Agent_**

1. LLM底层原理需要大致懂，不能什么都不知道
2. 主要是学习Agent思想 ：Model + Harness = Agent，需理解Agent就是给LLM提供一个工作环境，给LLM这个大脑装上器官，能使用Tool
3. RAG、Tool Loop、Human in Loop、Function Calling、ReAct等，目标是不仅知道怎么用，还要知道落地过程中会有哪些坑（边界、错误兜底等）→ 详见 [pitfalls.md](./pitfalls.md)

所有 AI 编程 Agent 共享同一个循环：**_调用模型、执行工具、回传结果_**。生产级系统会在其上叠加**策略、权限和生命周期层**。

```py
while True:
    response = client.messages.create(messages=messages, tools=tools)
    if response.stop_reason != "tool_use":
        break
    for tool_call in response.content:
        result = execute_tool(tool_call.name, tool_call.input)
        messages.append(result)
```
