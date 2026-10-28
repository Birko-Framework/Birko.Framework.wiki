# Localization

<!-- verify:context
using System.Globalization;
using Birko.Localization;
using Birko.Localization.Data;
using Birko.Data.Localization.Models;
using Birko.Data.Localization.Decorators;
using Birko.Data.Localization.Translations;
public class Product : AbstractModel, ILocalizable
{
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public IReadOnlyList<string> GetLocalizableFields() => new[] { nameof(Name), nameof(Description) };
}
public class RequestCulture : IEntityLocalizationContext
{
    public CultureInfo CurrentCulture { get; set; } = CultureInfo.GetCultureInfo("en");
    public CultureInfo DefaultCulture => CultureInfo.GetCultureInfo("en");
}
var culture = new RequestCulture();
ILocalizer localizer = null!;
ITranslationProvider provider = null!;
IEntityTranslations<Product> translations = null!;
var productId = Guid.NewGuid();
Birko.Data.SQL.PostgreSQL.Stores.AsyncPostgreSQLStore<Product> entityStore = null!;
Birko.Data.SQL.PostgreSQL.Stores.AsyncPostgreSQLStore<EntityTranslationModel> translationStore = null!;
-->

Two different problems, two halves of the framework:

| You need to translate… | Use | Example |
|---|---|---|
| **your application's text** — labels, messages, emails | `Birko.Localization` (+ `.Data`) | `"orders.empty"` → *"No orders yet"* / *"Zatiaľ žiadne objednávky"* |
| **your data** — a product's name, a category's description | `Birko.Data.Localization` (+ `.SQL`, `.MongoDB`, `.RavenDB`) | one `Product`, its `Name` in English, Slovak and German |

They are independent: use either without the other.

---

# UI strings

## A localizer

A localizer resolves a **key** in a **culture** from a translation provider:

```csharp
using Birko.Localization;

var provider = InMemoryTranslationProvider.Create()
    .AddTranslation("en", "greeting", "Hello {name}")
    .AddTranslation("sk", "greeting", "Ahoj {name}")
    .AddTranslation("en", "orders.empty", "No orders yet")
    .Build();

var settings = LocalizationSettings.Default
    .WithDefaultCulture(CultureInfo.GetCultureInfo("en"))
    .WithMissingKeyBehavior(MissingKeyBehavior.ReturnKey);

ILocalizer localizer = new Localizer(provider, settings);

var hi    = localizer.Get("greeting", new Dictionary<string, object?> { ["name"] = "Jana" },
                          CultureInfo.GetCultureInfo("sk"));      // "Ahoj Jana"
var empty = localizer.Get("orders.empty", CultureInfo.GetCultureInfo("sk-SK"));
                                                                   // no sk-SK, no sk → "No orders yet"
```

**The fallback chain** is: the exact culture (`sk-SK`) → its parent (`sk`) → the default culture → the
missing-key behaviour (`ReturnKey`, `ReturnEmpty` or `ThrowException`). Turn the middle step off with
`WithFallbackToParentCulture(false)`.

With no culture argument, the localizer asks its `ICultureResolver`. The default,
`ThreadCultureResolver`, reads `CultureInfo.CurrentUICulture` — which is what ASP.NET Core's request
localization middleware sets. Supply your own resolver for anything else.

Placeholders are `{name}` with a dictionary, or `{0}` with an `object[]`. Both are formatted in the
**resolved** culture, so numbers and dates in an interpolated value come out right for the reader.

## Where translations live

| Provider | Reads |
|---|---|
| `InMemoryTranslationProvider` | a builder — tests, seed data |
| `JsonTranslationProvider(dir)` | `en.json`, `sk.json`, `sk-SK.json` — nested objects flatten to dotted keys |
| `ResxTranslationProvider(dir, baseName)` | `.resx` files |
| `DatabaseTranslationProvider(store)` | `TranslationModel` rows in **any** Birko store, cached (5 min default) |
| `CompositeTranslationProvider(a, b, …)` | the first provider that has the key wins |

```csharp
// files ship with the app, overrides are edited in the database
var composite = new CompositeTranslationProvider(
    new DatabaseTranslationProvider(new AsyncInMemoryStore<TranslationModel>(), cacheDuration: TimeSpan.FromMinutes(1)),
    provider);
```

`{ "orders": { "empty": "No orders yet" } }` in `en.json` is the key `orders.empty`.

⚠️ **`DatabaseTranslationProvider`'s synchronous members block on async I/O** on a cache miss. On a
thread with a single-threaded `SynchronizationContext` (a WPF/WinForms UI thread, legacy ASP.NET) that
can deadlock — call `GetTranslationAsync` there.

⚠️ `JsonTranslationProvider` throws `DirectoryNotFoundException` at construction if the folder is
missing. That is on purpose: a typo in a path should fail at startup, not show every key raw.

## Plurals, numbers and dates

```csharp
var sk    = CultureInfo.GetCultureInfo("sk");
var form  = new CldrPluralizer().GetPluralForm(3, sk);              // Slovak: 1 | 2–4 | 0,5+ → 3 is form 1
var price = new NumberFormatter().FormatCurrency(1234.5m, "EUR", sk); // Slovak separators, € symbol
var ago   = new DateFormatter().FormatRelative(DateTime.UtcNow.AddHours(-2), DateTime.UtcNow, sk);
```

`CldrPluralizer` knows the CLDR rules for the common European languages and Arabic (six forms); an
unknown language falls back to *one / other*.

---

# Translated entity fields

## Declare what translates

```csharp
using Birko.Data.Localization.Models;

public class Product : AbstractModel, ILocalizable
{
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public decimal Price { get; set; }

    public IReadOnlyList<string> GetLocalizableFields() => new[] { nameof(Name), nameof(Description) };
}
```

Localizable fields must be public read/write `string` properties — anything else is refused when the
wrapper is built, not on the first write.

## Wrap the store

The wrapper needs the entity store, a **translation store**, and a context saying which culture the
current caller wants:

```csharp
using Birko.Data.Localization.Decorators;

public class RequestCulture : IEntityLocalizationContext
{
    public CultureInfo CurrentCulture { get; set; } = CultureInfo.GetCultureInfo("en");
    public CultureInfo DefaultCulture => CultureInfo.GetCultureInfo("en");
}

var culture  = new RequestCulture();
var products = new LocalizedStoreWrapper<InMemoryStore<Product>, Product>(
    new InMemoryStore<Product>(),
    new InMemoryStore<EntityTranslationModel>(),
    culture);

var id = products.Create(new Product { Name = "Chair", Price = 49m });   // English: the base row

culture.CurrentCulture = CultureInfo.GetCultureInfo("sk");
var chair = products.Read(id)!;
chair.Name = "Stolička";
products.Update(chair);                    // writes a translation row; the base row keeps "Chair"

var found = products.Read(x => x.Name == "Stolička");   // filters on the translated value
```

How it behaves:

- **The default culture lives on the entity itself.** Its values are the base columns; there are no
  translation rows for it.
- **Reads** overlay the current culture's translations; a field with no translation falls back to the
  base value.
- **Filters and sorting on a translated field are rewritten** to query the translation store, so
  `x.Name == "Stolička"` works in Slovak. A broad match is resolved in chunks of 500 entities.
- **An update in another culture never overwrites the base column.** The wrapper reads the stored
  base values back and writes those, sending your text to the translation row instead — that costs
  one extra read per update.
- **Deletes** remove the entity's translations too.

Async code uses `AsyncLocalizedStoreWrapper` / `AsyncLocalizedBulkStoreWrapper`.

⚠️ **The translation store must not be soft-deleting.** The wrapper refuses one at construction: a
"deleted" translation that still matches filters would resurface as a live value.

## Making the two writes one

A translated write touches two stores. By default that is **best effort** — the second write can fail
after the first succeeded. On SQL, MongoDB and RavenDB pass a real boundary:

```csharp
using Birko.Data.Localization.SQL;
using Birko.Data.SQL.PostgreSQL.Stores;

// entityStore, translationStore: AsyncPostgreSQLStore<Product> / <EntityTranslationModel>, settings already set

// build it AFTER SetSettings — the database is read when For() runs
var boundary = SqlLocalizedWriteBoundary.For(entityStore, translationStore, requireAtomic: true);
var products = new AsyncLocalizedBulkStoreWrapper<AsyncPostgreSQLStore<Product>, Product>(
    entityStore, translationStore, culture, boundary);
```

`For` returns an atomic boundary when both stores reach the same database, best effort otherwise;
`requireAtomic: true` throws instead of quietly downgrading. `MongoLocalizedWriteBoundary` and
`RavenLocalizedWriteBoundary` have the same shape.

On SQL the translation table needs its schema: `LocalizationSqlMappings.Register(registry)` before the
registry's `ApplyToDatabase()`. On MongoDB, `LocalizationMongoIndexes.EnsureAsync(store)` creates the
unique key and value-hash indexes.

## Every language at once

The wrapper follows one ambient culture. An editor screen wants all of them — that is
`IEntityTranslations<T>`, registered with `services.AddEntityTranslations<Product>()`:

```csharp
var all = await translations.GetAllCulturesAsync(productId);          // "sk" → "Name" → "Stolička"

await translations.SetAsync(productId, CultureInfo.GetCultureInfo("de"),
    new Dictionary<string, string?> { ["Name"] = "Stuhl", ["Description"] = null });   // null removes

var taken = await translations.ExistsAsync("Name", CultureInfo.GetCultureInfo("de"), "Stuhl");
```

Every method costs a fixed number of queries regardless of how many fields it touches.
`SetAsync` **refuses the default culture** — those values are the entity's own columns; update the
entity instead.

## Next

- [[Data and Stores]] — the decorators this wrapper composes with
- [[SQL Databases]] — model mappings and `ApplyToDatabase()`
- [[Validation and Rules]] — the messages you will want to translate
