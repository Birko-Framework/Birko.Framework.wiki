# Module Map

Every one of Birko's **195 library projects**, grouped by what you would use it for, with the page that
shows how. Counted from the source tree on 2026-10-28.

> 💡 **How to read the names.** `Birko.<Area>` is the abstraction; `Birko.<Area>.<Backend>` is one
> implementation of it. You import the abstraction plus the one backend you run on — never every
> backend. `Birko.Caching` + `Birko.Caching.Redis`, not all three caching projects.

---

## Data — 69 projects

The largest area, because every capability is repeated per storage backend.

| Group | Projects | What it does | Page |
|---|---|---|---|
| Core contracts | `Data.Core`, `Data.Stores`, `Data.Repositories`, `Data.Patterns` | models, filters, store and repository interfaces, base classes | [[Core Concepts]] |
| Storage backends | `Data.InMemory`, `Data.JSON`, `Data.XML`, `Data.MongoDB`, `Data.RavenDB`, `Data.ElasticSearch`, `Data.CosmosDB`, `Data.InfluxDB`, `Data.TimescaleDB` | one store per platform | [[Data and Stores]] |
| SQL | `Data.SQL` + `.MSSql`, `.MySQL`, `.PostgreSQL`, `.SqLite` | attribute-mapped tables, five providers, transactions | [[SQL Databases]] |
| Migrations | `Data.Migrations` + `.SQL`, `.MongoDB`, `.RavenDB`, `.ElasticSearch`, `.CosmosDB`, `.InfluxDB`, `.TimescaleDB` | versioned schema changes, per backend | [[SQL Databases]] |
| Decorators | `Data.Composition` | timestamp, soft delete, audit, versioning, caching around any store | [[Data Toolkit]] |
| Views and view models | `Data.Views`, `Data.ViewModel` + per-backend `.Views` / `.ViewModel` / `.View` | read-only projections, model ↔ view-model mapping | [[Data Toolkit]] |
| Sync | `Data.Sync` + `.Sql`, `.MongoDb`, `.RavenDB`, `.ElasticSearch`, `.CosmosDB`, `.Json`, `.Xml`, `.Tenant` | copy and reconcile data between two stores | [[Data Toolkit]] |
| Aggregates, processors, tagging | `Data.Aggregates`, `Data.Processors`, `Data.Tagging` | relational rows ↔ nested documents, XML/CSV/HTTP/ZIP stream pipelines, tags on any entity | [[Data Toolkit]] |
| Event sourcing | `Data.EventSourcing`, `.SQL` | an event-sourced store | [[Events and Messaging]] |
| Multi-tenancy | `Data.Tenant` | ambient tenant, tenant-scoped stores, middleware | [[Multi-Tenancy]] |
| Localization | `Data.Localization` + `.SQL`, `.MongoDB`, `.RavenDB` | translated entity fields | [[Localization]] |
| SQL caching | `Data.SQL.Caching` | cached SQL reads | [[Caching]] |

## Services

| Area | Projects | What it does | Page |
|---|---|---|---|
| **Communication** (21) | `Communication`, `.REST` (+`.Server`), `.gRPC` (+`.Server`), `.GraphQL`, `.SOAP`, `.WebSocket`, `.SSE` (+`.AspNetCore`), `.OAuth`, `.OAuth.Providers`, `.OAuth.OpenIdConnect`, `.AspNetCore`, `.Network`, `.Modbus`, `.Bluetooth`, `.NFC`, `.IR`, `.Camera`, `.Hardware` | call and serve APIs, sign people in with Google/Microsoft, talk to devices | [[Communication]] |
| **Security** (15) | `Security`, `.Jwt`, `.BCrypt`, `.Grants` (+`.AspNetCore`, `.SQL`), `.OAuth.Server` (+`.AspNetCore`, `.InMemory`, `.SqLite`), `.Vault` (+`.Configuration`), `.AzureKeyVault`, `.AspNetCore`, `.NFC` | tokens, hashing, permissions, being an OAuth server, secrets | [[Security]] |
| **AI** (7) | `AI.Contracts`, `AI`, `AI.Providers`, `AI.Agents`, `AI.Orchestration`, `AI.Resilience` (+`.Data`) | one interface over 15 LLM providers, agents, cost and rate control | [[AI and LLM]] |
| **Background jobs** (10) | `BackgroundJobs`, `.Hosting` + `.SQL`, `.MongoDB`, `.RavenDB`, `.ElasticSearch`, `.CosmosDB`, `.Redis`, `.JSON`, `.XML` | durable job queues, retries, schedules | [[Workflow and Background Jobs]] |
| **Workflow** (8) | `Workflow` + `.SQL`, `.MongoDB`, `.RavenDB`, `.ElasticSearch`, `.CosmosDB`, `.JSON`, `.XML` | state machines with guards and actions | [[Workflow and Background Jobs]] |
| **Event bus** (6) | `EventBus`, `.Outbox`, `.Outbox.SQL`, `.MessageQueue`, `.EventSourcing`, `.Tenant` | in-process and distributed publish/subscribe, transactional outbox | [[Events and Messaging]] |
| **Message queue** (4) | `MessageQueue` + `.InMemory`, `.Redis`, `.MQTT` | point-to-point and pub/sub queues | [[Events and Messaging]] |
| **CQRS** (1) | `CQRS` | commands, queries, a mediator and pipeline behaviours | [[Events and Messaging]] |
| **Messaging** (2) | `Messaging`, `.Razor` | email over SMTP, templates, Razor rendering | [[Email and Templates]] |
| **Caching** (3) | `Caching`, `.Hybrid`, `.Redis` (+ `Birko.Redis`) | in-memory, Redis and two-level caches | [[Caching]] |
| **Health** (8) | `Health`, `.Data` (+`.SQL`, `.ElasticSearch`, `.IndexManagement`), `.Redis`, `.Azure`, `.Security.Grants` | health checks for everything above | [[Health and Telemetry]] |
| **Telemetry** (2) | `Telemetry`, `.OpenTelemetry` | metrics and traces around stores, OpenTelemetry export | [[Health and Telemetry]] |
| **Storage** (2) | `Storage`, `.AzureBlob` | files and blobs — local disk or Azure | [[Files and Serialization]] |
| **Serialization** (5) | `Serialization` + `.Newtonsoft`, `.MessagePack`, `.Protobuf`, `.Yaml` | one serializer interface, five formats | [[Files and Serialization]] |

## Domain models — 15 projects

Ready-made entities for back-office and e-commerce apps, each with a `.SQL` companion that maps it to
tables: `Models`, `Models.Contracts`, `.Category`, `.Customers`, `.Inventory`, `.Pricing`, `.Product`,
`.SEO`, `.Users`, and `.SQL` for five of them. → [[Domain Models]]

## Rules, text and time

| Project | What it does | Page |
|---|---|---|
| `Validation` | fluent validators for any object | [[Validation and Rules]] |
| `Rules` | data-driven rules: serialisable AND/OR condition trees evaluated against any object | [[Validation and Rules]] |
| `Localization`, `Localization.Data` | translations, cultures, store-backed resources | [[Localization]] |
| `Time`, `Time.Abstractions` | a clock you can replace in tests | [[Utilities]] |

## Foundations and utilities

| Project | What it does | Page |
|---|---|---|
| `Contracts` | zero-dependency interfaces everything agrees on | [[Utilities]] |
| `Configuration` | the settings chain (`Settings` → `RemoteSettings` → `SqlSettings`) | [[Core Concepts]] |
| `Helpers` | collection and string extensions (batch, page, diff, slug, …) | [[Utilities]] |
| `Structures` | trees (AVL, interval), graphs (topological sort, Dijkstra) | [[Utilities]] |
| `Random` | a replaceable random provider, distributions, ID/token generators, noise | [[Utilities]] |
| `VersionControl.Git` | Git operations on a local repo (branches, commits, worktrees, safe merge checks), plus agent tools | [[Utilities]] |
| `DesignTokens` | the one `tokens.json` that styles web and desktop | [[Web UI]] |

## UI

| Project | What it does | Page |
|---|---|---|
| `Xaml.Core`, `Xaml.Avalonia`, `Xaml.Shell` | a desktop app shell on Avalonia, with an Avalonia-free MVVM core | [[Desktop XAML]] |
| [Birko.Web](https://github.com/Birko-Framework/Birko.Web) (separate repo) | 67 `<b-*>` Web Components, a mini-framework and an app shell | [[Web UI]] |

---

## Which ones do I import?

Start from the [Sandbox](https://github.com/Birko-Framework/Birko.Sandbox)'s list (see
[[Getting Started]]) and add one row from this page at a time. Two patterns cover most apps:

| App | Typical additions on top of the store layer |
|---|---|
| Web API | `Communication.AspNetCore`, `Security.Jwt`, `Security.Grants.AspNetCore`, `Data.Tenant`, `Health`, `Telemetry.OpenTelemetry`, `Validation` |
| Worker service | `BackgroundJobs.Hosting` + one job backend, `EventBus.Outbox.SQL`, `MessageQueue.Redis`, `Messaging` |

Hardware projects (`Communication.Bluetooth`, `.Camera`, `.Modbus`, …) and AI projects bring heavy
dependencies — if only one of your apps needs them, put them in a second aggregator.

## Next

- [[Getting Started]] — wire the first aggregator
- [[Core Concepts]] — the four ideas every page above builds on
