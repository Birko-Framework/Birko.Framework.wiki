# Security

<!-- verify:context
using Birko.Security;
using Birko.Security.Jwt;
using Birko.Security.Grants;
using Birko.Security.Grants.Services;
using Birko.Security.Grants.Stores;
using Birko.Security.AspNetCore;
using Birko.Security.Grants.AspNetCore;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
JwtTokenProvider provider = null!;
IPasswordHasher hasher = null!;
ISecretProvider secretProvider = null!;
IResourceGrantStore grantStore = null!;
IGrantService grants = null!;
WebApplication app = null!;
IServiceCollection services = null!;
Guid userId = Guid.NewGuid();
Guid tenantId = Guid.NewGuid();
Guid creator = Guid.NewGuid();
Guid colleague = Guid.NewGuid();
Guid deckId = Guid.NewGuid();
string plainPassword = string.Empty;
-->

Tokens, password hashing, per-resource permissions, an OAuth server of your own, and somewhere safe to
keep secrets. Signing people in *through* Google or Microsoft is on the [[Communication]] page — that is
a client of someone else's identity provider.

| Project | For |
|---|---|
| `Birko.Security` | core contracts: `IPasswordHasher`, `ITokenProvider`, `ISecretProvider`, PBKDF2, AES |
| `.Jwt` | issue and validate JWTs |
| `.BCrypt` | BCrypt password hashing |
| `.AspNetCore` | JWT bearer auth, `ICurrentUser`, `RequirePermission`, tenant resolution |
| `.Grants` | **who may do what to which resource** — roles, sharing, invitations |
| `.Grants.AspNetCore`, `.Grants.Stores` | `RequireGrant` endpoint filter; grant stores on any backend that can claim atomically |
| `.OAuth.Server` (+ `.AspNetCore`, `.InMemory`, `.SqLite`) | **be** an OAuth 2.1 authorization server |
| `.Vault`, `.Vault.Configuration` | HashiCorp Vault secrets |
| `.AzureKeyVault` | Azure Key Vault secrets |
| `.NFC` | NFC-tag based authentication |

## JWT

```csharp
// provider: JwtTokenProvider, built from your JwtSettings

var token = provider.GenerateToken(new Dictionary<string, string>
{
    ["sub"]    = userId.ToString(),
    ["tenant"] = tenantId.ToString(),
});

var result = provider.ValidateToken(token.Token);
if (result.IsValid)
{
    var sub = result.Claims["sub"];
}
```

`TokenOptions` on either call overrides lifetime and similar per token.

## Passwords

```csharp
var hash = hasher.Hash(plainPassword);
var ok   = hasher.Verify(plainPassword, hash);
```

Never store the plain value, and never compare hashes with `==` — `Verify` exists because the
comparison has to be constant-time.

## ASP.NET Core: who is calling, and what may they do

`Birko.Security.AspNetCore` wires JWT bearer authentication and gives every request an `ICurrentUser`:

```csharp
services.AddBirkoSecurity(o =>
{
    o.Jwt.Secret   = "at-least-32-characters-of-signing-secret!";
    o.Jwt.Issuer   = "my-app";
    o.Jwt.Audience = "my-app-api";
});

app.MapGet("/admin/users", () => Results.Ok())
   .RequirePermission("users.read");
```

Inject `ICurrentUser` anywhere for `UserGuid`, `TenantGuid`, `Roles` and `Permissions`.

💡 **Permissions in the token go stale; resolved permissions don't.** Call
`services.UseResolvedPermissions()` and `app.UseBirkoPermissionResolution()` (after
`UseAuthentication`), register your `IUserPermissionResolver`, and permissions are looked up per
request — so a revoke works on the next call instead of at token expiry.

⚠️ **A tenant header is not proof of tenancy.** The tenant middleware runs *before* authentication, so
on its own a caller could authenticate in tenant A and address tenant B. `app.UseBirkoTenantHeaderGuard()`
after `UseAuthentication` refuses a resolved tenant that disagrees with the token's claim (403,
`Tenant.HeaderClaimMismatch`). It is on by default — keep it.

## Grants — per-resource permissions

`RequirePermission` answers "may this user delete users?". **Grants** answer "may this user edit *this*
presentation?" — owner, editor, viewer, sharing, invitations. Declare the roles once; an invalid table
fails at startup, not at the first check:

```csharp
var table = new GrantOptions()
    .DefineRole("owner",  "read", "edit", "delete", "share")
    .DefineRole("editor", "read", "edit")
    .DefineRole("viewer", "read")
    .ResourceType("presentation", ResourceVisibility.Public)
    .ResourceType("draft")                 // Granted (default): no grant, no evidence it exists
    .Build();

var service = new GrantService(grantStore, table, new SystemDateTimeProvider());

await service.GrantOwnerOnCreateAsync(creator, "presentation", deckId);
await service.GrantAsync(creator, colleague, "presentation", deckId, "editor");

var canEdit = await service.CanAsync(colleague, "presentation", deckId, "edit");   // true
```

Lists are filtered the same way — `ListResourcesAsync(user, "presentation", "read")` returns either
"all of this type" or the exact ids the user may see, ready to become a store filter:

```csharp
var visible = await grants.ListResourcesAsync(userId, "presentation", "read", tenantId);
var ids = visible.Ids.Select(id => (Guid?)id).ToList();   // List of Guid? — see Data and Stores
```

In ASP.NET, `AddBirkoGrants` registers the services and `RequireGrant` gates an endpoint by its route id:

```csharp
services.AddBirkoGrants(g => g
    .DefineRole("owner",  "read", "edit", "delete", "share")
    .DefineRole("editor", "read", "edit")
    .DefineRole("author", "create")
    .ResourceType("presentation", ResourceVisibility.Public));

app.MapPut("/presentations/{id}", (Guid id) => Results.NoContent())
   .RequireGrant("presentation", "edit");
app.MapPost("/presentations", () => Results.Created())
   .RequireGrant("presentation", "create", routeParam: null);   // type-wide check
```

The answers follow one rule: **401** when not signed in, **403** when the caller may read the
resource but not do this, **404** when they may not even read it — the same answer as a resource that
does not exist, so ids cannot be probed.

Storage is yours: register an `IResourceGrantStore` and `IInvitationStore`. `Birko.Security.Grants.Stores`
registers both over any backend's store factory that can claim atomically (`services.AddBirkoGrantStores(factory)`;
JSON and XML are refused), and
`GrantStoreIndexes.EnsureAsync(factory)` creates the lookup indexes.

**Invitations and the first admin.** `IInvitationService.CreateAsync` offers a role to an email
address; `IGrantSignInService.OnSignInAsync` runs at every sign-in, makes a configured bootstrap
identity an admin, and redeems invitations waiting for the user's email.

⚠️ **Invitations redeem only for a verified email** — the identity provider's own `email_verified`,
not "they logged in with OAuth". Bootstrap admins are named `provider:subject` (e.g.
`google:110248…`), **never by email**.

⚠️ **The token's subject must be *your* user's Guid.** A Google `sub` or GitHub numeric id is not a
local user; `RequireGrant` answers 401 `Grant.UnmappedSubject`. Map the external identity to your own
user, then issue your own token.

## Be an OAuth server

`Birko.Security.OAuth.Server` implements OAuth 2.1: authorization code + PKCE, client credentials,
refresh tokens (stored hashed, rotated), device authorization (RFC 8628) and dynamic client
registration. No implicit flow, no password grant — OAuth 2.1 removed both.

<!-- verify:skip settings, tokenProvider and tokenOptions are the reader's; it is host startup code -->
```csharp
builder.Services.AddOAuthServerSqLiteStores("data/oauth.db");    // or AddOAuthServerInMemoryStores()
builder.Services.AddSingleton(sp => new OAuthServer(
    settings, tokenProvider, tokenOptions,
    sp.GetRequiredService<IOAuthClientStore>(), sp.GetRequiredService<IAuthorizationCodeStore>(),
    sp.GetRequiredService<IRefreshTokenStore>(), sp.GetRequiredService<IDeviceCodeStore>(),
    sp.GetRequiredService<IConsentStore>(),
    deviceVerificationUri: "https://auth.example.com/device"));

app.MapOAuthServer(o =>
{
    o.AllowDynamicRegistration = true;
    o.ConfigureRegistration = b => b.RequireAuthorization("admin");
});
```

`MapOAuthServer` maps `/token`, `/device_authorization`, `/device/approve`, `/authorize` and (opt-in)
`/register`. The user-facing ones require an authenticated principal — the user id comes from it,
never from a request field. OpenID Connect `id_token` issuance is out of scope here.

## Secrets

Both Vault and Azure Key Vault expose the same provider shape, so which one you use is configuration:

```csharp
var secret  = await secretProvider.GetSecretAsync("Db:Password");
var secrets = await secretProvider.ListSecretsAsync();
```

`Birko.Security.Vault.Configuration` plugs Vault into `IConfiguration`, so secrets arrive as ordinary
configuration values.

## Multi-tenancy

Tenant isolation lives in the data layer (`Birko.Data.Tenant`) rather than here, but it is a security
boundary and worth stating plainly:

⚠️ **The tenant wrappers fail *open* by default when no tenant is resolved** (opt into
`TenantIsolationMode.Strict` to fail closed — see [[Multi-Tenancy]]). That is deliberate — a system
operation legitimately has no tenant — but it means **anything that resolves a tenant must publish it**
via `ResolvedTenant.Publish(context, guid, source)`. A source that does not publish is a source the
correlation guard cannot see, and it will not complain.

If you use tenancy, scope the **read**, not just the write. A tenant term on writes alone leaves
reads, counts, previews and deletes operating across every tenant.

## Practical notes

- **Rotate anything that reaches a config file.** `appsettings.Development.json` should be gitignored
  and usually is — check yours.
- **A URI that parses is not a URL you trust.** On Unix, `/some/path` parses as an absolute `file:`
  URI. If you mean an HTTPS endpoint, check the scheme, not just that parsing succeeded.
- **Query-string tokens are accepted only where a header cannot be set** — WebSocket upgrades,
  EventSource, and paths you list in `Jwt.QueryTokenPathPrefixes`. Elsewhere they would end up in
  access logs and `Referer` headers.

## Next

- [[Communication]] — Google / Microsoft sign-in and the HTTP layer
- [[Data and Stores]] — tenant scoping and soft delete
