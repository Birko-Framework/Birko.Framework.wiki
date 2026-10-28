# AI and LLM

<!-- verify:context
using Birko.AI;
using Birko.AI.Providers;
using Birko.AI.Models;
using Birko.AI.Tools;
using Birko.AI.Agents;
ILlmProvider inner = null!;
ILlmProvider provider = null!;
public class StockLevelTool : Tool
{
    public override string Name => "stock_level";
    public override string Description => "";
    public override object? InputSchema => null;
    public override Task<string> ExecuteAsync(string w, Dictionary<string, object> i, CancellationToken c = default) => Task.FromResult("");
}
public class StockAgent : Agent
{
    public StockAgent(ILlmProvider llm, AgentOptions? options = null) : base(llm, options) { }
    protected override string SystemPrompt => "";
}
-->

One interface over fifteen LLM providers, tools the model can call, agents that loop until the job is
done, and the guard rails — rate limits, circuit breakers, spend tracking — you want before any of it
runs unattended.

## The providers

`Birko.AI.Providers` ships: **Claude**, **OpenAI**, **Gemini**, **Azure OpenAI**, **Ollama**,
**DeepSeek**, **Mistral**, **Groq**, **OpenRouter**, **GitHub Copilot**, **LM Studio**, **llama.cpp**,
**vLLM**, **SGLang**, **Z.AI**.

Anything OpenAI-compatible can reuse `OpenAiCompatibleProviderBase`, so a new endpoint is usually a
small subclass rather than a new integration.

## Calling a model

Providers are created through a factory, so the choice can come from configuration rather than code.
**Register the built-in providers once at start-up** — the factory starts empty:

```csharp
using Birko.AI.Factories;

ProviderRegistration.RegisterAll();                    // once, at start-up

var provider = LlmProviderFactory.Create("claude", new Dictionary<string, string>
{
    ["apiKey"] = Environment.GetEnvironmentVariable("ANTHROPIC_API_KEY") ?? "",
    ["model"]  = "claude-sonnet-4-6",
});                                                    // the name is case-insensitive

var response = await provider.SendMessageAsync(
    messages:     new List<Message> { new() { Role = "user", Content = "Summarise this." } },
    tools:        new List<Tool>(),
    systemPrompt: "You are concise.");

var text = string.Concat(response.Content?.Where(b => b.Type == "text").Select(b => b.Text) ?? []);
```

Each provider reads its own keys — `apiKey`, `model`, `baseUrl` for most; `endpoint` and `deployment`
for Azure; Ollama and llama.cpp need no key. Omit `model` and you get the provider's default.

⚠️ **A failed call returns, it does not throw.** Check `response.Failure` / `response.ErrorMessage`;
`response.IsTransient` and `response.RetryAfter` tell you whether waiting will help.

### Streaming

`SendMessageStreamingAsync` takes the same arguments and hands back a stream of text chunks:

```csharp
await using var streaming = await provider.SendMessageStreamingAsync(
    new List<Message> { new() { Role = "user", Content = "Write a haiku." } },
    new List<Tool>(),
    "You are a poet.");

if (streaming.Error is null)
{
    await foreach (var chunk in await streaming.GetStreamAsync())
        Console.Write(chunk);

    var usage = streaming.Usage;        // token counts, once the stream has finished
}
```

Dispose the response — it holds the HTTP connection open until you do.

### Registering your own

<!-- verify:skip MyProvider is written by the reader -->
```csharp
LlmProviderFactory.Register("my-provider", config => new MyProvider());

if (LlmProviderFactory.IsRegistered("my-provider"))
    var p = LlmProviderFactory.Create("my-provider");
```

Implement `ILlmProvider` — `Name`, `MessageCallback`, `SendMessageAsync`, `SendMessageStreamingAsync`.
That is the whole contract, and it is what makes a stub provider easy in tests.

## Tools — letting the model call your code

A tool is a name, a description, a JSON schema for its input, and one method. The model decides when
to call it; you decide what it does:

```csharp
public class StockLevelTool : Tool
{
    public override string Name        => "stock_level";
    public override string Description => "Returns how many units of a SKU are in stock.";

    public override object? InputSchema => new
    {
        type       = "object",
        properties = new { sku = new { type = "string", description = "The product SKU" } },
        required   = new[] { "sku" },
    };

    public override Task<string> ExecuteAsync(
        string workingDirectory, Dictionary<string, object> input, CancellationToken cancellationToken = default)
    {
        var sku = input["sku"]?.ToString();
        return Task.FromResult(sku == "W-100" ? "42" : "0");
    }
}
```

Pass it in `tools:` and the response may come back with `StopReason == "tool_use"` and a
`ContentBlock { Type = "tool_use", Name, Input, Id }`. You *can* run that loop yourself — call the
tool, append a `tool_result`, call the model again — but that loop is exactly what an agent is.

💡 Return errors as text (`"Error: …"`) rather than throwing. The model reads the result, and a clear
error message lets it correct itself on the next turn.

## Agents

An agent is a system prompt, a tool set, and that loop. `Birko.AI` holds the base class;
`Birko.AI.Agents` holds the catalogue.

### Writing one

Override the prompt and, if you want, the tools:

```csharp
public class StockAgent : Agent
{
    public StockAgent(ILlmProvider llm, AgentOptions? options = null) : base(llm, options) { }

    protected override string SystemPrompt =>
        "You answer stock questions. Use the stock_level tool; never guess a number.";

    protected override List<Tool> CreateTools() => new() { new StockLevelTool() };
}
```

The default `CreateTools()` gives a coding agent's kit — list, read, write, edit and search files, run
a command, display text, ask the user — all confined to `AgentOptions.WorkingDirectory`.

### Running one

```csharp
var agent = new StockAgent(provider, new AgentOptions { MaxIterations = 5, Interactive = false });
agent.SetMessageCallback((type, content) => Console.WriteLine($"[{type}] {content}"));

var result = await agent.RunWithOutcomeAsync("How many W-100 do we have?");

if (result.IsCompleted)
    Console.WriteLine(result.Conversation.Last().GetText());
else
    Console.WriteLine($"Stopped: {result.Outcome} {result.Detail}");
```

`RunWithOutcomeAsync` says **why** it stopped — `Completed`, `LlmFailed`, `MaxIterationsReached`,
`Truncated`, `StoppedByHook`, … — so a caller can tell "done" from "gave up". `ContinueWithOutcomeAsync`
adds a user turn to an existing conversation; `ResumeWithOutcomeAsync` picks one up after a restart.

`agent.Hooks` (an `AgentHooks` subclass) sees every iteration and every tool call, and can stop the run
or inject a message — the place for approvals, audit logs and budget checks.

### The catalogue

`AgentRegistration.RegisterAll()` registers the providers *and* the agents, then `AgentFactory` makes
them by name:

```csharp
using Birko.AI.Factories;

AgentRegistration.RegisterAll();

var coder = AgentFactory.Create(provider,
    new AgentOptions { WorkingDirectory = @"C:\work\repo", Interactive = false },
    agentType: "csharp");
```

| Agent type(s) | Does |
|---|---|
| `coding`, plus `csharp`, `typescript`, `python`, `react`, `angular`, `cpp`, `php`, `html`, `css`, … | reads and edits code in its language |
| `debug`, `refactor`, `test`, `documentation` (aliases `debugging`, `refactoring`, `testing`, `docs`) | a coding agent with one job |
| `diagramming` (`diagram`) | produces diagrams |
| `media`, `image`, `svg`, `bitmap` | image and media work |

`OrchestratorAgent` is not in the factory: it is an **abstract base** for your own planner agent, with
guidance prompts and JSON-extraction helpers for turning a model's plan into steps.

## Orchestration — when one prompt is not enough

`Birko.AI.Orchestration` is the scaffolding for multi-step work: an `ImplementationPlan` of steps,
a dispatcher that hands a step to an agent, and an analyser that works out which steps can run side
by side.

```csharp
using Birko.AI.Orchestration.Models;
using Birko.AI.Orchestration.Services;

var plan = new ImplementationPlan
{
    TaskDescription = "Add a stock endpoint",
    Steps =
    {
        new() { Index = 0, Title = "Model",    FilesToCreate = { "Stock.cs" } },
        new() { Index = 1, Title = "Endpoint", FilesToModify = { "Stock.cs", "Api.cs" } },
        new() { Index = 2, Title = "Docs",     FilesToCreate = { "README.md" } },
    },
};

var groups = new StepDependencyAnalyzer().AnalyzeParallelGroups(plan);
// [[Model, Docs], [Endpoint]] — Endpoint touches a file Model creates, Docs touches nothing shared
```

`ITaskDispatcher` is the seam between planning and execution. `DirectTaskDispatcher` runs a
`TaskAssignment` in-process; implement the interface to put assignments on a queue instead — see
[[Workflow and Background Jobs]]. `StepValidationService` checks a finished step (files exist,
expected content present) before the plan advances.

## Keeping it from costing too much

`Birko.AI.Resilience` wraps any provider. `TrackedLlmProvider` *is* an `ILlmProvider`, so it drops in
wherever the inner one was:

```csharp
using Birko.AI.Resilience.Configuration;
using Birko.AI.Resilience.Services;
using Microsoft.Extensions.Logging.Abstractions;

var limiter = new ProviderRateLimiter(new RateLimitConfiguration
{
    Enabled        = true,
    ProviderLimits = { new() { Provider = "claude", RequestsPerMinute = 50 } },
});

var costs = new CostTrackingService(new CostTrackingConfiguration
{
    Pricing = { new() { Provider = "claude", InputPricePerMillionTokens = 3, OutputPricePerMillionTokens = 15 } },
    Budget  = { DailyBudgetUsd = 20 },
}, NullLogger<CostTrackingService>.Instance);

ILlmProvider tracked = new TrackedLlmProvider(inner, limiter, costs);

var budget = await costs.CheckBudgetAsync();
if (!budget.IsWithinBudget) { /* stop the loop */ }
```

- **rate limiting** — `TrackedLlmProvider` waits out the window rather than letting the provider
  return 429s
- **cost tracking** — every call is priced from the token counts and recorded
- **circuit breaker** — `ProviderCircuitBreaker` counts consecutive failures per provider; check
  `CanRetry(name)` before you call, and `RecordSuccess` / `RecordFailure` after

⚠️ The second constructor argument is the **rate limiter**, not the cost tracker. Pass `null` to skip
one.

### Remembering it across restarts

Out of the box the usage log and the breaker state live in memory. `Birko.AI.Resilience.Data` keeps
them in **any Birko store**, so spend survives a deploy and a tripped breaker stays tripped:

```csharp
using Birko.AI.Resilience.Data.Models;
using Birko.AI.Resilience.Data.Stores;
using Birko.AI.Resilience.Configuration;
using Birko.AI.Resilience.Services;
using Microsoft.Extensions.Logging.Abstractions;

var usage   = new StoreUsageRepository(new AsyncInMemoryStore<UsageRecordModel>());
var breaker = new ProviderCircuitBreaker(
    failureThreshold: 3,
    openDuration:     TimeSpan.FromMinutes(5),
    store:            new StoreCircuitBreakerStore(new AsyncInMemoryStore<CircuitBreakerStateModel>()));

await breaker.LoadPersistedStateAsync();

var costs = new CostTrackingService(new CostTrackingConfiguration(),
    NullLogger<CostTrackingService>.Instance, usage);
```

Swap `AsyncInMemoryStore` for a SQL or MongoDB async store and nothing else changes.

## Layout

```
Birko.AI.Contracts      ILlmProvider, Message, Tool, AgentOptions — zero dependencies
  └─ Birko.AI           Agent base, hooks, AgentFactory, default tools
      ├─ .Providers     the fifteen
      ├─ .Agents        the catalogue above
      ├─ .Orchestration plans, dispatch, step validation
      └─ .Resilience    rate limit, circuit breaker, cost
          └─ .Data      the above, persisted in a Birko store
```

Depend on **`Birko.AI.Contracts`** alone if you only need to accept an `ILlmProvider` — it pulls
nothing else in.

## Next

- [[Workflow and Background Jobs]] — running agent work off the request thread
- [[Communication]] — the HTTP layer underneath
