<div align="center">

# ALGO Terminal

**AI Trading Assistant**

Market intelligence · Technical analysis · Trading automation

[![Website](https://img.shields.io/badge/Website-ALGO_Terminal-12b981?style=flat-square)](https://algoterminal.dev)
![Version](https://img.shields.io/badge/Documented_version-4.9.3-24292f?style=flat-square)
![Trading mode](https://img.shields.io/badge/Trading_mode-PAPER-24292f?style=flat-square)

[Website](https://algoterminal.dev) · [Features](#features) · [Performance](#performance) · [User Guide](#user-guide) · [Architecture](#architecture)

<img src="dashboard.jpg" alt="ALGO Terminal dashboard" width="960">

</div>

## About

ALGO Terminal is an intelligent trading assistant that combines automated market analysis, algorithmic trading, risk management and historical strategy research within a single platform.

I developed the trading model from practical experience in financial markets, technical analysis and historical research. My aim is to reduce repetitive analytical work and give traders a clear view of market conditions, potential opportunities and strategy performance.

The documented version operates in PAPER mode. Real exchange orders are disabled. The analytical trading model is distinct from the conversational AI assistant currently planned for further development.

## Features

### Market Scanner & Rating System

<img src="coins.jpg" alt="Market scanner and asset ratings" width="960">

The scanner organises cryptocurrency assets by technical rating, volume, market activity and price movement. Users can search for a pair and switch between Favourites, Top by stars, Most active, Top gainers, Top losers, New and All.

The rating system considers EMA, RSI, QQE, liquidity and trading volume. Stars represent confirmed analytical conditions, not a probability of profit.

### Technical Analysis

The trading model evaluates trend direction, momentum and market activity across multiple timeframes. TradingView chart visualisation supports the analysis of price movements and technical indicators.

### Trading Signals & Market Radar

<img src="alerts.jpg" alt="Trading signals, anomalies, trend starts and radar" width="960">

The terminal detects unusual market activity, emerging trends and potential LONG or SHORT opportunities. Each event records its detection time, initial price, current price and directional percentage change.

| Category | Purpose |
| --- | --- |
| Signals | Potential trading opportunities |
| Anomalies | Unusual market activity |
| Trend starts | Emerging trends |
| Radar | Early detection of market movements |

An alert is not necessarily an executed trade. Eligible simulated positions must pass the applicable risk checks.

### Market News

<img src="news.jpg" alt="Market news and observed price reactions" width="960">

The news module presents publication times, event importance, related assets and observed price reactions. It adds context to technical analysis. Price movement after a publication does not establish causation.

## Performance

### PAPER Trading History

<img src="history.jpg" alt="Closed simulated trades and historical backtest metrics" width="960">

The History section records closed simulated positions, entry and exit prices, direction, closing time and percentage results. The screenshot supplied for 8 December 2026 shows 17 closed trades, 6 winners and a displayed aggregate result of +35.65%. This is not a verified return on total account equity.

### Annual Backtest

<div align="center">
<img src="backtest-summary.svg" alt="Reported annual backtest: +140.8%, 809 trades, maximum drawdown -19.4%" width="800">
</div>

**28 November 2025 to 28 November 2026**

| Metric | Reported result |
| --- | ---: |
| Annual result | +140.8% |
| Total trades | 809 |
| Successful | 19.0% |
| Break-even | 33.3% |
| Losing | 47.7% |
| Maximum drawdown | −19.4% |

The developer describes this as a spot-market strategy test. The underlying methodology, market type, transaction costs and return calculation have not been independently verified. Backtesting, PAPER trading and live trading are separate processes. Simulated results do not represent realised profits or guarantee future returns.

## User Guide

<img src="documentation.jpg" alt="Integrated product documentation with 16 modules" width="960">

1. Open [algoterminal.dev](https://algoterminal.dev) and select English.
2. Use Dashboard to review simulated positions and recent alerts.
3. Open Coins to search, filter and compare assets.
4. Open Alerts to examine signals, anomalies and market movements.
5. Use History to review closed simulated trades and backtest statistics.
6. Open News for market context and Documentation for detailed explanations.
7. Use the Telegram sign-in option if profile access or notification settings are required.

The built-in documentation covers 16 topics:

| Getting started & analysis | Trading & support |
| --- | --- |
| Quick Start | Telegram Integration |
| Navigation & Access | Telegram Bot & Assistant |
| How It Works | Trade History |
| Dashboard | Backtesting & Performance |
| Market Scanner | Market News |
| Rating System | Profile & Security |
| Technical Analysis | FAQ & Troubleshooting |
| Trading Signals | Glossary |

## Architecture

The following diagrams describe the conceptual workflow, not the private implementation.

```mermaid
flowchart LR
    A[Market Data] --> B[Market Scanner]
    B --> C[Trading Model]
    C --> D[Ratings and Signals]
    D --> E[Risk Validation]
    E --> F[PAPER Execution]
    F --> G[Performance Analytics]
```

### Risk Management

```mermaid
flowchart TD
    A[Signal] --> B{Risk checks passed?}
    B -->|No| C[Wait]
    B -->|Yes| D[Simulated Position]
    D --> E[Position Management]
    E --> F[Exit Conditions]
    F --> G[Performance Review]
```

Risk controls are designed to consider data quality, position sizing, available capital and exposure. Internal trading rules and parameters remain private.

### Data Sources

| Source | Purpose |
| --- | --- |
| Bybit | Cryptocurrency market data |
| Binance | Additional instrument and market data |
| TradingView | Chart visualisation |
| CoinDesk and Decrypt | Market news |

### Technology Stack

| Layer | Technologies |
| --- | --- |
| Backend | Python, FastAPI, SQLite |
| Frontend | JavaScript, HTML, CSS |
| Data integration | REST API, WebSocket |
| Communication | Telegram Bot API |

## Roadmap

```mermaid
flowchart LR
    A[Market Intelligence] --> B[Trading Model]
    B --> C[AI Assistant]
    C --> D[Trading Automation]
    D --> E[Platform Expansion]
```

Development priorities include analytical accuracy, model reliability, conversational assistance and additional integrations. These are planned directions, not confirmed release dates.

## Intellectual Property

ALGO Terminal is independently developed software. The application source code, proprietary trading algorithms and internal strategy parameters remain private. This repository is intended for product presentation and documentation. Materials explicitly released under the [MIT License](LICENSE) are distributed according to its terms.

Cryptocurrency trading involves financial risk. The documented PAPER environment does not execute real orders.

---

<div align="center">

**Developed by [markxrus](https://github.com/Robert692x)**

[algoterminal.dev](https://algoterminal.dev)

</div>
