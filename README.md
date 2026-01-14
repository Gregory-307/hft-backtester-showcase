# HFT Backtester

A high-frequency trading backtester for mean reversion strategies on cryptocurrency perpetual futures. Built on [hftbacktest](https://github.com/nkaz001/hftbacktest) for accurate L2 order book simulation with queue position modeling.

## Features

- **Multiple Execution Modes**: From ultra-fast Numba JIT (~180x speedup) to full L2 queue simulation
- **Z-Score Mean Reversion**: Configurable entry/exit thresholds with Bollinger band-style signals
- **Realistic Fill Modeling**: Queue position simulation, latency modeling, maker/taker fees
- **Optional Filters**: ADX trend filter, order book wall detection, low volatility filter
- **Comprehensive Analysis**: Trade logs, equity curves, performance metrics, visualizations

## Performance

| Mode | 300 Files (~12 days) | Use Case |
|------|---------------------|----------|
| Numba JIT | **0.004s** | Parameter optimization |
| NumPy | 0.65s | Development |
| Full L2 | 21s | Final validation |

## Tech Stack

- Python 3.10+
- hftbacktest >= 2.4.0
- Numba >= 0.60.0 (JIT compilation)
- NumPy >= 2.0.0
- Matplotlib, Pandas

## Architecture

```
hft_backtester/
├── 1_src/                    # Core backtester
│   ├── backtest.py           # Main entry point
│   ├── strategy.py           # Mean reversion strategy logic
│   ├── accelerated.py        # Numba JIT implementation
│   └── analysis.py           # Performance analysis
│
├── 2_lib/                    # Shared libraries
│   └── indicators/           # Technical indicators (ADX, walls, volatility)
│
├── 3_results/                # Backtest outputs
│   ├── equity_curves/
│   ├── trade_logs/
│   └── visualizations/
│
├── 4_tools/                  # Utilities
│   └── benchmark_full.py     # Performance benchmarking
│
└── configs/                  # Strategy configurations
```

## Strategy

Z-score based mean reversion with configurable parameters:
- **Entry**: Long when z < -threshold, Short when z > +threshold
- **Exit**: Mean reversion to zero, trailing stop, or max hold time
- **Filters**: ADX trend filter, order book wall detection, volatility filter

## Results

*Sample results from backtests - see `/results` folder*

| Metric | Value |
|--------|-------|
| Test Period | ~12 days (300 files) |
| Instrument | ETH Perpetual |
| Execution | L2 orderbook simulation |

## Related Work

This is a public demonstration of HFT backtesting methodology built on the open-source hftbacktest library. Shows queue position modeling and realistic fill simulation for crypto perpetuals.

---

*Note: This repository contains methodology and sample outputs. Full implementation available on request for interview purposes.*
