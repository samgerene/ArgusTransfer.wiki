## Server Configuration

The `ArgusPipeHostBackgroundService` is a .NET hosted background service that listens on a named pipe, deserializes incoming ARGUS/1.0 requests, routes them through the middleware pipeline, and returns serialized responses.

### Registration

Register the pipe host in your `ConfigureServices`:

```csharp
Host.CreateDefaultBuilder(args)
    .ConfigureServices(services =>
    {
        services.AddArgusModules();
        services.AddArgusPipeHost(o =>
        {
            o.PipeName = "myservice";
            o.MaxConcurrentRequests = 20;
            o.RequestTimeout = TimeSpan.FromSeconds(120);
        });
    })
    .Build()
    .Run();
```

`AddArgusPipeHost` automatically calls `AddArgusPlainTextProtocol()` to register the default body serializer and registry.

### Configuration Options

The `ArgusPipeHostOptions` class controls server behavior:

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `PipeName` | `string` | `"argus"` | The name of the Windows named pipe to listen on |
| `MaxRequestBodySize` | `long` | `1,048,576` (1 MB) | Maximum allowed request body size in bytes. Requests exceeding this limit are rejected with 400 BadRequest |
| `ShutdownDrainTimeout` | `TimeSpan` | 30 seconds | Maximum time to wait for in-flight requests to complete during shutdown |
| `RequestTimeout` | `TimeSpan` | 60 seconds | Maximum time allowed for a single request handler to execute. Set to `Timeout.InfiniteTimeSpan` to disable |
| `MaxConcurrentRequests` | `int` | `10` | Maximum number of requests processed concurrently. When the limit is reached, new requests receive 503 ServiceUnavailable |

### Concurrency Limiting

The server uses a semaphore to limit concurrent request processing. When `MaxConcurrentRequests` is reached, incoming requests receive a `503 ServiceUnavailable` response with the body "Server concurrency limit reached" without entering the routing pipeline.

The server exposes two properties for monitoring:

- `CurrentRequestCount` -- the number of requests currently being processed
- `RejectedRequestCount` -- the total number of requests rejected due to concurrency limits

### Request Timeouts

Each request handler is given a `CancellationToken` linked to the `RequestTimeout`. If a handler exceeds the timeout, the token is cancelled and the server returns `503 ServiceUnavailable`.

The cancellation token is available in the handler via `context.RequestAborted`.

```csharp
app.MapGet("/long-operation", async context =>
{
    await SomeLongOperation(context.RequestAborted);

    context.Response = new ArgusResponse
    {
        StatusCode = ArgusStatusCode.Ok,
        Body = "Done"
    };
});
```

### Content Negotiation

If a request includes an `Accept` header, the server checks the `IArgusBodySerializerRegistry` for a matching serializer. If no serializer supports the requested content type, the server returns `406 NotAcceptable`.

### Body Size Limits

Requests with a `Content-Length` header exceeding `MaxRequestBodySize` are rejected with `400 BadRequest` before the body is read.

### Graceful Shutdown

When the host is stopped (e.g., via `Ctrl+C` or `IHostApplicationLifetime.StopApplication()`):

1. The server stops accepting new pipe connections
2. In-flight requests are given up to `ShutdownDrainTimeout` to complete
3. After the timeout, remaining requests are cancelled via their `CancellationToken`

### Minimal Configuration Example

Use all defaults (pipe name "argus", 10 concurrent requests, 60s timeout):

```csharp
services.AddArgusPipeHost();
```

Custom configuration:

```csharp
services.AddArgusPipeHost(options =>
{
    options.PipeName = "myservice";
    options.MaxRequestBodySize = 10_485_760; // 10 MB
    options.MaxConcurrentRequests = 50;
    options.RequestTimeout = TimeSpan.FromMinutes(2);
    options.ShutdownDrainTimeout = TimeSpan.FromSeconds(60);
});
```
