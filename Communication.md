# Communication

<!-- verify:context
using Birko.Communication.REST;
using Birko.Communication.OAuth;
using Birko.Communication.OAuth.OpenIdConnect;
using Birko.Communication.SSE;
using Birko.Communication.SSE.AspNetCore;
using Birko.Communication.WebSocket.Middleware;
using Birko.Communication.WebSocket.Messaging;
using Birko.Communication.Network.Ports;
using Birko.Communication.Modbus.Protocols;
using Birko.EventBus.Live;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Http;
RestClient client = null!;
WebApplication app = null!;
HttpClient http = null!;
string body = string.Empty;
string tenantId = string.Empty;
string clientId = string.Empty;
string clientSecret = string.Empty;
string cookieValue = string.Empty;
string? state = null;
string? code = null;
string? error = null;
public record RunEvent(string Kind, bool IsFinal);
-->

Nineteen projects for talking to other systems — over the network, or over a wire to hardware. Use
only what you need; they are independent of the data layer.

## Network protocols

| Protocol | Client | Server |
|---|---|---|
| REST / HTTP | `Birko.Communication.REST` | `.REST.Server` (standalone `HttpListener`) |
| gRPC | `.gRPC` (channel pool, auth interceptor) | `.gRPC.Server` (ASP.NET Core) |
| GraphQL | `.GraphQL` (queries, mutations, subscriptions) | — |
| SOAP | `.SOAP` | — |
| WebSocket | `.WebSocket` (`WebSocketPort`) | `.WebSocket` (standalone server, ASP.NET endpoints, proxy) |
| Server-Sent Events | `.SSE` (`SseClient`) | `.SSE` (`SseServer`), `.SSE.AspNetCore` (`SseResults`) |
| OAuth 2 client | `.OAuth`, `.OAuth.Providers` (GitHub device flow) | see [[Security]] |
| OpenID Connect sign-in | `.OAuth.OpenIdConnect` (Google, Microsoft) | — |
| ASP.NET integration | `.AspNetCore` | — |

## REST in practice

```csharp
using Birko.Communication.REST;

// cached per base URI — call it again with the same URI and you get the same instance
var client = RestClient.GetClient("https://api.example.com");

var json = client.Get("/products");
var made = client.Post("/products", """{"name":"Widget"}""");
           client.Put("/products/1", body);
           client.Delete("/products/1");
           client.Patch("/products/1", body);

// async equivalents
var async = await client.GetAsync("/products");
```

Each verb also takes optional headers and a query string:

```csharp
client.Get("/products", queryString: "page=2", headers: new() { ["X-Tenant"] = tenantId });
```

💡 `GetClient` caches one `RestClient` per base URI for the process, so you do not create an
`HttpClient` per call. Use `RestClient.ClearCache()` in tests.

## Serving REST without ASP.NET

`RestServer` is a small `HttpListener` server for tools, agents and devices that should not carry
ASP.NET Core — routes with `{param}` placeholders and a middleware pipeline:

```csharp
var server = new RestServer();

server.Get("/products/{id}", req =>
    Task.FromResult(RestResponse.Ok($$"""{"id":"{{req.GetPathParameter("id")}}"}""")));

server.UseMiddleware(async (req, next) =>
    req.GetHeader("X-Api-Key") == "secret" ? await next() : RestResponse.Unauthorized());

await server.StartAsync("http://localhost:5080/");
```

Inside an ASP.NET Core app, use Minimal APIs instead — this is for the places ASP.NET is too heavy.

## Sign in with Google or Microsoft

`Birko.Communication.OAuth.OpenIdConnect` runs an OpenID Connect web sign-in end to end: authorization
code with PKCE, a `nonce`, a `state` **bound to the browser**, and an `id_token` verified against the
provider's published keys. What happens afterwards — who may sign in, creating the user, the app's own
session — stays the app's.

```csharp
var states = new InMemoryOAuthStateStore();     // a shared IOAuthStateStore on a multi-node host
var google = new OpenIdSignIn(
    GoogleOpenIdProvider.Create(clientId, clientSecret, "https://app.example/signin/google/callback"),
    states, http);

// 1. start: set a random HttpOnly, Secure, SameSite=Lax cookie, then redirect to start.AuthorizationUrl
var start = await google.BeginAsync(binding: cookieValue, data: "/decks");

// 2. callback: hand back what the provider sent, plus the same cookie value
var result = await google.CompleteAsync(new OpenIdCallback(state, code, error), cookieValue);

if (result.Succeeded)
{
    var key = $"{result.Identity!.Provider}:{result.Identity.Subject}";   // google:1102…
    var returnTo = result.Data;                                            // "/decks"
}
```

`MicrosoftOpenIdProvider.Create(clientId, clientSecret, redirectUri, tenant: "organizations")` is the
same for Entra ID; pass `allowedTenantIds` to accept only your organisations.

`result.Status` says *why* a sign-in failed — `InvalidState` (start over), `ProviderRefused` (the
user cancelled), `CodeRejected`, `InvalidIdToken`, `ProviderUnavailable` (try later) — so the app can
answer each one properly. `result.Error` is for logs; never show it to the user.

⚠️ **Key users by `provider:subject`, never by email.** And `Identity.EmailVerified` is the
provider's own statement — Microsoft's `email` is **not** verified by default, so it reads `false`.

💡 Got an `id_token` some other way (a mobile app, a desktop client)? `IdTokenValidator.ValidateAsync(idToken,
nonce)` checks the signature, issuer, audience, expiry and nonce on its own. Register one per provider
as a singleton — it caches the provider's keys.

## Streaming to browsers: Server-Sent Events

For "tell the page when something changes", SSE is simpler than WebSocket: one HTTP response that
stays open, automatic reconnect in the browser, works through most proxies. In ASP.NET Core,
`SseResults.Stream` turns any channel or `IAsyncEnumerable` into an event stream with heartbeats:

```csharp
var live = new KeyedEventBroadcaster<Guid, RunEvent>();      // Birko.EventBus.Live

app.MapGet("/runs/{id}/events", (Guid id) =>
{
    var subscription = live.Subscribe(id);
    return SseResults.Stream(subscription.Reader,
        e => SseEvent.FromJson(e.Event, e.Event.Kind, e.Sequence.ToString()),
        isTerminal: e => e.Event.IsFinal,
        options: new SseStreamOptions { HeartbeatInterval = TimeSpan.FromSeconds(20) },
        owns: subscription);
});

live.Publish(Guid.NewGuid(), new RunEvent("progress", IsFinal: false));
```

The stream ends when the source completes, a terminal item is sent, or the client disconnects —
and `owns` is disposed in every case, so subscriptions do not leak.

Outside ASP.NET, `SseServer` broadcasts (`BroadcastAsync`, `SendToClientAsync`) and `SseClient`
consumes a stream with `OnEvent` / `OnMessage` events.

## WebSocket

```csharp
app.MapWebSocketEndpointNoAuth("/ws/echo", async (socket, context) =>
{
    while (true)
    {
        var message = await socket.ReceiveMessageAsync(maxMessageBytes: 256 * 1024, context.RequestAborted);
        if (!message.IsMessage) break;      // closed, or too big (already closed with MessageTooBig)
        Console.WriteLine(message.GetText());
    }
});
```

`ReceiveMessageAsync` reassembles a message split across frames and caps its size — a plain
`ReceiveAsync` returns a fragment and buffers without limit.

⚠️ **`MapWebSocketEndpoint` fails closed.** It requires authentication by default; with no
`WebSocketAuthenticationService` registered, mapping throws rather than accepting anonymous
upgrades. That service checks **static tokens** for machine-to-machine clients — per-user sign-in
belongs in [[Security]]'s JWT bearer, which also reads `?token=` on a WebSocket upgrade.

There is also a standalone `WebSocketServer`, a `WebSocketPort` client, a command router and a
WebSocket **proxy** endpoint for relaying to an upstream.

## GraphQL and gRPC

```csharp
using Birko.Communication.GraphQL;

public class ProductsPage  { public List<ProductRow> Products { get; set; } = new(); }
public class ProductRow   { public string Id { get; set; } = ""; public string Name { get; set; } = ""; }
public class PriceChanged { public string Id { get; set; } = ""; public decimal Price { get; set; } }

var gql = GraphQLClient.GetClient("https://api.example.com/graphql");   // cached per endpoint
var response = await gql.QueryAsync<ProductsPage>(
    "query($first:Int){ products(first:$first){ id name } }",
    variables: new { first = 20 });

if (response.HasErrors) { /* response.Errors */ }

using var sub = await gql.SubscribeAsync<PriceChanged>("subscription { priceChanged { id price } }");
var updates = sub.AsObservable();     // attach your IObserver<PriceChanged>
await sub.UnsubscribeAsync();         // sends the stop message; Dispose closes the socket
```

⚠️ **A subscription is `IDisposable`, not `IAsyncDisposable`** — `using`, not `await using`. Call
`UnsubscribeAsync()` first if the server should hear that you left.

<!-- verify:skip Greeter is generated from the reader's .proto -->
```csharp
using Birko.Communication.gRPC;

var settings = new GrpcSettings { Endpoint = "https://api.example.com:443" };
var auth = new GrpcAuthenticationInterceptor(() => tokenStore.CurrentAccessToken);
var greeter = GrpcClientFactory.CreateClient<Greeter.GreeterClient>(settings, auth);

// server side (Birko.Communication.gRPC.Server)
builder.Services.AddBirkoGrpc(new GrpcServerSettings { EnableDetailedErrors = true });
app.MapGrpcService<GreeterService>();
```

## Hardware and device protocols

| Project | For |
|---|---|
| `.Network` | raw TCP/UDP, including multicast |
| `.Modbus` | industrial PLCs, Modbus TCP and RTU |
| `.Bluetooth` | BLE devices |
| `.NFC` | tag read/write |
| `.IR` | infrared |
| `.Camera` | capture |
| `.Hardware` | serial ports and general device access |

They share one port abstraction — `Open`, `Write`, `Read`, `Close` — so a protocol written over a port
does not care whether the bytes travel over TCP or a serial cable. Reading a PLC's holding registers:

```csharp
var port = new TcpIp(new TcpIpSettings { Name = "plc-1", Address = "192.168.1.50", Port = 502 });

using var modbus = new ModbusClient(port, ModbusTransport.Tcp);
modbus.Connect();

var registers   = modbus.ReadHoldingRegisters(unitId: 1, startAddress: 0, quantity: 4).GetRegisters();
var temperature = modbus.ReadHoldingRegisters(1, 100, 2).GetFloat32();
modbus.WriteSingleRegister(1, 10, 1500);
```

The same `ModbusClient` over a serial port with `ModbusTransport.Rtu` talks to an RS-485 device.

These pull real hardware dependencies (`System.IO.Ports` and similar), which is a good reason to keep
them in a separate aggregator if you split yours by layer.

## Messaging

Separate from request/response — see also [[Workflow and Background Jobs]]:

- **`Birko.MessageQueue`** — queue abstraction, with InMemory, Redis and MQTT backends
- **`Birko.EventBus`** — publish/subscribe, with an outbox pattern for transactional delivery
- **`Birko.Messaging`** — templated messages (email and similar), with a Razor renderer

## Next

- [[Security]] — authenticating the calls you make and serve
- [[AI and LLM]] — provider calls are built on this layer
