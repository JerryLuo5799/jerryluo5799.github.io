---
layout: post
title:  "Agent 工程实战（六）：如何实时展示 Agent 的运行过程？"
date:   2026-12-21 09:30:00 +0800--
categories: [AI]
tags: [AI Agent, C#, Microsoft.Extensions.AI, SSE, 流式输出]
---

## 前言

我在周报助手的页面上放了三栏，同一个问题「汇总本周的阻塞项」同时发出去。到第 4 秒，前两栏还写着「等待中……」。第三栏已经显示：查过一次阻塞工单，结果是 1 张 APP-42；又查了 APP-42 的详情，它依赖 APP-38 和 OPS-7；现在正在第 3 次请求模型。

三栏背后是同一个 Agent，做的事情也一样。区别只在一个地方：Agent 在干活的这几秒里，页面能收到什么。

做过聊天应用的人通常会想到流式输出，让文字一个字一个字地冒出来。Agent 的情况不太一样。一次运行（Run）要请求好几次模型，中间夹着工具调用，真正写回答的往往只有最后一次。只推文字的话，用户等得最久的那一段，屏幕上恰好什么也没有。

这篇回答三个问题：Agent 的等待为什么和聊天不同；页面应该收到什么；在 C# 里怎么用 SSE 把运行过程推给浏览器。

## 一、Agent 的等待和聊天不一样

先看一次真实运行里，时间都花在哪儿。

周报助手手上有两个工具：`list_open_tickets` 按状态列工单，`get_ticket` 查单张工单的详情。问它「汇总本周的阻塞项」，一次典型的 Run 是这样的：

| 时间 | 发生了什么 |
|---|---|
| 0 s | 第 1 次请求模型 |
| 1.5 s | 模型要求调用 `list_open_tickets {"status":"阻塞"}`，应用执行，1 ms 后返回 1 张：APP-42 |
| 1.5 s | 第 2 次请求模型 |
| 2.6 s | 模型要求调用 `get_ticket {"id":"APP-42"}`，应用执行，1 ms 后返回：阻塞，依赖 APP-38、OPS-7 |
| 2.6 s | 第 3 次请求模型 |
| 4.5 s | 模型开始写回答，第一段文字是「本周共有」 |
| 6.3 s | 回答写完，Run 结束 |

有两点值得注意。

第一，工具本身几乎不花时间。工单存在本地 SQLite 里，每次查询 1 ms 左右，等待基本都花在请求模型上。

第二，前两次请求模型都没有返回文字。模型只说了「我要调哪个工具、带什么参数」，然后停下来等结果。到第 3 次请求，它手上有了数据，才开始写回答。

流式输出（streaming）指模型边生成边返回，内容一小段一小段地到，不用等整段写完。它对聊天很有用，因为聊天只有一轮，模型开口就是在写回答。放到 Agent 身上，前面那几轮不产出文字，流式也就帮不上忙。上面这次运行里，只推文字的页面要到 4.5 秒才收到第一个字，而 Agent 在第 1.5 秒就已经查到了结果。

![同一次运行，页面在等待时能看到什么](/assets/imgs/agent-eng-06-what-user-sees.svg)

图里这次运行算快的，只用了 6.3 秒。运行时长取决于模型请求几次、每次多快，后面的实测里有一次只推文字的页面等了 19 秒才出第一个字。

## 二、三种做法，差在给页面什么

把 Agent 的运行结果交给页面，常见有三种做法：

1. **整段返回**：一次普通的 HTTP 请求，等 Run 结束，回一个 JSON。
2. **文本流式**：服务端把模型生成的文字增量推给页面，页面边收边显示。
3. **类型化运行事件**：服务端把运行中发生的每一件事都变成一条事件推给页面。开始了、在请求模型、在调用哪个工具、工具查到了什么、文字增量、结束了，每件事一条。页面按事件类型决定怎么显示。

前两种只能告诉用户「结果」：一种是整段的结果，一种是逐字的结果。第三种还能告诉用户「过程」：Agent 现在在干什么，已经查到了什么。等的时间差不多，但看着「正在查询 get_ticket APP-42」和对着一行「等待中……」，感受完全不同。

三种做法在 Agent 内部是一样的。我写了一个流式的手写工具循环 `StreamingAgent`，它只负责如实产出事件。三个接口都调用它，区别只是把哪些事件交给页面：整段返回只取最后的回答，文本流式只转发文字增量，运行事件全部转发。

**Agent 负责报告发生了什么，页面负责决定怎么展示。** 以后要加一个只看进度条的移动端，或者把事件写进审计日志，都不用改 Agent。

## 三、运行事件该怎么设计

### 事件的外壳：Run ID、序号、时间、类型

每条事件都带同样的四个字段，加一份数据：

```csharp
/// 同一次 Run 的所有事件带同一个 RunId，Seq 从 1 递增，AtMs 是从 Run 开始算的毫秒数。
public sealed record AgentEvent(string RunId, int Seq, long AtMs, string Type, JsonElement Data);
```

每个字段都有用途：

- **RunId**：同一次运行的所有事件带同一个 ID。用户连点两次发送、页面重试，或者同时开着几个标签页时，页面靠它判断一条事件属于哪次运行。事件写进日志后，也靠它把一次运行的记录串起来。
- **Seq（序号）**：从 1 开始连续递增。页面按序号排列事件，序号跳了就说明中间漏了事件。断线后怎么从漏掉的地方接着收，是后面的话题，但前提是先有序号。
- **AtMs**：从 Run 开始算的毫秒数。有了它，事后可以画出一次运行的时间线，上面那张图就是这么来的。
- **Type**：事件类型，页面靠它选择处理函数。

### 事件类型

我用了 7 种：

| 类型 | 什么时候发 | 数据 |
|---|---|---|
| `run.started` | Run 开始 | 用户的问题 |
| `model.started` | 每次请求模型前 | 这是第几次请求 |
| `tool.started` | 执行工具前 | 调用 ID、工具名、参数 |
| `tool.completed` | 工具返回后 | 调用 ID、工具名、耗时、一句话摘要 |
| `text.delta` | 收到一段文字增量 | 文字 |
| `run.completed` | 模型不再要工具，Run 正常结束 | 完整回答、请求模型次数、调用工具次数 |
| `run.failed` | 达到模型调用上限，Run 没有正常结束 | 原因、已有的文字 |

有三个设计取舍：

**工具的开始和完成分成两条事件，用调用 ID 配对。** 页面收到 `tool.started` 时先显示「正在查询……」，收到 `tool.completed` 再把同一行改成「✓」。一个工具慢的时候，用户看到的是「卡在哪一步」，而不是「卡住了」。

**工具结果只推一句摘要，不推整个回包。** 比如「1 张：APP-42」「APP-42 阻塞，依赖 APP-38、OPS-7」。工具回包是给模型看的，里面可能有用户不该看到的字段，也可能很大。页面要的是让人知道进展，一句话就够了。

**结束要有明确的事件。** `run.completed` 和 `run.failed` 告诉页面「到此为止」。下一节会看到，这对 SSE 尤其重要。

### 在循环里产出事件

Microsoft.Extensions.AI 的 `IChatClient` 有一个流式接口 `GetStreamingResponseAsync`，返回的是一串 `ChatResponseUpdate`。我把工具循环写成 `IAsyncEnumerable<AgentEvent>`，一边收增量，一边产出事件（节选）：

```csharp
public async IAsyncEnumerable<AgentEvent> RunAsync(string question, [EnumeratorCancellation] CancellationToken ct = default)
{
    var runId = $"run_{DateTime.Now:yyyyMMdd_HHmmss}_{Guid.NewGuid().ToString("N")[..4]}";
    var watch = Stopwatch.StartNew();
    var seq = 0;
    AgentEvent E(string type, object data) =>
        new(runId, ++seq, watch.ElapsedMilliseconds, type, JsonSerializer.SerializeToElement(data, Json));

    yield return E("run.started", new { question });
    // ……准备 messages、工具列表

    for (var round = 1; round <= maxModelCalls; round++)
    {
        yield return E("model.started", new { round });
        var updates = new List<ChatResponseUpdate>();
        await foreach (var update in client.GetStreamingResponseAsync(messages, options, ct))
        {
            updates.Add(update);
            if (!string.IsNullOrEmpty(update.Text))
            {
                answer.Append(update.Text);
                yield return E("text.delta", new { text = update.Text });   // 文字一到就推
            }
        }

        // 增量收齐后再拼成完整回复，从里面找工具调用
        var calls = updates.ToChatResponse().Messages
            .SelectMany(m => m.Contents).OfType<FunctionCallContent>().ToList();
        if (calls.Count == 0)
        {
            yield return E("run.completed", new { answer = answer.ToString(), modelCalls = round, toolCalls });
            yield break;
        }

        foreach (var call in calls)
        {
            yield return E("tool.started", new { callId = call.CallId, name = call.Name, arguments = /* 参数 JSON */ });
            // ……执行工具，把结果作为 tool 消息追加进 messages
            yield return E("tool.completed", new { callId = call.CallId, name = call.Name, ms, summary = Summarize(result) });
        }
    }

    yield return E("run.failed", new { reason = $"达到模型调用上限 {maxModelCalls} 次", answer = answer.ToString() });
}
```

有一个细节：工具调用要等这一轮的增量全部收齐，用 `ToChatResponse()` 拼起来之后才找得到，所以 `tool.started` 总是在这一轮模型回复结束之后才发。文字则不用等，收到一段推一段。

## 四、用 SSE 推给浏览器

### SSE 是什么

SSE（Server-Sent Events）是浏览器原生支持的服务端推送：页面发一个普通的 GET 请求，服务器不马上结束响应，而是保持连接，一条一条地往下写消息。响应的类型是 `text/event-stream`，每条消息由几行「字段: 值」组成，消息之间用空行隔开。

对运行事件最有用的是三个字段（见 [HTML 标准的 Server-sent events 一章](https://html.spec.whatwg.org/multipage/server-sent-events.html)）：

- `event:` 事件类型。浏览器按它分发到对应的处理函数，不写时默认是 `message`。
- `id:` 事件 ID。浏览器会记住最后收到的 ID，重新连接时放在 `Last-Event-ID` 请求头里发回服务器。
- `data:` 数据。

我的做法是把事件类型写进 `event:`，把序号写进 `id:`，整条事件序列化成 JSON 放进 `data:`。一条 `tool.completed` 在网络上大致是这样（示意）：

```text
event: tool.completed
id: 4
data: {"runId":"run_20261203_031928_f21f","seq":4,"atMs":1500,"type":"tool.completed","data":{"callId":"…","name":"list_open_tickets","ms":1,"summary":"1 张：APP-42"}}

```

SSE 只能由服务器往浏览器推，但它走的就是普通的 HTTP 请求。Agent 的运行过程本来就是单向的，用 SSE 正合适。

### 服务端：Minimal API 一行返回

ASP.NET Core 10 的 Minimal API 有现成的 `TypedResults.ServerSentEvents`（见 [Minimal API 响应文档](https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis/responses?view=aspnetcore-10.0&wt.mc_id=MVP_324329)）。它接收一个 `IAsyncEnumerable<SseItem<T>>`，`SseItem<T>` 可以带事件类型、ID 和数据。Agent 本来就产出 `IAsyncEnumerable<AgentEvent>`，转换一下就行：

```csharp
app.MapGet("/api/events", (string q, CancellationToken ct) =>
    TypedResults.ServerSentEvents(Typed(Run(q, ct))));

static async IAsyncEnumerable<SseItem<AgentEvent>> Typed(IAsyncEnumerable<AgentEvent> events)
{
    await foreach (var evt in events)
    {
        // 事件类型进 event: 字段，序号进 id: 字段
        yield return new SseItem<AgentEvent>(evt, evt.Type) { EventId = evt.Seq.ToString() };
    }
}
```

只推文字的接口用的是同一个 `Run`，只是把 `text.delta` 以外的事件都过滤掉。整段返回的接口则把事件全部收完，只取最后一条里的回答。

### 页面：按类型注册处理函数

浏览器端用原生的 `EventSource`，不需要任何库。事件带了类型，就用 `addEventListener` 按类型注册处理函数（节选）：

```javascript
const es = new EventSource('/api/events?q=' + encodeURIComponent(q));
const on = (type, fn) => es.addEventListener(type, e => fn(JSON.parse(e.data)));

on('model.started',  e => step(`第 ${e.data.round} 次请求模型……`, 'run'));
on('tool.started',   e => step(`正在查询：${e.data.name} ${e.data.arguments}`, 'run', 't' + e.data.callId));
on('tool.completed', e => {   // 用调用 ID 找到「正在查询」那一行，改成完成
  const li = document.getElementById('t' + e.data.callId);
  li.className = 'done';
  li.textContent = `${e.data.name} ✓ ${e.data.summary}（${e.data.ms} ms）`;
});
on('text.delta',     e => answer.textContent += e.data.text);
on('run.completed',  e => { step(`完成：模型 ${e.data.modelCalls} 次，工具 ${e.data.toolCalls} 次`, 'done'); es.close(); });
on('run.failed',     e => { step('失败：' + e.data.reason, 'run'); es.close(); });
```

页面不用猜现在是什么阶段，每条事件自己说明了。

### 两个容易踩的坑

**一、收到结束事件要主动关闭连接。** HTML 标准写得很清楚：连接被关闭后，客户端会重新连接。服务端把事件发完、结束响应，在浏览器看来就是连接断了，它会自动重连，也就是把同一个 GET 请求再发一次。对这个接口来说，再发一次请求就会再跑一遍 Agent。所以页面收到 `run.completed` 或 `run.failed` 后要调用 `es.close()`。这也是结束必须有明确事件的原因。只推文字的那个接口没有结束事件，我只能在 `onerror` 里关闭连接，页面没法区分「正常结束」和「出错断开」。

**二、链路上任何一个环节缓冲了响应，流式就没了。** 我的共享代码里有一个模型客户端工厂，为了把原始 HTTP 请求和响应存档，它会先把模型的整个响应读完。这对普通请求没问题，但会让模型的流式输出变成「全部到齐后一次性交出」，后面的事件再怎么设计也快不起来。所以这里不抓 HTTP 包，改为把事件写进 Run 记录。同样的问题也可能出在为了记日志读取整个响应体的中间件，或者开着响应缓冲的反向代理上。只要发现事件是一批一批到的，就顺着链路查一下哪里在缓冲。

## 五、实测：事件不会让 Agent 变快

我写了一个小程序，站在页面的角度计时：三个接口各请求 5 次，每次都是独立的一次 Run，模型是 mimo-v2.6-flash。样本很小，只测了一个模型，数字只说明量级，不代表比例。三个指标的定义：

- **第一次有东西可看**：第一次收到能显示的内容。
- **第一次有实质内容**：第一次收到文字或工具状态，不算「已开始」「正在请求模型」这类提示。
- **最长空白**：相邻两次能显示的内容之间最长的间隔，包括开始到第一条、最后一条到结束。

| 方式 | 第一次有东西可看 | 第一次有实质内容 | 最长空白 | 全部结束 |
|---|---|---|---|---|
| 整段返回 | 11,340（10,060–14,001） | 同左 | 同左 | 11,342（10,060–14,001） |
| 文本流式 | 8,451（4,485–19,136） | 同左 | 同左 | 11,030（6,772–21,589） |
| 运行事件 | 2（1–5） | 1,499（1,008–1,737） | 3,665（1,845–5,759） | 9,856（6,327–10,475） |

（单位毫秒，中位数，括号里是最小到最大值）

先看最后一列。三种方式的总时长差不多，运行事件的中位数还短一点，但这和推送方式无关：每次运行请求模型 3 到 4 次、调用工具 2 到 4 次，总时长主要取决于这些。有一次我录屏时三栏同时跑，运行事件那栏反而最后完成，因为那次 Agent 多查了两张依赖工单。**事件不会让 Agent 变快。**

真正的区别在前三列：

- 整段返回，用户在整个运行期间什么也看不到，中位数 11 秒多。
- 文本流式，用户看到第一个字的时间波动很大，从 4.5 秒到 19.1 秒。19.1 秒那次 Agent 请求了 4 次模型，前面几轮全是空白。只推文字时，「最长空白」就等于「第一次看到东西」，因为文字一旦开始，基本会连续到结束。
- 运行事件，1.5 秒左右就能看到第一个工具结果，最长的一段空白中位数 3.7 秒，最差 5.8 秒。拿图里那次运行来说，最长的空白是第 3 次请求模型、等它开始写回答的那 1.8 秒，这段时间 Agent 确实没有新进展，事件也填不上。

除了计时，还要检查事件流本身靠不靠得住。运行事件那 5 次，计时程序每次都核对五件事：所有事件的 Run ID 一致；序号从 1 连续，不跳号；每个 `tool.started` 都有对应的 `tool.completed`；所有 `text.delta` 拼起来等于最终回答；最后一条是 `run.completed`。5 次都通过了。

这类规则不依赖模型，适合写成单元测试。我用写死的流式回复代替真实模型，写了 5 个用例：Run ID 一致、序号连续；工具的开始和完成成对、调用 ID 相同；文字增量拼起来等于回答；模型一直要工具时，以 `run.failed` 结束，最后一次请求不再带工具；模型调用了不存在的工具时，作为错误报告出来，而不是抛异常。

## 六、落地时还要想的几件事

**事件也要存下来。** 推给页面的同时，我把每条事件写进了 Run 记录（`runs/<runId>/events.jsonl`）。用户说「它刚才好像卡了一下」时，翻记录就能看到卡在哪一步、等了多久。页面看到的和记录里存的是同一份东西，排查时不用对两套数据。

**摘要写给人看，不是写给模型看。** `tool.completed` 的摘要是专门为页面生成的。工具回包里哪些字段可以给用户看，要像设计接口一样认真考虑，不要图省事把整个回包推过去。

**中间轮次的文字也会推出去。** 有的模型在调用工具前会先说一句「我先查一下」。这些文字在 `text.delta` 里，页面会照常显示，也会拼进最终回答。如果不想让它们混进回答，页面可以在收到 `tool.started` 时把前面的文字归到「过程」区域。这取决于产品设计，我的示例没有处理。

**事件格式就是接口。** 页面、日志、以后的移动端都会依赖事件类型和字段。改名或删字段之前，要像对待公开 API 一样考虑兼容。

## 总结

Agent 一次运行要好几秒到十几秒，其中大部分时间在请求模型，而前面几次请求通常不产出文字。所以只做文本流式不够，用户等得最久的那一段，屏幕上恰好什么也没有。

更好的做法是把运行中的每一步都变成带 Run ID 和序号的类型化事件，推给页面。它不会让 Agent 变快，但能让用户在等待时知道 Agent 在做什么、已经查到了什么。

落地时可以对照这几条检查：

- Agent 只产出事件，展示方式交给调用方；整段返回和文本流式都可以从同一个事件流派生。
- 每条事件都带 RunId、连续的 Seq、相对时间和类型。
- 工具的开始和完成分成两条事件，用调用 ID 配对；结果只推摘要。
- 有明确的结束事件，页面收到后主动 `close()`，避免 EventSource 自动重连又跑一遍。
- 用 `TypedResults.ServerSentEvents` 推送，事件类型写进 `event:` 字段，序号写进 `id:` 字段。
- 检查链路上有没有缓冲响应的环节。
- 用不调用模型的测试，检查事件流的 Run ID、序号、工具配对和结束事件。

这个主题也录了视频：[Agent 工程实战 06](https://www.bilibili.com/video/BV1bom1zmEBM/)；完整代码在 [agent-engineering-dotnet](https://github.com/JerryLuo5799/agent-engineering-dotnet/tree/main/episodes/ep06-run-events?wt.mc_id=MVP_324329)。

上一篇：[Agent 工程实战（五）：系统指令该写什么、不该写什么？](/2026/12/17/agent-engineering-05-system-instructions/)

下一篇：[Agent 工程实战（七）：如何保存会话并接着上次聊？](/2026/12/24/agent-engineering-07-sessions/)
