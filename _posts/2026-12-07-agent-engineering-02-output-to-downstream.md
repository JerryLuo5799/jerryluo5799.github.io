---
layout: post
title:  "Agent 工程实战（二）：模型的输出，什么时候能交给下游？"
date:   2026-12-07 09:30:00 +0800--
categories: [AI]
tags: [AI Agent, C#, Microsoft.Extensions.AI, 结构化输出, 业务校验]
---

## 前言

周报助手要做一件很常见的事：读一份周会纪要，把里面的待办抽出来，写进待办表。之后到期提醒、周报汇总，都从这张表里取数据。

纪要是会后根据语音转写整理的，其中一句是：

> 扩容完成后需要重新压测，会上定了由陈辰负责，12 月 3 日之前给出导出接口的压测报告。

项目里没有「陈辰」这个人，只有「陈晨」，语音转写把名字转错了。我让模型按固定格式抽待办，并让它把输出的 JSON 和 Schema 对照一遍。字段齐全，类型正确，日期也是标准格式，但负责人一栏还是「陈辰」。这条待办如果直接写进表里，提醒邮件就会发给一个不存在的人。

这篇想回答的问题是：**模型的输出，什么时候可以交给下游？** 这里说的下游，是接着使用模型输出的程序，比如数据库、发提醒邮件的服务、别的系统接口。我的答案是要过三道关：能解析、格式对、内容在业务上成立。前两道管格式，第三道管内容，前两道不能代替第三道。

文中的实测都用 mimo-v2.6-flash 跑，通过 OpenAI 兼容接口调用。每种做法跑二三十次，样本很小，只能说明「会发生」，不代表比例，换一个模型结果可能不同。代码用的是 .NET 10 和 Microsoft.Extensions.AI 10.11.1。

## 一、先把「交给下游」拆开

模型返回的永远是一段文字。下游要的是对象：一条待办有标题、负责人、截止日期、关联工单。从文字到能写进数据库的对象，中间要过三道关：

| 关卡 | 问的问题 | 谁来保证 |
|---|---|---|
| 能解析 | 这段文字是不是合法的 JSON，能不能变成程序里的对象 | 反序列化 |
| 格式对 | 字段齐不齐、类型对不对、必填的有没有 | JSON Schema |
| 内容成立 | 负责人是不是项目成员、工单存不存在、日期合不合理 | 应用的业务校验 |

反序列化，就是把一段 JSON 文字变成程序里的对象。JSON Schema 是一份描述「有哪些字段、各是什么类型、哪些必填」的格式说明。

常见做法大致对应这三道关：在提示词里约定格式，把 Schema 随请求发给模型，以及在应用里做业务校验。下面一道一道看，每一道能拦住什么，又会漏掉什么。

先定义下游要的对象。用 `record` 写，每个字段带一句说明，后面生成 Schema 时会用上：

```csharp
public sealed record ActionItem(
    [property: Description("要做的事，一句话")] string Title,
    [property: Description("负责人姓名，照纪要原文填写")] string Assignee,
    [property: Description("截止日期")] DateOnly DueDate,
    [property: Description("关联的工单编号，例如 APP-42；没有就填 null")] string? Ticket);

// 结构化输出要求顶层是对象，所以外面再包一层
public sealed record MeetingActions(List<ActionItem> Items);
```

`DueDate` 用 `DateOnly` 而不用 `string`，这是有意为之。模型如果把日期写成「12月3日」，反序列化这一步就会抛 `JsonException`，错误不会流到下游。类型本身就是第一道最便宜的检查。

## 二、在提示词里约定格式：只是一个请求

最直接的做法，是在系统指令里把格式写清楚，再由应用自己反序列化：

```csharp
private const string FormatByPrompt = """
    只输出一个 JSON 数组，不要输出任何其他内容。每一项包含四个字段：
    title：要做的事，一句话；
    assignee：负责人姓名，照纪要原文填写；
    dueDate：截止日期，格式 yyyy-MM-dd；
    ticket：关联的工单编号，例如 APP-42，没有就填 null。
    """;

var response = await client.GetResponseAsync(messages);
var items = JsonSerializer.Deserialize<List<ActionItem>>(response.Text, JsonSerializerOptions.Web);
```

这种做法大部分时候能用。我跑了 22 次，21 次都顺利解析出 5 条待办。剩下 1 次，模型在 JSON 外面包了一层 Markdown 代码块：

~~~text
```json
[
  {"title": "完成报表服务扩容到两个实例", "assignee": "周强", "dueDate": "2026-11-30", "ticket": "OPS-7"},
  ...
~~~

提示词里明明写了「不要输出任何其他内容」，但这句话只是请求，模型并不是每次都照做。开头多出的三个反引号，就足以让 `JsonSerializer` 抛异常。

解析失败反倒不是最糟的情况，至少程序知道出了问题。更麻烦的是另外 21 次：它们都顺利解析了，负责人也都照抄成「陈辰」。这一层不检查内容，5 条待办原样写进了表里。

所以，只靠提示词约定格式，解析失败的情况要自己兜住。我在代码里把常见的失败翻译成人能看懂的原因，比如「回复包在代码块里」「JSON 前面多了文字」，出错时一眼就能看出模型多写了什么。不过兜住了解析失败，内容对不对，这一层还是管不了。

## 三、Schema 约束：管得住格式，管不住内容

### 怎么接上

Microsoft.Extensions.AI 提供了泛型版的 `GetResponseAsync<T>()`：框架根据类型 `T` 生成 JSON Schema，随请求一起发给模型，拿到回复后再反序列化成 `T`（见 [Microsoft Learn 的结构化输出快速入门](https://learn.microsoft.com/dotnet/ai/quickstarts/structured-output?wt.mc_id=MVP_324329)）：

```csharp
var response = await client.GetResponseAsync<MeetingActions>(messages);

if (response.TryGetResult(out var result) && result?.Items is not null)
{
    // 拿到的已经是 List<ActionItem>
}
```

在原始请求里，这份 Schema 放在 `response_format` 字段中。下面节选了其中一个字段：

```json
"response_format": {
  "type": "json_schema",
  "json_schema": {
    "name": "MeetingActions",
    "schema": {
      "type": "object",
      "properties": {
        "items": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "assignee": { "description": "负责人姓名，照纪要原文填写", "type": "string" },
              "ticket":   { "description": "关联的工单编号，例如 APP-42；没有就填 null", "type": ["string", "null"] }
            },
            "required": ["title", "assignee", "dueDate", "ticket"],
            "additionalProperties": false
          }
        }
      }
    }
  }
}
```

C# 里写的 `[Description]` 变成了 Schema 里的 `description`，`string?` 变成了 `["string", "null"]`，四个字段都是必填，也不允许出现额外字段。

### Schema 有多大约束力，取决于服务商

这里要分清两件事：**把 Schema 发给模型**，和**服务商保证输出符合 Schema**。

OpenAI 的 [Structured Outputs 指南](https://developers.openai.com/api/docs/guides/structured-outputs)把两者分得很清楚。它的说法是，Structured Outputs 会把「completed, non-refusal model output」约束在你提供的 JSON Schema 之内；在和旧版 JSON 模式对比时又说：「While both ensure valid JSON is produced, only Structured Outputs ensure schema adherence.」这个保证由服务商提供，要在请求里开启严格模式（`strict`），文档里的示例带着 `"strict": true`。没有开启，或者服务商、模型不支持时，Schema 就只是写进请求里的一份说明，遵不遵守由模型决定。

我这次的请求里并没有 `strict` 字段。31 次运行，31 次都能反序列化，每次都是 5 条待办。但这只是这次实测的结果，不是保证。换一个服务商或模型之前，先确认它支不支持严格模式、支持到什么程度。

### 格式全对，内容照样会错

31 次全部通过格式检查，内容上的问题却一点没少：

- 15 次负责人还是「陈辰」。
- 1 次关联工单写成了 `"APP-42 / OPS-7"`，两个编号挤在同一个字段里。对 Schema 来说这是一个合法字符串，`ticket` 的类型本来就是 `["string", "null"]`。
- 另外 16 次，模型自己把名字改成了「陈晨」。

最后这 16 次值得单独说。Schema 里明明写着「照纪要原文填写」，模型还是改了。这次碰巧改对了，但它是在猜，而且没有留下任何记录说明它改过。哪天它把一个本来正确的名字「纠正」成别人，下游同样无从察觉。和照抄「陈辰」相比，这种悄悄的修正更难发现。

同一份 OpenAI 指南也写道：「Structured Outputs can still contain mistakes.」紧接着又说，应用仍然要处理拒答、不完整的响应和 API 错误，并且要「validate any business rules that the schema does not express」。Schema 能描述的是形状，「负责人必须是项目成员」这种规则，它表达不了。

### 把名单写进 enum 行不行

有人会想：既然 Schema 管不了人名，那就把成员名单写进 `enum`，让负责人只能从这五个名字里选。

我试了这个做法：把成员名单写进 `enum`，问模型「纪要原文：由陈辰负责……负责人是谁？照原文填写」。开 `strict` 和不开各跑 5 次，10 次都输出「陈晨」。

结果看起来是对的，但问题被掩盖了：enum 逼着模型从合法值里挑一个，原文里的错误就这样被悄悄抹掉。如果原文写的是一个真正不在项目里的人，比如外包同事或刚离职的人，enum 也会把他「纠正」成某个成员。我们要的是发现问题，不是把问题藏起来。

## 四、业务校验：用应用自己的数据判断内容

第三道关和模型无关。它只用应用自己手里的数据，比如成员名单、工单库、开会日期，逐条检查模型的输出：

```csharp
public sealed class BusinessValidator(
    IReadOnlyDictionary<string, Member> members, Func<string, bool> ticketExists, DateOnly meetingDate)
{
    public Verdict Check(ActionItem item)
    {
        var problems = new List<string>();

        if (string.IsNullOrWhiteSpace(item.Title))
            problems.Add("待办内容为空");

        if (!members.ContainsKey(item.Assignee))
        {
            // 语音转写最常见的错是同音字：长度相同、只差一个字，就提示最可能的人
            var similar = members.Keys.FirstOrDefault(name => DiffersByOneChar(name, item.Assignee));
            problems.Add(similar is null
                ? $"负责人「{item.Assignee}」不在项目成员名单中"
                : $"负责人「{item.Assignee}」不在项目成员名单中，是不是「{similar}」？");
        }

        if (item.DueDate < meetingDate)
            problems.Add($"截止日期 {item.DueDate:yyyy-MM-dd} 早于开会日期 {meetingDate:yyyy-MM-dd}");

        if (item.Ticket is { Length: > 0 } ticket && !ticketExists(ticket))
            problems.Add($"关联工单 {ticket} 不存在");

        return new Verdict(item, problems);
    }
}
```

规则一共四条：待办内容不能为空；负责人必须在成员名单里；截止日期不能早于开会日期；如果填了关联工单，这个工单必须存在。通过的写进待办表，不通过的拦下来，原因记进 Run 记录（上一篇介绍过，就是给每一步编号、记时间的日志）。

这几条规则有三个特点：

- **只看结果，不管来源。** 待办是模型抽的、人填的还是别的系统传过来的，规则都一样。所以换模型、换框架，这段代码都不用动。
- **拦下来要给原因。** 「负责人『陈辰』不在项目成员名单中，是不是『陈晨』？」这句话可以直接拿去问人。拦下的条目交给人确认，比让模型猜更可靠。
- **规则本身可以写成单元测试，不用调用模型。** 我把实测中出现过的坏输出原样写成了测试用例，比如「陈辰」、挤在一起的工单号、包在代码块里的回复、写成「12月3日」的日期。一共 8 个用例，全部通过。以后每遇到一种新的坏输出，就往里加一条。

加上业务校验之后的一次运行：

```text
抽到的待办 + 业务校验：
  ✓ 周强  11-30  OPS-7  扩容报表服务到两个实例（OPS-7）
  ✗ 陈辰  12-03  —      导出接口扩容后压测，输出压测报告
       ↳ 负责人「陈辰」不在项目成员名单中，是不是「陈晨」？
  ✓ 李娜  12-01  APP-38 完成驱动升级回归测试并发布
  ✓ 王磊  12-02  APP-40 整理各项目经理对周报汇总格式的需求，发出需求清单
  ✓ 赵敏  12-05  APP-44 审批通知邮件模板改版第一版设计稿（供评审）

写入待办表 4 条，拦下 1 条
```

需要说明一点：这次演示用的是第一次出现「陈辰」的那次运行，在它之前的 7 次，模型都自己改成了「陈晨」。在重复运行里，只要「陈辰」出现，每次都被拦下。工单号挤在一起的那次，「APP-42 / OPS-7」也因为「关联工单必须存在」被拦下了，那次一共拦下 2 条。

## 五、三道关各管什么

把实测结果放在一起看：

| 做法 | 管什么 | 实测里漏过去的 |
|---|---|---|
| 提示词约定格式 | 什么都不保证，只是请求 | 22 次里 1 次包了代码块，解析失败；能解析的 21 次，「陈辰」全部进了下游 |
| Schema 约束 | 格式：字段、类型、必填 | 31 次都能解析；15 次「陈辰」、1 次两个工单号挤在一起，都放行了 |
| Schema + 业务校验 | 内容：人、日期、工单是否成立 | 都拦下了，并给出原因 |

另外要说明，前两种做法的提示词不完全一样：第一种把格式和「照原文填写」写在系统指令里，第二种写在 Schema 的 description 里。所以两组「模型自己改名」的次数不能直接比较，我不从这里下结论。

怎么选，我的建议是：

- **能用 Schema 就用。** 它让「能解析」这件事从碰运气变成大概率成立；开了严格模式，在支持的服务商上还能变成有保证。字段类型尽量用强类型，比如日期用 `DateOnly`、固定选项用枚举，让反序列化顺便做一部分检查。
- **服务商不支持结构化输出时，退回到提示词约定。** 这时要自己兜住解析失败：记下原始回复，说清楚错在哪，必要时重试。
- **只要输出会写库、发邮件、调别的接口，业务校验就不能省。** 用 Schema 也一样。Schema 表达不了「这个人是不是项目成员」，也挡不住模型悄悄改值。
- **不要用 enum 去掩盖输入里的错误。** 原文写错了，应该被发现，而不是被抹平。

## 总结

Schema 让输出「能读」：字段和类型都对，程序能接住。业务校验让输出「能用」：内容在业务上成立，下游可以放心使用。交给下游之前，两道都要过。

落地时可以对照这几条检查：

1. 下游要的对象用强类型定义，日期、枚举不要用 `string` 糊弄过去。
2. 用 `GetResponseAsync<T>()` 拿结构化输出；确认服务商是否支持、是否开启了严格模式，没开就别当成保证。
3. 业务规则只依赖应用自己的数据，写成独立的校验器，每条规则都写单元测试，不调用模型。
4. 不合格的条目拦下来，记录原因，交给人确认，不要让模型替你猜。
5. 实测中出现的每一种坏输出，都原样存成测试用例，测试集会越用越全。

这个主题也录了视频：[Agent 工程实战 02](https://www.bilibili.com/video/BV1SDUPzeEJ1/)；完整代码在 [agent-engineering-dotnet](https://github.com/JerryLuo5799/agent-engineering-dotnet/tree/main/episodes/ep02-output-to-downstream?wt.mc_id=MVP_324329)。

上一篇：[Agent 工程实战（一）：一次 Agent Run 到底发生了什么？](/2026/12/03/agent-engineering-01-agent-run/)

下一篇：[Agent 工程实战（三）：怎样设计一个模型容易用对的工具？](/2026/12/10/agent-engineering-03-tool-design/)
