# HybridCache: large values and time series

Dec 14, 2026 @DeepSigma

## Summary

HybridCache suits small, bounded, read-heavy values but not raw financial time series. Its 1 MB payload limit is only a default and can be raised, yet the whole-value design is the real mismatch: every read, write and L1 copy handles the entire series.

For series data, split it into small time-bucketed entries, or use Redis time series or a dedicated time-series database, and keep HybridCache for derived results. This page is a companion to Doc.

## The payload limit

`MaximumPayloadBytes` defaults to 1 MB, and values over it are logged and not stored ([Microsoft Learn](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid)). It is set in `AddHybridCache`:

```csharp
builder.Services.AddHybridCache(options =>
{
    options.MaximumPayloadBytes = 8 * 1024 * 1024; // raise deliberately, not by default
});
```

Raising it removes the error but not the cost. HybridCache stores and reads whole values, which creates these problems for time series:

- **Whole-value reads.** An L2 read transfers and deserializes the entire entry, even when the caller wants the last 50 points.
- **Rewrite on update.** Appending one tick means rebuilding and rewriting the full entry.
- **L1 memory.** Each instance keeps whole objects in L1, and nothing trims L1 under memory pressure.
- **No range queries.** There is no way to ask a cached value for a time window or an aggregate.

These points are design reasoning, not benchmarks. Measure with your own data before deciding.

## Where HybridCache still fits

Use it for small, bounded results that many requests read and few requests change:

- The last N daily closes for a symbol
- Pre-aggregated OHLC bars for a chart
- Reference data such as instrument metadata and calendars
- Computed snapshots, such as a portfolio valuation or risk summary, that are expensive to produce

Its stampede protection helps most here: one caller recomputes an expensive snapshot while the others wait.

## Options for the series itself

| Option | Best for | Trade-offs |
| --- | --- | --- |
| Chunk the series into HybridCache entries | Bars and aggregates that are read in whole time buckets | You manage bucket boundaries and the short-lived current bucket; no queries across buckets |
| Redis time series | Range queries and aggregations over recent history, with retention | A separate client and store to run, outside HybridCache; Redis 8 or Redis Cloud/Software required |
| Dedicated time-series database | Durable history, high ingest rates, downsampling, audit queries | A new system to operate; examples are TimescaleDB, InfluxDB, QuestDB and ClickHouse |
| In-process sliding window | The newest ticks, read at the lowest latency | Per-instance state, lost on restart, must be rebuilt or fed from a stream |

Notes on the rows:

- **Redis time series.** Redis 8 added it as a built-in data type ([Redis blog](https://redis.io/blog/redis-8-ga/)). It stores timestamped values, supports queries by time or value range and aggregations over periods, and lets you set a retention period ([Redis docs](https://redis.io/docs/develop/data-types/timeseries/)). It returns only the data a query needs, so an average over an interval does not require streaming every raw point ([Redis docs](https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/timeseries/)).
- **Time-series databases.** The four products named are common choices from general knowledge; they were not researched for this page, so compare them against your own requirements.
- **Combining them.** A common split is a time-series database or Redis time series for history, an in-process window for live data, and HybridCache for expensive derived results.

## Example: chunked keys

One entry per symbol, interval and day keeps each value small. A day of one-minute bars is at most 1,440 bars. Closed days never change, so they can live longer than the current day.

```csharp
public sealed record Bar(DateTime Start, decimal Open, decimal High,
                         decimal Low, decimal Close, long Volume);

public class BarCache(HybridCache cache, IBarStore store)
{
    public async Task<IReadOnlyList<Bar>> GetMinuteBarsAsync(
        string symbol, DateOnly day, CancellationToken ct = default)
    {
        var closed = day < DateOnly.FromDateTime(DateTime.UtcNow);

        var options = new HybridCacheEntryOptions
        {
            // Closed days are immutable: cache long. Today changes: cache briefly.
            Expiration = closed ? TimeSpan.FromDays(7) : TimeSpan.FromSeconds(5),
            LocalCacheExpiration = closed ? TimeSpan.FromHours(1) : TimeSpan.FromSeconds(2)
        };

        return await cache.GetOrCreateAsync(
            $"bars:1m:{symbol}:{day:yyyy-MM-dd}",
            (store, symbol, day),
            static async (s, token) => await s.store.LoadMinuteBarsAsync(s.symbol, s.day, token),
            options,
            tags: [$"symbol:{symbol}"],
            cancellationToken: ct);
    }
}
```

A caller that needs a week of bars requests seven small entries, and a correction to one symbol is applied with `RemoveByTagAsync($"symbol:{symbol}")`. Treat this as a starting sketch: `IBarStore` is a placeholder for your own data access, and the expirations are examples to tune.

## Financial considerations

- **A cache is not the system of record.** Prices, positions and history must come from a durable store; the cache only speeds up reads.
- **Decide the staleness tolerance per data type.** L1 can lag L2 by up to `LocalCacheExpiration`, which may be unacceptable for live prices but fine for closed-day history.
- **Invalidate on corrections.** Late trades, price corrections and restatements need a path that removes affected entries, such as tags per symbol.
- **Bound the data you cache.** Cap the entry size, the number of symbols and the history depth, so memory use stays predictable.

### Open questions

These decide which option fits:

- [ ] How many symbols, and what tick or bar frequency?
- [ ] How long a history must be queryable, and at what granularity?
- [ ] How stale may live values be, per data type?
- [ ] Is a Redis deployment already available, and which version?
- [ ] Are there audit or retention requirements for the stored series?

## Sources

- [HybridCache library in ASP.NET Core, Microsoft Learn](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid)
- [Redis 8 is now GA, Redis blog](https://redis.io/blog/redis-8-ga/)
- [Time series data type, Redis docs](https://redis.io/docs/develop/data-types/timeseries/)
- [Time series with Redis Open Source, Redis docs](https://redis.io/docs/latest/operate/oss_and_stack/stack-with-enterprise/timeseries/)

As of December 14, 2026.
