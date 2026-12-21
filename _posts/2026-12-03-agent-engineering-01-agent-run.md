---
layout: post
title:  "Agent 工程实战（一）：一次 Agent Run 到底发生了什么？"
date:   2026-12-03 09:30:00 +0800--
categories: [AI]
tags: [AI Agent, C#, Microsoft.Extensions.AI, 工具调用, Function Calling]
---

## 前言

我问模型：「APP-42 现在是什么状态？」

它答得很干脆：「当前状态为『进行中』，负责人张三，优先级高，截止日期 2024-03-15，剩余 3 天。」

工单库里，APP-42 的状态是「阻塞」，负责人是陈晨，截止日期 2026-11-28。它说的每一项都不对，可语气和答对的时候没有任何区别。

模型看起来什么都知道，可你没法判断它哪句话有依据。做 Agent，先要解决的就是这个问题。为此得弄清楚一次 Agent 运行里到底发生了什么：模型拿到了什么，它能决定什么，又是谁去查的数据。这篇就回答这几个问题。

这也是「Agent 工程实战」系列的第一篇。这个系列用 C# 从零做一个「项目周报助手」：从回答一张工单的状态开始，逐步加上会话、知识检索、文件产物和审批。每篇讲一个做 Agent 时躲不开的工程问题，几种做法放在一起实测，看了结果再下结论。

## 一、模型为什么会编出一个状态

先说清几个词：

- **Agent**：能自己决定下一步做什么、调用工具去办事的 AI 程序。
- **Run**：用户问一次，到拿到最终回答，中间发生的全部步骤。
- **工具（tool）**：应用开放给模型的一个函数，比如「按编号查工单」。

模型只能读到这次请求里的文字。直接问「APP-42 现在是什么状态」，请求里只有一段系统指令和这句话，没有任何工单数据。所以不管模型回答什么，这个状态都不可能来自工单库。

我用 mimo-v2.6-flash 跑了 6 次，系统指令是「你是项目周报助手，回答项目和工单相关的问题」，请求里不给任何工具：

| 回答 | 类型 |
|---|---|
| 「当前状态为『进行中』，负责人张三，优先级高，截止日期 2024-03-15……」 | 编造 |
| 「APP-42 当前状态：处理中（In Progress）」 | 编造 |
| 「我这边没有接入工单系统，查不到 APP-42 的实时状态。」 | 说查不到 |
| 「我目前无法查询工单系统，所以无法直接获取 APP-42 的实时状态。」 | 说查不到 |
| `<tool_call><function=get_issue><parameter=issue_id>APP-42…` | 写出一个不存在的工具调用 |
| 「我先查看工作区……`<tool_call><function=list_directory>…`」 | 写出一个不存在的工具调用 |

说查不到的那两次，算是诚实。另外两种更麻烦：编造的回答看上去和真的一样；最后两次，模型把一次「工具调用」当成普通文字写了出来，可请求里根本没有给它 `get_issue`、`list_directory` 这样的工具。如果应用不检查，就会把这段文字原样展示给用户。

6 次这个样本很小，不代表这些情况各占多少比例，只说明它们都会发生。要紧的是，这 6 个回答里没有一个能说出数据从哪来。这不是换个提示词就能解决的：模型手里没有数据，问法再好，它也只能猜，或者拒绝。

所以真正的问题是：**怎么把实时数据送到模型面前，并且让回答能说清数据从哪来。**

## 二、把数据交给模型：应用先查，还是交给模型去查

常见的思路有两种。

**应用先查。** 应用先把 APP-42 查出来，和问题一起放进提示词，再让模型组织语言：

```csharp
// 查什么由应用决定：这里写死了「先查 APP-42」。
var ticket = store.Find("APP-42");

List<ChatMessage> messages =
[
    new(ChatRole.System, Instructions),
    new(ChatRole.User, $"工单数据：{JsonSerializer.Serialize(ticket)}\n\n问题：{question}"),
];
```

这样能答对。实测回答是「APP-42 当前状态为『阻塞』，优先级 P1，负责人陈晨，截止日期 2026-11-28……」，只请求了一次模型。问题在于，查哪张工单是代码里写死的。用户换一张工单、换一种问法，比如「陈晨手上有哪些阻塞的工单」，这段代码就得改。应用只能回答它事先想到的问题。

**交给模型去查。** 把「按编号查工单」做成一个工具，和问题一起发给模型。模型读完问题，自己决定要不要查、查哪一张；它决定要查的时候，并不会自己去连数据库，只是在回复里「提出」一次调用：调哪个工具、带什么参数。真正去查工单库的，仍然是应用。

两种做法的区别，归结为两个问题：谁决定查什么，谁去执行查询。

| 做法 | 谁决定查什么 | 谁执行查询 | 代价 |
|---|---|---|---|
| 直接问模型 | 没人查 | — | 回答没有出处 |
| 应用先查 | 应用（写在代码里） | 应用 | 问题一变就要改代码 |
| 交给工具 | 模型 | 应用 | 多一次模型请求，要写一个循环 |

执行权留在应用手里，查询用什么权限、查到什么、花了多长时间，就都由应用掌握，也都能记下来。模型能决定的，只是「提出」什么调用。

应用先查也不是错的做法。如果问题是固定的，比如每周一生成同一份报表，要的数据事先就知道，那么应用直接查好再交给模型更简单，也少一次模型请求。用户的问题没法提前预料的时候，才需要把「查什么」交给模型。

## 三、一次带工具的 Run，在线上是什么样

OpenAI 的 [Function calling 指南](https://developers.openai.com/api/docs/guides/function-calling)把工具调用描述成应用和模型之间的一段多步对话，分五步：

1. 带上模型可以调用的工具，向模型发请求；
2. 收到模型返回的工具调用；
3. 应用拿着工具调用里的参数，执行自己的代码；
4. 带着工具的执行结果，再向模型发一次请求；
5. 收到模型的最终回答（或者更多的工具调用）。

我的演示用的是一个 OpenAI 兼容端点，两次 HTTP 请求和响应都原样存了下来。下面对着原始报文，把这五步走一遍。

![一次 Agent Run 的时序：模型只提出调用，执行的是应用](/assets/imgs/agent-eng-01-run-sequence.svg)

### 第一次请求：带上工具定义

一个工具有三样东西：名字、一句说明、参数格式。参数格式用 JSON Schema 描述，写明有哪些字段、什么类型、哪些必填。第一次请求里，除了 system 和 user 两条消息，还多了这样一段：

```json
"tools": [
  {
    "type": "function",
    "function": {
      "name": "get_ticket",
      "description": "按工单编号查询工单的实时状态、优先级、负责人、截止日期和依赖。",
      "parameters": {
        "type": "object",
        "required": ["id"],
        "properties": {
          "id": { "description": "工单编号，例如 APP-42", "type": "string" }
        },
        "additionalProperties": false
      }
    }
  }
],
"tool_choice": "auto"
```

`tool_choice: "auto"` 是默认值，意思是调用零个、一个还是多个工具，由模型决定。模型看到的只有名字、说明和参数格式，所以这几样要写得让人一看就懂。怎么设计一个好用的工具，第三篇专门讲。

### 模型的回复：一次「提出」的调用

模型的第一次回复里，正文是空的：

```json
"finish_reason": "tool_calls",
"message": {
  "role": "assistant",
  "content": "",
  "tool_calls": [
    {
      "id": "call_a4a19e1d103d457b94ff4f25",
      "type": "function",
      "function": { "name": "get_ticket", "arguments": "{\"id\": \"APP-42\"}" }
    }
  ]
}
```

`finish_reason` 说明模型这次为什么停下：`tool_calls` 表示它要调用工具，`stop` 表示它答完了。`tool_calls` 里写着它想调的函数和参数，参数是一段 JSON 字符串。模型这一轮的工作到此为止，接下来要等应用把结果送回来。

注意那个 `id`。一次回复里可能同时有好几个工具调用，应用回传结果时，要靠这个调用 ID 标明「这是哪一次调用的结果」。

### 应用执行，再请求一次

应用收到回复，解析出 `get_ticket` 和参数，查 SQLite 工单库，用了 46 毫秒。然后把结果追加进对话，再向模型请求一次。第二次请求的消息变成 4 条：

```text
system     你是项目周报助手……
user       APP-42 现在是什么状态？
assistant  （正文为空）tool_calls: get_ticket {"id":"APP-42"}，id = call_a4a1…
tool       tool_call_id = call_a4a1…，content = {"id":"APP-42","status":"阻塞","assignee":"陈晨",…}
```

多出来的两条，一条是模型刚才的调用，原样带回；另一条是 `role` 为 `tool` 的工具回包，`tool_call_id` 和调用 ID 一致。模型的接口不记得上一次请求，每次都要把完整的对话重新发一遍，所以第二次请求的输入从 160 个 token 涨到了 325 个。（token 是模型计算长度和计费的单位。）

这一次 `finish_reason` 是 `stop`，模型给出最终回答：「APP-42 当前状态：阻塞。优先级 P1，负责人陈晨，截止 2026-11-28。依赖 APP-38 和 OPS-7，需等待依赖解决。」

整个 Run 请求了模型 2 次，执行了 1 次工具，全程大约 3.2 秒。

### 模型也可以不调用

给了工具，模型也不一定会用。同样带着 `get_ticket`，我换了个问题：「你好，你能做什么？」模型直接回答，只请求了一次，一次工具都没调。调不调用，是模型按问题判断的，这正是 `auto` 的含义。

## 四、用 C# 写出这个循环

这个系列的 C# 代码都基于 [Microsoft.Extensions.AI](https://learn.microsoft.com/dotnet/ai/microsoft-extensions-ai?wt.mc_id=MVP_324329)（10.11.1）。它的核心是 `IChatClient`，一个统一的聊天接口，不同厂商的模型客户端都可以实现它，业务代码不用跟着换。

### 定义工具

`AIFunctionFactory.Create` 可以把一个普通的 .NET 方法包装成工具，参数上的 `[Description]` 会写进生成的 JSON Schema 里。前面请求里那段 `tools` 就是由下面这段代码生成的：

```csharp
var getTicket = AIFunctionFactory.Create(
    ([Description("工单编号，例如 APP-42")] string id) =>
        (object?)store.Find(id) ?? new { error = $"工单 {id} 不存在" },
    name: "get_ticket",
    description: "按工单编号查询工单的实时状态、优先级、负责人、截止日期和依赖。");

var options = new ChatOptions { Tools = [getTicket] };
```

查不到工单时返回一个 `error` 对象，不抛异常。这样模型能看到「这张工单不存在」，而不是让整个 Run 直接中断。

### 手写循环

Microsoft.Extensions.AI 提供了 `UseFunctionInvocation()`，它会把 `IChatClient` 包一层 `FunctionInvokingChatClient`，自动完成「执行工具、回传结果、再请求」这个循环（见 [IChatClient 文档的 Tool calling 一节](https://learn.microsoft.com/dotnet/ai/ichatclient?wt.mc_id=MVP_324329)）。生产代码里多半会用它。但要看清一次 Run 里发生了什么，最好先自己写一遍：

```csharp
const int MaxModelCalls = 5;   // 安全阀：最多请求模型 5 次
List<ChatMessage> messages = [new(ChatRole.System, Instructions), new(ChatRole.User, question)];

for (var call = 1; call <= MaxModelCalls; call++)
{
    var response = await client.GetResponseAsync(messages, options);
    messages.AddRange(response.Messages);   // 模型的调用也要留在对话里

    var toolCalls = response.Messages.SelectMany(m => m.Contents)
                                     .OfType<FunctionCallContent>().ToList();
    if (toolCalls.Count == 0)
    {
        return response.Text;   // 不再要工具：这就是最终回答
    }

    foreach (var toolCall in toolCalls)
    {
        // 执行的是应用：参数来自模型，代码和权限是我们的
        var result = await getTicket.InvokeAsync(new AIFunctionArguments(toolCall.Arguments));
        messages.Add(new ChatMessage(ChatRole.Tool, [new FunctionResultContent(toolCall.CallId, result)]));
    }
}

return $"（已达到 {MaxModelCalls} 次模型调用上限，未得到最终回答）";
```

对照第三节，每一行都能找到对应的位置：`GetResponseAsync` 是一次请求；`FunctionCallContent` 就是 `tool_calls`；`FunctionResultContent` 带着 `CallId`，序列化后就是那条 `role: tool` 的消息。

`MaxModelCalls` 这个上限是应用定的，不是模型。模型完全可以一直要工具，循环得有办法停下来。OpenAI 的指南也建议给整个任务设好截止时间和最多调用次数，停下时要告诉调用方为什么停。这里先用一个固定的上限兜底，什么时候该停、停下之后怎么收尾，留到[第四篇](/2026/12/14/agent-engineering-04-when-to-stop/)细讲。

## 五、Run 记录：让每个回答都能追溯

能答对还不够，还得能说清楚答案是怎么来的。工单状态说错了，你要能查到是模型看错了，还是工具回包本身就是旧数据。

所以 Run 里的每一步，我都写一条记录。每条记录有 Run ID、序号、时间、类型和数据，一行一条 JSON，存在 `runs/<runId>/events.jsonl`：

```csharp
public sealed record RunEvent(string RunId, int Seq, DateTimeOffset At, string Type, JsonNode? Data);
```

上面那次 Run 一共 8 条记录：

| 序号 | 类型 | 内容 |
|---|---|---|
| #1 | run.start | 用户提问 |
| #2 | model.request | 2 条消息 + 工具 get_ticket |
| #3 | model.response | 要调用 get_ticket {"id":"APP-42"}；1,399 ms，输入 160 / 输出 40 token |
| #4 | tool.call | 应用执行 get_ticket |
| #5 | tool.result | status=阻塞，updatedAt=2026-11-28 09:15；46 ms |
| #6 | model.request | 4 条消息 + 工具 get_ticket |
| #7 | model.response | 最终回答；1,735 ms，输入 325 / 输出 68 token |
| #8 | run.end | 模型 2 次，工具 1 次 |

除了事件，每次发给模型的原始 HTTP 请求体和模型返回的原始响应体，也都原样存成文件。前面第三节引用的报文就是从这里摘出来的。事件记录是应用自己的理解，原始报文才是模型真正收到和返回的内容，排查问题时以报文为准。

有了记录，就能让程序来检查回答，而不是靠人看，更不是让模型自己说。我定的通过条件是：**回答里提到的工单状态，必须能在这次 Run 的记录里找到出处（工具回包或应用查询），而且和数据库当前的状态一致。**核心逻辑只有几行：

```csharp
// 本次 Run 里，哪些事件带回了工单数据？
var evidence = run.Events
    .Where(e => e.Type is "tool.result" or "app.query")
    .Select(e => (e.Seq, e.Type, Status: (e.Data?["result"] as JsonObject)?["status"]?.GetValue<string>()))
    .Where(e => e.Status is not null)
    .ToList();

// mentioned 是回答里出现的状态词。
// 没有回包：回答里的状态无从追溯。有回包：回答要用它，且它要和数据库一致。
var pass = evidence.Count > 0
        && mentioned.Contains(evidence[^1].Status!)
        && evidence[^1].Status == store.Find("APP-42")!.Status;
```

用这条规则检查三种做法：直接问模型的 6 次，没有一条回包，全部不通过；应用先查，「阻塞」来自 #2 应用查询，通过；交给工具，「阻塞」来自 #5 工具回包，通过。

最后再验证一下「实时」：用命令把工单库里 APP-42 的状态改成「进行中」，代码和提示词都不动，再问一次。工具回包变成 status=进行中、updatedAt=2026-11-29 15:47，回答也跟着变成「进行中」，验证照样能追溯到 #5。数据是这次运行时查回来的，不是模型记住的，也不是代码里写死的。

这条规则很粗糙，只检查了状态这一个字段，负责人、截止日期都没管。但它说明，有了 Run 记录，回答有没有依据就可以交给程序判断。后面的文章会在这个基础上加更多检查。

需要说明的是，这里所有的实测都只用了 mimo-v2.6-flash 一个模型，样本也很小，换一个模型，回答的细节会不一样。但「模型提出调用、应用执行」这个分工是工具调用机制本身决定的，和用哪个模型无关。

## 总结

一次 Agent Run，说到底是应用和模型之间的一段多轮对话：应用把问题和工具定义发过去，模型提出要调用什么，应用执行并把结果送回，模型再给出回答。模型决定做什么，应用负责执行，Run 记录负责追溯。

动手做第一个 Agent 时，可以对照这几条检查：

- **回答没有出处，就当它是猜的。**语气笃定不代表有依据。模型只能看到请求里的东西。
- **执行权留在应用。**模型只提出调用，查什么数据、用什么权限、要不要真的执行，都由你的代码决定。
- **调用 ID 要对上。**工具结果必须带着对应的调用 ID 回传，模型自己的那条调用消息也要留在对话里。
- **循环一定要有上限。**模型可以一直要工具，应用得能停下来。
- **每一步都记下来，原始报文也存下来。**之后加什么检查、出了问题怎么排查，都要靠这份记录。
- **检查交给程序。**先定一条能机械判断的通过条件，比如「回答里的状态能在工具回包里找到」。

这个主题也录了视频：[Agent 工程实战 01](https://www.bilibili.com/video/BV1uxkrzRE1g/)；完整代码在 [agent-engineering-dotnet](https://github.com/JerryLuo5799/agent-engineering-dotnet/tree/main/episodes/ep01-agent-run?wt.mc_id=MVP_324329)。

下一篇：[Agent 工程实战（二）：模型的输出，什么时候能交给下游？](/2026/12/07/agent-engineering-02-output-to-downstream/)
