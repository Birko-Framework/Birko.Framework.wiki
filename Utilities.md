# Utilities

<!-- verify:context
using Birko.Random;
using Birko.Helpers;
using Birko.Structures.Caches;
using Birko.Structures.Buffers;
using Birko.Structures.Filters;
using Birko.Structures.Graphs;
using Birko.Structures.Tries;
using Birko.Structures.Trees;
using Birko.VersionControl.Git;
public class Order { public Guid? Id { get; set; } public decimal Total { get; set; } public string Status { get; set; } = ""; }
var repoPath = @"C:\work\repo";
-->

The small projects with **no dependencies on the rest of Birko** worth knowing about — the ones you
would otherwise copy from an old project or pull a package for.

| Project | For | Depends on |
|---|---|---|
| `Birko.Time.Abstractions` | `IDateTimeProvider` — a clock you can replace in tests | nothing |
| `Birko.Time` | business days, holidays, working hours, time zones | Time.Abstractions |
| `Birko.Random` | seedable generators, distributions, noise, IDs and tokens | nothing |
| `Birko.Structures` | LRU cache, ring buffer, Bloom filter, graphs, tries, interval tree… | nothing |
| `Birko.Helpers` | batching, diffs, CSV, path safety, process runner, expression builder | nothing |
| `Birko.Contracts` | the shared model interfaces and `RetryPolicy` | nothing |
| `Birko.Configuration` | the `Settings` chain every store is configured with | Contracts |
| `Birko.VersionControl.Git` | drive `git` from .NET — and expose it to an AI agent | Helpers, AI |

---

## Time — a clock you can control

**Never call `DateTime.UtcNow` in code you want to test.** Take an `IDateTimeProvider`:

```csharp
using Birko.Time;

IDateTimeProvider clock = new SystemDateTimeProvider();        // production

var fake = new TestDateTimeProvider(new DateTimeOffset(2026, 3, 1, 9, 0, 0, TimeSpan.Zero));
fake.Advance(TimeSpan.FromDays(31));                           // tests: time moves when you say so
var due = fake.Today;                                          // 2026-04-01
```

Background jobs, caches, telemetry and the SQL stores all take one — that is why
`new InMemoryJobQueue(new SystemDateTimeProvider())` asks for it.

### Business days

```csharp
var holidays = new HolidayCalendar("SK", new[]
{
    Holiday.Fixed("New Year", 1, 1),
    Holiday.Fixed("Christmas Eve", 12, 24),
    Holiday.OneTime("Company day", 2026, 6, 12),
});

var calendar = new BusinessCalendar(
    WorkingHours.Default.WithDay(DayOfWeek.Friday, new DaySchedule(new TimeOnly(8, 0), new TimeOnly(14, 0))),
    holidays,
    TimeZoneInfo.FindSystemTimeZoneById("Europe/Bratislava"));

var deadline = calendar.AddBusinessDays(new DateOnly(2026, 12, 22), 3);   // skips the 24th and the weekend
var open     = calendar.IsWorkingTime(DateTimeOffset.UtcNow);             // checked in the calendar's zone
```

`HolidayCalendar.With(other)` merges two calendars — a national one plus your company's.

💡 Holidays that move every year (Easter) are not computed for you: add them with `Holiday.OneTime`.

---

## Random — reproducible when you need it, secure when you must

Every generator implements `IRandomProvider`, so the choice is a constructor argument:

| Provider | Use | Thread-safe |
|---|---|---|
| `CryptoRandomProvider` | tokens, keys, anything security-sensitive | yes |
| `SystemRandomProvider` | general purpose | yes |
| `MersenneTwisterProvider(seed)`, `XorShiftProvider`, `SplitMixProvider` | **seeded** — simulations, games, procedural content | **no** — one per thread |
| `TestRandomProvider` | queue exact values for a test | — |

```csharp
var rng    = new MersenneTwisterProvider(seed: 42);           // same seed, same sequence, every run
var normal = new NormalDistribution(rng, mean: 100, stdDev: 15);
var sample = normal.Next();

var terrain = new PerlinNoise(seed: 7).Noise(0.5, 1.25);      // smooth 2-D noise

var id     = GuidGenerator.NewGuidV7();                       // time-ordered: index-friendly primary keys
var shortId = NanoIdGenerator.New(12);                         // URL-safe short id
var apiKey = TokenGenerator.NewApiKey("bk_live");             // prefixed, cryptographically random
var flake   = new SnowflakeGenerator(machineId: 3).Next();     // 64-bit, sortable, per-machine
```

⚠️ **Do not use a seeded provider for anything secret.** Mersenne Twister is predictable from its
output by design. `TokenGenerator` and `NanoIdGenerator.New(...)` use the crypto source.

---

## Structures — the collections .NET does not ship

```csharp
var recent = new LruCache<string, Order>(capacity: 1_000);    // evicts the least recently used
recent.Put("A-17", new Order());
if (recent.TryGet("A-17", out var order)) { }

var lastMinute = new RingBuffer<double>(60);                  // full? the oldest value is overwritten
lastMinute.Write(21.5);

var seen = new BloomFilter<string>(expectedCount: 100_000, falsePositiveRate: 0.01);
seen.Add("user@example.com");
var maybe = seen.MayContain("user@example.com");             // false is certain, true is "probably"
```

```csharp
var build = new DirectedGraph<string>();
build.AddEdge("Data.Core", "Data.Stores");
build.AddEdge("Data.Stores", "Data.SQL");
var order = build.TopologicalSort();                          // null when there is a cycle

var words = new Trie();
words.Insert("birko"); words.Insert("bird");
var suggestions = words.GetWordsWithPrefix("bir");            // autocomplete

var bookings = new IntervalTree<DateTime>();
bookings.Insert(new DateTime(2026, 5, 1), new DateTime(2026, 5, 3));
var clash = bookings.AnyOverlapping(new Interval<DateTime>(new DateTime(2026, 5, 2), new DateTime(2026, 5, 4)));
```

Also there: `BinaryHeap<T>`, `Deque<T>`, `SkipList`, `DisjointSet<T>` (union-find), `WeightedGraph<T>`,
`AVLTree`, `CompressedTrie`.

⚠️ **None of these are thread-safe.** Guard a shared `LruCache` with a lock, or use
[[Caching]] when you need a real cache.

---

## Helpers

```csharp
// call an API that takes at most 50 ids per request, and get one list back
var ids    = Enumerable.Range(1, 500).ToList();
var totals = await BatchHelper.ProcessInBatchesAsync<int, decimal>(ids,
    async (batch, ct) => { await Task.Delay(1, ct); return batch.Select(i => (decimal)i); },
    batchSize: 50);

// what to insert, what to delete, what to keep — by key
var current = new List<Order>();
var desired = new List<Order>();
var diff = EnumerableHelper.DiffByKey(current, desired, o => o.Id);
// diff.Added, diff.Removed, diff.Unchanged

// a filter built up from optional search fields
var minTotal = (decimal?)100m;
var filter = new ExpressionBuilder<Order>(o => o.Status == "open")
    .AndIf(minTotal.HasValue, o => o.Total >= minTotal!.Value)
    .Build();
```

| Helper | Does |
|---|---|
| `PathValidator.CombineAndValidate(base, userPath)` | joins a user-supplied name to a folder and **throws on `..` traversal** |
| `ProcessRunner.RunAsync(request)` | runs a process with a timeout, drains stdout and stderr concurrently, kills the whole tree on timeout |
| `CsvParser(stream)` | streaming CSV with quoted fields |
| `GuidHelper.Normalize(guid)` | `Guid.Empty` → `null`, so "no id" has one spelling |
| `StringHelper`, `HtmlHelper`, `EnumHelper` | hashing, tag stripping, safe enum parsing |

```csharp
var result = await ProcessRunner.RunAsync(new ProcessRunRequest("dotnet", new[] { "--version" })
{
    Timeout = TimeSpan.FromSeconds(30),
});
if (result.Succeeded) Console.WriteLine(result.StandardOutput);
```

⚠️ **`ProcessRunner` throws on cancellation but reports a timeout.** A timeout is a result
(`TimedOut == true`, tree killed); your `CancellationToken` firing is an `OperationCanceledException`.

---

## Contracts and Configuration

`Birko.Contracts` holds the interfaces the rest of the framework agrees on — `IGuidEntity`,
`ITimestamped`, `ILogEntity`, `ICopyable<T>`, `ILoadable<T>`, `IDefault` — with **zero dependencies**,
so a project that only *describes* models need not pull in a store.

It also holds `RetryPolicy`, shared by background jobs and message queues:

```csharp
var retry = new Birko.RetryPolicy
{
    MaxRetries = 5, BaseDelay = TimeSpan.FromSeconds(2), MaxDelay = TimeSpan.FromMinutes(1),
    UseExponentialBackoff = true, AddJitter = true,
};
var wait = retry.GetDelay(attemptNumber: 3);    // 8 s, ±25 % jitter, never above MaxDelay
```

`Birko.Configuration` is the `Settings → PasswordSettings → RemoteSettings` chain described in
[[Core Concepts]].

---

## Git

`GitService` wraps the `git` executable — no libgit2, so it behaves exactly like your terminal:

```csharp
var git = new GitService(new GitServiceOptions { CommandTimeout = TimeSpan.FromMinutes(1) });

var branch  = await git.GetCurrentBranchAsync(repoPath);
var changes = await git.GetStatusAsync(repoPath);             // index + work-tree state per file
await git.CreateBranchAsync(repoPath, GitService.SanitizeBranchName("feature/Price rounding"));

var check = await git.CheckMergeAsync(repoPath, "feature/price-rounding", "main");
if (check.CanMerge)
    await git.MergeAsync(repoPath, "feature/price-rounding", "main");
```

A failing command throws `GitCommandException` with the arguments, exit code and stderr.
`CommitAsync` returns `CommitOutcome.NoChanges` rather than throwing when nothing was staged.

`Birko.VersionControl.Git.Tools` exposes the same operations as **tools for an LLM agent**
(`git_status`, `git_diff`, …) — see [[AI and LLM]].

---

## Design tokens

`Birko.DesignTokens` is a small console tool, not a library: `tokens.json` → the web CSS and the
Avalonia AXAML. `dotnet run --project Birko.DesignTokens -- generate` regenerates; `verify` fails CI on
drift; `contrast` checks every theme against WCAG AA. See [[Web UI]] and [[Desktop XAML]].

## Next

- [[Core Concepts]] — settings and models in context
- [[Workflow and Background Jobs]] — where `IDateTimeProvider` and `RetryPolicy` get used
