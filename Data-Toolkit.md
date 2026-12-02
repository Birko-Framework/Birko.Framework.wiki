# Data Toolkit

<!-- verify:context
using Birko.Data.Stores;
using Birko.Data.Composition;
using Birko.Data.Patterns.Models;
using Birko.Data.Patterns.Decorators;
using Birko.Data.Patterns.Specification;
using Birko.Data.Repositories;
using Birko.Data.Tenant.Models;
using Birko.Data.InMemory.Stores;
using Birko.Data.Sync;
using Birko.Data.Sync.Stores;
using Birko.Data.Sync.Models;
using Birko.Data.Views;
using Birko.Data.Aggregates.Core;
using Birko.Data.Processors;
using Birko.Data.Tagging;
using Microsoft.Extensions.DependencyInjection;
public class Order : AbstractLogModel, ITenant, ISoftDeletable, IAuditable
{
    public Guid TenantGuid { get; set; }
    public string? TenantName { get; set; }
    public DateTime? DeletedAt { get; set; }
    public Guid? CreatedBy { get; set; }
    public Guid? UpdatedBy { get; set; }
    public Guid CustomerGuid { get; set; }
    public string Number { get; set; } = string.Empty;
    public decimal Total { get; set; }
    public List<OrderLine> Lines { get; set; } = new();
}
public class OrderLine : AbstractModel
{
    public Guid OrderGuid { get; set; }
    public string Sku { get; set; } = string.Empty;
    public int Quantity { get; set; }
}
public class Customer : AbstractModel
{
    public string Name { get; set; } = string.Empty;
}
public class LargeOrder : Specification<Order>
{
    public override System.Linq.Expressions.Expression<Func<Order, bool>> ToExpression() => o => o.Total >= 1000m;
}
public class OrderCsv : CsvProcessor<OrderLine>
{
    public OrderCsv() : base(delimiter: ';') { }
}
public class CurrentUser : IAuditContext
{
    public Guid? CurrentUserGuid => Guid.Empty;
}
IAsyncBulkStore<Order> raw = new AsyncInMemoryStore<Order>();
IAsyncBulkStore<Order> orders = raw;
ITenantContext tenants = new TenantContext();
IAsyncBulkStore<Order> local = null!;
IAsyncBulkStore<Order> remote = null!;
IAsyncSyncKnowledgeItemStore<SyncKnowledgeItem> knowledge = null!;
ITagService tags = null!;
IServiceCollection services = null!;
Guid orderId = Guid.NewGuid();
-->

The store API in [[Data and Stores]] is deliberately small: create, read, update, delete, count. This
page is everything Birko builds **on top of** it — behaviour you add by wrapping a store, and tools that
work against any store.

| Project | What it adds |
|---|---|
| `Birko.Data.Patterns` | decorators (timestamp, audit, soft delete, slug, default, versioning), specifications, paging, unit of work |
| `Birko.Data.Composition` | `StoreWrapperBuilder` — assembles the right decorator chain for a model |
| `Birko.Data.Repositories` | repositories over stores, with DI registration |
| `Birko.Data.ViewModel` | repositories that map a view model to a stored model |
| `Birko.Data.Sync` | one- or two-way synchronisation between two stores; its knowledge store runs on any backend |
| `Birko.Data.Views` (+ 5 backends) | read-only joined and aggregated projections |
| `Birko.Data.Aggregates` | a root entity with its children, flattened and expanded |
| `Birko.Data.Processors` | streaming CSV / XML import, from a file, a ZIP or a URL |
| `Birko.Data.Tagging` | tags attached to any entity |

Migrations are on [[SQL Databases]]; tenancy has its own page, [[Multi-Tenancy]].

---

# Decorators

A decorator is a store that wraps a store. Your code still calls `CreateAsync` / `ReadAsync`; the
wrapper adds behaviour on the way through. Each one is triggered by an **interface on the model**:

| Model implements | Decorator | Does |
|---|---|---|
| `ITimestamped` (any `AbstractLogModel`) | Timestamp | sets `CreatedAt` / `UpdatedAt` |
| `IAuditable` | Audit | sets `CreatedBy` / `UpdatedBy` from an `IAuditContext` |
| `ITenant` | Tenant | scopes every read and write — see [[Multi-Tenancy]] |
| `ISoftDeletable` | SoftDelete | `Delete` sets `DeletedAt`; reads hide deleted rows |
| `ISluggable` | Sluggable | normalises `Slug` and keeps it unique |
| `IDefault` | Default | keeps exactly one row with `IsDefault = true` |
| `IEventSourced` | EventSourcing | records an event for every write |
| `IVersioned` | Versioned | optimistic concurrency on `Version` |

## Let the builder assemble the chain

```csharp
public class Order : AbstractLogModel, ITenant, ISoftDeletable, IAuditable
{
    public Guid TenantGuid { get; set; }
    public string? TenantName { get; set; }
    public DateTime? DeletedAt { get; set; }
    public Guid? CreatedBy { get; set; }
    public Guid? UpdatedBy { get; set; }
    public string Number { get; set; } = string.Empty;
    public decimal Total { get; set; }
}
```

```csharp
IAsyncBulkStore<Order> orders = StoreWrapperBuilder.Build(
    new AsyncInMemoryStore<Order>(),
    clock:         new SystemDateTimeProvider(),
    auditContext:  new CurrentUser(),
    tenantContext: tenants,
    tenantMode:    TenantIsolationMode.Strict);
```

`Build` looks at which interfaces `Order` implements and applies only those decorators — here
Timestamp, Audit, Tenant and SoftDelete. A decorator that needs a context (audit, tenant, event store)
is skipped when you pass `null` for it.

**The order is fixed, and it is the point of the builder** (outermost first):

```
Default → Sluggable → SoftDelete → Tenant → Audit → Timestamp → EventSourcing → your store
```

Getting it wrong by hand produces bugs that look like data corruption: with Tenant *outside* Sluggable,
slug uniqueness was enforced across all tenants and one customer's slug collided with another's; with
EventSourcing *outside* Tenant, a refused cross-tenant write still left an event behind.

⚠️ **`IVersioned` models are refused** with `NotSupportedException`: the builder has no versioning link,
and silently building a chain that never checks `Version` would be worse. Wrap those yourself.

## Wrapping by hand

Every decorator is an ordinary class, so you can compose your own chain:

```csharp
var clock = new SystemDateTimeProvider();

IAsyncBulkStore<Order> chain =
    new AsyncSoftDeleteBulkStoreWrapper<IAsyncBulkStore<Order>, Order>(
        new AsyncTimestampBulkStoreWrapper<IAsyncBulkStore<Order>, Order>(raw, clock),
        clock);

await chain.DeleteAsync(x => x.Total == 0m);   // sets DeletedAt; the rows stay
```

💡 Take the clock as an `IDateTimeProvider` (from `Birko.Time`) rather than calling `DateTime.UtcNow`
in your code, and tests can pin time.

---

# Specifications

A business rule, named once and reused as a filter or as an in-memory check:

```csharp
public class LargeOrder : Specification<Order>
{
    public override System.Linq.Expressions.Expression<Func<Order, bool>> ToExpression()
        => o => o.Total >= 1000m;
}
```

```csharp
var rule  = new LargeOrder();
var big   = await orders.ReadAsync(rule.ToExpression());   // as a store filter
var check = rule.IsSatisfiedBy(new Order { Total = 50m }); // as a plain predicate

var bigOrSmall = rule.Or(new LargeOrder().Not());          // And / Or / Not compose
```

---

# Repositories

A repository sits above a store and is where domain behaviour goes. If you have none, use the store —
the repository adds nothing by itself.

```csharp
public class OrderRepository : AbstractAsyncBulkRepository<Order>
{
    public OrderRepository(IAsyncBulkStore<Order> store) : base(store) { }

    public Task<IEnumerable<Order>> OpenAsync()
        => ReadAsync(x => x.DeletedAt == null && x.Total > 0m);
}
```

<!-- verify:skip MyOrderStore is the reader's concrete store type -->
```csharp
services.AddRepository<MyOrderStore, OrderRepository>();   // scoped by default
```

`Birko.Data.Patterns.Paging.AsyncPagedRepositoryWrapper` adds `ReadPagedAsync(filter, orderBy, page,
pageSize)` returning a `PagedResult<T>` (items, total count, page count) over any bulk repository.

**View-model repositories** (`Birko.Data.ViewModel`) are the same idea with a mapping step: the API
works with a view model, the store with a model, and you implement `MapToModel`. They never write to an
object the store handed back — the stored row is copied before the view model is merged in — so a
cached or in-memory store cannot be changed behind the repository's back.

---

# Sync

Keep two stores in step — a local SQLite file and a server, an on-premises database and a cloud copy:

```csharp
var sync = new AsyncSyncProvider<IAsyncBulkStore<Order>, Order, SyncKnowledgeItem>(
    local, remote, knowledge);

var preview = await sync.PreviewAsync(new SyncOptions());          // what would change
var result  = await sync.SyncAsync(new SyncOptions
{
    Direction      = SyncDirection.Bidirectional,                  // or Upload / Download
    ConflictPolicy = ConflictResolutionPolicy.NewestWins,          // LocalWins, RemoteWins, Custom
    BatchSize      = 100,
});

Console.WriteLine($"{result.Created} created, {result.Updated} updated, {result.Conflicts} conflicts");
```

The **knowledge store** remembers what was synced when, per entity and per `Scope`, which is what makes
the next run incremental. It is `AsyncSyncKnowledgeStore` over any backend's store factory —
`new AsyncSyncKnowledgeStore(factory)`, in `Birko.Data.Sync` — and it does not have to match the stores being synced.

- `NewestWins` compares `UpdatedAt`, so give synced models a timestamp (`AbstractLogModel`) and let the
  Timestamp decorator maintain it.
- `SyncFilterOptions<T>` narrows what is fetched on each side and what may be saved to each side.
- For a multi-tenant model use `TenantSyncProvider` from `Birko.Data.Sync.Tenant` — see [[Multi-Tenancy]].

---

# Views

A view is a **read-only** projection — joined, grouped, aggregated — defined once and run on whichever
backend holds the data:

```csharp
public class CustomerTotals
{
    public Guid? CustomerGuid { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Spent { get; set; }
    public int Orders { get; set; }
}

public class CustomerTotalsView : IViewMapping<CustomerTotals>
{
    public void Configure(ViewDefinitionBuilder<CustomerTotals> view) => view
        .HasName("customer_totals")
        .From<Customer>()
        .Join<Customer, Order, Guid?>(c => c.Guid, o => o.CustomerGuid)
        .Select<Customer, Guid?>(c => c.Guid, v => v.CustomerGuid)
        .Select<Customer, string>(c => c.Name, v => v.Name)
        .GroupBy<Customer, Guid?>(c => c.Guid)
        .Sum<Order, decimal>(o => o.Total, v => v.Spent)
        .Count<Order>(v => v.Orders);
}
```

Then query it through an `IViewStore<TView>` — `QueryAsync(filter, orderBy, limit, offset)`,
`QueryFirstAsync`, `CountAsync`. The implementations are `SqlViewStore`, `MongoViewStore`,
`ElasticSearchViewStore`, `RavenViewStore` and `CosmosViewStore`.

`HasQueryMode` chooses how it runs: `OnTheFly` builds the query each time (a `SELECT … JOIN`, an
aggregation pipeline), `Persistent` reads a view created in the database by an `IViewManager`
(`EnsureAsync`, `RefreshAsync` for materialised views), and `Auto` tries the persistent one first.

`ViewMapRegistry.RegisterFromAssembly(...)` finds every `IViewMapping<T>` at start-up.

---

# Aggregates

An aggregate is a root and the children that only make sense with it — an order and its lines.
`Birko.Data.Aggregates` describes the shape once:

```csharp
public class OrderAggregate : AggregateDefinition<Order>
{
    public OrderAggregate()
    {
        HasMany(o => o.Lines).Via(l => l.OrderGuid);
    }
}
```

`AggregateMapper<T>` (or `new OrderAggregate().CreateMapper()`) then **flattens** a root plus its
children into one `FlattenResult<T>` — the shape a document store or a sync payload wants — and
**expands** one back into the `Insert` / `Update` / `Delete` operations needed to make the relational
side match. You supply an `IRelatedDataProvider` that reads children from your stores.

`.Through<TJunction>(parentFk, childFk)` describes a many-to-many via a junction table. A navigation
registered without `Via` or `Through`, or registered twice, is refused.

---

# Processors — streaming import

Read a large CSV or XML file one record at a time, without loading it whole:

```csharp
public class OrderCsv : CsvProcessor<OrderLine>
{
    public OrderCsv() : base(delimiter: ';')
    {
        OnElementValue = (column, value) =>
        {
            if (column == "0") _item.Sku = value;
            if (column == "1") _item.Quantity = int.Parse(value);
        };
    }
}
```

```csharp
var csv = new OrderCsv();
var lines = new List<OrderLine>();
csv.OnItemProcessedSync = line => lines.Add(line);

using var file = File.OpenRead("orders.csv");
csv.ProcessStream(file);
```

CSV columns arrive by index (`"0"`, `"1"`, …); `SkipFirst` (default `true`) drops the header row.
`XmlProcessor<T>` raises the same callbacks with element names. The record being filled is the
protected `_item`, which is why the mapping lives in a subclass.

Transport decorators wrap a format processor: `ZipProcessor<TProcessor, T>` reads an entry from an
archive, `HttpProcessor<TProcessor, T>` downloads the file first — so "a zipped CSV at this URL" is two
wrappers around `OrderCsv`, not new code.

---

# Tagging

Free-form tags on any entity, scoped per tenant:

```csharp
var urgent = await tags.CreateTagAsync("urgent", color: "#dc2626");

await tags.AttachTagAsync("Order", orderId, urgent.Guid);
await tags.AttachTagByNameAsync("Order", orderId, "wholesale");   // creates it if missing

var onOrder = await tags.GetEntityTagsAsync("Order", orderId);
```

`TagServiceBase` holds the logic; you implement its storage hooks over your own stores and register it
with `services.AddTagService<MyTagService>()`. Implementing `ITaggable` gives a model a static
`TagEntityType`, so the entity-type string is written once.

⚠️ The base re-checks every tag your hooks return against the current tenant. Loading another tenant's
tag by id throws `CrossTenantTagAccessException`; a list silently drops it. Your hooks should still
filter by tenant — the check is a safety net, and it fails loudly so you find the missing filter in
development.

## Next

- [[Multi-Tenancy]] — the tenant decorator in depth
- [[SQL Databases]] — migrations, indexes, transactions
- [[Data and Stores]] — the store API all of this wraps
