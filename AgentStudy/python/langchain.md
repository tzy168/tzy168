```python
# 三种对话消息类型
from langchain_core.messages import HumanMessage, AIMessage, SystemMessage
```

**_LCEL_**（LangChain Expression Language，LangChain 表达式语言）是 LangChain 框架中用来构建复杂 AI 应用流程的一种声明式语法。它最直观的特点就是用 管道符 | 将多个处理步骤连接起来，形成一个链式管道（pipeline）。

```py
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

prompt = ChatPromptTemplate.from_template("给我讲一个关于 {topic} 的笑话")
model = ChatOpenAI()
parser = StrOutputParser()

chain = prompt | model | parser   # 这就是 LCEL 管道
```

- prompt 负责把 topic 变量填入模板，生成一条完整的提示词；
- model 是语言模型，接收提示词并生成回答；
- parser 把模型返回的原始消息对象转换成纯字符串。

数据沿着 prompt → model → parser 的顺序流动，最终得到用户可读的文本。

**StrOutputParser** 把 AIMessage 对象转成纯字符串，加上 parser 后，chain 返回的直接是字符串，不是 AIMessage 对象

```py
    chain = prompt | llm | StrOutputParser()
```

---

### 流式输出

```py
async def main():
    prompt = ChatPromptTemplate.from_messages([
        ("system", "你是一个有帮助的 AI 助手。"),
        ("human", "{question}"),
    ])

    chain = prompt | llm | StrOutputParser()

    print("流式输出开始：")
    # astream 返回一个异步生成器，每次 yield 一个文字片段
    # 对应 NestJS 版的 for await (const chunk of chain.stream(...))
    async for chunk in chain.astream({"question": "用 200 字介绍一下武汉"}):
        print(chunk, end="", flush=True)
        # flush=True 确保立刻输出到终端，不缓冲

    print("\n流式输出结束")
```
