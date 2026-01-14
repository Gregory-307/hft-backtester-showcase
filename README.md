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
- Numba >= 0.60.0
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
├── 2_lib/                    # Shared libraries
│   └── indicators/           # Technical indicators
├── 3_results/                # Backtest outputs
├── 4_tools/                  # Utilities
└── configs/                  # Strategy configurations
```

## Strategy

Z-score based mean reversion:
- **Entry**: Long when z < -threshold, Short when z > +threshold
- **Exit**: Mean reversion to zero, trailing stop, or max hold time
- **Filters**: ADX trend filter, order book wall detection, volatility filter
