---
layout: post
title:  "Agent 工程实战（三）：怎样设计一个模型容易用对的工具？"
date:   2026-12-10 09:30:00 +0800--
categories: [AI]
tags: [AI Agent, C#, Microsoft.Extensions.AI, 工具设计, Function Calling]
---

## 前言

给 Agent 接数据，最省事的做法是开放一个能执行 SQL 的工具：表结构告诉模型，剩下的让它自己写。一个工具就能回答所有问题，看上去很划算。

我用项目周报助手试了一个很普通的问题：「上周新建的 P1 工单里，哪些还没关闭？」模型第一次写的 SQL 查出来的结果其实是对的。可它没有停，又查了两次，最后自己把一张「已解决」的工单加回了答案里。同一个问题重复跑 11 次，11 次都多算了这一张。

换成一个专门的业务工具 `find_open_tickets`，同样跑 11 次，11 次都对，而且每次的调用参数一模一样。

模型还是那个模型，问题也一字未改，变的只有工具。这篇想讲清楚两件事：工具设计为什么会决定模型能不能答对，以及在 C# 里怎么把一个工具设计成模型容易用对的样子。

## 一、模型答错，是因为它不知道团队的约定

先看这个问题背后藏着什么。「上周新建的 P1 工单里，哪些还没关闭」，里面有两个词需要定义：

- **上周**：哪几天算上周？我们团队的约定是周一到周日。今天是 2026-12-03（周四），上周就是 11-23 到 11-29。
- **没关闭**：哪些状态算没关闭？团队约定是「待处理、进行中、阻塞」三种。「已解决」的意思是已经修好、等验证后再关闭，不算待跟进。

上周新建的 P1 工单一共 5 张：

| 编号 | 状态 | 新建时间 | 标题 |
|---|---|---|---|
| APP-42 | 阻塞 | 11-24 09:30 | 导出周报时接口超时 |
| OPS-10 | 已关闭 | 11-24 16:00 | 数据库主从切换演练 |
| APP-45 | 已解决 | 11-25 10:30 | 报表导出偶发 500 错误 |
| OPS-7 | 进行中 | 11-26 14:00 | 报表服务扩容到两个实例 |
| APP-46 | 待处理 | 11-29 21:40（周日晚上） | 移动端审批推送丢失 |

按团队约定，答案是 APP-42、APP-46、OPS-7 三张。

模型多算的那张是 APP-45。它最后的说明里写着「APP-45 状态为已解决但尚未关闭」。说实话，这个理解字面上说得通：「已解决」确实不等于「已关闭」。错的不是模型的语文，而是它根本不知道我们团队怎么定义「没关闭」。

这类定义在每个团队里都有：「本月」按自然月还是按财务月，「活跃用户」是登录过还是下过单，「逾期」从截止日当天算还是第二天算。团队里的人天天在用，觉得不言自明；可一旦没写下来，模型就只能猜。

OpenAI 的 [Function calling 指南](https://developers.openai.com/api/docs/guides/function-calling)里有个很好用的检查办法，叫「实习生测试」（Pass the intern test）：

> Can an intern/human correctly use the function given nothing but what you gave the model?

只把工具的名字、说明和参数交给一个新来的实习生，他能不能把这个工具用对？拿通用 SQL 工具来试：说明里只有表名和列名，实习生不会知道「已解决」算不算没关闭，也不会知道状态字段存的是中文还是英文。人都答不上来的问题，就别指望模型能答对。

## 二、两种工具设计

### 通用查询：一个工具接收任意 SQL

```csharp
AIFunctionFactory.Create(QueryDatabase, name: "query_database",
    description: "对工单数据库执行 SQL 查询并返回结果。数据库是 SQLite，表 tickets 的列：" +
                 "id, project, title, status, priority, assignee, due_date, created_at, updated_at。");

public object QueryDatabase([Description("要执行的 SQL 语句")] string sql)
{
    using var connection = store.OpenReadOnly(); // 只读连接：写语句会被拒绝
    // …… 执行 sql，返回 { columns, rows }，出错时返回 { error }
}
```

`AIFunctionFactory.Create` 是 Microsoft.Extensions.AI 里把一个 C# 方法包装成工具的办法：方法名、说明和参数会生成工具定义，随请求一起发给模型。

这个工具里，应用唯一能做的校验是「只读」：写语句会被 SQLite 拒绝。至于这句 SQL 在业务上对不对（日期范围算没算对、状态条件写没写对），应用判断不了。

### 按业务能力拆分：一个工具做一件业务上的事

```csharp
AIFunctionFactory.Create(FindOpenTickets, name: "find_open_tickets",
    description: "查询某一周新建、目前还没关闭（待处理、进行中、阻塞）的工单。日期范围由系统按周一到周日换算。");

public OpenTicketsResult FindOpenTickets(
    [Description("优先级")] Priority priority,
    [Description("哪一周：this_week 本周，last_week 上周")] Week week)
```

两种设计放在一起比较：

| | 通用查询 | 按业务能力拆分 |
|---|---|---|
| 名字 | `query_database` | `find_open_tickets`、`get_ticket` |
| 模型要填的参数 | 一整句 SQL | 优先级（P1/P2/P3）、哪一周（this_week/last_week） |
| 「上周」由谁换算 | 模型 | 应用代码 |
| 「没关闭」由谁定义 | 模型 | 应用代码 |
| 返回 | 原始的列和行 | 工单列表，加上这次用的日期范围和状态定义 |
| 应用能做的校验 | 只读 | 参数类型和取值范围，业务规则写在代码里 |

通用查询的吸引力在于灵活：一个工具，什么都能查。代价是，回答问题所需的全部业务知识都得由模型自己补上，包括表结构、状态值怎么写、日期怎么比较、业务词怎么定义。

## 三、实测：把定义留给模型猜，会发生什么

两种工具共用同一个手写的工具调用循环，系统指令也完全相同：告诉模型今天的日期、一周从周一开始，要求回答的第一行只写工单编号，方便程序核对。标准答案由程序按团队约定逐条判断算出，既不经过模型，也不经过被比较的工具。回答第一行的工单编号多一张、少一张，都算不通过。

模型用的是 mimo-v2.6-flash。样本很小，只能说明这些情况会发生，不代表比例，也不代表其他模型。

我跑了两批，每批每种工具 11 次（1 次单独运行加 10 次重复）：

| 批次 | 工具 | 通过 | 平均工具调用次数 | 平均输入 / 输出 Token |
|---|---|---|---|---|
| A：数据里还没有 APP-45 | 通用查询 | 11/11 | 1.5 | 1249 / 382 |
| A | 业务工具 | 11/11 | 1.0 | 995 / 166 |
| B：加入已解决的 APP-45 | 通用查询 | **0/11** | 1.9 | 1390 / 497 |
| B | 业务工具 | **11/11** | 1.0 | 1048 / 181 |

（A 批时，系统指令还没有「第一行只写编号」这条要求，有 4 次被旧的核对代码误判。我人工看过，这 4 次都是对的，表里按人工核对计。）

A 批说明了一件容易被忽略的事：**没有边界情况的时候，通用工具看起来完全没问题。** 一旦数据里出现「已解决」这种需要团队约定才能判断的状态，通用工具就一次都没答对，业务工具不受影响。

通过率之外，模型具体写的 SQL 更能说明问题：

- 通用工具这 22 次运行一共写了 38 句 SQL，按文本逐字比较有 31 种不同写法。
- 有 9 次，第一句 SQL 里猜了英文状态值 `'closed'` 或 `'resolved'`，可库里存的是中文。其中 4 次只写了 `status != 'closed'`，这个条件等于没写，模型看到结果不对，才换成中文重查。
- 有 9 次中途专门查了一次「状态有哪些取值」，A 批 2 次，B 批 7 次。
- B 批 11 次里，SQL 排除了「已解决」的只有 1 次，就是前言里那一次。模型随后又查了两次，自己把 APP-45 加了回去：

```sql
-- 第 1 句：结果是对的，返回 APP-42、APP-46、OPS-7
SELECT ... FROM tickets WHERE priority = 'P1'
  AND created_at >= '2026-11-23' AND created_at < '2026-11-30'
  AND status NOT IN ('已关闭', '关闭', 'closed', '已解决', 'resolved') ORDER BY id

-- 第 2 句：看看都有哪些状态
SELECT status, COUNT(*) FROM tickets WHERE priority = 'P1'
  AND created_at >= '2026-11-23' AND created_at < '2026-11-30' GROUP BY status

-- 第 3 句：专门把「已解决」的查出来，然后算进了答案
SELECT id, title, status, assignee, due_date FROM tickets WHERE priority = 'P1'
  AND created_at >= '2026-11-23' AND created_at < '2026-11-30' AND status = '已解决'
```

业务工具这边，22 次每次都只调用 1 次 `find_open_tickets`，参数每次都是 `{"priority":"P1","week":"last_week"}`。

这组对比里，我觉得最值得记住的是「写法的多少」。同一个问题重复问，模型每次填的参数五花八门，说明工具留给它的自由度太大，它在替你做本该由你做的决定。好的工具，同一个问题每次的调用参数应该基本一样。

也要说明一点：把「没关闭」的定义写进通用工具的说明或系统指令，模型多半会照做。但那仍然是在请模型遵守；写进工具代码，才是每次都会执行。

## 四、C# 实现：把业务规则写进工具

### 名字和说明：说清做什么，把定义写出来

`find_open_tickets` 这个名字直接说明了它做的业务动作。说明里写出了团队约定：「没关闭」是哪三种状态，日期范围按周一到周日换算。

Anthropic 在 [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) 里的建议说的是同一件事：写工具说明时，想象你在向一个新同事介绍它，把你脑子里默认的东西都写出来，包括「definitions of niche terminology」（专有术语的定义）。

### 参数：只留业务上要选的，用枚举限定取值

```csharp
[JsonConverter(typeof(JsonStringEnumConverter<Priority>))]
public enum Priority { P1, P2, P3 }

[JsonConverter(typeof(JsonStringEnumConverter<Week>))]
public enum Week
{
    [JsonStringEnumMemberName("this_week")] ThisWeek,
    [JsonStringEnumMemberName("last_week")] LastWeek,
}
```

枚举（enum）就是参数只能从几个固定值里选。C# 方法的参数类型用了枚举，Microsoft.Extensions.AI 生成的参数 Schema 里就会带上 `enum`，模型看到的是这样：

```json
"properties": {
  "priority": { "description": "优先级", "type": "string", "enum": ["P1", "P2", "P3"] },
  "week": { "description": "哪一周：this_week 本周，last_week 上周", "type": "string", "enum": ["this_week", "last_week"] }
},
"required": ["priority", "week"],
"additionalProperties": false
```

这样做有两个好处：模型不用猜取值的写法，只能从列出来的值里选；就算模型传了个枚举之外的值（比如 `"high"`），参数在反序列化时就会被拒绝，根本到不了工具代码。项目里有一条测试专门验证这一点。

OpenAI 的指南里也有对应的建议：「Use enums and object structure to prevent invalid states」，用枚举和对象结构排除不合法的状态。

还要注意参数里**没有**什么：没有开始日期和结束日期。今天是哪天、一周从周几开始，应用都知道，就不该让模型来填。指南里的说法是「Don't make the model fill arguments you already know」，你已经知道的参数，别让模型填。

### 实现：日期换算和状态集合都在代码里

```csharp
/// <summary>业务定义：这三种状态算「没关闭」。已解决、已关闭都不算。</summary>
public static readonly string[] OpenStatuses = ["待处理", "进行中", "阻塞"];

public (DateOnly From, DateOnly To) WeekRange(Week week)
{
    var monday = today.AddDays(-(((int)today.DayOfWeek + 6) % 7));   // 本周一
    if (week == Week.LastWeek)
    {
        monday = monday.AddDays(-7);
    }

    return (monday, monday.AddDays(6));   // 周一到周日
}
```

查询时日期用左闭右开：大于等于开始日，小于结束日的下一天。

```sql
WHERE priority = $priority
  AND status IN ($s0, $s1, $s2)
  AND created_at >= $from AND created_at < $to   -- $to 是周日的下一天
```

这里有个很容易写错的地方。`created_at` 存的是「2026-11-29 21:40」这样的字符串，如果写成 `created_at <= '2026-11-29'`，周日晚上新建的 APP-46 就会被漏掉，因为按字符串比较，「2026-11-29 21:40」比「2026-11-29」大。这条也写进了测试：业务工具「周日晚上新建的工单也算上周」，通用工具「用小于等于周日比较会漏掉周日晚上的工单」。用通用工具时，这种细节每次都要靠模型自己写对；放进业务工具，写对一次就够了。

### 返回值：把应用是怎么理解这次查询的，一起交回去

通用工具返回的是原始的列和行。业务工具的返回值多了几个字段：

```json
{
  "week": "上周",
  "createdBetween": "2026-11-23 ~ 2026-11-29",
  "openStatuses": "待处理、进行中、阻塞",
  "count": 3,
  "tickets": [
    { "id": "APP-42", "title": "导出周报时接口超时", "status": "阻塞", "assignee": "陈晨", "createdAt": "2026-11-24 09:30" },
    { "id": "OPS-7", "title": "报表服务扩容到两个实例", "status": "进行中", "assignee": "周强", "createdAt": "2026-11-26 14:00" },
    { "id": "APP-46", "title": "移动端审批推送丢失", "status": "待处理", "assignee": "赵敏", "createdAt": "2026-11-29 21:40" }
  ]
}
```

`createdBetween` 和 `openStatuses` 告诉模型：应用把「上周」理解成了哪几天，把哪些状态算作没关闭。模型拿到这些，在回答里就能把口径说清楚，比如「上周（2026-11-23 至 11-29）新建的 P1 工单中共有 3 张尚未关闭」。用户看到口径，也能判断这个结果是不是自己想要的。

`count` 直接给出数量，模型就不用自己去数。

### 业务规则写成测试

规则写进了代码，就能用测试来守。这两个工具我一共写了 10 条业务断言，全部不调用模型，例如：

- 上周按周一到周日换算
- 周日晚上新建的工单也算上周
- 已关闭和已解决的工单都不算没关闭
- 枚举外的优先级在参数反序列化时就被拒绝
- 通用工具拒绝写语句

规则留给模型去猜的话，就没法这样测，只能一遍遍地跑模型，看它这次猜得对不对。

## 五、通用查询工具什么时候还能用

这篇不是说通用查询工具一律不能用。它适合的场景是：问题本身就没有固定的业务定义，用的人能看懂 SQL、自己判断结果对不对，比如开发者自己做临时的数据分析。

如果是给业务用户用的 Agent，问题里的「上周」「没关闭」「逾期」都有团队约定，答案还要直接拿去用，那么这些约定就应该写进工具。

按业务能力拆分，也不等于每张表、每个接口都包成一个工具。Anthropic 那篇文章专门提醒过：工具多了不一定更好，一个常见的错误是把现有的 API 端点原样包成工具（「tools that merely wrap existing software functionality or API endpoints」）。拆分的单位是「业务上要做的一件事」，比如「查某周还没关闭的工单」。OpenAI 的指南也建议，总是连着调用的几个函数，干脆合并成一个；一轮对话开始时可用的工具，尽量少于 20 个（它自己也说只是一个软性建议）。

## 总结

工具的名字、参数和返回值，就是你把业务规则交给模型的方式。规则不写进工具，模型就只能猜；猜对了是运气，猜错了，它的回答还会显得很有道理。

设计一个工具时，可以逐条检查：

1. **实习生测试**：只看工具的名字、说明和参数，一个新人能不能用对？他会问你什么问题，就把答案写进去。
2. **业务词有没有定义**：问题里的「上周」「没关闭」这类词，工具说明或代码里有没有给出明确的定义？
3. **参数能不能少一点**：应用已经知道的（今天的日期、当前用户），不要让模型填；能枚举的，用枚举。
4. **返回值有没有带上口径**：把应用这次怎么理解查询（日期范围、状态定义）一起返回。
5. **规则有没有测试**：业务规则在代码里，就为它写不调用模型的测试，边界情况（周日晚上、已解决）要单独测。
6. **重复跑几次，看参数**：同一个问题跑上 10 次，看模型每次填的参数一不一样。写法五花八门，说明工具把本该由你做的决定交给了模型。

一句话：业务规则要写进工具，不要留给模型猜。

这个主题也录了视频：[Agent 工程实战 03](https://www.bilibili.com/video/BV1QYUTzCEuv/)；完整代码在 [agent-engineering-dotnet](https://github.com/JerryLuo5799/agent-engineering-dotnet/tree/main/episodes/ep03-tool-design?wt.mc_id=MVP_324329)。

上一篇：[Agent 工程实战（二）：模型的输出，什么时候能交给下游？](/2026/12/07/agent-engineering-02-output-to-downstream/)

下一篇：[Agent 工程实战（四）：多步工具调用什么时候该停？](/2026/12/14/agent-engineering-04-when-to-stop/)
