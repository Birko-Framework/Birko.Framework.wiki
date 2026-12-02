# Events and Messaging

<!-- verify:context
using Birko.EventBus;
using Birko.EventBus.Local;
using Birko.EventBus.Extensions;
using Birko.MessageQueue;
using Birko.MessageQueue.InMemory;
using Birko.CQRS;
using Microsoft.Extensions.DependencyInjection;
public record OrderPlaced : EventBase
{
    public Guid OrderGuid { get; init; }
    public decimal Total { get; init; }
    public override string Source => "orders";
}
public class SendReceipt : IEventHandler<OrderPlaced>
{
    public Task HandleAsync(OrderPlaced @event, EventContext context, CancellationToken cancellationToken = default)
        => Task.CompletedTask;
}
public record GetOrderTotal(Guid OrderGuid) : IQuery<decimal>
{
}
public class GetOrderTotalHandler : IQueryHandler<GetOrderTotal, decimal>
{
    public Task<decimal> HandleAsync(GetOrderTotal query, CancellationToken cancellationToken = default)
        => Task.FromResult(42m);
}
public class Invoice
{
    public Guid OrderGuid { get; set; }
}
var services = new ServiceCollection();
IEventBus bus = new InProcessEventBus();
var orderGuid = Guid.NewGuid();
-->

Four layers that are easy to confuse, so here is the one-line version of each:

| You want to… | Use | Projects |
|---|---|---|
| tell the rest of **this process** that something happened | event bus | `Birko.EventBus` |
| tell **other processes** that something happened | event bus over a queue | `Birko.EventBus.MessageQueue` + a queue backend |
| move **messages** between services, point-to-point or by topic | message queue | `Birko.MessageQueue` + `.InMemory` / `.Redis` / `.MQTT` |
| publish **only if the database write survived** | transactional outbox | `Birko.EventBus.Outbox` (+ `.SQL`) |
| route a request to exactly **one handler** that returns something | mediator / CQRS | `Birko.CQRS` |
| keep **every change** as an event and rebuild state from it | event sourcing | `Birko.Data.EventSourcing` (+ `.SQL`) |

All of them are independent of the store layer except event sourcing and the SQL outbox, which persist
through it. Email and SMS are a different thing again — see [[Email and Templates]].

---

# Event bus

## Declare an event and a handler

An event is a record deriving from `EventBase`, which stamps `EventGuid`, `OccurredAt` and an optional
`CorrelationGuid`. You supply `Source`:

```csharp
public record OrderPlaced : EventBase
{
    public Guid OrderGuid { get; init; }
    public decimal Total { get; init; }
    public override string Source => "orders";
}

public class SendReceipt : IEventHandler<OrderPlaced>
{
    public Task HandleAsync(OrderPlaced @event, EventContext context, CancellationToken cancellationToken = default)
    {
        // context.CorrelationGuid, context.TenantGuid, context.DeliveryCount, context.Metadata
        return Task.CompletedTask;
    }
}
```

## Publish

Without DI — handy in tests and console apps:

```csharp
using var bus = new InProcessEventBus();

using var subscription = bus.Subscribe(new SendReceipt());
await bus.PublishAsync(new OrderPlaced { OrderGuid = orderGuid, Total = 42m });
```

With DI, handlers are resolved from a fresh scope per publish, so a scoped `DbContext`-style dependency
in a handler works:

```csharp
services.AddEventBus(o => o.MaxConcurrency = 4);          // default 1 = handlers run one after another
services.AddEventHandler<OrderPlaced, SendReceipt>();
services.AddEventDeduplication(TimeSpan.FromMinutes(10)); // drop a repeat of the same EventGuid
```

`PublishAsync` awaits the handlers. It is a dispatch, not a fire-and-forget.

⚠️ **A failing handler does not fail the publish by default.** `ErrorHandling` defaults to
`ErrorHandlingMode.Continue`: the exception goes to `OnHandlerError` and the next handler runs. Set
`ErrorHandlingMode.Stop` when one handler's failure must surface to the publisher — and wire
`OnHandlerError` either way, or failures are invisible.

## Pipeline, enrichers, topics

- **`IEventPipelineBehavior`** wraps every dispatch (`AddEventPipelineBehavior<T>()`) — logging, metrics,
  de-duplication (`DeduplicationBehavior`) and rule filtering are all behaviours.
- **`IEventEnricher`** fills the `EventContext` before dispatch (`AddEventEnricher<T>()`).
  `CorrelationEventEnricher` copies the correlation id; `Birko.EventBus.Tenant` adds the tenant.
- **Topics** matter once events leave the process. The default is `events.` + the kebab-cased type name
  (`OrderPlaced` → `events.order-placed`); put `[Topic("orders.placed")]` on the type and use
  `AttributeTopicConvention` to choose your own.

💡 For pushing events to **browser** clients, `KeyedEventBroadcaster<TKey, TEvent>` fans one event out to
every subscriber of a key (a document, a tenant) through bounded channels — the shape an SSE endpoint
wants. A slow subscriber drops events (counted in `Dropped`) rather than stalling the publisher.

---

# Across processes

## Message queues

`IMessageQueue` is a `Producer` plus a `Consumer`. Messages go to a **destination** (a queue, stream or
topic name), and payloads are serialized as JSON by default:

```csharp
var queue = new InMemoryMessageQueue();
await queue.ConnectAsync();

await queue.Consumer.SubscribeAsync("invoices", async (message, ct) =>
{
    Console.WriteLine(message.Body);
    await Task.CompletedTask;
});

await queue.Producer.SendAsync("invoices", new Invoice { OrderGuid = orderGuid });
```

For typed handling implement `IMessageHandler<T>` and pass it to `SubscribeAsync<T>`. With
`ConsumerOptions { AckMode = MessageAckMode.ManualAck }` you call `AcknowledgeAsync` / `RejectAsync`
yourself.

| Backend | Project | Class | Good for |
|---|---|---|---|
| **InMemory** | `Birko.MessageQueue.InMemory` | `InMemoryMessageQueue` | tests, single process |
| **Redis Streams** | `Birko.MessageQueue.Redis` | `RedisStreamQueue(RedisStreamSettings)` | durable work queues, consumer groups |
| **MQTT** | `Birko.MessageQueue.MQTT` | `MqttMessageQueue(MqttSettings)` | IoT devices, brokers like Mosquitto |

💡 `ConnectAsync` is on the concrete classes, not on `IMessageQueue` — call it at startup. Nothing in
the DI extensions below connects the queue for you.

⚠️ **A backend refuses what it cannot do instead of ignoring it.** A `Priority` or `TimeToLive` on a
message, or a prefetch count, that a transport has no way to honour throws rather than being silently
dropped (`TransportSupport`). If a send fails on one backend and works on another, that is usually why.

`EncryptingMessageSerializer` wraps any serializer with your encrypt/decrypt functions, so payloads at
rest on the broker are ciphertext.

## The distributed event bus

`Birko.EventBus.MessageQueue` puts the same `IEventBus` over a queue, so publishing code does not change
when events start crossing process boundaries:

<!-- verify:skip needs an IMessageQueue registered by the reader, per backend -->
```csharp
services.AddSingleton<IMessageQueue>(redisQueue);
services.AddDistributedEventBus(o =>
{
    o.RetryPolicy       = new Birko.RetryPolicy { MaxRetries = 5 };
    o.DeadLetterOptions = new Birko.MessageQueue.Retry.DeadLetterOptions();   // "<topic>.dlq"
});
services.AddEventHandler<OrderPlaced, SendReceipt>();
```

A hosted service subscribes every registered handler's event type to its topic at startup
(`AutoSubscribe`, on by default). Events travel in an `EventEnvelope` that carries the correlation and
tenant ids with them.

⚠️ **Retries need a transport that can count deliveries.** Setting `RetryPolicy` or
`DeadLetterOptions` on a queue that cannot (MQTT, or Redis without a consumer group and
`PendingRetryMilliseconds > 0`) throws at construction, because otherwise the policy would never apply
and nobody would notice.

## The transactional outbox

Publishing after a database write has a gap: the write commits, the process dies, the event is lost. The
outbox closes it by **writing the event to a table** and publishing it later from a background processor.

<!-- verify:skip the outbox needs a store factory over the database the reader chooses -->
```csharp
services.AddDistributedEventBus();
services.AddOutbox(storeFactory,            // Birko.EventBus.Outbox.Stores, over your database
                   o => o.PollingInterval = TimeSpan.FromSeconds(2));
services.AddOutboxEventBus();            // IEventBus.PublishAsync now writes to the outbox
```

`AddInMemoryOutbox()` is the test-only equivalent. The processor (a hosted service) claims a batch,
publishes it through the **inner** bus, marks it published, and cleans up after `RetentionPeriod`.

⚠️ **Delivery is at-least-once, by design.** An entry can be published and then fail to be marked —
after a crash it goes out again. The alternative order loses events instead. Make handlers idempotent and
turn on `AddEventDeduplication`.

⚠️ An `InMemoryOutboxStore` gives you the shape but not the guarantee — an outbox that does not outlive
the process is a queue with extra steps. Use `AddOutbox(storeFactory)` in production.

⚠️ **The outbox is only atomic inside the business write's transaction.** On SQL, MongoDB and RavenDB the outbox
entry joins the unit of work the business write runs in, on the same database, and rolls back with it
(measured). Cosmos DB, Elasticsearch and InMemory cannot, so they need `allowNonTransactional: true`; JSON
and XML are refused.

---

# CQRS — one request, one handler

Where an event has any number of handlers and returns nothing, a **request** has exactly one handler and
returns a result:

```csharp
public record GetOrderTotal(Guid OrderGuid) : IQuery<decimal>
{
}

public class GetOrderTotalHandler : IQueryHandler<GetOrderTotal, decimal>
{
    public Task<decimal> HandleAsync(GetOrderTotal query, CancellationToken cancellationToken = default)
        => Task.FromResult(42m);
}
```

Register and send:

```csharp
using Birko.CQRS.Extensions;

services.AddCqrs();
services.AddQueryHandler<GetOrderTotal, decimal, GetOrderTotalHandler>();

using var provider = services.BuildServiceProvider();
var mediator = provider.GetRequiredService<IMediator>();
var total = await mediator.SendAsync(new GetOrderTotal(orderGuid));
```

Commands are the same with `ICommand` (no result, `Unit`) or `ICommand<TResult>`; register them with
`AddCommandHandler`. `IPipelineBehavior<TRequest, TResult>` wraps a request type the way event
behaviours wrap events — validation and transactions usually live there.

💡 Handlers are registered explicitly, one line each. There is no assembly scan, so a handler that is
not registered fails loudly at `SendAsync` instead of being picked up by accident.

---

# Event sourcing

`Birko.Data.EventSourcing` wraps **any store**: every `Create`, `Update` and `Delete` is also appended to
an event store as a versioned `DomainEvent`, so you keep the current row *and* its history.

```csharp
using Birko.Data.EventSourcing.Events;
using Birko.Data.EventSourcing.Models;
using Birko.Data.EventSourcing.Stores;

public class Account : AbstractModel, IEventSourced
{
    public decimal Balance { get; set; }
    public long Version { get; set; }
    public void ApplyEvent(Birko.Data.EventSourcing.Events.IEvent @event) => Version = @event.Version;
    public Birko.Data.EventSourcing.Events.IEvent[] GetUncommittedEvents() => [];
    public void MarkEventsAsCommitted() { }
    public void LoadFromEvents(IEnumerable<Birko.Data.EventSourcing.Events.IEvent> events)
    {
        foreach (var e in events) ApplyEvent(e);
    }
}

IAsyncEventStore eventStore = null!;        // e.g. new SqlEventStore<PostgreSQLConnector>(sqlSettings)
IAsyncBulkStore<Account> accounts = null!;  // any async bulk store

var store = new AsyncEventSourcingBulkStoreWrapper<IAsyncBulkStore<Account>, Account>(accounts, eventStore);

var id      = await store.CreateAsync(new Account { Balance = 100m });
var history = await store.GetHistoryAsync(id);   // Created, Updated, Deleted …
var rebuilt = await store.ReplayAsync(id);       // state from events alone
```

`accounts.WithEventSourcing(eventStore)` does the same wrapping when you only need the store interface.

`SqlEventStore<DB>` (`Birko.Data.EventSourcing.SQL`) is the shipped event store; its unique
(aggregate, version) key turns a concurrent write into an `EventStoreConcurrencyException` rather than a
silent overwrite.

⚠️ **Two `IEvent` types exist.** `Birko.EventBus.IEvent` is a bus message;
`Birko.Data.EventSourcing.Events.IEvent` is a stored domain event. Importing both namespaces makes `IEvent`
ambiguous — qualify one.

⚠️ The event is appended **before** the row is written, and the two are not one transaction unless you
make them one. A failed inner write leaves an event with no row.

## Bridging the two

`Birko.EventBus.EventSourcing` connects them: `EventStoreEventBus` decorates an `IAsyncEventStore` so
every appended domain event is also published on the bus as `DomainEventPublished`, and
`EventReplayService` republishes an aggregate's history — the way to rebuild a projection after you
change it.

## Multi-tenant events

`Birko.EventBus.Tenant` stamps the ambient tenant onto every event (`TenantEventEnricher`) and restores
it around each handler, the outbox processor included (`AddEventTenantScope()`). Without it, a handler
running on a background thread sees no tenant and — because the tenant wrappers fail open — reads across
all of them. See [[Security]].

## Next

- [[Workflow and Background Jobs]] — work that should run later, with retries
- [[Email and Templates]] — the other kind of "message"
- [[Data and Stores]] — the stores event sourcing wraps
