# Validation and Rules

<!-- verify:context
using Birko.Validation;
using Birko.Validation.Fluent;
using Birko.Validation.Integration;
using Birko.Rules;
public class Customer : AbstractModel
{
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public int Age { get; set; }
    public string Country { get; set; } = string.Empty;
}
public class CustomerValidator : AbstractValidator<Customer>
{
    public CustomerValidator()
    {
        RuleFor(x => x.Name).Required().MaxLength(100);
    }
}
var customer = new Customer();
var alarms = new RuleSet("alarms");
-->

Two projects that look alike and answer different questions:

| Project | Answers | Rules are… |
|---|---|---|
| `Birko.Validation` | *Is this object allowed to be saved?* | C# code, fixed at compile time |
| `Birko.Rules` | *Does this data match a condition somebody configured?* | data — built at runtime, storable, editable by users |

Use **Validation** for invariants ("an email must look like an email"). Use **Rules** when the condition
itself is configuration — an alarm threshold, a pricing tier, a warehouse policy. The two meet in
`RuleBasedValidator`, which turns a rule set into a validator.

---

# Validation

## A validator

Inherit `AbstractValidator<T>` and declare rules in the constructor:

```csharp
using Birko.Validation.Fluent;

public class CustomerValidator : AbstractValidator<Customer>
{
    public CustomerValidator()
    {
        RuleFor(x => x.Name).Required().MaxLength(100);
        RuleFor(x => x.Email).Required().Email();
        RuleFor(x => x.Age).Range(18, 130);
        RuleFor(x => x.Country).In("SK", "CZ", "AT");
        RuleFor(x => x.Email).MustSatisfy(c => !c.Email.EndsWith("@example.com"),
                                          "Use a real address.", "FAKE_EMAIL");
    }
}
```

| Rule | Checks |
|---|---|
| `Required()` | not null, not empty |
| `Email()` | address shape |
| `MinLength` / `MaxLength` / `Length(min, max)` | string length |
| `Range(min, max)`, `GreaterThanOrEqual`, `LessThanOrEqual` | any `IComparable` |
| `Matches(pattern)` | regex |
| `In(...)`, `NotEqual(value)` | allowed / forbidden values |
| `Must(value => …)` | custom check on the property |
| `MustSatisfy(entity => …)` | custom check across the whole object |

Every rule takes an optional message; `Must`/`MustSatisfy` also take an error code.

## Running it

```csharp
var result = new CustomerValidator().Validate(customer);

if (!result.IsValid)
{
    foreach (var error in result.Errors)
        Console.WriteLine($"{error.PropertyName}: {error.ErrorCode} {error.Message}");

    var forApi = result.ToDictionary();   // property → messages, the shape ProblemDetails wants
}
```

A failure is data, not an exception — `Validate` only throws for a `null` instance. Throw it yourself
with `throw new ValidationException(result)` when you want one.

⚠️ **`In()` with no values throws at construction.** An empty allowed-set would make the property
unsatisfiable, so it is refused when the validator is built rather than failing every object later.

## Validating on every save

Wrap a store, and nothing invalid gets written:

```csharp
var store = new ValidatingStoreWrapper<InMemoryStore<Customer>, Customer>(
    new InMemoryStore<Customer>(), new CustomerValidator());

try
{
    store.Create(new Customer { Name = "" });
}
catch (ValidationException ex)
{
    var errors = ex.ValidationResult.Errors;   // what failed, per property
}
```

`Create`, `Update` and `Save` validate; reads and deletes pass straight through. For async code use
`AsyncValidatingStoreWrapper`, or `AsyncValidatingBulkStoreWrapper` to keep the bulk API.

⚠️ **A filtered update is validated too — and that costs a read.** `UpdateAsync(filter, action)` on the
bulk wrapper loads the matching rows, applies your change in memory and validates the result before
writing. That is what stops "switch to the filtered overload" from becoming "skip validation", but on
a large match it is not free.

💡 The sync `ValidatingStoreWrapper` implements `IStore<T>` only. If you need bulk operations *and*
validation, use the async bulk wrapper.

---

# Rules

A rule is a condition held as **data**: a field, an operator and a value.

```csharp
using Birko.Rules;

var tooHot = new Rule("Temperature", ComparisonOperator.GreaterThan, 80)
{
    Name = "Overheat", Severity = RuleSeverity.Critical,
};

var outOfRange = RuleGroup.Or(
    tooHot,
    new Rule("Temperature", ComparisonOperator.LessThan, -20),
    Rule.Between("Humidity", 90, 100));

var alarms = new RuleSet("Cold-store alarms", outOfRange);
```

Operators: `Equal`, `NotEqual`, `GreaterThan(OrEqual)`, `LessThan(OrEqual)`, `Between`, `IsNull`,
`IsNotNull`, `Contains`, `NotContains`, `StartsWith`, `EndsWith`, `Like`, `In`, `NotIn`. Groups nest,
and any rule or group can be negated with `IsNegated` or switched off with `IsEnabled`.

## Evaluating in memory

The evaluator needs a **context** — something that can answer "what is the value of this field?":

```csharp
var reading = DictionaryRuleContext.From(("Temperature", 85), ("Humidity", 40));

var evaluator = new RuleEvaluator();              // stateless — one instance for the app
var fired = evaluator.Evaluate(alarms, reading);  // only the rules that matched

foreach (var hit in fired)
    Console.WriteLine($"{hit.Rule.Name ?? "rule"} ({hit.Severity}): {hit.ActualValue}");
```

| Context | Reads |
|---|---|
| `DictionaryRuleContext` | a `string → object` map — telemetry, form posts, ad-hoc data |
| `ObjectRuleContext<T>` | any object by reflection, including dotted paths (`Address.City`) |

⚠️ **A field the object doesn't have matches nothing.** On `ObjectRuleContext` a typo such as
`"Temprature"` is a mistake in the rule, not a missing value — so even `IsNull` does not match it. A
dictionary is open-ended, so there a missing key *does* read as null.

## The same rule as a database filter

`RuleExpressionConverter` turns a rule tree into an `Expression<Func<T, bool>>`, so a rule a user
configured can run **inside the database** through any store:

```csharp
var adults = new Rule("Age", ComparisonOperator.GreaterThanOrEqual, 18);
var filter = RuleExpressionConverter.ToExpression<Customer>(adults);

var store   = new InMemoryStore<Customer>();
var matches = store.Read(filter, null, null, null);
```

⚠️ **A rule that cannot become a predicate matches nothing — never everything.** An unknown field, a
disabled rule or an empty group yields `x => false`, and negation is never applied to such a leaf. A
"not anything" that silently became "every row" is the bug this guards against.

⚠️ **Case is the one place the two paths differ.** The in-memory evaluator compares strings
case-insensitively; a store filter uses the database's own comparison (ordinal on SQLite and
PostgreSQL). `Name Equal "widget"` can match in memory and not in the database.

`Birko.Data.Patterns` wraps the same converter as `RuleSpecification<T>`, if you use specifications.

## Rules as a validator

```csharp
var mustBeAdult = new Rule("Age", ComparisonOperator.LessThan, 18)
{
    Description = "Customers must be adults.", Severity = RuleSeverity.High,
};

var validator = new RuleBasedValidator<Customer>(new RuleSet("Signup", mustBeAdult));
var result    = validator.Validate(customer);    // Age 17 → one error on "Age"
```

⚠️ **Here a rule describes the violation.** A rule that *matches* becomes an error — so write
"age **under** 18", not "age at least 18". The error code is `RULE_<SEVERITY>` and the message is the
rule's `Description`.

## Next

- [[Data and Stores]] — the stores a validator wraps and a rule filters
- [[Localization]] — translated messages for the errors above
