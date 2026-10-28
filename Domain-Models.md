# Domain Models

<!-- verify:context
using Birko.Models.Product;
using Birko.Models.Customers;
using Birko.Models.Category;
var products  = new InMemoryStore<Product>();
var customers = new InMemoryStore<Customer>();
var categories = new InMemoryStore<Category>();
-->

Ready-made business entities — products, customers, prices, stock, users — so an e-commerce or
back-office app does not start by re-inventing `Customer` for the fifth time. They are ordinary Birko
models: every store from [[Data and Stores]] persists them unchanged.

Use them as they are, extend them, or ignore them entirely. Nothing else in the framework requires
them.

## The projects

| Project | Gives you |
|---|---|
| `Birko.Models` | value objects — `Money`, `MoneyWithTax`, `Quantity`, `Percentage`, `PostalAddress` — plus `AbstractTree` and `SourceValue` |
| `Birko.Models.Contracts` | small capability interfaces: `ICatalogItem`, `IPriceable`, `IHierarchical`, `IDocument<TLine>`, `IBatchable`, `IAddressable`, `IContactable`, … **zero dependencies** |
| `Birko.Models.Category` | `Category` — a tree with materialised path and slug |
| `Birko.Models.Customers` | `Customer`, `BaseCustomer`, `Address`, `InvoiceAddress`, `ContactPerson`, `CustomerBankAccount` |
| `Birko.Models.Inventory` | `StockItem`, `StockItemVariant`, `StorageLocation`, `StockMovement`, `StockBalance`, `InventoryDocument` + lines |
| `Birko.Models.Pricing` | `Currency`, `CurrencyRate`, `Tax`, `PriceGroup`, `PriceList`, `PriceListEntry`, `Discount` |
| `Birko.Models.Product` | `Product`, `MeasureUnit`, `UnitConversion`, `ProductPartnerCode` |
| `Birko.Models.SEO` | `SEO` — title and description per URL path |
| `Birko.Models.Users` | `User`, `UserLogin`, `UserProfile`, `Role`, `RolePermission`, `Tenant`, `UserRole`, `UserTenant` |

Each domain follows the same three-folder shape:

```
Models/       what you store        Birko.Models.Customers.Customer
ViewModels/   what you show/edit    Birko.Models.Customers.ViewModels.Customer
Filters/      reusable queries      Birko.Models.Customers.Filters.Customer
```

The SQL companions — `Birko.Models.SQL` plus `Birko.Models.{Customers,Inventory,Pricing,Product,Users}.SQL` —
are covered [below](#on-a-sql-database).

## Using a model with a store

They are plain models, so there is nothing to learn:

```csharp
var id = products.Create(new Product
{
    SKUCode     = "W-100",
    BarCode     = "8580000000017",
    Name        = "Widget",
    Description = "A widget.",
    Category    = "tools",
});

var widget = products.Read(id);
```

Most entities derive from `AbstractLogModel`, so they carry `Guid`, `CreatedAt` and `UpdatedAt`, and
the timestamp decorator fills them in for you.

### Shipped filters

The `Filters/` classes implement `IFilter<T>` — a named query you can hand around instead of a lambda:

```csharp
using Birko.Models.Product.Filters;

var bySlug = new ProductBySlug<Product>("widget");
var hits   = products.Read(bySlug.Filter(), null, null, null);
```

## View models and `LoadFrom`

A model and its view model are separate classes. The model knows how to load itself from the view
model, which is what a repository or an edit form calls:

```csharp
var form = new Birko.Models.Customers.ViewModels.Customer { Name = "ACME", Code = "C-001" };

var customer = new Customer();
customer.LoadFrom(form);          // copies Name, Code, and the price group's Guid
customers.Create(customer);
```

`CopyTo` goes the other way between two models of the same type, and returns a clone of the right
runtime type — `Customer.CopyTo` overrides the base one so it never silently drops the subclass's
fields.

## Value objects

Immutable, equality by value, and they refuse to mix units:

```csharp
using Birko.Models.ValueObjects;

var price = new Money(9.99m, "EUR");
var total = price.Multiply(3).Round(2);          // 29.97 EUR
var sum   = total.Add(new Money(5m, "EUR"));     // 34.97 EUR

var stock = new Quantity(12m, "pcs").Subtract(new Quantity(2m, "pcs"));
```

⚠️ `new Money(1m, "EUR").Add(new Money(1m, "USD"))` throws. Adding across currencies needs a rate —
that is `CurrencyRate` in `Birko.Models.Pricing`, applied by you, not by the value object.

## Trees: categories and anything `IHierarchical`

`Category` implements `IHierarchical` — `ParentGuid`, a materialised `Path` (`/root/child/…`) and
`Depth` — so "everything under this category" is one prefix query, not a recursive walk:

```csharp
using Birko.Models.Contracts;

var root  = new Category { Guid = Guid.NewGuid(), Title = "Tools", Description = "" };
var child = new Category { Guid = Guid.NewGuid(), Title = "Hammers", Description = "" };

HierarchyHelper.ComputePath(root,  root.Guid,  null);
HierarchyHelper.ComputePath(child, child.Guid, root);    // child.Path = "/{root}/{child}", Depth = 1

categories.Create(new[] { root, child });

var underTools = categories.Read(c => c.Path.StartsWith(root.Path + "/"), null, null, null);
```

`HierarchyHelper.RewriteDescendantPaths` fixes the subtree when you move a node, and `IsDescendantOf`
stops you moving a node under itself.

## On a SQL database

The domain models carry **no SQL attributes** — so the core projects stay storage-neutral. SQL mapping
is a separate, fluent layer in `Birko.Models.SQL`, and each domain ships its canonical mappings in a
sibling project:

| Mapping project | Maps |
|---|---|
| `Birko.Models.Users.SQL` | users, logins, profiles, roles, permissions, tenants and the joins |
| `Birko.Models.Customers.SQL` | customers, addresses, contact persons |
| `Birko.Models.Inventory.SQL` | stock items, locations, movements, balances, document lines |
| `Birko.Models.Pricing.SQL` | currencies, taxes, price groups |
| `Birko.Models.Product.SQL` | measure units and conversions, partner codes |

Import only the domains you persist. Register the mappings once at start-up, **before the first store
call**:

```csharp
using Birko.Models.SQL.Mapping;
using Birko.Models.Customers.SQL.Mappings;

var registry = new ModelMapRegistry();
registry.Register(new CustomerMapping());
registry.Register(new AddressMapping());
registry.ApplyToDatabase();      // table names, lengths, precision, keys, indexes

var store = new SQLiteStore<Customer>();
store.SetSettings(new SqLiteSettings(@"C:\data", "shop.db"));
store.Create(new Customer { Name = "ACME", Code = "C-001" });   // table "Customers" created on first use
```

`registry.RegisterFromAssembly(typeof(Program).Assembly)` picks up every `IModelMapping<T>` in an
assembly instead of listing them.

### Writing your own mapping

The same API maps your own models — handy when you cannot or do not want to put attributes on them:

```csharp
using Birko.Models.SQL.Mapping;

public class Invoice : AbstractLogModel
{
    public string Number { get; set; } = string.Empty;
    public decimal Total { get; set; }
}

public class InvoiceMapping : IModelMapping<Invoice>
{
    public void Configure(ModelMap<Invoice> map)
    {
        map.ToTable("Invoices").HasPrimary(x => x.Guid);
        map.Property(x => x.Number).HasMaxLength(32).HasUniqueIndex("UX_Invoices_Number");
        map.Property(x => x.Total).HasPrecision(18).HasScale(2);
    }
}
```

⚠️ **A mapping that cannot be applied is refused, not dropped.** `HasMaxLength` on a `decimal`, or
`HasPrecision` on a `string`, throws from `ApplyToDatabase()`. It used to be accepted and silently
ignored, which is how 73 columns ended up as unbounded text.

## Extending a model

The classes are not sealed, and their `LoadFrom` / `CopyTo` methods are `virtual` — derive, add your
fields, and chain to `base`:

```csharp
using Birko.Models.Customers;

public class ShopCustomer : Customer
{
    public int LoyaltyPoints { get; set; }

    public virtual ShopCustomer CopyTo(ShopCustomer clone)
    {
        clone = (ShopCustomer)base.CopyTo((Customer)clone);
        clone.LoyaltyPoints = LoyaltyPoints;
        return clone;
    }
}
```

If a store already holds plain `Customer` rows, `ShopCustomer` is a **different table** on SQL — the
type is the identity. Decide early which one you persist.

## How the domains depend on each other

```
Birko.Models.Contracts      zero dependencies
Birko.Models                value objects
  ├─ .Category    → Contracts, Data.Patterns (tree, slugs)
  ├─ .SEO
  ├─ .Product      → Contracts, Data.Patterns (slugs)
  ├─ .Pricing
  ├─ .Customers    → Pricing   (a customer belongs to a PriceGroup)
  ├─ .Inventory    → Contracts
  └─ .Users
```

⚠️ **`Customers` pulls in `Pricing`.** `Customer.PriceGroupGuid` loads from
`Birko.Models.Pricing.ViewModels.PriceGroup`, so importing customers without pricing will not compile.

## Next

- [[Data and Stores]] — the stores these models are saved with
- [[SQL Databases]] — attributes, providers and migrations, the alternative to fluent mapping
