## Error Handling

ArgusTransfer surfaces failures in three complementary ways: a non-success **status code** on the response, an `ArgusRequestException` raised by the client when the caller opts in, and a structured RFC 7807 **`ArgusProblemDetails`** body when the handler wants to ship machine-readable error context. This page covers all three and how they fit together.

For pipe-level failures (timeouts, connection errors, disposed clients) see [[Troubleshooting]].

### Failure surface

| Failure type | Where it shows up | When |
|---|---|---|
| Non-success `ArgusStatusCode` (4xx / 5xx) | `response.StatusCode` | Always -- a response is returned to the caller. |
| `ArgusRequestException` | thrown from `EnsureSuccessStatusCode()` and the `*EnsureSuccessAsync` client overloads | Only when the caller opts in to validation. |
| `ArgusProblemDetails` body | `response.Body` (with `Content-Type: application/problem+json`) | When a handler chooses to emit a structured error. |
| `TimeoutException` / `ObjectDisposedException` | thrown from `ArgusClient` | Pipe-level concerns -- see [[Troubleshooting]]. |

### EnsureSuccessStatusCode on ArgusResponse

`ArgusResponse.EnsureSuccessStatusCode()` returns `this` when `(int)StatusCode` is in the 2xx range, and throws `ArgusRequestException` otherwise. It enables fluent-style assertions on a response without manual status checks:

```csharp
var body = (await client.GetAsync("/healthendpoint"))
    .EnsureSuccessStatusCode()
    .Body;
```

The exception is populated from the failing response: `StatusCode`, the canonical reason phrase from `ArgusStatusCodeExtensions.ToReasonPhrase()` (matching what was on the wire), and the response body for diagnostics.

### ArgusRequestException

`ArgusRequestException` is the rich exception type carrying the failing response details:

| Property | Type | Description |
|---|---|---|
| `StatusCode` | `ArgusStatusCode` | The numeric/enum status returned by the server. |
| `ReasonPhrase` | `string` | The canonical reason phrase, matching the response status line. |
| `ResponseBody` | `string` | The full response body (may be empty or `null`). |

The exception's `Message` follows the form `"Argus request failed with status code 404 (Not Found)."` so it reads sensibly in logs without unpacking the typed properties.

```csharp
try
{
    var response = (await client.GetAsync("/items/{id}"))
        .EnsureSuccessStatusCode();
}
catch (ArgusRequestException ex) when (ex.StatusCode == ArgusStatusCode.NotFound)
{
    logger.LogInformation("Item not found: {Reason}", ex.ReasonPhrase);
}
catch (ArgusRequestException ex)
{
    logger.LogError("Argus request failed: {Status} {Reason}\n{Body}",
        (int)ex.StatusCode, ex.ReasonPhrase, ex.ResponseBody);
}
```

Standard `Exception(string)` and `Exception(string, Exception)` constructors are also available for callers that want to wrap or rethrow.

### Validating success on the client

Each `ArgusClient` verb method has an `EnsureSuccessAsync`-suffixed counterpart that performs the same request and chains `EnsureSuccessStatusCode()` on the result. The 16 overloads mirror the existing methods exactly:

| Verb | Overloads |
|---|---|
| `Send`  | `SendEnsureSuccessAsync(request, ...)` |
| `Get`   | `GetEnsureSuccessAsync(route, ...)` -- with or without query parameters |
| `Post`  | `PostEnsureSuccessAsync(route, body?, ...)` -- string body, query+string-body, or `Stream` body |
| `Put`   | `PutEnsureSuccessAsync(route, body?, ...)` -- string body, query+string-body, or `Stream` body |
| `Patch` | `PatchEnsureSuccessAsync(route, body?, ...)` -- string body, query+string-body, or `Stream` body |
| `Delete` | `DeleteEnsureSuccessAsync(route, ...)` -- with or without query parameters |
| `Head`  | `HeadEnsureSuccessAsync(route, ...)` -- with or without query parameters |

Worked example:

```csharp
public async Task<SampleItem> LoadAsync(Guid id, CancellationToken ct)
{
    // Throws ArgusRequestException on any non-2xx response.
    var response = await this.client.GetEnsureSuccessAsync(
        $"/sampleitems/{id}",
        cancellationToken: ct);

    return JsonSerializer.Deserialize<SampleItem>(response.Body);
}
```

The non-`EnsureSuccess` methods on `ArgusClient` never throw on non-2xx -- they always return the response and leave the decision to the caller.

### ArgusProblemDetails (RFC 7807)

`ArgusProblemDetails` is a structured error body modelled after [RFC 7807](https://www.rfc-editor.org/rfc/rfc7807). It's the recommended way to ship machine-readable error context to clients.

#### Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `Type` | `string` | `"about:blank"` | A URI reference identifying the problem type. |
| `Title` | `string` | `null` | Short, human-readable summary. |
| `Status` | `int` | `0` | Numeric status code (matches `(int)ArgusStatusCode`). |
| `Detail` | `string` | `null` | Human-readable explanation specific to this occurrence. |
| `Instance` | `string` | `null` | URI / correlation token / request identifier for this specific occurrence. |
| `Extensions` | `IDictionary<string, object>` | empty | Additional members serialized at the top level of the JSON object. |

The associated MIME type constant is `ArgusProblemDetails.ProblemContentType` (`"application/problem+json"`).

#### Static factories

For each non-2xx status code there's a factory method that pre-populates `Status` and a default `Title` (the canonical reason phrase). All accept optional `detail`, `title`, and `type` overrides:

```csharp
ArgusProblemDetails.BadRequest("name is required")
ArgusProblemDetails.Unauthorized()
ArgusProblemDetails.Forbidden()
ArgusProblemDetails.NotFound("no item with id 7 exists")
ArgusProblemDetails.NotAcceptable()
ArgusProblemDetails.Conflict("item already exists")
ArgusProblemDetails.UnprocessableEntity("price must be positive")
ArgusProblemDetails.InternalServerError()
ArgusProblemDetails.NotImplemented()
ArgusProblemDetails.ServiceUnavailable()
```

#### Producing a problem-details response

Inside a handler, build the problem details and call `ToResponse()` to convert it into an `ArgusResponse` with the JSON body and the `application/problem+json` content type already set:

```csharp
app.MapPost("/sampleitems", context =>
{
    if (string.IsNullOrWhiteSpace(context.Request.Body))
    {
        var problem = ArgusProblemDetails.BadRequest("body is required");
        problem.Instance = context.CorrelationToken.ToString();

        context.Response = problem.ToResponse();
        return Task.CompletedTask;
    }

    // ... happy path
    return Task.CompletedTask;
});
```

#### Parsing a problem-details body on the client

The static `ArgusProblemDetails.FromJson(string)` parses a wire body back into the model. Unrecognized top-level members are captured as `JsonElement` values in `Extensions`:

```csharp
try
{
    var response = await this.client.PostEnsureSuccessAsync("/sampleitems", body);
}
catch (ArgusRequestException ex) when (ex.StatusCode == ArgusStatusCode.BadRequest)
{
    var problem = ArgusProblemDetails.FromJson(ex.ResponseBody);
    logger.LogInformation("Validation failed: {Detail}", problem.Detail);
}
```

#### Extensions value types

`ToJson()` writes scalar values directly through `Utf8JsonWriter`. The supported runtime types in `Extensions` are: `string`, `bool`, `int`, `long`, `double`, `decimal`, `Guid`, `DateTime`, `JsonElement`, and `null`. Anything else throws `NotSupportedException` -- callers wanting to embed nested objects can pre-serialize with `JsonSerializer.SerializeToElement(...)` and assign the resulting `JsonElement`.

### Registering the JSON body serializer

`JsonArgusBodySerializer` (content type `application/json`) is shipped alongside the default `PlainTextArgusBodySerializer` but is **not registered automatically**. Register it explicitly when the host should accept JSON request bodies or content-negotiate JSON responses:

```csharp
services.AddArgusBodySerializer<JsonArgusBodySerializer>();
```

`application/problem+json` bodies are valid JSON and are accepted by any registered JSON serializer; no separate serializer is required for problem-details payloads.

### See also

- [[Client Usage|Client-Usage]] -- the non-throwing verb methods and their overloads
- [[Serialization]] -- the `IArgusBodySerializer` contract and `JsonArgusBodySerializer`
- [[Wire Format Reference|Wire-Format-Reference]] -- status codes and reason phrases
- [[Troubleshooting]] -- pipe-level failures (timeouts, connection errors)
