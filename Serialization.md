## Serialization

ArgusTransfer handles two layers of serialization: **wire serialization** (the ARGUS/1.0 protocol format) and **body serialization** (the message payload).

### Wire Serializers

The `ArgusRequestSerializer` and `ArgusResponseSerializer` handle reading and writing the full ARGUS/1.0 wire format. These are used internally by the client and server -- you do not need to interact with them directly in most cases.

Each serializer provides:
- A **byte-safe `Stream` API**, used by the client and the pipe host: `WriteAsync(Stream, message)` / `ReadAsync(Stream)` (plus `WriteAsync(Stream, response, acceptContentType)` on the response serializer). Bodies are written and read as raw bytes, `Content-Length` and chunk sizes are byte counts, and compressed bodies are supported.
- A **synchronous string API** for testing and in-memory use: `Write(message)` / `Read(string text)`
- **`StreamWriter` / `StreamReader` overloads**, kept for compatibility: `WriteAsync(StreamWriter, message)` flushes the writer and writes bytes to its `BaseStream` (byte-safe); `ReadAsync(StreamReader)` and `Read(string)` count `Content-Length` in UTF-8 bytes.

Use the `Stream` overloads for transport code. The text-based paths (string, `StreamReader`, synchronous `StreamWriter`) decode chunked data as UTF-8, so they only round-trip streamed bodies that are valid UTF-8 text, and they throw `InvalidOperationException` for a message with a `Content-Encoding`.

| Situation | `Stream` overloads | Text-based overloads |
|---|---|---|
| Non-ASCII string body | ✓ | ✓ |
| Binary streamed body | ✓ | corrupted (non-UTF-8 bytes) |
| `Content-Encoding` (compression) | ✓ | `InvalidOperationException` |
| Body shorter than `Content-Length` | `EndOfStreamException` | truncated body returned |

The serializers' `ContentEncodings` property lists the encodings used to compress and decompress bodies on the `Stream` overloads (gzip by default). See [[Compression]].

### Body Serializers

Body serializers handle the conversion of the message body for a specific content type. They implement the `IArgusBodySerializer` interface:

```csharp
public interface IArgusBodySerializer
{
    string ContentType { get; }

    string WriteBody(string body);

    string ReadBody(string body);
}
```

| Member | Description |
|--------|-------------|
| `ContentType` | The MIME type this serializer handles (e.g., `"text/plain"`, `"application/json"`) |
| `WriteBody` | Transforms the body before writing to the wire |
| `ReadBody` | Transforms the body after reading from the wire |

### Built-in: PlainTextArgusBodySerializer

ArgusTransfer ships with a `PlainTextArgusBodySerializer` that handles `text/plain` content. It performs a pass-through -- the body is written and read as-is without transformation.

This serializer is registered automatically when you call `AddArgusPipeHost()` or `AddArgusPlainTextProtocol()`.

### Body Serializer Registry

The `IArgusBodySerializerRegistry` resolves serializers by content type:

```csharp
public interface IArgusBodySerializerRegistry
{
    IArgusBodySerializer DefaultSerializer { get; }

    bool TryGetSerializer(string contentType, out IArgusBodySerializer serializer);
}
```

- `DefaultSerializer` -- the fallback serializer when no content type is specified
- `TryGetSerializer` -- looks up a serializer matching the given content type

The server uses the registry to:
1. Select the appropriate serializer for reading request bodies based on the `Content-Type` header
2. Validate `Accept` headers -- returning 406 NotAcceptable if no matching serializer is found

### Registering Serializers

**Register the default plain text protocol:**

```csharp
services.AddArgusPlainTextProtocol();
```

This is called automatically by `AddArgusPipeHost()`, so you typically do not need to call it explicitly.

**Add a custom body serializer** (for example the `JsonArgusBodySerializer` written in the next section -- the library itself ships only `PlainTextArgusBodySerializer`):

```csharp
services.AddArgusBodySerializer<JsonArgusBodySerializer>();
```

Serializers are deduplicated -- registering the same type twice has no effect.

### Writing a Custom Body Serializer

To support a custom content type, implement `IArgusBodySerializer`:

```csharp
public class JsonArgusBodySerializer : IArgusBodySerializer
{
    public string ContentType => "application/json";

    public string WriteBody(string body)
    {
        // Transform body before writing to wire (if needed)
        return body;
    }

    public string ReadBody(string body)
    {
        // Transform body after reading from wire (if needed)
        return body;
    }
}
```

Register it during service configuration:

```csharp
services.AddArgusBodySerializer<JsonArgusBodySerializer>();
```

### Chunked Transfer Encoding

For large or streaming payloads, ArgusTransfer supports chunked transfer encoding via the `ArgusChunkedEncoding` class. Chunked encoding is used automatically when a message has a `BodyStream` set instead of a `Body` string.

**Chunked format:**

```
{hex-chunk-size}\r\n
{chunk-data}\r\n
...
0\r\n
\r\n
```

On the client side, use the stream overloads of `PostAsync`, `PutAsync`, or `PatchAsync` to send chunked bodies:

```csharp
using var stream = File.OpenRead("data.bin");
var response = await client.PostAsync("/upload", stream, "application/octet-stream");
```

The server enforces `MaxRequestBodySize` on chunked bodies to prevent denial-of-service via unbounded streams.

### Structured Error Bodies

For machine-readable error responses, `ArgusProblemDetails` (an RFC 7807 model under `ArgusTransfer.Protocol`) serializes itself to a JSON string with `System.Text.Json` and sets `Content-Type: application/problem+json` on the response. Because body serializers transform strings, the default `PlainTextArgusBodySerializer` passes that JSON through unchanged -- no extra serializer registration is needed:

```csharp
context.Response = ArgusProblemDetails.BadRequest("name is required");

// or, with the correlation token as the problem's instance:
context.Problem(ArgusStatusCode.BadRequest, "name is required");
```

See [[Error Handling|Error-Handling]] for the full property model, the factory methods, client-side parsing with `TryRead`, and how `Extensions` are serialized.

### Content Negotiation Flow

When a request arrives at the server:

1. If the request has a `Content-Type` header, the registry resolves the appropriate serializer for reading the body
2. If the request has an `Accept` header, the registry checks for a matching serializer -- if none is found, the server returns **406 NotAcceptable**
3. If no `Accept` header is present, the default serializer is used for the response body
