### SSE 是什么

**_SSE_**（Server-Sent Events）是 HTTP 协议的一种机制，服务器可以主动向客户端推送数据流，连接保持打开状态，数据一段一段地发过来。
对比几种实现流式输出的方案：

- SSE 单向：服务器推客户端，HTTP 协议，浏览器原生支持，LLM 流式输出
- WebSocket 双向通信，需要握手升级协议，实时聊天室、协同编辑
- 普通 HTTP 等全部生成完才返回，简单问答，不需要流式

AI 聊天场景选 SSE 的原因：

- 方向单一（服务端 → 客户端），SSE 够用
- 浏览器原生 EventSource API 支持，不需要额外库
- HTTP 协议，可以复用 Nginx 等基础设施
- 比 WebSocket 实现简单得多

SSE 的数据格式:

```
data: 你\n\n
data: 好\n\n
data: ，\n\n
data: 我\n\n
data: [DONE]\n\n
```

每条消息以 data: 开头，两个换行结束。

API

````py
# 定义一个异步生成器函数，用于逐步产生 SSE 事件。
    async def generate():
        """
        异步生成器函数，yield 每一个 SSE 事件。
        FastAPI 的 StreamingResponse 会把这个生成器的每次 yield 发给客户端。
        """
        try:
            # 调用 AI 服务的流式对话方法，每次迭代得到一小块回复内容（chunk）。
            async for chunk in ai_service.chat_stream(body.message):
                # 如果这一块内容不为空（有时可能返回空字符串，跳过即可）。
                if chunk:
                    # 构造 SSE 格式的字符串：以 "data: " 开头，后面跟 JSON 字符串。
                    # json.dumps 将字典 {"content": chunk} 转为 JSON，
                    # ensure_ascii=False 保证中文等非 ASCII 字符不被转义。
                    data = json.dumps({"content": chunk}, ensure_ascii=False)
                    # 每次 yield 一个完整的 SSE 事件，格式：data: 内容\n\n
                    # 两个换行符是 SSE 协议规定的分隔符。
                    yield f"data: {data}\n\n"

            # 所有内容发送完毕后，发送一个结束标记。
            # 前端可以据此判断流结束。
            yield f"data: {json.dumps({'content': '[DONE]'})}\n\n"

        except Exception as e:
            # 如果在生成过程中发生错误，捕获异常并向客户端发送错误信息。
            error_data = json.dumps({"error": str(e)}, ensure_ascii=False)
            yield f"data: {error_data}\n\n"
            ```
````
