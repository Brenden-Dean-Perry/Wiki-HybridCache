# C# HybridCache wiki

Dec 14, 2026 @DeepSigma

## Overview

HybridCache is a .NET caching abstraction that combines a fast in-process cache (L1) with an optional shared distributed cache (L2) behind one `GetOrCreateAsync` call. It ships in the `Microsoft.Extensions.Caching.Hybrid` NuGet package, was released as generally available in March 2025 for .NET 9 ([.NET blog](https://devblogs.microsoft.com/dotnet/hybrid-cache-is-now-ga/)), and also targets .NET 8, .NET Standard 2.0 and .NET Framework 4.7.2 ([Microsoft Learn](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid)).

It replaces the hand-written pattern of checking `IMemoryCache`, then `IDistributedCache`, then the database, and then writing the result back to each.

What you get over using `IMemoryCache` and `IDistributedCache` directly:

- **Two tiers in one API.** L1 and L2 are read and written for you.
- **Stampede protection.** Concurrent requests for the same key run the factory once.
- **Tag-based invalidation.** Group entries by tag and invalidate the group.
- **Serialization handled for you.** `System.Text.Json` by default, pluggable.
- **Configurable limits.** Maximum key length and payload size are enforced.

| Item | Value |
| --- | --- |
| Package | `Microsoft.Extensions.Caching.Hybrid` |
| Abstract type | `Microsoft.Extensions.Caching.Hybrid.HybridCache` |
| Registration | `services.AddHybridCache()` |
| Default L1 | In-process `IMemoryCache` |
| Optional L2 | Any `IDistributedCache` (Redis, SQL Server, Postgres) |
| Default limits | 1 MB payload, 1024-character keys |

## L1 and L2 caches

L1 is a small, fast cache inside each application process; L2 is a larger cache outside the process that every instance of the app shares. HybridCache checks L1 first, falls back to L2, and only then runs your code to load the data.

*Diagram: Each instance keeps a private L1; all instances share one L2 (L1 and L2 architecture · 2 instances, 1 shared L2)*

Each instance checks its own L1 first, then the shared L2, and only then the source of truth.

**L1 (primary, in-memory).** By default this is `IMemoryCache` living in the app's own memory. Reads cost no network trip, but each server has its own private copy, and it is lost when the process restarts.

**L2 (secondary, distributed).** Any registered `IDistributedCache`, such as Redis, SQL Server or Postgres. Entries are serialized, so reads cost a network round-trip, but all app instances see the same data and it survives app restarts. L2 is optional: with none registered, HybridCache is still useful as an L1 cache with stampede protection ([Microsoft Learn](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid)).

|  | L1 | L2 |
| --- | --- | --- |
| Where it lives | Inside each app process | Separate service (Redis, SQL Server, Postgres) |
| Backed by | `IMemoryCache` | `IDistributedCache` |
| Shared between app instances | No, one copy per instance | Yes |
| Survives an app restart | No | Yes |
| Speed | Fastest, no network | Slower, network round-trip plus serialization |
| Entry lifetime setting | `LocalCacheExpiration` | `Expiration` |
| Required | Always present | Optional |

Two consequences to plan for:

- **L1 can be briefly stale.** If instance A refreshes a key in L2, instance B may keep serving its older L1 copy until `LocalCacheExpiration` passes. Keep `LocalCacheExpiration` short for data that changes.
- **A cold instance warms from L2.** A freshly started instance has an empty L1, but finds most entries in L2, so the database is not hit again.

### How L1 works internally

At its core, the default L1 is a thread-safe dictionary, with expiration and eviction logic wrapped around it. `MemoryCache` is documented as thread-safe and safe to use from many threads at once ([Microsoft Learn](https://learn.microsoft.com/aspnet/core/performance/caching/memory)).

| Aspect | Behavior |
| --- | --- |
| Storage | Entries sit in `ConcurrentDictionary` instances, one for string keys and one for other key types, held inside an internal state object that also tracks the total size ([source](https://source.dot.net/Microsoft.Extensions.Caching.Memory/MemoryCache.cs.html)). |
| What is stored | References to your objects, not copies. If code mutates a cached object, every reader sees the change, so cache immutable objects ([Microsoft Learn](https://learn.microsoft.com/aspnet/core/performance/caching/memory)). |
| Reads | A lookup finds the entry, then checks whether it has expired. An expired entry is removed and counted as a miss; a valid one has its last-accessed time updated. |
| Expiration | Absolute and sliding expiration are both supported, and the entry goes when either limit passes. There is no per-entry timer: expiry is checked when the cache is touched. |
| Background scan | Cache activity can start a background scan that removes expired entries, at most once per `ExpirationScanFrequency` (one minute by default per [this article](https://startdebugging.net/2026/10/what-happens-to-an-expired-memorycache-entry-and-when-is-it-removed/)). Callers never wait for it. |
| Size limit | Off by default, so the cache can grow without bound. With `SizeLimit` set, every entry must declare a size in units you choose, and an entry that would exceed the limit is not cached. |
| Compaction | When over the limit, or when `Compact` is called, expired entries go first, then entries by priority from lowest to highest, with least recently used first inside each priority. `NeverRemove` entries are kept. |
| Memory pressure | Not monitored. The runtime does not trim the cache when system memory is low, so you must bound it yourself. |

What this means for HybridCache:

- `LocalCacheExpiration` sets how long an entry may live in L1, but an expired entry can stay in memory until a read touches it or a scan runs. It is never served once expired.
- Cached objects in L1 are shared references unless HybridCache copies them, which is why the serialization section recommends immutable types.
- If L1 holds many or large values, set a size limit on the underlying memory cache or keep `MaximumPayloadBytes` modest, because nothing trims L1 under memory pressure.

These internals describe the current `Microsoft.Extensions.Caching.Memory` source and may change between releases; the documented options (`SizeLimit`, `ExpirationScanFrequency`, `Compact`) are the stable surface.

## How a lookup flows

Every `GetOrCreateAsync` call walks the same path: L1, then L2 if one is configured, then your factory. The first tier that has the value ends the walk.

*Diagram: A lookup falls through L1, then L2, then your factory (lookup flow · 3 outcomes, 2 decisions)*

Three outcomes, from fastest to slowest:

1. **L1 hit.** The value is in this instance's memory and returns immediately.
2. **L2 hit.** L1 missed but the shared cache has it. The value is deserialized, copied into L1 and returned.
3. **Full miss.** Neither tier has it, so the factory runs, and the result is stored in L2 and L1 ([Microsoft Learn](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid)).

In the full-miss case only one concurrent caller per key runs the factory on a given instance, which is the stampede protection described later.

## Getting started

Install the package, register the service once, and inject `HybridCache` wherever you need it.

1. Install the package:

```bash
dotnet add package Microsoft.Extensions.Caching.Hybrid
```

2. Register it in `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHybridCache();

var app = builder.Build();
```

3. Inject it. `HybridCache` is an abstract class, so you take a dependency on it directly:

```csharp
public class ProductService(HybridCache cache, IProductRepository repo)
{
    // use cache here
}
```

With only this registration you have an L1 cache and stampede protection. L2 is added in a later section.

Global defaults and limits are set through the options overload. The values below are the defaults from the documentation for the limits, plus an example expiration:

```csharp
builder.Services.AddHybridCache(options =>
{
    options.MaximumPayloadBytes = 1024 * 1024; // 1 MB, larger values are not cached
    options.MaximumKeyLength = 1024;           // longer keys bypass the cache
    options.DefaultEntryOptions = new HybridCacheEntryOptions
    {
        Expiration = TimeSpan.FromMinutes(5),
        LocalCacheExpiration = TimeSpan.FromMinutes(5)
    };
});
```

## Basic examples

The core call is `GetOrCreateAsync`: give it a key and a factory, and it returns the cached value or runs the factory to create it.

### Read through the cache

```csharp
public class ProductService(HybridCache cache, IProductRepository repo)
{
    public async Task<Product?> GetProductAsync(int id, CancellationToken ct = default)
    {
        return await cache.GetOrCreateAsync(
            $"product:{id}",
            async token => await repo.GetByIdAsync(id, token),
            cancellationToken: ct);
    }
}
```

On a miss in both tiers the factory runs once and the result is stored in L1 and, if configured, L2.

### Avoid closure allocations with state

The stateful overload passes your inputs in as a tuple so the lambda can be `static` and captures nothing:

```csharp
return await cache.GetOrCreateAsync(
    $"product:{id}",
    (repo, id),
    static async (state, token) => await state.repo.GetByIdAsync(state.id, token),
    cancellationToken: ct);
```

### Per-entry options

Override the defaults for a single call with `HybridCacheEntryOptions`:

```csharp
var options = new HybridCacheEntryOptions
{
    Expiration = TimeSpan.FromMinutes(30),       // total lifetime, including L2
    LocalCacheExpiration = TimeSpan.FromMinutes(2) // how long L1 keeps it
};

var product = await cache.GetOrCreateAsync(
    $"product:{id}",
    async token => await repo.GetByIdAsync(id, token),
    options,
    cancellationToken: ct);
```

A short `LocalCacheExpiration` with a long `Expiration` is a common pairing: instances re-read from L2 often, and the database is rarely touched.

### Write and remove directly

```csharp
// Store a value without reading first
await cache.SetAsync($"product:{product.Id}", product, cancellationToken: ct);

// Remove from both L1 and L2
await cache.RemoveAsync($"product:{product.Id}", ct);
```

Call `RemoveAsync` after you update the source of truth, so the next read fetches fresh data. It removes from the primary and secondary caches ([Microsoft Learn](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid)).

### Minimal API example

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddHybridCache();
var app = builder.Build();

app.MapGet("/weather/{city}", async (string city, HybridCache cache, CancellationToken ct) =>
    await cache.GetOrCreateAsync(
        $"weather:{city.ToLowerInvariant()}",
        async token =>
        {
            await Task.Delay(500, token); // stand-in for a slow call
            return new WeatherReport(city, 21);
        },
        new HybridCacheEntryOptions { Expiration = TimeSpan.FromMinutes(1) },
        cancellationToken: ct));

app.Run();

record WeatherReport(string City, int TemperatureC);
```

The first request for a city takes about the delay; repeats within a minute return immediately.

## Adding an L2 distributed cache

HybridCache uses whatever `IDistributedCache` you register as its L2, so adding a shared tier is one extra registration; your `GetOrCreateAsync` calls do not change.

### Redis

```bash
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis
```

```csharp
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
});

builder.Services.AddHybridCache(options =>
{
    options.DefaultEntryOptions = new HybridCacheEntryOptions
    {
        Expiration = TimeSpan.FromMinutes(30),        // L2 lifetime
        LocalCacheExpiration = TimeSpan.FromMinutes(2) // L1 lifetime
    };
});
```

```json
{
  "ConnectionStrings": {
    "Redis": "localhost:6379"
  }
}
```

To try it locally, run Redis in Docker:

```bash
docker run --name redis-dev -p 6379:6379 -d redis
```

The Redis registration pattern is the one shown in the [Microsoft Learn HybridCache article](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid).

### SQL Server and other backends

Any `IDistributedCache` works. For SQL Server, install `Microsoft.Extensions.Caching.SqlServer` and register `AddDistributedSqlServerCache` with your connection string, schema and table name. The documentation lists SQL Server and Postgres alongside Redis as supported L2 stores.

### Things to know

- **In-memory "distributed" caches do not count.** With the default memory-based primary cache, an `IDistributedCache` registered through `AddDistributedMemoryCache` is not used as L2. You need an out-of-process store.
- **No L2 means no L2.** Without a real distributed cache registered, the cache runs in-process only.
- **Order of registration does not matter** as long as both the distributed cache and `AddHybridCache` are registered before the app starts.
- **Buffer-based L2 is in preview.** `IBufferDistributedCache` avoids `byte[]` allocations and is available in preview for the Redis, SQL Server and Postgres packages.

## Tags, invalidation and stampede protection

### Tags

Tags label related entries so you can invalidate them together without knowing every key.

```csharp
var tags = new List<string> { "products", $"category:{categoryId}" };

var product = await cache.GetOrCreateAsync(
    $"product:{id}",
    async token => await repo.GetByIdAsync(id, token),
    tags: tags,
    cancellationToken: ct);

// Later, after a category changes:
await cache.RemoveByTagAsync($"category:{categoryId}", ct);
```

Rules from the [documentation](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid):

- Tag invalidation is logical: entries created before the call are treated as misses. The old bytes stay in `IMemoryCache` and `IDistributedCache` until they expire.
- `RemoveByTagAsync("*")` invalidates everything, including untagged entries. Globs such as `"foo*"` are not supported.
- A tag cannot be empty, whitespace or `*`.
- Large numbers of tags can hurt performance.

### Stampede protection

A cache stampede happens when many requests ask for the same missing key at once and all hit the database. HybridCache lets one caller run the factory while the others wait for its result.

```csharp
// 100 concurrent calls for the same key: the factory runs once
var tasks = Enumerable.Range(0, 100).Select(_ =>
    cache.GetOrCreateAsync("report:daily", async token =>
    {
        Console.WriteLine("Factory running"); // printed once
        await Task.Delay(1000, token);
        return new Report();
    }).AsTask());

await Task.WhenAll(tasks);
```

Limits to remember:

- Protection is per `HybridCache` instance. Separate app instances sharing one L2 can each run the factory once for the same key.
- The factory's cancellation token is cancelled only when every waiting caller has cancelled.

### Keys

- Build keys from trusted identifiers with a delimiter, such as `$"order:{customerId}:{orderId}"`, so different values cannot collide.
- Never use raw user input as a key.
- Keys longer than `MaximumKeyLength` (1024 by default) bypass the cache, and values over `MaximumPayloadBytes` (1 MB by default) are logged and not stored.
- If your backing store treats keys as case-insensitive, keys that differ only by case can overwrite each other.

## Serialization

Values are serialized whenever they go to or come from L2. By default `string` and `byte[]` are handled directly and every other type uses `System.Text.Json`, so plain classes and records work with no setup.

To use another format, chain a serializer onto `AddHybridCache`:

```csharp
builder.Services.AddHybridCache(options =>
{
    options.DefaultEntryOptions = new HybridCacheEntryOptions
    {
        Expiration = TimeSpan.FromSeconds(10),
        LocalCacheExpiration = TimeSpan.FromSeconds(5)
    };
})
.AddSerializer<SomeProtobufMessage, GoogleProtobufSerializer<SomeProtobufMessage>>();
```

Use `AddSerializerFactory<T>()` instead when one factory should handle many types. A custom serializer implements `IHybridCacheSerializer<T>`.

Two practical notes from the [documentation](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid):

- To let HybridCache reuse one instance instead of copying, make the cached type `sealed` and mark it `[ImmutableObject(true)]`.
- Native AOT apps need source-generated or AOT-compatible serializers.

## Best practices and pitfalls

| Practice | Why |
| --- | --- |
| Set `LocalCacheExpiration` shorter than `Expiration` | Limits how long one instance can serve data another instance already refreshed |
| Use stable, delimited keys such as `product:42` | Prevents collisions and keeps keys under the 1024-character limit |
| Tag related entries | Lets you invalidate a group with one `RemoveByTagAsync` call |
| Cache DTOs or records, not EF Core tracked entities | Cached values are serialized to L2, and tracked entities carry state that should not be shared |
| Use the stateful `GetOrCreateAsync` overload with `static` lambdas on hot paths | Avoids a closure allocation per call |
| Pass the factory's `CancellationToken` into downstream calls | The token is cancelled only when all waiting callers cancel, so it is safe to honor |
| Keep values under 1 MB, or raise `MaximumPayloadBytes` deliberately | Larger values are logged and not cached |

Common pitfalls:

- **Expecting L2 without registering one.** With no `IDistributedCache` backend, you only have L1.
- **Treating `RemoveByTagAsync` as a delete.** It marks entries stale logically; the bytes remain until they expire.
- **Assuming stampede protection spans servers.** It is per instance.
- **Putting secrets or user input in keys.** Keys can end up in logs and in the L2 store.
- **Caching mutable objects and mutating the result.** Treat cached values as read-only.

For teams that need more than the built-in implementation, the documentation notes that custom `HybridCache` implementations are allowed, with FusionCache given as an example.

For large values and time series data, including when to use something other than HybridCache, see [Large Values and Time Series](./Docs/HybridCache%20large%20values%20and%20time%20series.md)

## Sources

- [HybridCache library in ASP.NET Core, Microsoft Learn](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid)
- [Hello HybridCache, .NET Blog (March 12, 2025)](https://devblogs.microsoft.com/dotnet/hybrid-cache-is-now-ga/)
- [Microsoft.Extensions.Caching.Hybrid on NuGet](https://www.nuget.org/packages/Microsoft.Extensions.Caching.Hybrid/)

* [Cache in-memory in ASP.NET Core, Microsoft Learn](https://learn.microsoft.com/aspnet/core/performance/caching/memory)
* [MemoryCache.cs source, source.dot.net](https://source.dot.net/Microsoft.Extensions.Caching.Memory/MemoryCache.cs.html)
* [What happens to an expired MemoryCache entry, startdebugging.net](https://startdebugging.net/2026/10/what-happens-to-an-expired-memorycache-entry-and-when-is-it-removed/)
