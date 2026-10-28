# Files and Serialization

<!-- verify:context
using Birko.Storage;
using Birko.Storage.Local;
using Birko.Storage.AzureBlob;
using Birko.Serialization;
using Birko.Serialization.Json;
using Birko.Serialization.Xml;
using Birko.Serialization.Newtonsoft;
using Birko.Serialization.MessagePack;
using Birko.Serialization.Protobuf;
IFileStorage storage = null!;
AzureBlobStorage blobs = null!;
Stream upload = Stream.Null;
byte[] png = Array.Empty<byte>();
public class Product
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}
var product = new Product { Name = "Widget", Price = 9.99m };
-->

Two small layers that most applications need sooner or later: **somewhere to put files** (uploads,
images, exports) and **a way to turn objects into bytes** that is not hard-wired to one library.

| Project | For |
|---|---|
| `Birko.Storage` | `IFileStorage` — upload, download, list, copy, move — plus `LocalFileStorage` |
| `Birko.Storage.AzureBlob` | the same interface over Azure Blob Storage, with SAS presigned URLs |
| `Birko.Serialization` | `ISerializer` + System.Text.Json and System.Xml implementations |
| `.Serialization.Newtonsoft` | Json.NET |
| `.Serialization.MessagePack` | compact binary |
| `.Serialization.Protobuf` | Protocol Buffers (protobuf-net) |
| `.Serialization.Yaml` | YAML (YamlDotNet) |

---

# File storage

Paths are forward-slash keys — `products/42/photo.png` — on every backend. Folders are just prefixes.

## Local disk

```csharp
using Birko.Storage;
using Birko.Storage.Local;
using Birko.Time;

var storage = new LocalFileStorage(new StorageSettings(@"C:\data\files", "files"), new SystemDateTimeProvider());

var file = await storage.UploadAsync("products/42/photo.png", upload, "image/png");
Console.WriteLine($"{file.Path} {file.Size} bytes, etag {file.ETag}");

var found = await storage.DownloadAsync("products/42/photo.png");
if (found.Found)
{
    using var stream = found.Value!;   // you own the stream - dispose it
}
```

A miss is not an exception: `DownloadAsync` and `GetReferenceAsync` return a `StorageResult<T>`
whose `Found` is false. `DeleteAsync` returns whether there was anything to delete.

## The rest of the interface

```csharp
var all    = await storage.ListAsync(prefix: "products/42/", maxResults: 100);
var exists = await storage.ExistsAsync("products/42/photo.png");
var info   = await storage.GetReferenceAsync("products/42/photo.png");   // metadata, no content

await storage.CopyAsync("products/42/photo.png", "archive/42/photo.png");
await storage.MoveAsync("tmp/upload.png", "products/43/photo.png");
await storage.DeleteAsync("products/42/photo.png");

// helpers for small files
await storage.UploadBytesAsync("thumbs/42.png", png, "image/png");
var bytes = await storage.DownloadBytesAsync("thumbs/42.png");
```

## Upload rules

`StorageOptions` — per call, or once as `StorageSettings.DefaultOptions` — enforce what an upload may be:

```csharp
var options = new StorageOptions
{
    MaxFileSize         = 5 * 1024 * 1024,
    AllowedContentTypes = new[] { "image/png", "image/jpeg" },
    OverwriteExisting   = true,
    Metadata            = new() { ["uploadedBy"] = "jana" },
};

await storage.UploadAsync("avatars/jana.png", upload, "image/png", options);
```

A violation throws a typed `StorageException`: `FileTooLargeException`, `ContentTypeNotAllowedException`,
`FileAlreadyExistsException`, `InvalidPathException`.

⚠️ **Overwriting is off by default.** A second upload to the same path throws
`FileAlreadyExistsException` unless `OverwriteExisting` is set — so two users uploading
`avatar.png` cannot silently replace each other.

💡 **The size limit counts bytes actually written**, not the length a stream claims, and a local upload
goes to a temp file first — a failed or cancelled upload never leaves half a file in place of a good one.

⚠️ **Paths are validated.** `..` segments and rooted paths throw `InvalidPathException`, so a
user-supplied file name cannot escape the storage root. Still build paths from your own ids, not
from the file name a browser sent.

💡 `StorageSettings` takes an optional `pathPrefix` (e.g. `tenant-123/`) applied to every path —
cheap per-tenant isolation inside one root or container.

## Azure Blob Storage

Same interface, so the code above is unchanged. Authentication is an Entra ID service principal:

<!-- verify:skip account URI, tenant and credentials are the reader's -->
```csharp
var blobs = new AzureBlobStorage(
    new AzureBlobSettings("https://myaccount.blob.core.windows.net", "uploads",
                          tenantId, clientId, clientSecret),
    new SystemDateTimeProvider());
```

It also implements `IPresignedUrlStorage`, so a browser can download — or upload — directly, without
the bytes passing through your server:

```csharp
blobs.AccountName = "myaccount";
blobs.AccountKey  = "base64-account-key";   // only needed for SAS URLs

var download = await blobs.GetDownloadUrlAsync("reports/q3.pdf",
    new PresignedUrlOptions { Expiry = TimeSpan.FromMinutes(15), ContentDisposition = "attachment" });
var uploadUrl = await blobs.GetUploadUrlAsync("incoming/scan.pdf");
```

⚠️ A presigned URL is a bearer credential for its lifetime: anyone holding it can use it. Keep
`Expiry` short (the default is one hour) and never log it.

---

# Serialization

One interface, `ISerializer`, with the same surface for every format: to and from `string`,
`byte[]` and `Stream`, sync and async. Code that takes an `ISerializer` does not care which
library is behind it — which is what lets the SSE layer, the stores and the message queues
let you choose.

```csharp
ISerializer json = new SystemJsonSerializer();          // camelCase, compact by default

var text = json.Serialize(product);                     // {"name":"Widget","price":9.99}
var back = json.Deserialize<Product>(text);

var bytes = json.SerializeToBytes(product);
await json.SerializeAsync(Stream.Null, product);

Console.WriteLine($"{json.Format} {json.ContentType}"); // Json application/json
```

## Choosing a format

```csharp
ISerializer xml      = new SystemXmlSerializer();
ISerializer newton   = new NewtonsoftJsonSerializer();
ISerializer msgpack  = new MessagePackBinarySerializer();   // contractless: no attributes needed
ISerializer protobuf = new ProtobufBinarySerializer();      // needs [ProtoContract] on your types
```

| Serializer | Format | Use for |
|---|---|---|
| `SystemJsonSerializer` | JSON | the default — APIs, files, events |
| `NewtonsoftJsonSerializer` | JSON | when you already depend on Json.NET's settings or converters |
| `SystemXmlSerializer` | XML | interop; same quirks as `XmlSerializer` (no `Dictionary`) |
| `MessagePackBinarySerializer` | binary | compact, fast payloads between your own services |
| `ProtobufBinarySerializer` | binary | a schema shared with non-.NET peers |
| `YamlDotNetSerializer` | YAML | human-edited config, manifests |

Each constructor takes the library's own options (`JsonSerializerOptions`, `JsonSerializerSettings`,
`MessagePackSerializerOptions`, YamlDotNet's builders) when the defaults do not fit.

⚠️ **For binary formats, `Serialize` returns Base64.** `ISerializer.Serialize` has to return a
`string`, so MessagePack and Protobuf encode their bytes. Use `SerializeToBytes` or the stream
overloads when you actually want the bytes.

⚠️ **Protobuf needs attributes; MessagePack does not.** protobuf-net throws on a type without
`[ProtoContract]` / `[ProtoMember]`. The MessagePack serializer defaults to the contractless resolver,
so plain classes work — at the cost of writing property names into every payload.

```csharp
using Birko.Serialization.Yaml;

public class AppConfig { public string Name { get; set; } = string.Empty; public int Port { get; set; } }

ISerializer yaml = new YamlDotNetSerializer();   // camelCase, ignores unknown keys when reading
var config = yaml.Deserialize<AppConfig>(File.ReadAllText("app.yaml"));
```

## Next

- [[Data and Stores]] — JSON and XML file stores use these serializers
- [[Communication]] — SSE events and REST bodies
