### 多轮对话 & 会话历史管理

> 本质是对***history***字段传参给LLM的管理
> 包括上下文窗口限制、会话历史存储策略、格式化（HumanMessage / AIMessage 对象）后传给LLM

**问题一：历史消息存哪里？**

- 存内存：服务重启就丢了，多实例部署时共享不了
- 存 Redis：快，但需要额外维护
- 存 PostgreSQL（本课选择）：和业务数据放一起，方便查询，持久化

**问题二：历史消息传多少？**

- 传太少：AI 忘事，前面说的话很快就不记得了
- 传太多：超出模型的 context window，报错；API 费用也更高（用云端模型时）
- 解决方案：滑动窗口，只保留最近 N 条消息

**问题三：历史消息怎么格式化？**

- 数据库里存的是字符串
- LangChain 需要的是 HumanMessage / AIMessage 对象
- 需要一个转换层

1. 搞清楚多轮对话的三个核心问题：历史存哪里、传多少、怎么格式化
2. 补充了 get_recent_messages 方法，只取最近 N 条历史
3. 用 LangChain 的 trim_messages 实现了 Token 长度控制
4. 讲解了会话 ID 的设计策略
5. 实现了 PostgresChatHistory 自定义存储类，对接 LangChain 的历史管理接口
6. 用 **RunnableWithMessageHistory** 演示了自动历史管理
