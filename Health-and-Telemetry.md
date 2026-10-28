# Health and Telemetry

<!-- verify:context
using Birko.Health;
using Birko.Health.Checks;
using Birko.Health.Data;
using Birko.Telemetry;
public class Product : AbstractModel
{
    public string Name { get; set; } = string.Empty;
}
var runner = new HealthCheckRunner();
-->

Two questions an operator asks of a running service: **is it healthy?** and **what is it doing?**
`Birko.Health` answers the first with checks you can put behind `/health`; `Birko.Telemetry` answers the
second with metrics and traces for every store call, exported through OpenTelemetry.

| Project | Gives you |
|---|---|
| `Birko.Health` | `IHealthCheck`, `HealthCheckRunner`, `HealthReport`, disk and memory checks |
| `Birko.Health.Data` | reachability checks: SQL, MongoDB, ElasticSearch, RavenDB, CosmosDB, InfluxDB, TimescaleDB, Vault, MQTT, SMTP, TCP, WebSocket, SSE |
| `Birko.Health.Redis` | `RedisHealthCheck` |
| `Birko.Health.Azure` | Azure Blob Storage and Key Vault checks |
| `Birko.Health.Data.SQL` | `SchemaDriftHealthCheck` — do the tables still match the models? |
| `Birko.Health.Data.ElasticSearch` | `ElasticSearchMappingDriftHealthCheck` — does the index mapping match? |
| `Birko.Health.Data.IndexManagement` | `IndexDeclarationDriftHealthCheck` — are the declared MongoDB / RavenDB / Cosmos indexes there? |
| `Birko.Health.Security.Grants` | `StaleGrantHealthCheck` — grants naming a role that no longer exists |
| `Birko.Telemetry` | store instrumentation wrappers and a correlation-id middleware |
| `Birko.Telemetry.OpenTelemetry` | `AddBirkoOpenTelemetry()` — OTLP / console exporters wired to Birko's meters |

---

# Health checks

## A check is one method

```csharp
public class QueueDepthCheck : IHealthCheck
{
    public Task<HealthCheckResult> CheckAsync(CancellationToken ct = default)
    {
        var depth = 12;   // ask your queue
        return Task.FromResult(depth < 1000
            ? HealthCheckResult.Healthy($"{depth} queued")
            : HealthCheckResult.Degraded($"{depth} queued — consumers falling behind"));
    }
}
```

Three answers: **Healthy**, **Degraded** (working, but someone should look) and **Unhealthy** (not
working). Each can carry a description, an exception and a `Data` dictionary.

## Register and run

```csharp
var runner = new HealthCheckRunner(defaultTimeout: TimeSpan.FromSeconds(5))
    .Register("disk",   new DiskSpaceHealthCheck("C:\\", warningThresholdMb: 2048), "system", "live")
    .Register("memory", new MemoryHealthCheck(warningThresholdMb: 1024), "system", "live")
    .Register("search", new ElasticSearchHealthCheck("http://localhost:9200"), "db", "ready")
    .Register("broker", new TcpHealthCheck("localhost", 1883), "ready");

var report = await runner.RunAsync();            // every check, concurrently
var ready  = await runner.RunAsync(tag: "ready"); // only the ones tagged "ready"

Console.WriteLine($"{report.Status} in {report.TotalDuration.TotalMilliseconds:F0} ms");
foreach (var (name, result) in report.Entries)
    Console.WriteLine($"  {name}: {result.Status} {result.Description}");
```

`report.Status` is the **worst** entry. Checks run in parallel, each under its own timeout; a check that
throws is reported Unhealthy with the exception attached, so one broken check never hides the others.

Per-check timeout, and what a timeout should mean:

```csharp
runner.Register(new HealthCheckRegistration(
    "slow-report-db",
    () => new TcpHealthCheck("reports.internal", 5432),   // factory: a fresh instance per run
    tags: new[] { "ready" },
    timeout: TimeSpan.FromSeconds(2),
    timeoutStatus: HealthStatus.Degraded));
```

## The built-in checks

Most network checks take a URL or a host and port. SQL takes a connection factory, so it works with
any ADO.NET provider:

```csharp
var sql = new SqlHealthCheck(
    () => new Microsoft.Data.Sqlite.SqliteConnection("Data Source=shop.db"),
    query: "SELECT 1");

var mongo = new MongoDbHealthCheck("localhost", 27017);
var smtp  = new SmtpHealthCheck("mail.example.com", 587);
var vault = new VaultHealthCheck("https://vault.example.com:8200");
```

Where a driver already has a better ping than "open a socket" — MongoDB, MQTT, WebSocket — pass it:

```csharp
var mqtt = new MqttHealthCheck(ct => Task.FromResult(true), "MQTT broker");   // your client's ping
```

## Drift checks: is the database still what the code thinks?

The framework creates tables and indexes on first use, but **never repairs an existing one** — a model
change leaves the old column in place. The drift checks are how you find out before a request does:

| Check | Compares |
|---|---|
| `SchemaDriftHealthCheck(() => connector, entityTypes)` | SQL columns and indexes against the models, plus every index schema-ensure failed to build |
| `ElasticSearchMappingDriftHealthCheck(probes)` | index mappings against the declared ones |
| `IndexDeclarationDriftHealthCheck(probes)` | MongoDB / RavenDB / Cosmos indexes against the `IndexDefinition`s you create them from |
| `StaleGrantHealthCheck(store, roleTable)` | stored grants against the roles configuration still declares |

⚠️ **These report Degraded, never Unhealthy — and "could not compare" is never Healthy.** Drift needs a
human, and an instance with one stale column is still serving. Reporting it Unhealthy would pull it out
of the load balancer, which is how a diagnostic becomes an outage.

## Serving it over HTTP

There is no middleware to install — map an endpoint to the runner:

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Http;

var app = WebApplication.CreateBuilder().Build();

app.MapGet("/health/live", async () =>
{
    var report = await runner.RunAsync(tag: "live");
    return report.Status == HealthStatus.Unhealthy ? Results.StatusCode(503) : Results.Ok();
});

app.MapGet("/health", async () =>
{
    var report = await runner.RunAsync();
    return Results.Json(new
    {
        status = report.Status.ToString(),
        checks = report.Entries.ToDictionary(e => e.Key, e => new { status = e.Value.Status.ToString(), e.Value.Description }),
    }, statusCode: report.Status == HealthStatus.Unhealthy ? 503 : 200);
});
```

💡 Return 503 on **Unhealthy** only. Degraded means "still serving" — a probe that fails on it turns every
drift warning into a restart loop.

---

# Telemetry

## Instrument a store

Wrap any store and every call records a duration, a count and — on failure — an error, plus a trace
span named `{StoreType}.{Operation}`:

```csharp
var inner = new InMemoryStore<Product>();
var store = inner.WithBulkInstrumentation<InMemoryStore<Product>, Product>();

store.Create(new Product { Name = "Widget" });   // recorded
var all = store.Read();                          // recorded
```

There is one wrapper per store shape — `WithInstrumentation`, `WithBulkInstrumentation`,
`WithAsyncInstrumentation`, `WithAsyncBulkInstrumentation` — and the wrapper implements the same
interface, so callers do not change.

💡 C# cannot infer the entity type from the store, so the extension takes both type arguments
explicitly. Constructing the wrapper directly reads the same:
`new AsyncInstrumentedBulkStoreWrapper<AsyncInMemoryStore<Product>, Product>(inner)`.

What gets emitted (`BirkoTelemetryConventions`):

| Name | Kind |
|---|---|
| `Birko.Data.Store` | meter and activity source |
| `birko.store.operation.duration` | histogram |
| `birko.store.operation.count` | counter |
| `birko.store.operation.errors` | counter |
| `birko.store.type`, `birko.store.entity_type`, `birko.store.operation`, `birko.store.bulk` | tags on all of the above |

## Export it with OpenTelemetry

```csharp
using Birko.Telemetry.OpenTelemetry;
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.Hosting;

var builder = WebApplication.CreateBuilder();

builder.Services.AddBirkoTelemetry(o => o.CorrelationIdHeaderName = "X-Correlation-Id");
builder.Services.AddBirkoOpenTelemetry(o =>
{
    o.ServiceName  = "shop-api";
    o.OtlpEndpoint = "http://localhost:4317";        // gRPC; use :4318 for HTTP/protobuf
    o.EnableConsoleTraceExporter = builder.Environment.IsDevelopment();
    o.AdditionalActivitySourceNames.Add("Shop.Orders");
});

var app = builder.Build();
app.UseBirkoCorrelationId();   // reads or creates X-Correlation-Id and echoes it on the response
```

The `Birko.Data.Store` meter and activity source are always subscribed; add your own names through the
`Additional*` lists. A malformed `OtlpEndpoint` fails at startup, not on the first export.

⚠️ **ASP.NET Core request tracing is opt-in** (`EnableAspNetCoreInstrumentation = true`) because it needs
the separate `OpenTelemetry.Instrumentation.AspNetCore` package. The project itself needs
`OpenTelemetry.Extensions.Hosting` and `OpenTelemetry.Exporter.OpenTelemetryProtocol` (plus
`.Exporter.Console` if you use it) — shared projects bring source, not packages.

## Correlation ids

`UseBirkoCorrelationId()` takes the incoming header, or generates a GUID, then puts it in three places:
the current `Activity`'s baggage (`correlation-id`), `HttpContext.Items["CorrelationId"]`, and the response
header. Log it and one id follows a request across services.

## Next

- [[Caching]] — `RedisHealthCheck` belongs beside a Redis cache
- [[SQL Databases]] — the schema the drift check compares against
- [[Security]] — the grants `StaleGrantHealthCheck` reads
