# Multi-Tenancy

<!-- verify:context
using Birko.Data.Stores;
using Birko.Data.Tenant.Models;
using Birko.Data.Tenant.Stores;
using Birko.Data.Tenant.Middleware;
using Birko.Data.InMemory.Stores;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
public class Invoice : AbstractModel, ITenant
{
    public Guid TenantGuid { get; set; }
    public string? TenantName { get; set; }
    public string Number { get; set; } = string.Empty;
    public decimal Total { get; set; }
}
ITenantContext tenants = new TenantContext();
IAsyncBulkStore<Invoice> raw = new AsyncInMemoryStore<Invoice>();
IAsyncBulkStore<Invoice> invoices = new AsyncTenantBulkStoreWrapper<IAsyncBulkStore<Invoice>, Invoice>(raw, tenants);
IServiceCollection services = null!;
IApplicationBuilder app = null!;
HttpContext context = null!;
Guid acme = Guid.NewGuid();
Guid globex = Guid.NewGuid();
IAsyncBulkStore<Invoice> local = null!;
IAsyncBulkStore<Invoice> remote = null!;
Birko.Data.Sync.Stores.IAsyncSyncKnowledgeItemStore<Birko.Data.Sync.Json.Models.JsonSyncKnowledgeItem> knowledge = null!;
-->

One database, many customers, and no customer ever sees another's rows. Birko does this with an
**ambient tenant** and a **store wrapper** that reads it on every call — so the code that reads and
writes invoices does not mention tenants at all.

| Project | Gives you |
|---|---|
| `Birko.Data.Tenant` | `ITenant`, `ITenantContext`, the tenant store wrappers, ASP.NET middleware |
| `Birko.Security.AspNetCore` | the guard that checks the resolved tenant against the caller's JWT |
| `Birko.EventBus.Tenant` | carries the tenant from the publisher to a background event handler |
| `Birko.Data.Sync.Tenant` | per-tenant synchronisation between two stores |

## 1. Mark the model

```csharp
using Birko.Data.Tenant.Models;

public class Invoice : AbstractModel, ITenant
{
    public Guid TenantGuid { get; set; }
    public string? TenantName { get; set; }
    public string Number { get; set; } = string.Empty;
    public decimal Total { get; set; }
}
```

## 2. Wrap the store

```csharp
ITenantContext tenants = new TenantContext();

IAsyncBulkStore<Invoice> raw = new AsyncInMemoryStore<Invoice>();
IAsyncBulkStore<Invoice> invoices =
    new AsyncTenantBulkStoreWrapper<IAsyncBulkStore<Invoice>, Invoice>(
        raw, tenants, TenantIsolationMode.Strict);
```

For a single-entity store there is a shorter form: `store.AsTenantAware(tenants, mode)`. The wrapper
works over **any** backend — SQL, MongoDB, a JSON file — because it is a decorator, not a feature of
the provider.

What the wrapper then does on every call:

| Operation | With a tenant in scope |
|---|---|
| `Read`, `Count`, filter-based `Update` / `Delete` | the filter gets `TenantGuid == current` added |
| `Create` | stamps `TenantGuid` with the current tenant |
| `Update` / `Delete` of an item | refuses with `TenantMismatchException` if the **stored** row belongs to someone else |

That last row is checked against the row **as stored**, not the object you passed in.
`TenantGuid` is a settable property and is routinely bound straight from a request body, so it is the
caller's *claim*, not a fact — an item-level write reads the persisted row and decides on that.

## 3. Set the tenant

```csharp
await tenants.WithTenantAsync(acme, "Acme", async () =>
{
    await invoices.CreateAsync(new Invoice { Number = "A-1", Total = 120m });
    var mine = await invoices.ReadAsync(x => x.Total > 100m);   // Acme's rows only
});
```

`TenantContext` is backed by `AsyncLocal`, so the scope flows through `await` and is restored when the
delegate returns. Scopes nest, and **the innermost one wins**.

## Permissive vs Strict — what happens with no tenant

This is the decision that matters, and the default is the one that surprises people.

| `TenantIsolationMode` | No tenant in scope… |
|---|---|
| `Permissive` *(default)* | **fails open** — reads return every tenant's rows, filter writes hit every tenant, creates stamp `Guid.Empty` |
| `Strict` | throws `TenantScopeRequiredException` (reads, counts, creates) or `TenantMismatchException` (item writes) |

⚠️ **Permissive is fail-open by design**, so a back-office job can operate on everything without
ceremony. The price is that *forgetting* to set a tenant looks exactly like deliberately not setting
one. **Use `Strict` for anything a customer can reach**, and make cross-tenant work an explicit scope:

```csharp
var all = await tenants.WithAllTenantsAsync(() => invoices.CountAsync());

// the per-tenant admin loop — each WithTenant narrows back down inside the all-tenants scope
await tenants.WithAllTenantsAsync(async () =>
{
    foreach (var t in new[] { acme, globex })
        await tenants.WithTenantAsync(t, null, () => invoices.CountAsync());
});
```

`TenantScopeRequiredException` derives from `InvalidOperationException`, so existing catches still
work — but it is its own type so a host can answer **400** rather than a blanket 500.

## In ASP.NET Core

```csharp
services.AddTenantContextSingleton();

app.UseTenantMiddleware(o =>
{
    o.TenantHeaderName = "X-Tenant-Id";   // the default
    o.TenantRouteKey   = "tenantId";      // also try a route value
    o.RequireTenant    = true;            // 401 when nothing resolves
});
```

The middleware tries, in order, the header, the query string, the route value and a
`CustomTenantResolver`, then sets the tenant for the request and clears it afterwards.

⚠️ **Pick the context's lifetime once, and resolve it from DI everywhere.** A store built without an
`ITenantContext` falls back to the static `Tenant.Current` — a *different* object from the one the
middleware set — and in Permissive mode that silently means unfiltered access. Under
`AddTenantContextScoped()` the middleware takes the context per request, so it stays correct; but the
event-bus bridge below needs a **process-wide** context, so if you use both, register
`AddTenantContextSingleton()`.

### Writing your own resolver

Anything that resolves a tenant — your own middleware, a subdomain lookup — must **publish** it:

```csharp
ResolvedTenant.Publish(context, acme, "the subdomain");
```

The publication is what `UseBirkoTenantHeaderGuard()` (in `Birko.Security.AspNetCore`) checks after
authentication: a caller whose JWT says tenant A but who addresses tenant B gets a **403**, whichever
door they came through. A resolver that sets the tenant but does not publish is invisible to that guard,
and nothing will tell you.

```
app.UseTenantMiddleware();          // resolves and publishes
app.UseAuthentication();
app.UseAuthorization();
app.UseBirkoTenantHeaderGuard();    // resolved tenant must match the token's claim
```

## Scope the read, not just the write

A tenant term added only to writes leaves reads, counts, previews and deletes running across every
tenant. The wrapper scopes all of them, which is the reason to use it instead of adding
`x.TenantGuid == t` to queries by hand. If you write a custom query path (a raw SQL view, a report),
scope its read too.

## Events: keeping the tenant across the queue

An event published in a request is often handled later, on a background thread, where there is no
request and no tenant. `Birko.EventBus.Tenant` closes that gap:

<!-- verify:skip Birko.EventBus.Tenant is not in the Sandbox import list the snippet build compiles against -->
```csharp
using Birko.EventBus.Tenant;

services.AddEventTenantScope();
```

- **Publish side** — `TenantEventEnricher` stamps `EventContext.TenantGuid` from the ambient tenant, so
  the outbox row records who published it.
- **Consume side** — `TenantEventScopeAccessor` runs the handler inside `WithTenantAsync(thatTenant)`,
  so a `Strict` repository in the handler works.

An event with **no** tenant is treated as a system event and handled inside `WithAllTenantsAsync`.
Every such dispatch is counted per source on `TenantEventScopeAccessor.AllTenantsDispatches` — a
tenant-scoped source showing up there means its publish ran outside any tenant scope.

⚠️ The bridge is a singleton and reads a process-wide context. Wiring it against a scoped
`ITenantContext` is refused when the container builds it, rather than quietly widening every event to
all tenants.

## Sync, per tenant

```csharp
using Birko.Data.Sync.Json.Models;
using Birko.Data.Sync.Tenant.Models;
using Birko.Data.Sync.Tenant.Providers;

var sync = new TenantSyncProvider<IAsyncBulkStore<Invoice>, Invoice, JsonSyncKnowledgeItem>(
    local, remote, knowledge, tenants);

var result = await sync.SyncAsync(new TenantSyncOptions { TenantGuid = acme });
```

`TenantSyncProvider` adds the tenant predicate to the fetch **and** to every save and delete, and keeps
each tenant's sync knowledge apart (its scope becomes `Default@tenant:…`). It resolves the tenant
**once** per run, from the options or the ambient context, and refuses rather than choosing:

- both given and different → `TenantMismatchException`
- neither given, on an `ITenant` model → `TenantScopeRequiredException` — wrap the call in
  `WithAllTenantsAsync` if you really mean every tenant.

See [[Data Toolkit]] for the sync engine itself.

## Checklist

- Model implements `ITenant`
- Store wrapped — directly, or by `StoreWrapperBuilder` ([[Data Toolkit]])
- `TenantIsolationMode.Strict` on anything a customer can reach
- One `ITenantContext` registration, resolved from DI, never `Tenant.Current` in a DI app
- Custom resolvers call `ResolvedTenant.Publish`
- `UseBirkoTenantHeaderGuard()` after authentication
- `AddEventTenantScope()` if events are handled off the request

## Next

- [[Data Toolkit]] — composing the tenant wrapper with soft delete, audit and timestamps
- [[Security]] — JWT claims and the tenant guard
- [[Data and Stores]] — the stores being wrapped
