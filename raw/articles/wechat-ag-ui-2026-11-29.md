---
source_url: https://mp.weixin.qq.com/s/ykm5rfoy_fh-2lEinyaaig
ingested: 2026-11-29
sha256: 9e0f884bd5f543db071f7aa01a45918bf6eb107a0c1f56155140d3f4a0f37239
---
> 来源：微信公众号原文《Github 18k star，Agent 接前端终于有标准了，MCP 和 A2A 之后的第三块拼图！》（curl 抓取正文，脚本剔 HTML 标签）
> 整理说明：已删除文首「点击上方卡片关注我」、文末 HiAPI 推广位与「相关推荐」列表；分节小标题补为 `##`，四处代码补了围栏，其余正文逐字保留。

# Github 18k star，Agent 接前端终于有标准了，MCP 和 A2A 之后的第三块拼图！

后端用 LangGraph 搭好了一个 Agent，命令行里跑得挺顺，真要放进产品，前端的活才刚开始：文字得一个字一个字流出来，它调了哪个工具、跑到第几步要显示，删数据之前得弹个框让用户点确认，用户在页面上改了筛选条件，还得想办法告诉 Agent。

更头疼的是每个框架吐出来的东西都不一样。LangGraph 一套事件，CrewAI 一套，Mastra 又是一套，前端为了适配写了一堆胶水代码，哪天后端换框架，这些代码基本白写。

AG-UI 专门规定 Agent 和用户界面之间怎么说话：后端运行时按标准吐事件，前端只认事件，不关心后端用的是什么框架。

## 它补的是哪一块

最近 Agent 圈的协议有点多，先把位置摆清楚。

MCP 管 Agent 和工具之间，让 Agent 能查数据库、调 API。A2A 管 Agent 和 Agent 之间，让几个 Agent 分工协作。AG-UI 管的是 Agent 和人之间，也就是 Agent 怎么出现在你的产品界面里。

三个协议互不冲突，一个应用里可以同时用上。AG-UI 还能把 MCP Apps 这类工具自带的界面直接渲染出来。

接进来的框架已经不少。Google ADK、微软 Agent Framework、AWS Strands Agents、Mastra、Pydantic AI、Agno、LlamaIndex、AG2 是官方自己做的集成，LangGraph 和 CrewAI 是合作伙伴，社区还接了 Claude Agent SDK、Cloudflare Agents 等。亚马逊的 Bedrock AgentCore 也能直接部署 AG-UI 服务。

## 一次运行，就是一串事件

AG-UI 的核心说穿了很简单：Agent 每跑一次，就往前端推一串事件。

生命周期。每次运行以 `RUN_STARTED` 开头，以 `RUN_FINISHED` 或 `RUN_ERROR` 结束，中间可以穿插 `STEP_STARTED`、`STEP_FINISHED` 标出步骤。前端靠这几个事件显示加载状态和进度。

文字消息。`TEXT_MESSAGE_START`、`CONTENT`、`END` 三件套，`CONTENT` 每次带一小段文字，前端拼起来就是打字机效果。

工具调用。`TOOL_CALL_START`、`ARGS`、`END`，参数也是一段段流过来的，前端可以边收边画卡片。

状态同步。`STATE_SNAPSHOT` 发完整状态，`STATE_DELTA` 只发改动，用的是标准的 JSON Patch。状态一大，就不用每次整份传。

推理过程、子 Agent、进度这些在 1.0 里也有对应的事件。

怎么传输协议不管。默认是 HTTP POST 加 SSE，也可以走 WebSocket、webhook，还有 protobuf 二进制编码。事件格式也不要求一字不差，框架原生的事件只要能对上，中间件会帮你转。

## 几十行 Python，就是一个 AG-UI 后端

光说不直观，写一个最小的后端。先装 Python SDK 和 FastAPI：

```
pip install ag-ui-protocol fastapi uvicorn
```

新建 `server.py`：

```python
import uuid
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from ag_ui.core import (
    PROTOCOL_VERSION, RunAgentInput, RunStartedEvent, RunFinishedEvent,
    TextMessageStartEvent, TextMessageContentEvent, TextMessageEndEvent,
)
from ag_ui.encoder import EventEncoder

app = FastAPI()

@app.post("/")
async def run(input: RunAgentInput):
    encoder = EventEncoder()

    async def events():
        yield encoder.encode(RunStartedEvent(
            thread_id=input.thread_id, run_id=input.run_id,
            protocol_version=PROTOCOL_VERSION))
        msg_id = str(uuid.uuid4())
        yield encoder.encode(TextMessageStartEvent(message_id=msg_id, role="assistant"))
        for word in ["Hello", " from", " AG-UI"]:
            yield encoder.encode(TextMessageContentEvent(message_id=msg_id, delta=word))
        yield encoder.encode(TextMessageEndEvent(message_id=msg_id))
        yield encoder.encode(RunFinishedEvent(thread_id=input.thread_id, run_id=input.run_id))

    return StreamingResponse(events(), media_type="text/event-stream")
```

启动，再用 curl 发一次请求：

```
uvicorn server:app --port 8000
```

```bash
curl -N -X POST localhost:8000/ -H "Content-Type: application/json" \
  -d '{"threadId":"t1","runId":"r1","messages":[],"tools":[],"context":[],"state":{},"forwardedProps":{}}'
```

返回的就是一行行 SSE，节选几行：

```
data: {"type":"RUN_STARTED","threadId":"t1","runId":"r1","protocolVersion":"1.0"}
data: {"type":"TEXT_MESSAGE_CONTENT","messageId":"...","delta":"Hello"}
data: {"type":"TEXT_MESSAGE_CONTENT","messageId":"...","delta":" from"}
data: {"type":"RUN_FINISHED","threadId":"t1","runId":"r1"}
```

前端用 `@ag-ui/client` 里的 `HttpAgent` 连上去，存成 `client.mjs`，node 直接跑：

```js
import { HttpAgent } from "@ag-ui/client"

const agent = new HttpAgent({ url: "http://localhost:8000/" })
agent.addMessage({ id: "u1", role: "user", content: "hi" })

await agent.runAgent({}, {
  onTextMessageContentEvent: ({ event }) => process.stdout.write(event.delta),
})
```

终端里会一段段打出 `Hello from AG-UI`。例子里的文字是写死的，换成调 OpenAI、Claude 也一样，把模型流式返回的每一段包成 `TEXT_MESSAGE_CONTENT` 就行。用 LangGraph、ADK 这些已有集成的框架，连这一步都省了，装上对应的包，事件自动转好。

## 不只是一个聊天框

只是流式输出文字的话，各家框架自己也做得到。AG-UI 多管了几件事，我觉得这几件才是它值钱的地方。

状态是双向的。Agent 能改状态，前端也能改。下面是官方 Dojo 里的共享状态演示，我实际操作了一遍：左边填名字、选兴趣，这些直接写进 Agent 的状态；在右边让它记住我写开源 AI 工具、喜欢短回答，它调工具把笔记写回状态，中间的笔记板跟着就刷新了。

工具可以定义在前端。前端发起运行时把工具列表一起传过去，比如一个让用户确认操作的 `confirmAction`。Agent 想用就发工具调用事件，真正执行的是前端代码。给 Agent 开放哪些工具，应用可以按用户权限决定，敏感操作不交给 Agent 直接做。

能停下来等人。1.0 把人在回路写进了协议。Agent 要删数据、发邮件之前，可以让这次运行以中断结束，`RUN_FINISHED` 里带上中断原因和期望的回复格式。用户点了批准或者改了内容，前端再发起一次新运行，把答复放进 `resume` 字段，Agent 接着往下干。中断还能设过期时间，过期再批准会直接报错，不会拿一个半小时前的确认去执行操作。

## 怎么上手

最快的是用脚手架起一个项目：

```
npx create-ag-ui-app my-agent-app
```

不带参数会让你选框架，也可以直接指定，比如 `--langgraph-py`、`--mastra`、`--adk`、`--pydantic-ai`，生成的是前后端都配好的模板。

想先看效果，打开 dojo.ag-ui.com。每个框架、每个功能都有现成演示，点 Code 能看源码，一个例子几十到两百行。

前端用 React 的话，CopilotKit 就是现成的 AG-UI 客户端，聊天窗、生成式 UI、审批组件都有。它跟 AG-UI 出自同一个团队，但不是必选，用 `@ag-ui/client` 自己写界面完全可以。

有一点提前说。1.0 有几处不兼容的改动，比如可选字段要省略而不是传 null，TypeScript 包里的 zod 校验挪到了 `@ag-ui/core/schemas` 子路径。0.x 的 Agent 接 1.0 的客户端还能用，客户端会自动转换旧格式并打警告。各框架的集成包更新很勤，不少还在 0.0.x，升级前先看一眼迁移文档。

## 写在最后

如果你的 Agent 只是在一个框架里跑个聊天，用框架自带的界面就够了，不必多套一层协议。

要是打算把 Agent 做进正经产品，界面要展示工具调用、要跟表单同步状态、要有审批，或者后端以后可能换框架，AG-UI 值得早点接。前端代码只认这一套事件，后端从 LangGraph 换到 ADK，界面那边基本不用动。先跑一遍 Dojo，再用脚手架起个模板，半小时就能看明白它适不适合你。

## 延伸阅读

项目地址：github.com/ag-ui-protocol/ag-ui

官方文档：docs.ag-ui.com
