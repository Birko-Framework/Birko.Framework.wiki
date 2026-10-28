# Caching

<!-- verify:context
using Birko.Caching;
using Birko.Caching.Memory;
using Birko.Caching.Hybrid;
using Birko.Caching.Redis;
using Birko.Redis;
public class Product : AbstractDatabaseModel
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Country { get; set; } = string.Empty;
}
ICache cache = new MemoryCache();
RedisSettings redisSettings = null!;
Guid productId = Guid.NewGuid();
-->

One `ICache` interface, three backends, and a SQL store that caches its own reads. Swap the backend and
the calling code does not change — the same idea as [[Data and Stores]], applied to caching.

| Project | Gives you |
|---|---|
| `Birko.Caching` | `ICache`, `CacheEntryOptions`, `CacheResult<T>` and the in-process `MemoryCache` |
| `Birko.Caching.Redis` | `RedisCache` — distributed, shared across processes |
| `Birko.Caching.Hybrid` | `HybridCache` — a fast local L1 in front of a shared L2 |
| `Birko.Redis` | `RedisSettings` and `RedisConnectionManager`, shared with the Redis queue and job backends |
| `Birko.Data.SQL.Caching` | `CachedAsyncDataBaseBulkStore<DB,T>` — a SQL store whose reads are cached and invalidated on write |

## Choosing a backend

| Backend | Use when |
|---|---|
| **`MemoryCache`** | one process; tests; anything you can afford to lose on restart. **Start here.** |
| **`RedisCache`** | several instances must see the same entries |
| **`HybridCache`** | several instances, and the Redis round trip is noticeable on hot keys |

## The interface

Every backend implements the same seven calls, all async:

```csharp
await cache.SetAsync("product:42", "Widget", CacheEntryOptions.Absolute(TimeSpan.FromMinutes(10)));

var hit = await cache.GetAsync<string>("product:42");
if (hit.HasValue)
    Console.WriteLine(hit.Value);

var exists = await cache.ExistsAsync("product:42");
await cache.RemoveAsync("product:42");
await cache.RemoveByPrefixAsync("product:");     // everything under a prefix
await cache.ClearAsync();                        // this cache's entries — never the store behind it
```

`GetAsync` returns a `CacheResult<T>` rather than a nullable value, so **"not cached" and "cached a
null" are different answers**. Check `HasValue`, not `Value != null`.

## Get-or-create

The call you will use most. On a miss it runs the factory once, caches the result and returns it:

```csharp
var name = await cache.GetOrSetAsync(
    $"product:{productId}:name",
    async ct => { await Task.Delay(10, ct); return "Widget"; },   // your expensive lookup
    CacheEntryOptions.Sliding(TimeSpan.FromMinutes(5)));
```

Concurrent callers for the same key wait for the first one's factory instead of all running it — a
per-key lock in memory and in the hybrid cache, a Redis `SET NX` lock in `RedisCache`. That is the
stampede protection you would otherwise write yourself.

⚠️ **A cached `null` is a hit.** `GetOrSetAsync` returns it and does *not* run the factory again. If a
null may have been cached under the key, ask for a nullable `T` so the compiler tells you.

## Expiry

```csharp
var ttl     = CacheEntryOptions.Absolute(TimeSpan.FromMinutes(10));      // gone after 10 minutes
var sliding = CacheEntryOptions.Sliding(TimeSpan.FromMinutes(2));        // gone 2 minutes after last read
var both    = CacheEntryOptions.AbsoluteAndSliding(TimeSpan.FromHours(1), TimeSpan.FromMinutes(5));

var pinned = new CacheEntryOptions { AbsoluteExpiration = TimeSpan.FromHours(1), Priority = CachePriority.High };
```

With no options, `MemoryCache` and `RedisCache` default to **5 minutes absolute**
(`CacheEntryOptions.Default`). A zero or negative duration is refused with
`ArgumentOutOfRangeException` on every backend — it is a bug, not a way to say "do not cache".

## Redis

```csharp
var settings = new RedisSettings("localhost", port: 6379)
{
    KeyPrefix = "shop",          // give the cache a namespace of its own — see below
    Database  = 0,
};

using var redis = new RedisCache(settings, defaultExpiration: TimeSpan.FromMinutes(10));
await redis.SetAsync("product:42", "Widget");
```

Values are serialised with `System.Text.Json` (camelCase) — anything a JSON round trip cannot carry,
the Redis cache cannot either. `MemoryCache` stores the object itself, so a type that works in tests can
still fail against Redis; test against the backend you ship.

To share one connection between the cache, `Birko.MessageQueue.Redis` and `Birko.BackgroundJobs.Redis`,
build a `RedisConnectionManager` once and pass it in:

```csharp
var connection = new RedisConnectionManager(redisSettings);
var shared     = new RedisCache(connection, redisSettings);   // does not own — or dispose — the connection
```

⚠️ **Without a `KeyPrefix`, `ClearAsync()` and `RemoveByPrefixAsync("")` throw
`WholeDatabaseDeleteException`.** An unprefixed cache cannot tell its keys apart from the queued messages
and pending jobs that share the database, and "clear the cache" used to mean `FLUSHDB`. Set a
`KeyPrefix`. If you really mean to empty the database, `FlushDatabaseAsync()` exists on `RedisCache`
only — deliberately not on `ICache` — and needs `allowAdmin=true` in `RawConnectionString`.

## Hybrid: local L1 in front of Redis

```csharp
var hybrid = new HybridCache(
    l1: new MemoryCache(),
    l2: new RedisCache(redisSettings),
    options: new HybridCacheOptions
    {
        L1DefaultExpiration     = TimeSpan.FromSeconds(30),
        L1MaxExpiration         = TimeSpan.FromMinutes(5),
        WriteThrough            = true,
        FallbackToL1OnL2Failure = true,   // a Redis outage degrades to local-only, it does not throw
    });
```

Reads check L1, then L2, then backfill L1. Writes go to both. `L1MaxExpiration` caps how long a local
copy may live, which is **how stale another instance's change can look here** — L1 is not invalidated
across processes, so keep it short.

💡 With `FallbackToL1OnL2Failure` on (the default), an L2 error is swallowed and reported as a miss.
Your caller's own cancellation is never swallowed.

## Caching SQL reads

`CachedAsyncDataBaseBulkStore<DB,T>` is an async SQL bulk store — the full store API — whose reads go
through any `ICache` and whose writes invalidate the table:

```csharp
using Birko.Data.SQL.Stores;
using Birko.Data.SQL.Caching;
using Birko.Data.SQL.Connectors;

var store = new CachedAsyncDataBaseBulkStore<SqLiteConnector, Product>(
    cache, new SqlCacheOptions { DefaultExpiration = TimeSpan.FromMinutes(10) });
store.SetSettings(new SqLiteSettings(@"C:\data", "shop.db"));

var local = await store.ReadAsync(x => x.Country == "SK");   // cached
await store.CreateAsync(new Product { Name = "Widget" });     // drops every cached read of the table
```

What it does for you, so you do not have to:

- **Caches a JSON copy**, never the instance it handed you. Mutating a returned entity does not change
  what the next caller reads.
- **Keys include the database identity** (`sql:{database}:{table}:…`), so stores on different databases
  can share one cache.
- **Never caches inside a transaction**, so uncommitted rows are never served to other callers — and
  invalidates again after a `SqlUnitOfWork` commits.
- **Bypasses the cache** for a filter it cannot describe by value, rather than risk two different
  queries sharing a key.

⚠️ Commit through `SqlUnitOfWork`, not a raw `DbTransaction` you commit yourself. Only the unit of work
runs the post-commit invalidation; the raw path leaves a window where another reader can cache the
pre-commit rows.

⚠️ Writes made **outside** this store — another service, a migration, a hand-run `UPDATE` — do not
invalidate anything. Cached reads stay stale until their TTL runs out.

## Next

- [[Data and Stores]] — the stores being cached
- [[Health and Telemetry]] — a `RedisHealthCheck`, and timings for every store call
