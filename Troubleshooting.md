## Troubleshooting

A field guide for the symptoms most users hit first. Each section starts with the symptom and works back to the root cause. For application-level failures (4xx/5xx status codes, problem-details bodies, ensuring success on the client) see [[Error Handling|Error-Handling]].

### Pipe connection or permission errors

**Symptoms** -- the client throws `UnauthorizedAccessException`, `IOException` ("All pipe instances are busy"), or simply hangs until the client's timeout fires.

Things to check:

1. **Pipe name match.** The server registers a pipe via `services.AddArgusPipeHost(o => o.PipeName = "myservice")`; the client must use the same name in `AddArgusClient("myservice")` or `new ArgusClient("myservice")`.
2. **Same machine.** ArgusTransfer uses the local `NamedPipeClientStream(".", pipeName, ...)` -- it does not span machines.
3. **Cross-platform pipe ACLs.** On Linux/macOS, named pipes are mapped to UNIX domain sockets. Ensure the user running the client has read/write access to the socket file the host process created.
4. **Windows service and user-session client.** Since 1.2.0 the host applies a default pipe ACL that grants Authenticated Users read/write access, so a client in a normal user session can connect to a host running as a service (e.g. LocalSystem). If you supply your own `ArgusPipeHostOptions.PipeSecurity`, make sure it grants the client's identity `ReadWrite` and `Synchronize` -- see [[Server Configuration|Server-Configuration]]. Anonymous or unauthenticated clients are not covered by the default ACL.
5. **Server already exited.** A pipe host that crashed during startup leaves no listener. Check the host's logs and the `ArgusLoggingMiddleware` output.

### TimeoutException from ArgusClient

**Symptom** -- the client throws `TimeoutException` with a message naming the pipe and elapsed seconds.

`ArgusClient.DefaultTimeout` is 30 seconds out of the box. Each call accepts a per-request `timeout:` argument that overrides the default for that one request:

```csharp
var response = await client.GetAsync(
    "/slow-operation",
    timeout: TimeSpan.FromMinutes(5),
    cancellationToken: stoppingToken);
```

The timeout covers **both** the connect step and the read step -- so a client may time out either because the server isn't listening or because the handler is taking too long. The action log from `ArgusLoggingMiddleware` will tell you which side.

### Intermittent IOException or EndOfStreamException

**Symptom** -- requests occasionally fail with `IOException` ("Pipe is broken") or `EndOfStreamException` ("The stream ended before a status line was received."), usually around a host restart or deployment.

The server went away while the request was in flight. These failures are transient: enable a retry policy on the client so idempotent requests are retried automatically:

```csharp
services.AddArgusClient("myservice", TimeSpan.FromSeconds(30), retry => retry.MaxRetries = 3);
```

`POST` and `PATCH` are not retried after they were sent unless you set `RetryNonIdempotentRequests = true`, because the server may already have processed them. See [Automatic Retries](Client-Usage#automatic-retries).

> Starting with the first release after 1.2.1 (the one that introduces `ArgusRetryPolicy`), a connection closed before the response arrives raises `EndOfStreamException` instead of `FormatException("Missing status line.")`. Code that caught `FormatException` for that case should catch `IOException` instead.

### Telling exceptions apart

| Exception | Meaning | Where it comes from |
|---|---|---|
| `TimeoutException` | The configured per-request or default timeout elapsed before the request completed (including any retries). | `ArgusClient.SendAsync` |
| `EndOfStreamException` | The server closed the connection before sending a status line or before the complete body arrived -- typically a host restart or crash mid-request. An `IOException`, so retryable. | `ArgusResponseSerializer.ReadAsync` via `ArgusClient` |
| `IOException` | The pipe broke during the request (e.g. "Pipe is broken"). | `ArgusClient.SendAsync` |
| `FormatException` (client side) | The server sent a malformed or blank status line. Not retried by default. | `ArgusResponseSerializer` |
| `ObjectDisposedException` | The `ArgusClient` instance was disposed before the request could be sent. | `ArgusClient.SendAsync` |
| `ArgusRequestException` | The server replied with a non-2xx status code and the caller used `EnsureSuccessStatusCode()` or an `*EnsureSuccessAsync` overload. | `ArgusResponse.EnsureSuccessStatusCode()` -- see [[Error Handling|Error-Handling]] |
| `FormatException` | Malformed chunk-size header on a chunked body (`ArgusChunkedEncoding`). | Server-side body read |
| `InvalidOperationException` | Chunked body exceeded the configured `maxBodySize`. | Server-side body read |

### Content-Type mismatches and 406 NotAcceptable

**Symptom** -- responses come back as `406 NotAcceptable` even though the route exists.

The server chooses a body serializer by matching the request's `Accept` header (or the response's eventual `Content-Type`) against the registered `IArgusBodySerializerRegistry`. If no serializer is registered for the requested content type, the server returns 406.

Fix: register a serializer for that content type at host startup. The library only ships `PlainTextArgusBodySerializer`; for JSON, register your own implementation (see [[Serialization]] for a `JsonArgusBodySerializer` example):

```csharp
services
    .AddArgusModules()
    .AddArgusPipeHost(o => o.PipeName = "myservice")
    .AddArgusBodySerializer<JsonArgusBodySerializer>();
```

`AddArgusPipeHost()` always registers the plain-text serializer, so plain-text responses keep working without extra registration. See [[Serialization]] for the full registration story.

### Chunked transfer-encoding errors

**Symptom** -- the server logs `FormatException: Invalid chunk size: ...` or `InvalidOperationException: Chunked body size exceeds the maximum allowed size of N bytes.`

`ArgusChunkedEncoding` reads chunk-size headers with `int.TryParse` against `NumberStyles.HexNumber` and rejects negative values. A garbled or malicious chunk-size header therefore raises `FormatException` rather than allocating against an attacker-controlled size.

The cumulative chunked body size is also bounded by a `maxBodySize` parameter (0 disables the limit). When the cap is exceeded the reader throws `InvalidOperationException`. Tune the cap in your host options if you genuinely need to ingest larger streams.

### Module discovery returns nothing

**Symptom** -- the server starts, but no routes are reachable; every request returns `404 NotFound`.

`AddArgusModules()` scans **the calling assembly only** for `IArgusModule` implementations. If your modules live in a separate assembly from the host's `Program.cs`, the scan finds nothing.

Two ways to fix it:

1. **Move the host wiring into the assembly that contains the modules.** Often the cleanest solution -- the assembly that owns the routes also owns the host bootstrap.
2. **Register the modules explicitly.** Either call `AddArgusModules()` from inside the assembly that hosts them (e.g., from a static helper), or register modules directly:

```csharp
services.AddSingleton<IArgusModule, MyModule>();
services.AddSingleton<IArgusModule, MyOtherModule>();
```

Either way, confirm at startup with the logging middleware that the routes you expect are wired.

### A route doesn't match

**Symptom** -- the server returns `404 NotFound` for a route that you're sure is registered, or `501 NotImplemented` for a verb you mapped.

Things to check:

1. **Trailing slash.** `/items` and `/items/` are different routes. The template you registered must match the request route exactly except for case on literal segments.
2. **Case-sensitivity.** Literal segments are matched **case-insensitively**, but route parameter values are case-sensitive when you read them from `context.RouteValues`.
3. **Constraint mismatch.** A request like `/items/not-a-guid` against the template `/items/{id:Guid}` does not match (the constraint rejects the segment) and you'll see `404 NotFound`. Confirm the segment satisfies the constraint -- see [[Routing and Modules|Routing-And-Modules]].
4. **Verb mismatch.** A 501 response means the **route** matched but no handler is registered for the request's verb. Map the missing verb (`MapPut`, `MapPatch`, ...) on the same template.

### Server reads an empty body

**Symptom** -- on the server, `context.Request.Body` is `null` or empty even though the client sent a body.

A request carries its payload either as `Body` (a string, sent inline with `Content-Length`) **or** as `BodyStream` (chunked transfer encoding) -- never both. The framework clears the other property when one is set.

Inside a handler:

- If the client sent a string body, read `context.Request.Body`.
- If the client used a stream overload (`PostAsync(route, stream, ...)`), read `context.Request.BodyStream` (or check `context.Request.IsStreamed`). The stream is positioned at the start; consume it once.

Reading `Body` when the request used `BodyStream` (or vice versa) returns `null` / empty. There is no automatic conversion between the two.

### 401 Unauthorized or 403 Forbidden

**Symptom** -- requests that used to work now return `401` or `403` with a problem details body.

`ArgusAuthenticationMiddleware` is registered (`AddArgusAuthentication<THandler>()`) and **every endpoint requires authentication by default**. Check:

1. **Credentials sent?** Set them with `request.SetAuthorization(scheme, parameter)`; the `detail` of the problem details response contains the handler's reason, if it gave one.
2. **Endpoint meant to be public?** Mark it with `.AllowAnonymous()`, or set `RequireAuthentication = false` and protect selected endpoints with `.RequireAuthentication()`.
3. **Metadata typo?** An `authorize` metadata value other than `true`/`false` requires authentication.
4. **`403`** means the handler returned `ArgusAuthenticationResult.Forbidden(...)`: the credentials are valid, but the caller may not access the endpoint.

Each rejection is logged as a warning by `ArgusAuthenticationMiddleware` with the correlation token. See [[Authentication]].

### Compression errors

| Symptom | Cause | Fix |
|---|---|---|
| `400 Bad Request` "Unsupported Content-Encoding '…'" | The request's `Content-Encoding` is not in the host's `Compression.Encodings`. | Use `gzip`, or register the encoding on the host. |
| `400 Bad Request` "Decompressed body size exceeds the maximum allowed size …" | The decompressed request is larger than `MaxRequestBodySize` (zip-bomb protection). | Raise `MaxRequestBodySize` if the payload is legitimate. |
| `400 Bad Request` "The body could not be decoded with Content-Encoding '…'" | Corrupt compressed data. | Check the sender. |
| `InvalidOperationException` "A body with a Content-Encoding is binary and can only be written and read with the Stream overloads." | A message with `Content-Encoding` went through a text-based serializer overload. | Use `WriteAsync(Stream, …)` / `ReadAsync(Stream, …)`. |
| Requests to an older host time out or arrive garbled | Client compression is enabled against a host that does not support it. | Disable `client.Compression.Enabled` or upgrade the host. |

See [[Compression]].

### Non-ASCII bodies hang or binary bodies arrive corrupted

**Symptom** (versions up to 1.2.1) -- a request whose body contains non-ASCII characters (e.g. `é`, `€`) hangs until `TimeoutException`, or a binary streamed body arrives larger and corrupted.

Versions up to 1.2.1 counted `Content-Length` in characters on read and converted chunk data to text. Later versions read and write bodies as raw bytes; upgrade both client and host. If you call the serializers yourself, use the `Stream` overloads -- see [[Serialization]].

### Unhandled exceptions return 500

**Symptom** -- a handler bug produces `500 Internal Server Error` with a generic message.

That is by design: the host never sends exception details to clients. Find the error log entry by the correlation token in the response's `instance` field, or register `AddArgusExceptionHandler(o => o.IncludeExceptionDetails = true)` in development. See [[Error Handling|Error-Handling]].

### See also

- [[Error Handling|Error-Handling]] -- 4xx/5xx status codes, `ArgusRequestException`, problem-details bodies
- [[Wire Format Reference|Wire-Format-Reference]] -- chunked encoding, status codes, header semantics
- [[Server Configuration|Server-Configuration]] -- pipe-host options
- [[Client Usage|Client-Usage]] -- timeouts, cancellation, automatic retries, the verb methods
