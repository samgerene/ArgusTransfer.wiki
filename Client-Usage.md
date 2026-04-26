## Client Usage

The `IArgusClient` interface and its `ArgusClient` implementation send requests over a named pipe and return responses using the ARGUS/1.0 protocol.

### Registration

Register the client with dependency injection:

```csharp
services.AddArgusClient("mypipe");
```

With a custom default timeout:

```csharp
services.AddArgusClient("mypipe", TimeSpan.FromSeconds(60));
```

The client is registered as **transient**. Each request creates a new named pipe connection. If an `IArgusBodySerializerRegistry` is registered (e.g., via `AddArgusPipeHost` or `AddArgusPlainTextProtocol`), the client uses it automatically.

### Convenience Methods

The client provides typed methods for each verb:

| Method | Description |
|--------|-------------|
| `GetAsync(route)` | Send a GET request |
| `PostAsync(route, body)` | Send a POST request with an optional string body |
| `PutAsync(route, body)` | Send a PUT request with an optional string body |
| `PatchAsync(route, body)` | Send a PATCH request with an optional string body |
| `DeleteAsync(route)` | Send a DELETE request |
| `HeadAsync(route)` | Send a HEAD request |

All methods accept optional `timeout` and `cancellationToken` parameters.

### Basic Usage

```csharp
public class MyService : BackgroundService
{
    private readonly IArgusClient client;

    public MyService(IArgusClient client)
    {
        this.client = client;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        // GET
        var response = await this.client.GetAsync("/items", cancellationToken: stoppingToken);
        Console.WriteLine($"Status: {response.StatusCode}");
        Console.WriteLine($"Body: {response.Body}");

        // POST
        var json = JsonSerializer.Serialize(new { name = "Widget" });
        response = await this.client.PostAsync("/items", json, cancellationToken: stoppingToken);

        // PUT
        var updateJson = JsonSerializer.Serialize(new { name = "Updated Widget" });
        response = await this.client.PutAsync("/items/some-id", updateJson, cancellationToken: stoppingToken);

        // DELETE
        response = await this.client.DeleteAsync("/items/some-id", cancellationToken: stoppingToken);
    }
}
```

### Query Parameters

Overloads accepting `IReadOnlyDictionary<string, string>` append query parameters to the route:

```csharp
var queryParams = new Dictionary<string, string>
{
    { "page", "1" },
    { "size", "25" }
};

var response = await client.GetAsync("/items", queryParams, cancellationToken: stoppingToken);
// Sends: GET /items?page=1&size=25 ARGUS/1.0
```

Query parameter overloads are available for `GetAsync`, `PostAsync`, `PutAsync`, `PatchAsync`, `DeleteAsync`, and `HeadAsync`.

### Streaming Bodies

For large payloads, send a `Stream` body using chunked transfer encoding:

```csharp
using var fileStream = File.OpenRead("largefile.bin");

var response = await client.PostAsync(
    "/upload",
    fileStream,
    contentType: "application/octet-stream",
    cancellationToken: stoppingToken);
```

Stream body overloads are available for `PostAsync`, `PutAsync`, and `PatchAsync`.

### Timeouts

The client has a `DefaultTimeout` property (30 seconds by default). You can override it per request:

```csharp
// Set a default timeout for all requests
client.DefaultTimeout = TimeSpan.FromSeconds(60);

// Override for a specific request
var response = await client.GetAsync(
    "/slow-operation",
    timeout: TimeSpan.FromMinutes(5),
    cancellationToken: stoppingToken);
```

### Low-Level SendAsync

For full control, build an `ArgusRequest` manually and send it with `SendAsync`:

```csharp
var request = new ArgusRequest
{
    Verb = ArgusVerb.POST,
    Route = "/items",
    Body = jsonBody
};

request.Headers["X-Custom-Header"] = "custom-value";

var response = await client.SendAsync(request, cancellationToken: stoppingToken);
```

### Validating Success Status

Each verb method has an `EnsureSuccessAsync`-suffixed counterpart that throws `ArgusRequestException` on a non-2xx response, eliminating an explicit status check at every call site:

```csharp
// Throws on 4xx / 5xx; returns the ArgusResponse on 2xx.
var response = await this.client.GetEnsureSuccessAsync("/items/123");
var item = JsonSerializer.Deserialize<SampleItem>(response.Body);
```

The 16 overloads mirror the existing methods exactly (including query-parameter and `Stream`-body variants):

- `SendEnsureSuccessAsync`
- `GetEnsureSuccessAsync` / `PostEnsureSuccessAsync` / `PutEnsureSuccessAsync` / `PatchEnsureSuccessAsync` / `DeleteEnsureSuccessAsync` / `HeadEnsureSuccessAsync`

Equivalently, for a single request, you can call `EnsureSuccessStatusCode()` on the response yourself:

```csharp
var response = (await this.client.GetAsync("/items/123"))
    .EnsureSuccessStatusCode();
```

The non-`EnsureSuccess` methods never throw on non-2xx -- they always return the response and leave the decision to the caller. See [[Error Handling|Error-Handling]] for the full overload list, the `ArgusRequestException` shape, and producing structured error bodies via `ArgusProblemDetails`.

### Reading Responses

The `ArgusResponse` provides:

| Property | Type | Description |
|----------|------|-------------|
| `StatusCode` | `ArgusStatusCode` | The response status code |
| `Body` | `string` | The response body (if any) |
| `Headers` | `Dictionary<string, string>` | Response headers |
| `CorrelationToken` | `Guid` | Matches the request's correlation token |
| `Timestamp` | `DateTime` | When the response was created |

```csharp
var response = await client.GetAsync("/items/123");

if (response.StatusCode == ArgusStatusCode.Ok)
{
    var item = JsonSerializer.Deserialize<SampleItem>(response.Body);
}
else if (response.StatusCode == ArgusStatusCode.NotFound)
{
    Console.WriteLine("Item not found");
}
```

### Disposal

`IArgusClient` implements `IDisposable`. When using dependency injection, the container manages the client's lifetime. If creating one manually, dispose it when done:

```csharp
using var client = new ArgusClient("mypipe");
var response = await client.GetAsync("/items");
```
