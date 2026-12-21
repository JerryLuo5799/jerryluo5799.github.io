---
layout: post
title:  "Agent 工程实战（四）：多步工具调用什么时候该停？"
date:   2026-12-14 09:30:00 +0800--
categories: [AI]
tags: [AI Agent, C#, Microsoft.Extensions.AI, 工具调用, 停止条件]
---

## 前言

我问项目周报助手：「哪个任务延期风险最大？」

这个问题模型一步答不了。它得先列出还没关闭的工单，再顺着依赖一张张查下去：APP-42 阻塞，它依赖的 APP-38 和 OPS-7 也都过了截止日期，而 APP-40 又在等 APP-42。查到这一层，才说得出「风险最大的是 APP-42」。

[第一篇](/2026/12/03/agent-engineering-01-agent-run/)里写过一个最简单的工具循环：模型提出调用，应用执行，把回包交回去，模型再决定下一步。只要模型还在要工具，这个循环就能一直转下去。所以写循环时绕不开一个问题：**它什么时候该停，由谁来决定？**

这篇先看不给循环会出什么事，再讲手写循环要设哪几个停止条件、停下来以后怎么收尾，最后和 Microsoft.Extensions.AI 自带的 `UseFunctionInvocation()` 对比一下。

## 一、只给一轮工具，模型会把没做完的事写成文字

先试最省事的做法：模型要什么工具，应用执行一次，然后第二次请求不再带工具，让它直接回答。

这次给模型两个工具：

- `list_open_tickets`：列出没关闭的工单，有状态和截止日期，但**不含依赖**；
- `get_ticket`：查单张工单的详情，含依赖的工单编号。

要判断延期风险，至少要走三步：列工单，查依赖，回答。只给一轮，模型只能走完第一步。

第一轮它调了 `list_open_tickets`。第二次请求不带工具，它交回来的「回答」是这样一串文字：

```text
<tool_call><function=get_dependencies><parameter=ticket_id>APP-42</parameter></function></tool_call><tool_call><function=get_dependencies><parameter=ticket_id>APP-38</parameter></function></tool_call>…
```

它还想继续查，可这一次请求里没有工具了，它就把想做的调用当成文字写了出来。`get_dependencies` 这个工具我们根本没提供过，名字是它自己编的。

我又重复跑了 10 次，只有 1 次给出了正常的回答，剩下 9 次都是 `<tool_call>` 文字，里面的工具名有 `get_ticket_details`、`get_ticket_detail`（都不存在），也有真实的 `get_ticket`。

（本文所有实测都只用了 mimo-v2.6-flash 一个模型，每种做法跑 10 到 11 次。样本很小，只能说明这些情况会发生，不代表比例，换一个模型结果也可能不同。）

问题出在：**一个任务要几轮工具调用，是由任务决定的，应用事先定不了。** 这个问题要三轮，换一个问题可能要五轮。固定轮数只能碰运气，所以需要循环。可循环一旦写出来，就要给它设好出口。

## 二、循环的四个出口

我给手写循环设了四个停止条件：

1. **模型不再要工具。**回复里没有工具调用，说明它认为信息够了，给出的就是最终回答。这是正常的出口。
2. **模型调用次数用完。**每请求一次模型都要等几秒，次数要有上限。
3. **Token 预算用完。**Token 是模型计费和计算长度的单位。工具循环每多一轮，都要把前面全部的对话再发一遍，输入会越来越长。正常跑一次这个问题，三次请求的累计 Token 是 331、1,297、2,917，后一轮比前一轮涨得多。
4. **没有进展。**模型第二次提出完全相同的调用（同一个工具、同样的参数），就判定为原地打转。工具回包不会变，再执行一次也拿不到新信息。

第 2、3 条早晚也能拦住原地打转，但那要白白耗光预算。第 4 条能在第一次重复时就停下来。

这四条都由应用判断，不能交给模型。模型不知道你给了多少预算，也不知道自己是不是在兜圈子。

![带停止条件的工具循环](/assets/imgs/agent-eng-04-stop-loop.svg)

停下来的原因要定义成明确的类型，不要只写一句日志：

```csharp
/// 循环为什么停下来。每次 Run 结束都要能回答这个问题。
public enum StopReason
{
    FinalAnswer,   // 模型不再要工具，给出了最终回答
    MaxCalls,      // 模型调用次数用完
    TokenBudget,   // Token 预算用完
    NoProgress,    // 模型重复提出完全相同的调用，没有进展
}
```

三个预算放在一个 `StopPolicy` 类里，循环每一步问它一次：

```csharp
public sealed class StopPolicy(int maxModelCalls, int maxTokens)
{
    private readonly HashSet<string> _seen = [];

    // 省略：MaxModelCalls / MaxTokens / ModelCalls / Tokens 属性
    public int CallsLeft => MaxModelCalls - ModelCalls;

    public void Charge(long? inputTokens, long? outputTokens)
    {
        ModelCalls++;
        Tokens += (int)((inputTokens ?? 0) + (outputTokens ?? 0));
    }

    /// 请求模型之前检查：要给收尾回答留 1 次调用。
    public StopReason? BeforeModelCall()
    {
        if (CallsLeft <= 1)
        {
            return StopReason.MaxCalls;
        }

        return Tokens >= MaxTokens ? StopReason.TokenBudget : null;
    }

    /// 同一个工具、同样的参数第二次出现，就当作没有进展。
    public bool IsRepeat(string name, string arguments) => !_seen.Add($"{name} {arguments}");
}
```

循环本身的骨架（省略了记录和打印）：

```csharp
StopReason reason;
while (true)
{
    if (policy.BeforeModelCall() is { } stop) { reason = stop; break; }

    var response = await client.GetResponseAsync(messages, new ChatOptions { Tools = toolList });
    policy.Charge(response.Usage?.InputTokenCount, response.Usage?.OutputTokenCount);

    var requested = response.Messages.SelectMany(m => m.Contents)
                                     .OfType<FunctionCallContent>().ToList();
    if (requested.Count == 0)
    {
        return response.Text;            // 出口 1：模型给出最终回答
    }

    // 这一轮提出的调用全都做过：再执行也拿不到新信息。
    if (requested.All(c => policy.IsRepeat(c.Name, Args(c))))
    {
        reason = StopReason.NoProgress;
        break;
    }

    messages.AddRange(response.Messages);
    // 执行工具，把回包作为 tool 消息追加进 messages
}
// 走到这里是被预算或「没有进展」叫停的：进入收尾（见第四节）
```

每一轮我还会往 Run 记录里写一条 `round` 事件，内容是已经调了几次、还剩几次、Token 用了多少、还剩多少。正常跑一次是这样的：

```text
#5  round  第 1 轮：已调用模型 1 次，剩 7 次；Token 已用 331，剩 19,669
#9  round  第 2 轮：已调用模型 2 次，剩 6 次；Token 已用 1,297，剩 18,703
#16 round  第 3 轮：已调用模型 3 次，剩 5 次；Token 已用 2,917，剩 17,083
#17 run.end 结束：模型给出最终回答 · 模型调用 3 次 · 工具调用 5 次 · Token 2,917
```

第 2 轮模型一次提出了 4 个 `get_ticket`（APP-42、APP-38、OPS-7、APP-40），所以工具调用一共是 5 次，模型调用只有 3 次。

## 三、预算检查放在请求之前，就当不了硬上限

把 Token 预算调到 1,200 再跑一次，结果是循环停在了「达到 Token 预算」，最终却用了 **2,236** 个 Token，接近预算的两倍。

![Token 预算 1,200，最后用了 2,236](/assets/imgs/agent-eng-04-token-budget.svg)

超出的部分有两个来源：

- **检查发生在请求之前。**第 2 次请求前，累计只有 323，低于预算，所以放行了。可这一次请求本身就花了 888，等响应回来，累计已经是 1,211。一次请求会花多少，要等响应回来才知道。
- **收尾也要花 Token。**停下以后还要再请求一次模型，让它用已有信息作答（下一节细说）。这次请求不带工具，但前面的全部对话都要带上，又花了 1,025。

所以「在请求前检查」只能算软上限：它保证超过以后不再开始新的一轮，不保证总量不超。真需要硬上限，就得在预算里留出余量，至少够最后一轮加一次收尾。

调用次数也是同样的道理。`BeforeModelCall` 里写的是 `CallsLeft <= 1` 就停，最后 1 次是专门留给收尾的。把上限设成 3 次时，第 2 轮结束后只剩 1 次，循环停在「达到模型调用上限」，收尾正好用掉最后这 1 次，总数 3 次，没有超。

## 四、停下来以后：让模型收尾，并说清还缺什么

循环被叫停时，最省事的做法是直接给用户回一句「查询中止」，可前面几轮查到的东西就全扔了。更好的做法是**不带工具再请求一次**，把停的原因告诉模型，让它只用已经查到的信息作答：

```csharp
private const string CloseOut =
    "查询已停止：{0}。不要再调用工具，只根据上面已经查到的信息回答；如果有没查到的，说明还缺什么。";

messages.Add(new ChatMessage(ChatRole.User, string.Format(CloseOut, StopPolicy.Describe(reason))));
var close = await client.GetResponseAsync(messages);   // 不带 Tools
policy.Charge(close.Usage?.InputTokenCount, close.Usage?.OutputTokenCount);
```

这和第一节的「只给一轮工具」看起来很像，第二次请求都不带工具，差别在于提示。第一节没告诉模型发生了什么，它就接着把想做的调用写成了文字。这里明确告诉它查询已经停了、不要再调工具，还要说清缺什么。两次被预算叫停的真实运行里，收尾回答都给出了结论（风险最大：APP-42），也都交代了缺口：

| 停止原因 | 收尾回答怎么交代缺口 |
|---|---|
| 达到调用上限（3 次） | 「补充说明：……的完整详情（dependsOn 等）尚未逐条查询……若需要完整依赖链判断，可再查这几张工单。」 |
| 达到 Token 预算（1,200） | 「另说明：未查询 APP-38、OPS-7 的详细依赖关系，如需更精确判断还需调用 get_ticket。」 |

「没有进展」这条分支在全部真实运行里一次都没触发过，模型没有原地打转。为了确认这条分支能用，我手写了一组固定回包，也就是事先写好的模型回复，重放时不请求模型。回包里，模型第 2、3 轮都要 `get_ticket {"id":"APP-38"}`，到第 3 轮循环判定重复，不再执行，转入收尾。工具照常真实执行，但这组回包里的模型回复（包括收尾回答）和 Token 数都是构造的，只能证明循环在这种情况下停得下来、记得下原因，不能当成模型行为的实测。

收尾回答也要核对，不能全信。调用上限那次，模型在补充说明里列出了「尚未逐条查询」的工单，其中有 APP-40，可第 2 轮其实已经查过 APP-40 了。模型对自己查过什么的描述也可能出错。哪些查过、哪些没查，以 Run 记录里的 `tool.result` 为准。

最后，停止原因要写进 Run 记录（`loop.stop` 和 `run.end` 事件）。我给每次运行定的通过条件里，第一条就是「Run 记录写明停止原因」，其余几条是：调用次数不超预算，回答第一行是「风险最大：工单编号」，回答里提到的每个工单都在某次工具回包里出现过。答案对了不等于通过。为什么停下、停在哪里，也要能查到。

## 五、框架托管的循环：省了代码，但看不出为什么停

Microsoft.Extensions.AI 自带一个现成的工具循环：在 `IChatClient` 外面套一层 `UseFunctionInvocation()`，框架会自动执行工具、交回回包、再请求，直到模型不再要工具：

```csharp
var client = new ChatClientBuilder(inner)
    .UseFunctionInvocation(configure: f => f.MaximumIterationsPerRequest = maxIterations)
    .Build();

var response = await client.GetResponseAsync(messages, new ChatOptions { Tools = tools });
```

`MaximumIterationsPerRequest` 就是最大轮数。按[文档](https://learn.microsoft.com/dotnet/api/microsoft.extensions.ai.functioninvokingchatclient.maximumiterationsperrequest?wt.mc_id=MVP_324329)，默认值是 40，而且包括第一次请求。另外有个 `MaximumConsecutiveErrorsPerRequest`：工具连续抛异常达到这个次数，框架就把异常抛回给调用方（我用的 10.11.1 里默认是 3）。

用默认的 40 跑 10 次，10 次都答对，每次都只请求了 3 次模型。这道题三轮就够，用不着自己写循环。

麻烦出在预算触顶的时候。我把最大轮数改成 2，又跑了一次，拿到的结果和默认 40 那次一模一样：请求 3 次，回答 APP-42。光看返回值，分不出这两次有什么不同。

翻原始 HTTP 请求才找到区别。默认 40 那次，第 3 次请求带着工具，是模型自己不再要工具了；最大轮数 2 那次，第 3 次请求**没有 `tools` 字段**。也就是说，到了上限以后，框架执行完最后一轮工具，又不带工具请求了一次，让模型收尾。这是我在 10.11.1 上实测看到的行为。框架确实做了收尾，可它没告诉模型「你是因为触顶才停的」，返回值里也没有停止原因。

所以两种做法的分工很清楚：

| | 手写循环 | `UseFunctionInvocation` |
|---|---|---|
| 代码量 | 自己写循环、计数、收尾 | 一行配置 |
| 停止条件 | 调用次数、Token、没有进展，按需加 | 我用到的只有最大轮数（默认 40）和连续出错上限 |
| 为什么停 | 写进 Run 记录 | 返回值里没有，要翻原始请求推断 |
| 触顶后的收尾 | 告诉模型停的原因，让它说明缺什么 | 不带工具再请求一次，不说原因 |
| 本次实测（各 10 次） | 10 次全过 | 10 次全过 |

在这道题上，两种做法正常跑的结果一样，模型自己三轮就停了。区别都出在不正常的时候：预算用完、模型兜圈子时，谁知道为什么停，停下以后怎么收尾。如果你的应用要按 Token 控制成本，要向用户解释「这次为什么没查完」，或者要事后审计每次运行，那就自己掌握循环；如果只是让模型多调几次工具，框架托管就够了，但要记得它默认最多 40 轮。

## 总结

一个任务要几轮工具调用，事先定不了，所以要用循环。循环一旦写出来，什么时候停、为什么停，都要由应用决定，并且写进记录。

落地时可以对照这几条：

- **设齐出口**：模型不再要工具、调用次数、Token 预算、没有进展，四条都要有。
- **预算检查放在请求前，只能当软上限**。要硬上限，给最后一轮和收尾留出余量。
- **给收尾预留 1 次调用**。收尾时不带工具，告诉模型停的原因，让它用已有信息回答，并说明还缺什么。
- **停止原因写进 Run 记录**，把它当成通过条件来检查；收尾回答里「查过什么」的说法，也要拿工具回包核对。
- **用框架托管的循环时**，记住默认最大轮数是 40。它不会告诉你为什么停，需要的话就自己加记录，或者干脆自己写循环。

这个主题也录了视频：[Agent 工程实战 04](https://www.bilibili.com/video/BV1WmUTzPEkd/)；完整代码在 [agent-engineering-dotnet](https://github.com/JerryLuo5799/agent-engineering-dotnet/tree/main/episodes/ep04-when-to-stop?wt.mc_id=MVP_324329)。

上一篇：[Agent 工程实战（三）：怎样设计一个模型容易用对的工具？](/2026/12/10/agent-engineering-03-tool-design/)

下一篇：[Agent 工程实战（五）：系统指令该写什么、不该写什么？](/2026/12/17/agent-engineering-05-system-instructions/)
