# Email and Templates

<!-- verify:context
using Birko.Messaging;
using Birko.Messaging.Email;
using Birko.Messaging.Templates;
public class WelcomeModel
{
    public string Name { get; set; } = string.Empty;
    public string? Coupon { get; set; }
}
IEmailSender sender = null!;
var settings = new EmailSettings("smtp.example.com", 587, "mailer", "secret");
var model = new WelcomeModel { Name = "Ada" };
-->

`Birko.Messaging` sends **messages to people** — email over SMTP today, with the same contract for SMS
and push. It renders the body from a template first. This is a different thing from the event bus and
queues in [[Events and Messaging]], which move messages between programs.

| Project | For |
|---|---|
| `Birko.Messaging` | `EmailMessage`, `SmtpEmailSender`, `StringTemplateEngine`, the SMS / push contracts |
| `Birko.Messaging.Razor` | `RazorTemplateEngine` — full Razor (`.cshtml`) templates, from strings or files |

## Sending an email

```csharp
var settings = new EmailSettings("smtp.example.com", 587, "mailer", "secret")
{
    DefaultFrom = new MessageAddress("noreply@example.com", "Example Shop"),
    Timeout     = 10_000,                       // ms, for the WHOLE send — see below
};

using var sender = new SmtpEmailSender(settings);

var result = await sender.SendAsync(new EmailMessage
{
    Recipients = [new MessageAddress("ada@example.com", "Ada")],
    Subject    = "Welcome",
    Body       = "<p>Hello Ada</p>",
    IsHtml     = true,
});
```

`EmailSettings` sits on the usual settings chain (`RemoteSettings`): host in `Location`, plus `Port`,
`UserName`, `Password`, and `UseSecure`, which defaults to **true**. `From` falls back to `DefaultFrom`;
with neither, the send fails rather than guessing.

`EmailMessage` also carries `Cc`, `Bcc`, `ReplyTo`, `PlainTextBody` (the text alternative to an HTML
body), `Attachments` (`MessageAttachment` — set `IsInline` + `ContentId` for images referenced as
`cid:`), `Priority` and custom `Headers`. For one-liners there is
`SendAsync(from, to, subject, body, isHtml)`.

## Failures are results, not exceptions

`SendAsync` returns a `MessageResult`. A refused or broken send comes back as `Success == false`, with
`Error`, the `Exception`, and — the useful part — a **`FailureKind`** saying whether retrying can help:

```csharp
var result = await sender.SendAsync(new EmailMessage
{
    Recipients = [new MessageAddress("ada@example.com")],
    Subject    = "Receipt",
    Body       = "Thanks!",
});

if (!result.Success)
{
    switch (result.FailureKind)
    {
        case MessageFailureKind.Transient:  /* 4xx, timeout, dropped connection — retry later */ break;
        case MessageFailureKind.Permanent:  /* 5xx, bad mailbox, no recipients — do not retry */ break;
        case MessageFailureKind.Unknown:    /* could not tell — retry with a cap */ break;
    }
}
```

`IsTransientFailure` is the shortcut. The kind is decided from the SMTP status code, the failed
recipients and the inner exception (`SmtpFailureClassifier`) — never from the exception type alone, because
`SmtpException` covers both "server busy" and "no such user".

⚠️ **`EmailSettings.Timeout` bounds the whole send**, including the wait behind another send on the same
sender, and holds on the async path too. A send abandoned at the deadline is a failed, **Transient**
result. **Your own cancellation is different**: cancelling the token you passed still throws
`OperationCanceledException`, so "I gave up" and "the server was slow" stay distinguishable.

💡 One `SmtpEmailSender` sends one message at a time (it serialises on an internal lock). Register it as
a singleton and let a background job queue absorb bursts — see [[Workflow and Background Jobs]]; the
`FailureKind` maps directly onto "retry this job or give up".

## Templates without Razor

`StringTemplateEngine` fills `{{Property.Path}}` placeholders from any object by reflection, with optional
sections:

```csharp
var engine = new StringTemplateEngine();

var body = await engine.RenderAsync(
    "Hello {{Name}}!{{#if Coupon}} Your code: {{Coupon}}{{/if}}",
    model);                                     // "Hello Ada!"
```

A `{{#if}}` section is kept when the value is **present**: not null, not blank, not `false`. A `0` is
present — a quantity of zero is a value, not an absence.

⚠️ **Mistakes throw instead of reaching a customer.** A placeholder naming a property that does not exist,
an unbalanced `{{#if}}` / `{{/if}}` or a nested section raises `TemplateRenderException` — no literal
`{{Name}}` lands in someone's inbox.

### Encoding merged values

Values are merged **as-is** by default. When the output is markup, pass an encoder; `RawPaths` lists the
values you trust:

```csharp
var engine = new StringTemplateEngine();

var markdown = await engine.RenderAsync(
    "**Hi {{Name}}**",
    model,
    new TemplateRenderOptions { Encoder = new MarkdownValueEncoder() });
```

An engine that cannot apply an encoder throws `NotSupportedException` rather than merging the values
unencoded.

## Razor templates

`Birko.Messaging.Razor` implements the same `ITemplateEngine` with full Razor, so `@Model`, loops and
layouts work:

```csharp
using Birko.Messaging.Razor;

using var razor = new RazorTemplateEngine(new RazorTemplateOptions
{
    TemplateBasePath = Path.Combine(AppContext.BaseDirectory, "EmailTemplates"),
});

var inline = await razor.RenderAsync("<p>Hello @Model.Name</p>", model);
var file   = await razor.RenderFileAsync("Welcome", model);   // EmailTemplates/Welcome.cshtml
```

Compiled templates are cached (`EnableCaching`, on by default). After editing a file at runtime call
`InvalidateFileCache("Welcome")`.

💡 Because both engines implement `ITemplateEngine`, start with `StringTemplateEngine` and move to Razor
when a template needs a loop — the calling code does not change.

## Stored templates

`IMessageTemplate` — `Name`, `Subject`, `BodyTemplate`, `IsHtml` — is the shape for templates kept in a
database or configuration. Both engines accept one directly:
`engine.RenderAsync(template, model)`.

## SMS and push

`ISmsSender` (`SmsMessage`) and `IPushSender` (`PushMessage` — title, image, click action, badge, data)
share `IMessageSender<T>`: `SendAsync`, `SendBatchAsync`, and the same `MessageResult`. The framework
ships the contracts; the provider (Twilio, FCM, …) is yours to implement against them, which keeps your
calling code provider-neutral.

## Next

- [[Events and Messaging]] — messages between programs rather than to people
- [[Workflow and Background Jobs]] — sending mail off the request thread, with retries
- [[Security]] — keeping the SMTP password out of config files
