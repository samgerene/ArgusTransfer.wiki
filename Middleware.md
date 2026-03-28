## Middleware

Middleware components inspect, modify, or short-circuit requests as they flow through the pipeline. ArgusTransfer supports two levels of middleware: **global** and **per-endpoint**.

### IArgusMiddleware Interface

All middleware implements the `IArgusMiddleware` interface:

```csharp
public interface IArgusMiddleware
{
    Task InvokeAsync(ArgusContext context, ArgusRequestDelegate next);
}
```

- Call `await next(context)` to pass control to the next middleware (or the handler)
- Skip calling `next` to **short-circuit** the pipeline -- set `context.Response` directly and return

### Global Middleware

Global middleware runs for **every** request, regardless of which endpoint is matched. Register it in your module's `AddRoutes` method:

```csharp
public void AddRoutes(IArgusRouteBuilder app)
{
    app.UseMiddleware(new ArgusLoggingMiddleware(logger));

    app.MapGet("/items", handler);
    app.MapPost("/items", handler);
}
```

Global middleware executes in registration order. The first registered middleware is the outermost layer.

### Per-Endpoint Middleware

Per-endpoint middleware runs only for a specific route. Attach it using the `WithMiddleware` method on the endpoint convention builder:

```csharp
app.MapPost("/items", handler)
    .WithMiddleware(new MyValidationMiddleware());
```

Per-endpoint middleware runs **after** global middleware in the pipeline.

### Pipeline Execution Order

```
Request arrives
   |
   v
Global Middleware 1 (outermost)
   |
   v
Global Middleware 2
   |
   v
Per-Endpoint Middleware 1
   |
   v
Per-Endpoint Middleware 2
   |
   v
Endpoint Handler
   |
   v  (unwinds back through middleware)
Per-Endpoint Middleware 2
   |
   v
Per-Endpoint Middleware 1
   |
   v
Global Middleware 2
   |
   v
Global Middleware 1
   |
   v
Response sent
```

### Built-in: ArgusLoggingMiddleware

ArgusTransfer includes `ArgusLoggingMiddleware`, which logs the start and completion of each request using `ILogger<ArgusLoggingMiddleware>`:

**On request entry:**
```
ARGUS {Verb} {Route} [{CorrelationToken}]
```

**On response completion:**
```
ARGUS {Verb} {Route} [{CorrelationToken}] -> {StatusCode} in {ElapsedMs}ms
```

Usage:

```csharp
public void AddRoutes(IArgusRouteBuilder app)
{
    var logger = loggerFactory.CreateLogger<ArgusLoggingMiddleware>();
    app.UseMiddleware(new ArgusLoggingMiddleware(logger));

    // ... register routes
}
```

### Writing Custom Middleware

#### Example: Authorization Middleware

This middleware checks for an authorization header and short-circuits with `401 Unauthorized` if it is missing:

```csharp
public class AuthorizationMiddleware : IArgusMiddleware
{
    public async Task InvokeAsync(ArgusContext context, ArgusRequestDelegate next)
    {
        if (!context.Request.Headers.ContainsKey("Authorization"))
        {
            context.Response = new ArgusResponse
            {
                StatusCode = ArgusStatusCode.Unauthorized
            };
            return; // short-circuit -- do not call next
        }

        await next(context);
    }
}
```

#### Example: Timing Middleware

This middleware measures how long the downstream pipeline takes and adds the elapsed time as a response header:

```csharp
public class TimingMiddleware : IArgusMiddleware
{
    public async Task InvokeAsync(ArgusContext context, ArgusRequestDelegate next)
    {
        var stopwatch = Stopwatch.StartNew();

        await next(context);

        stopwatch.Stop();

        if (context.Response != null)
        {
            context.Response.Headers["X-Elapsed-Ms"] =
                stopwatch.ElapsedMilliseconds.ToString();
        }
    }
}
```

### Sharing Data Between Middleware and Handlers

Use `context.Items` to pass data through the pipeline:

```csharp
// In middleware
context.Items["UserId"] = "user-123";

await next(context);

// In handler
var userId = (string)context.Items["UserId"];
```
