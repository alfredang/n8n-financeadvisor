# 📈 n8n Finance Advisor

> A dark-themed, one-page **stock analysis dashboard** paired with an **AI day-trading agent** on Telegram. Enter a symbol to see live price, OHLC, volume and an interactive chart — then ask the Telegram bot for a Buy / Sell / Hold recommendation with full reasoning.

![Stock Analysis Dashboard — home screen](screenshot.png)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](#)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](#)
[![TradingView](https://img.shields.io/badge/TradingView-Widget-2962FF?logo=tradingview&logoColor=white)](https://www.tradingview.com/)
[![TwelveData](https://img.shields.io/badge/TwelveData-API-00B386)](https://twelvedata.com/)
[![n8n](https://img.shields.io/badge/n8n-Workflow-EA4B71?logo=n8n&logoColor=white)](https://n8n.io/)
[![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?logo=telegram&logoColor=white)](https://telegram.org/)

---

## ✨ Features

- **Symbol search** with quick chips (AAPL, TSLA, NVDA, BTC/USD, …) and timeframe selector (1 min → 1 week).
- **Live stat cards** — Price (Close), Today's Change %, **Open / High / Low**, Volume, and 52-week range (via TwelveData).
- **Switchable chart engines** — toggle between the full **TradingView** interactive widget and a lightweight **TwelveData** candlestick chart (with SMA-20 + volume). One-click **"View on Yahoo Finance"** link too.
- **Floating Telegram chat widget** — bottom-right launcher that deep-links to your AI trading bot with symbol-aware prompts ("Should I buy AAPL?").
- **⚙️ Settings panel** — users enter their own **TwelveData API key** and **Telegram bot username**, stored only in their browser (localStorage). No secrets are hardcoded or committed.
- **AI day-trading agent (n8n)** — a Telegram-triggered workflow that resolves natural-language input to a ticker, pulls multi-timeframe candles + 24 h news sentiment, and replies with a decisive **Buy / Sell / Hold** call, entry / stop-loss / target levels, and a reasoning breakdown.

## 🏗️ Architecture

```
┌─────────────────────────────┐         ┌──────────────────────────────┐
│   index.html (dashboard)    │         │   Telegram: @your_bot        │
│                             │         │                              │
│  Symbol ▶ TwelveData /quote │         │  user: "should I buy AAPL?"  │
│         ▶ TradingView chart │         │            │                 │
│         ▶ TwelveData chart  │         │            ▼                 │
│  ⚙️ key + bot in localStorage│         │   n8n AI Agent workflow      │
│  💬 Telegram launcher ───────┼────────▶│   • Extract ticker (LLM)     │
└─────────────────────────────┘         │   • Candles 1m/15m/1h (TD)   │
                                        │   • News sentiment (NewsAPI) │
                                        │   • GPT-4.1-mini → Buy/Sell  │
                                        │            │                 │
                                        │            ▼ recommendation  │
                                        └──────────────────────────────┘
```

- **`index.html`** — self-contained dashboard (HTML/CSS/vanilla JS). Data: TwelveData REST; chart: TradingView widget + lightweight-charts.
- **`Built a Profitable AI Agent Day Trader.json`** — importable n8n workflow powering the Telegram bot.

## 🚀 Getting Started

### 1. Run the dashboard
It's a single static file — just open it, or serve locally:

```bash
python3 -m http.server 8777
# then visit http://localhost:8777/index.html
```

On first load, click **⚙️ Settings** and enter:
- **TwelveData API key** — get a free one at <https://twelvedata.com/account/api>
- **Telegram bot username** — e.g. `@your_bot` (the `@` is optional)

Both are saved only in your browser's localStorage.

### 2. Set up the AI agent (n8n)
1. Import `Built a Profitable AI Agent Day Trader.json` into your n8n instance.
2. Add credentials: Telegram bot, OpenAI, NewsAPI.
3. Replace `YOUR_TWELVEDATA_API_KEY` in the three TwelveData nodes with your key (or use an n8n credential).
4. Activate the workflow and message your bot.

### 3. Local secrets
Copy `.env.example` to `.env` and fill in your values. **`.env` is gitignored** — never commit real keys.

```bash
cp .env.example .env
```

## 🛠️ Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Charts | TradingView widget, TradingView Lightweight Charts |
| Market data | TwelveData REST API |
| News | NewsAPI |
| Automation | n8n workflow |
| AI | OpenAI GPT-4.1-mini |
| Messaging | Telegram Bot |

## 🔒 Security

- No API keys are committed. The website reads the TwelveData key from the user's browser (localStorage); the n8n workflow uses a placeholder.
- `.env` (real keys) is gitignored; `.env.example` documents the variables.

## ⚠️ Disclaimer

For research and educational purposes only. **Not financial advice.** Markets are risky; do your own research.

---

Powered by [Tertiary Infotech Academy Pte Ltd](https://www.tertiaryinfotech.com/)
