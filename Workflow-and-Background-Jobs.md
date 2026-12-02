# Workflow and Background Jobs

<!-- verify:context
using Microsoft.Extensions.DependencyInjection;
public class Order
{
    public decimal Total { get; set; }
    public bool Paid { get; set; }
    public string? TrackingNumber { get; set; }
}
public class SendEmailJob : IJob
{
    public Task ExecuteAsync(JobContext context, CancellationToken cancellationToken = default)
        => Task.CompletedTask;
}
public class InvoiceInput { public Guid OrderGuid { get; set; } }
public class InvoiceJob : IJob<InvoiceInput>
{
    public Task ExecuteAsync(InvoiceInput input, JobContext context, CancellationToken cancellationToken = default)
        => Task.CompletedTask;
}
public class CleanupJob : IJob
{
    public Task ExecuteAsync(JobContext context, CancellationToken cancellationToken = default)
        => Task.CompletedTask;
}
IServiceCollection services = null!;
var workflow = new WorkflowBuilder<Order>("Orders").InitialState("New").State("New").And().Build();
var instance = WorkflowInstance<Order>.Create(workflow, new Order());
var engine = new WorkflowEngine();
-->

Two separate things that often appear together: **jobs** run work later, **workflows** track what
state something is in. Both persist to the same backends as [[Data and Stores]], and both run fine
in-memory for tests.

---

# Background jobs

Enqueue work now, run it elsewhere — after the request returns, after a delay, on another node, or
every five minutes.

## A job is one method

```csharp
public class SendEmailJob : IJob
{
    public Task ExecuteAsync(JobContext context, CancellationToken cancellationToken = default)
    {
        // context.JobGuid, context.AttemptNumber, context.Metadata
        return Task.CompletedTask;
    }
}
```

A job that needs data implements `IJob<TInput>`; the input is serialised (JSON by default) into the
queue and handed back to you:

```csharp
public class InvoiceInput { public Guid OrderGuid { get; set; } }

public class InvoiceJob : IJob<InvoiceInput>
{
    public Task ExecuteAsync(InvoiceInput input, JobContext context, CancellationToken cancellationToken = default)
        => Task.CompletedTask;
}
```

## Hosting it in an ASP.NET Core or worker app

`Birko.BackgroundJobs.Hosting` wires everything — queue, dispatcher, processor loop, recurring
scheduler — as hosted services. Register your jobs in DI and you are done:

```csharp
using Birko.BackgroundJobs.Hosting;

services.AddTransient<SendEmailJob>();
services.AddTransient<InvoiceJob>();

services.AddBackgroundJobs(o =>
{
    o.Queue.MaxConcurrency  = 8;
    o.Queue.PollingInterval = TimeSpan.FromSeconds(2);
    o.Queue.RetryPolicy     = new RetryPolicy { MaxRetries = 5, BaseDelay = TimeSpan.FromSeconds(10) };
});

services.AddRecurringJob<CleanupJob>("nightly-cleanup", TimeSpan.FromHours(24));
```

Jobs are resolved from a **fresh DI scope per execution**, so a job can take a scoped `DbContext`-style
dependency in its constructor.

Then anywhere in your app, enqueue through the `JobDispatcher` singleton:

```csharp
using Birko.BackgroundJobs.Processing;

JobDispatcher jobs = null!;     // injected

var id = await jobs.EnqueueAsync<SendEmailJob>();
await jobs.EnqueueAsync<InvoiceJob, InvoiceInput>(new InvoiceInput { OrderGuid = Guid.NewGuid() });
await jobs.ScheduleAsync<SendEmailJob>(TimeSpan.FromMinutes(30));         // run later
await jobs.EnqueueOnAsync<SendEmailJob>("emails");                        // a named queue
await jobs.EnqueueWithPriorityAsync<SendEmailJob>(priority: 10);

var status = await jobs.GetStatusAsync(id);                               // Pending, Processing, Completed, Dead, …
await jobs.CancelAsync(id);
```

## Where the queue lives

`AddBackgroundJobs` defaults to `InMemoryJobQueue` — fine for tests and a single process, gone on
restart. For anything that must survive a restart, register a persistent `IJobQueue` **before**
`AddBackgroundJobs`; it keeps yours:

```csharp
using Birko.BackgroundJobs.Hosting;
using Birko.BackgroundJobs.SQL;
using Birko.Data.SQL.Connectors;
using Birko.Data.SQL.PostgreSQL.Stores;

var settings = new PostgreSqlSettings("db.local", "shop", "app", "secret");

services.AddSingleton<IJobQueue>(new SqlJobQueue<PostgreSQLConnector>(settings));
services.AddBackgroundJobs();
```

Backends: **SQL** (any of the providers) · **MongoDB** · **RavenDB** · **ElasticSearch** · **CosmosDB** ·
**Redis** · **JSON** · **XML**. The API above does not change.

💡 Running several nodes? Register an `IJobLockProvider` too (`SqlJobLockProvider`, or
`FileJobLockProvider` on one machine) so only **one** node's recurring scheduler enqueues each
occurrence. The processors can all run — a job is claimed by exactly one of them.

## Retries

A failed job — one that throws — is retried with backoff until it runs out of attempts, then marked
`Dead`:

```csharp
var policy = new RetryPolicy
{
    MaxRetries            = 5,
    BaseDelay             = TimeSpan.FromSeconds(30),
    MaxDelay              = TimeSpan.FromHours(1),
    UseExponentialBackoff = true,          // 30 s, 60 s, 120 s, … capped at 1 h
};

var third = policy.GetDelay(3);            // what attempt 3 will wait

var once = new JobDescriptor { JobType = typeof(SendEmailJob).AssemblyQualifiedName!, MaxRetries = 0 };
```

`JobDescriptor.MaxRetries` overrides the policy for one job; `RetryPolicy.None` turns retries off.

## Without a host

Everything above is plain classes, so a console app or a test can drive it directly:

```csharp
using Birko.BackgroundJobs.Processing;

var queue      = new InMemoryJobQueue(new SystemDateTimeProvider());
var dispatcher = new JobDispatcher(queue, new SystemDateTimeProvider());
var executor   = new JobExecutor(type => Activator.CreateInstance(type)!);
var processor  = new BackgroundJobProcessor(queue, executor, new JobQueueOptions { MaxConcurrency = 2 });

await dispatcher.EnqueueAsync<SendEmailJob>();

using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));
var loop = processor.RunAsync(cts.Token);     // dequeues and executes until cancelled

var scheduler = new RecurringJobScheduler(queue, new SystemDateTimeProvider());
scheduler.Register<CleanupJob>("cleanup", TimeSpan.FromMinutes(5));
var ticks = scheduler.RunAsync(cts.Token);
```

---

# Workflows

A state machine with guards and actions, for things that move through defined states — an order, an
approval, a document.

```csharp
var workflow = new WorkflowBuilder<Order>("Orders")
    .InitialState("New")
    .State("New").And()
    .State("Paid").And()
    .State("Shipped").IsFinal().And()
    .Transition("pay",  "New",  "Paid").And()
    .Transition("ship", "Paid", "Shipped").And()
    .Build();

var instance = WorkflowInstance<Order>.Create(workflow, new Order());

var result = await new WorkflowEngine().FireAsync(workflow, instance, "pay");

if (result.IsSuccess)
    Console.WriteLine(instance.CurrentState);   // "Paid"
```

Firing a trigger that isn't valid from the current state fails rather than moving — check
`result.IsSuccess`, or `IsNotFound` / `IsDenied` for why.

## Guards and actions

A **guard** decides whether a transition may happen, given the data. An **action** runs as it
happens. States have **entry and exit** actions too:

```csharp
var orders = new WorkflowBuilder<Order>("Orders")
    .InitialState("New")
    .State("New").And()
    .State("Paid")
        .OnEntry((i, ct) => { Console.WriteLine($"paid {i.Data.Total}"); return Task.CompletedTask; })
        .And()
    .State("Shipped").IsFinal().And()
    .Transition("pay", "New", "Paid")
        .Guard(i => i.Data.Total > 0m, "An empty order cannot be paid")
        .Action((i, ct) => { i.Data.Paid = true; return Task.CompletedTask; })
        .And()
    .Transition("ship", "Paid", "Shipped")
        .Guard(i => i.Data.TrackingNumber is not null, "No tracking number yet")
        .And()
    .Build();

var order = WorkflowInstance<Order>.Create(orders, new Order { Total = 0m });
var denied = await engine.FireAsync(orders, order, "pay");

if (denied.IsDenied)
    Console.WriteLine(string.Join("; ", denied.DenialReasons));   // "An empty order cannot be paid"
```

`engine.GetPermittedTriggers(definition, instance)` lists what can fire *now* — exactly what a UI needs
to decide which buttons to show.

`new WorkflowEngine((change, workflowName, instanceGuid) => …)` gets a callback on every state change,
and `instance.History` keeps the full trail.

## Persisting instances

`IWorkflowInstanceStore<TData>` keeps instances between requests. `FactoryWorkflowInstanceStore` runs over any
backend's store factory; here the JSON-file backend, and the calls are identical on SQL, MongoDB, RavenDB,
ElasticSearch, CosmosDB, XML and InMemory:

```csharp
using Birko.Data.JSON.Stores;
using Birko.Data.Stores;
using Birko.Workflow.Stores;

var factory = StoreFactory.Create("Json", "data/workflows", p => p.AddJson());
var instances = new FactoryWorkflowInstanceStore<Order>(factory);

await instances.SaveAsync(workflow.Name, instance);

var loaded = await instances.LoadAsync(instance.InstanceGuid);
var unpaid = await instances.FindByStateAsync(workflow.Name, "New");
```

SQL is the same with that backend's factory: `StoreFactory.Create("PostgreSQL", connectionString, p => p.AddPostgreSQL())`.

⚠️ All workflows share one table or collection per backend, so **every query takes the workflow name**.
Saving an instance under a different name than it was stored with is refused rather than silently
relabelling somebody else's row.

`AddWorkflowEngine()` (in `Birko.Workflow.Extensions`) registers the engine in DI.

## Diagrams

A workflow can draw itself as **Mermaid** or **DOT** — a cheap way to review a state machine with
someone who does not read C#:

```csharp
using Birko.Workflow.Visualization;

string mermaid = new MermaidDiagramGenerator().Generate(workflow);
string dot     = new DotDiagramGenerator().Generate(workflow);
```

Paste the Mermaid output into any GitHub issue or wiki page and it renders:

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Paid : pay
    Paid --> Shipped : ship
    Shipped --> [*]
```

---

# Putting them together

The common shape: a workflow action **enqueues a job** rather than doing slow work inside the
transition, so the state change commits fast and the email, invoice or AI call happens in the
background with retries.

```csharp
using Birko.BackgroundJobs.Processing;

JobDispatcher jobs = null!;     // injected

var flow = new WorkflowBuilder<Order>("Orders")
    .InitialState("New")
    .State("New").And()
    .State("Paid").And()
    .Transition("pay", "New", "Paid")
        .Action((i, ct) => jobs.EnqueueAsync<SendEmailJob>(ct))
        .And()
    .Build();
```

## Next

- [[Data and Stores]] — the backends both of these persist to
- [[AI and LLM]] — long-running agent work belongs on a queue
