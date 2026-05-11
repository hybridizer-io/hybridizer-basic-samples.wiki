# StrategyBacktest

GPU-accelerated trading-strategy backtester. Exhaustive parameter sweep of moving-average crossover strategies across tens of thousands of `(shortMA, longMA)` combinations in parallel — one CUDA thread per combination, walking the same price history.

Source: [src/4.Finance/StrategyBacktest/Program.cs](https://github.com/hybridizer-io/hybridizer-basic-samples/blob/master/src/4.Finance/StrategyBacktest/Program.cs)

```bash
dotnet run -- --file history.csv
dotnet run -- --symbol BTC-USD
dotnet run -- --symbol AAPL --days 3650
```

Parameter space:
- `shortMA ∈ [2..200]`, `longMA ∈ [5..400]` → ~78 K combinations.
- Initial equity 10 000; the kernel computes final equity, Sharpe, drawdown, # trades per combination.

Output:
- A heatmap PNG via `HeatmapGenerator.cs` showing PnL / Sharpe across the (short, long) plane.
- The top-ranked combinations printed to stdout.

`PriceDataLoader.cs` can load a local CSV or fetch from a public OHLCV API (the `--symbol` form). What this sample shows beyond a kernel:
- **Realistic data pipeline** — load, normalize, send to GPU, gather + analyze.
- **Output post-processing on host** — picking the parameter winner is a sort, not worth GPU-accelerating.

Useful as a template for any "score a model under N parameter combinations" workload.
