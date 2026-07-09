# DalalView 📈

A web application for retail traders to track, analyze, and stay on top of Indian equities. Built for the NSE and BSE, DalalView gives you real-time-ish quotes, watchlists, portfolio tracking, and clean charts — without the clutter of a full brokerage terminal.

> **Disclaimer:** DalalView is an informational tool only. It is **not** investment advice, and it does not place trades or connect to any broker for order execution. Market data may be delayed. Always verify prices with your broker before acting. See [Disclaimer](#disclaimer) below.

---

## Features

- **Live watchlists** — track any NSE/BSE-listed stock, grouped into custom lists (e.g. "Nifty 50", "My Bets", "Dividend Plays").
- **Portfolio tracking** — log your holdings with buy price and quantity to see live P&L, day change, and overall returns.
- **Interactive charts** — candlestick and line charts with common intervals (1D, 1W, 1M, 1Y, 5Y) and basic indicators (SMA, EMA, RSI, MACD).
- **Corporate actions & fundamentals** — market cap, P/E, P/B, 52-week high/low, dividend yield, and upcoming ex-dividend / results dates.
- **Price alerts** — set target-price or percent-move alerts and get notified by email or browser push.
- **Market overview** — Nifty 50 / Sensex snapshots, top gainers and losers, and sector heatmaps.
- **Dark mode** — because markets are stressful enough.
- **Advanced Anlytics** - Beyond insight -actionable 

---

## Tech Stack

| Layer      | Technology                          |
|------------|-------------------------------------|
| Frontend   | React + Vite, TailwindCSS, Recharts |
| Backend    | Python 3.11, FastAPI                |
| Database   | PostgreSQL                          |
| Cache      | Redis (quote caching + rate limits) |
| Market data| Pluggable provider adapter (see [Data Providers](#data-providers)) |
| Auth       | JWT-based sessions                  |
| Deployment | Docker + Docker Compose             |

---

## Getting Started

### Prerequisites

- [Docker](https://www.docker.com/) and Docker Compose, **or**
- Node.js 18+ and Python 3.11+ if running services manually
- An API key from a market-data provider (see below)

### Quick start (Docker)

```bash
git clone https://github.com/your-username/dalalview.git
cd dalalview

# Copy the example env file and fill in your keys
cp .env.example .env

# Build and run everything
docker compose up --build
```

The app will be available at `http://localhost:3000` and the API at `http://localhost:8000`.

### Manual setup

**Backend**

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

**Frontend**

```bash
cd frontend
npm install
npm run dev
```

---

## Configuration

All configuration is handled via environment variables. Copy `.env.example` to `.env` and update the values.

| Variable              | Description                                        | Example                        |
|-----------------------|----------------------------------------------------|--------------------------------|
| `DATABASE_URL`        | PostgreSQL connection string                       | `postgresql://user:pass@db:5432/dalalview` |
| `REDIS_URL`           | Redis connection string                            | `redis://cache:6379/0`         |
| `MARKET_DATA_PROVIDER`| Which data adapter to use                          | `nse` / `alphavantage` / `mock`|
| `MARKET_DATA_API_KEY` | API key for your chosen provider                   | `your-key-here`                |
| `JWT_SECRET`          | Secret used to sign session tokens                 | `a-long-random-string`         |
| `SMTP_*`              | Mail server settings for email alerts (optional)   | —                              |

---

## Data Providers

DalalView talks to market-data sources through a simple adapter interface, so you can plug in whichever provider you have access to. Adapters live in `backend/app/providers/`.

Bundled adapters:

- `mock` — deterministic fake data, great for local development and demos (no API key needed).
- `nse` — pulls delayed quotes from public NSE endpoints. **Check NSE's terms of use before relying on this in production.**
- `alphavantage` — Alpha Vantage's BSE/NSE-listed symbols (requires a free API key).

To add your own, implement the `MarketDataProvider` base class and register it in `providers/__init__.py`.

> ⚠️ **On data licensing:** Real-time NSE/BSE data is licensed and generally requires a paid vendor or broker feed. Free/public sources are typically **delayed by 15+ minutes** and may restrict redistribution. Make sure your usage complies with the provider's terms.

---

## Project Structure

```
dalalview/
├── backend/
│   ├── app/
│   │   ├── api/          # FastAPI routes
│   │   ├── providers/    # Market-data adapters
│   │   ├── models/       # SQLAlchemy models
│   │   ├── services/     # Portfolio, alerts, indicators
│   │   └── main.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   └── App.jsx
│   └── package.json
├── docker-compose.yml
└── .env.example
```

---

## Roadmap

- [ ] Broker integration (read-only holdings import via Zerodha Kite / Upstox APIs)
- [ ] Options chain viewer
- [ ] Backtesting sandbox for simple strategies
- [ ] Mobile-friendly PWA
- [ ] CSV import/export for portfolios

---

## Contributing

Contributions are welcome! Please open an issue to discuss significant changes before submitting a PR. Make sure tests pass (`pytest` for backend, `npm test` for frontend) and follow the existing code style.

---

## Disclaimer

DalalView is provided for **informational and educational purposes only**. It does not constitute investment, financial, or trading advice, and nothing in the application should be interpreted as a recommendation to buy or sell any security. Market data may be delayed or inaccurate. The maintainers accept no liability for any losses arising from use of this software. Investing in securities carries risk, including the possible loss of principal. Consult a SEBI-registered investment adviser before making financial decisions.

---

## License

Distributed under the MIT License. See `LICENSE` for details.
