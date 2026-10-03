## Dependency Injection

ArgusTransfer integrates with `Microsoft.Extensions.DependencyInjection` through a set of extension methods on `IServiceCollection`.

### Extension Methods

#### AddArgusModules

```csharp
services.AddArgusModules();
```

Scans the calling assembly for all classes implementing `IArgusModule`, registers each as a **transient** service, and registers `ArgusRouter` as a **singleton**. The router automatically calls `AddRoutes` on each discovered module during construction.

#### AddArgusPipeHost

```csharp
services.AddArgusPipeHost();
services.AddArgusPipeHost(options => { options.PipeName = "myservice"; });
```

Registers `ArgusPipeHostBackgroundService` as a **hosted service** (singleton lifetime). Automatically calls `AddArgusPlainTextProtocol()` to register the default body serializer. The optional `Action<ArgusPipeHostOptions>` configures the server -- see [[Server Configuration|Server-Configuration]] for all options.

#### AddArgusClient

```csharp
services.AddArgusClient("mypipe");
services.AddArgusClient("mypipe", TimeSpan.FromSeconds(60));
```

Registers `IArgusClient` as a **transient** service backed by `ArgusClient`. If an `IArgusBodySerializerRegistry` is available in the container, the client uses it automatically. See [[Client Usage|Client-Usage]] for details.

An overload adds automatic retries of transient pipe failures:

```csharp
services.AddArgusClient("mypipe", TimeSpan.FromSeconds(60), retry =>
{
    retry.MaxRetries = 3;
    retry.Strategy = RetryBackoffStrategy.Exponential;
});
```

The action receives an `ArgusRetryPolicy` with its defaults already set; passing `null` leaves retries disabled. This overload also gives the client an `ILogger<ArgusClient>` when logging is registered, so each retry is logged as a warning. See [Automatic Retries](Client-Usage#automatic-retries).

#### AddArgusPlainTextProtocol

```csharp
services.AddArgusPlainTextProtocol();
```

Registers `PlainTextArgusBodySerializer` as a singleton and adds it to the `IArgusBodySerializer` enumerable. Registers `ArgusBodySerializerRegistry` as the `IArgusBodySerializerRegistry` singleton. This method is called automatically by `AddArgusPipeHost()`.

#### AddArgusBodySerializer&lt;T&gt;

```csharp
services.AddArgusBodySerializer<JsonArgusBodySerializer>(); // your own IArgusBodySerializer implementation
```

Registers an additional `IArgusBodySerializer` implementation. Uses `TryAddEnumerable` to avoid duplicate registrations. See [[Serialization]] for writing custom serializers.

### Recommended Registration Order

```csharp
Host.CreateDefaultBuilder(args)
    .ConfigureServices(services =>
    {
        services.AddArgusModules();                            // 1. Discover modules and build router
        services.AddArgusPipeHost(o => o.PipeName = "sample"); // 2. Register server (includes plain text protocol)
        services.AddArgusClient("sample");                     // 3. Register client (optional)
        services.AddArgusBodySerializer<MySerializer>();        // 4. Add custom serializers (optional)
    })
    .Build()
    .Run();
```

### Service Lifetimes

| Service | Lifetime | Registered By |
|---------|----------|---------------|
| `IArgusModule` implementations | Transient | `AddArgusModules()` |
| `ArgusRouter` | Singleton | `AddArgusModules()` |
| `ArgusPipeHostBackgroundService` | Singleton (Hosted Service) | `AddArgusPipeHost()` |
| `IArgusClient` / `ArgusClient` | Transient | `AddArgusClient()` |
| `PlainTextArgusBodySerializer` | Singleton | `AddArgusPlainTextProtocol()` |
| `IArgusBodySerializerRegistry` | Singleton | `AddArgusPlainTextProtocol()` |
| Custom `IArgusBodySerializer` | Per implementation | `AddArgusBodySerializer<T>()` |

### Using RequestServices in Handlers

The `ArgusContext.RequestServices` property provides access to the DI container from within route handlers:

```csharp
app.MapGet("/items", context =>
{
    var myService = context.RequestServices.GetRequiredService<IMyService>();

    var result = myService.GetItems();

    context.Response = new ArgusResponse
    {
        StatusCode = ArgusStatusCode.Ok,
        Body = JsonSerializer.Serialize(result)
    };

    return Task.CompletedTask;
});
```
