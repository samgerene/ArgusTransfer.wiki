## Routing and Modules

### Modules

Routes are organized into **modules** -- classes that implement the `IArgusModule` interface. Each module registers its route handlers with the router during startup.

```csharp
public interface IArgusModule
{
    void AddRoutes(IArgusRouteBuilder app);
}
```

Modules are automatically discovered when you call `services.AddArgusModules()`. This scans the calling assembly for all `IArgusModule` implementations, registers them as transient services, and wires their routes into a singleton `ArgusRouter`. For modules in other assemblies, pass those assemblies explicitly: `services.AddArgusModules(typeof(MyModule).Assembly)` -- see [[Dependency Injection|Dependency-Injection]].

### Registering Routes

The `IArgusRouteBuilder` provides mapping methods for each verb:

```csharp
app.MapGet(routeTemplate, handler);
app.MapPost(routeTemplate, handler);
app.MapPut(routeTemplate, handler);
app.MapPatch(routeTemplate, handler);
app.MapHead(routeTemplate, handler);
app.MapDelete(routeTemplate, handler);
```

Each method takes a route template string and an `ArgusHandlerDelegate`, which is a `Func<ArgusContext, Task>`. The handler receives the request context and is responsible for setting `context.Response`.

### Route Templates

Route templates define URL patterns with support for literal segments, parameters, and constraints.

| Pattern | Description | Example Match |
|---------|-------------|---------------|
| `/items` | Literal segment | `/items` |
| `/items/{id}` | Parameterized segment | `/items/abc123` |
| `/items/{id:Guid}` | GUID-constrained parameter | `/items/a1b2c3d4-e5f6-7890-abcd-ef1234567890` |
| `/items/{id:ShortGuid}` | ShortGuid-constrained parameter | `/items/1ARVERnEGkSMO` |

Literal segment matching is **case-insensitive**.

### Route Constraints

Built-in constraints validate that a route parameter matches a specific format. Two constraints ship with ArgusTransfer:

| Name | Implementation | Validates |
|------|----------------|-----------|
| `:Guid` | `GuidRouteConstraint` | A standard GUID, e.g. `a1b2c3d4-e5f6-7890-abcd-ef1234567890` (anything `Guid.TryParse` accepts). |
| `:ShortGuid` | `ShortGuidRouteConstraint` | A 22-character URL-safe base64-encoded GUID, e.g. `kOWyz9bub0Ihq7onHtDLGg`. |

The constraint name is **case-insensitive**, so `{id:Guid}`, `{id:guid}`, and `{id:GUID}` all bind the same constraint. The route parameter value extracted into `context.RouteValues["id"]` is the raw string -- parse it back to a `Guid` (or convert via `GuidExtensions.FromShortGuid()` for short GUIDs) inside the handler.

```csharp
// /items/cfb2e590-eed6-4223-b2ba-271ed0cb06da
app.MapGet("/items/{id:Guid}", context =>
{
    var id = Guid.Parse(context.RouteValues["id"]);
    // ...
});

// /items/kOWyz9bub0Ihq7onHtDLGg
app.MapGet("/items/{id:ShortGuid}", context =>
{
    var id = context.RouteValues["id"].FromShortGuid();
    // ...
});
```

A request whose segment fails the constraint **does not match** the template -- the router falls through to the next candidate route, and ultimately returns `404 NotFound` if nothing matches.

#### Custom constraints

The `IArgusRouteConstraint` interface is public:

```csharp
public interface IArgusRouteConstraint
{
    bool Match(string routeSegment);
}
```

Today, only the two built-in names (`Guid`, `ShortGuid`) are wired into the route template parser, which is itself `internal`. There is **no public API** yet for registering a custom name like `:Hex` and having it resolved out of the route template syntax. Until that surfaces, the practical pattern is to use the unconstrained `{name}` parameter and validate inside the handler:

```csharp
app.MapGet("/blob/{id}", context =>
{
    var id = context.RouteValues["id"];

    if (!id.All(c => "0123456789abcdefABCDEF".Contains(c)))
    {
        context.Response = new ArgusResponse { StatusCode = ArgusStatusCode.NotFound };
        return Task.CompletedTask;
    }

    // ... happy path
    return Task.CompletedTask;
});
```

#### Template validation

Route templates are validated when they are registered. `MapGet`, `MapPost` and the other `Map*` methods throw an `ArgumentException` (parameter `routeTemplate`) for a template that references an unknown or empty constraint name (e.g. a typo such as `{id:Giud}`) or contains a parameter without a name (`{}`, `{:Guid}`). A `null` template or handler throws `ArgumentNullException`. Because modules add their routes when the `ArgusRouter` is created, a mistyped template fails at startup instead of when the first request reaches it:

```
System.ArgumentException: The route template '/items/{id:Giud}' references an unknown route constraint: 'Giud'. Known constraints: Guid, ShortGuid. (Parameter 'routeTemplate')
```

### ArgusContext

The `ArgusContext` object is passed to every handler and middleware. It carries all the information about the current request:

| Property | Type | Description |
|----------|------|-------------|
| `Request` | `ArgusRequest` | The incoming request (verb, route, body, headers) |
| `Response` | `ArgusResponse` | Set this in your handler to produce a response |
| `RouteValues` | `IReadOnlyDictionary<string, string>` | Parameters extracted from the route template |
| `QueryValues` | `IReadOnlyDictionary<string, string>` | Query string parameters |
| `CorrelationToken` | `Guid` | The correlation token from the request |
| `EndpointMetadata` | `IReadOnlyDictionary<string, string>` | Metadata attached to the endpoint |
| `RequestAborted` | `CancellationToken` | Triggered when the request is cancelled or timed out |
| `Items` | `IDictionary<string, object>` | Share data between middleware and the handler |
| `RequestServices` | `IServiceProvider` | Resolve services from the DI container |
| `User` | `ClaimsPrincipal` | The authenticated caller, set by `ArgusAuthenticationMiddleware`; `null` for anonymous requests (see [[Authentication]]) |

`ArgusContext.Problem(statusCode, detail, ...)` sets the response to a problem details error with the correlation token as `instance` -- see [[Error Handling|Error-Handling]].

### Endpoint Convention Builder

Each `MapXxx` method returns an `IArgusEndpointConventionBuilder` for further configuration:

```csharp
app.MapGet("/items/{id:Guid}", handler)
    .WithMetadata("cache", "60")
    .WithMiddleware(new MyValidationMiddleware());

app.MapGet("/health", healthHandler).AllowAnonymous();
```

- `WithMetadata(key, value)` -- attaches key-value metadata accessible via `context.EndpointMetadata`
- `WithMiddleware(middleware)` -- adds per-endpoint middleware that runs after global middleware
- `RequireAuthentication()` / `AllowAnonymous()` -- set the `authorize` metadata used by `ArgusAuthenticationMiddleware` (namespace `ArgusTransfer.Authentication`; see [[Authentication]])

### Routing Behavior

The router evaluates routes in the following order:

1. **Route matched, verb matched** -- the handler is invoked
2. **Route matched, verb not matched** -- returns `501 NotImplemented`
3. **No route matched** -- returns `404 NotFound`

For `HEAD` requests, the router automatically strips the body from the response after the handler executes.

#### Performance

Route templates are parsed once, when they are registered, and a request's route is split only once and compared with the parsed templates. Each endpoint's middleware pipeline (global middleware, endpoint middleware and handler) is built on its first request and reused afterwards. Middleware added later with `UseMiddleware` or `WithMiddleware` still takes effect: adding middleware discards the affected cached pipelines, which are rebuilt on the next request. Register middleware at startup (in `AddRoutes`) anyway; the router is not designed to have routes or middleware added while it serves requests.

### Complete Module Example

This example from the sample application shows a full CRUD module:

```csharp
public class SampleItemModule : IArgusModule
{
    private static readonly ConcurrentDictionary<Guid, SampleItem> Store =
        new ConcurrentDictionary<Guid, SampleItem>();

    private static readonly JsonSerializerOptions SerializerOptions = new JsonSerializerOptions
    {
        PropertyNamingPolicy = JsonNamingPolicy.CamelCase,
        PropertyNameCaseInsensitive = true
    };

    public void AddRoutes(IArgusRouteBuilder app)
    {
        // List all items
        app.MapGet("/sampleitems", context =>
        {
            var items = Store.Values.ToList();
            context.Response = new ArgusResponse
            {
                StatusCode = ArgusStatusCode.Ok,
                Body = JsonSerializer.Serialize(items, SerializerOptions)
            };
            return Task.CompletedTask;
        });

        // Get a single item by ID
        app.MapGet("/sampleitems/{id:Guid}", context =>
        {
            var id = Guid.Parse(context.RouteValues["id"]);

            if (Store.TryGetValue(id, out var item))
            {
                context.Response = new ArgusResponse
                {
                    StatusCode = ArgusStatusCode.Ok,
                    Body = JsonSerializer.Serialize(item, SerializerOptions)
                };
                return Task.CompletedTask;
            }

            context.Response = new ArgusResponse
            {
                StatusCode = ArgusStatusCode.NotFound
            };
            return Task.CompletedTask;
        });

        // Create a new item
        app.MapPost("/sampleitems", context =>
        {
            var item = JsonSerializer.Deserialize<SampleItem>(
                context.Request.Body, SerializerOptions);
            item.Id = Guid.NewGuid();
            Store[item.Id] = item;

            context.Response = new ArgusResponse
            {
                StatusCode = ArgusStatusCode.Created,
                Body = JsonSerializer.Serialize(item, SerializerOptions)
            };
            return Task.CompletedTask;
        });

        // Update an existing item
        app.MapPut("/sampleitems/{id:Guid}", context =>
        {
            var id = Guid.Parse(context.RouteValues["id"]);

            if (!Store.ContainsKey(id))
            {
                context.Response = new ArgusResponse
                {
                    StatusCode = ArgusStatusCode.NotFound
                };
                return Task.CompletedTask;
            }

            var item = JsonSerializer.Deserialize<SampleItem>(
                context.Request.Body, SerializerOptions);
            item.Id = id;
            Store[id] = item;

            context.Response = new ArgusResponse
            {
                StatusCode = ArgusStatusCode.Ok,
                Body = JsonSerializer.Serialize(item, SerializerOptions)
            };
            return Task.CompletedTask;
        });

        // Delete an item
        app.MapDelete("/sampleitems/{id:Guid}", context =>
        {
            var id = Guid.Parse(context.RouteValues["id"]);

            if (Store.TryRemove(id, out var item))
            {
                context.Response = new ArgusResponse
                {
                    StatusCode = ArgusStatusCode.Ok,
                    Body = JsonSerializer.Serialize(item, SerializerOptions)
                };
                return Task.CompletedTask;
            }

            context.Response = new ArgusResponse
            {
                StatusCode = ArgusStatusCode.NotFound
            };
            return Task.CompletedTask;
        });
    }
}
```
