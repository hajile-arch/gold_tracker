# 🥇 Gold Tracker MY

Compare gold investment account prices across six Malaysian banks, see whether today is a good day to buy or sell, and find out what moved the price.

**Live:** https://trackthegold.streamlit.app

![Python](https://img.shields.io/badge/Python-3.10+-blue) ![Streamlit](https://img.shields.io/badge/Streamlit-dashboard-ff4b4b) ![Flask](https://img.shields.io/badge/Flask-API-black) ![MongoDB](https://img.shields.io/badge/MongoDB-history-47A248)

![Live prices and buy/sell verdict](docs/dashboard.png)

![90-day analytics, forecast and bank leaderboard](docs/analytics.png)

## Features

**Live prices**
- Selling and buying prices from **CIMB, UOB, Maybank, Public Bank, RHB and HSBC**, refreshed every 15 minutes during market hours (weekdays, 8 AM to 6 PM MYT)
- Best bank to buy from and to sell to, skipping any bank whose quote is more than 3 hours out of date
- Spread per bank, market open/closed status, and today's intraday chart with CSV export

**Should I buy or sell today?**
- Two cards, *If you're buying* and *If you're selling*, each with a verdict: good, normal or wait
- A range bar shows where today's market price sits between the 30-day low and high

**Analytics and forecast (last 90 days)**
- Price change, cheapest day to buy, best day to sell, and current trend in RM per day
- Daily chart with a 7-day average and a 5-day forecast range
- Bank leaderboard: average spread, and how often each bank was cheapest to buy from or best to sell to

**What moved gold**
- Latest gold headlines from Google News
- The three biggest daily price moves, each with the headlines published around that day

Plus a dark and light theme toggle.

## How it works

```
Bank websites ──scrape──▶ Flask API (Render) ──save──▶ MongoDB Atlas
                              │   ▲
                       JSON   │   │ /auto_collect (cron, every 15 min)
                              ▼
                     Streamlit dashboard ──▶ Google News RSS
```

- **API ([app.py](app.py))** scrapes the banks in a background thread, so visitors never wait on a scrape. Each result is cached in memory for 15 minutes and saved to MongoDB.
- **Dashboard ([dashboard.py](dashboard.py))** only talks to the API. It fetches news headlines itself.
- **History** builds up while the API runs. An external cron job calls `/auto_collect` so prices are recorded even when nobody has the page open.

### How the numbers are worked out

- **Market price** is the median across banks, so one odd bank doesn't skew it.
- **Glitch filter:** a bank quote more than 10% away from the other banks at the same moment is ignored, since it's almost always a scraper error.
- **Buy/sell verdict** compares today's market price with each of the last 30 days. If 25% or fewer of those days were better, the verdict is good. If 75% or more were better, it's wait. Anything in between is normal.
- **Forecast** is a straight line fitted through the last 30 days of prices and extended 5 trading days ahead. The range is twice the typical gap between the line and the real prices. It's a rough guide, not a prediction.
- **News** is matched to price moves by date only. A headline from the same day isn't proof that it caused the move.

## Run locally

**1. Install dependencies** (Python 3.10+; Chrome is needed for the Public Bank scraper)
```bash
pip install -r requirements.txt
```

**2. Create a `.env` file** in the project root (it's git-ignored)
```
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/
SCRAPER_API_KEY=...   # scrape.do proxy key, used for Maybank
```

**3. Start the API** (runs on port 10000)
```bash
python app.py
```

**4. Start the dashboard against your local API**
```bash
# macOS / Linux
API_URL=http://localhost:10000 streamlit run dashboard.py
# Windows PowerShell
$env:API_URL="http://localhost:10000"; streamlit run dashboard.py
```

Open http://localhost:8501. The first load takes up to a minute while the API scrapes every bank.

Without `API_URL`, the dashboard uses the deployed API, so you can skip steps 2 and 3 if you only want to work on the UI.

## Deploy

**API on Render** (web service):
- Build command: `pip install -r requirements.txt`
- Start command: `gunicorn app:app --workers 1 --threads 4 --bind 0.0.0.0:$PORT`
- Environment variables: `MONGODB_URI`, `SCRAPER_API_KEY`
- Keep it at one worker. The price cache lives in memory, so each extra worker would keep its own copy and run its own scrapes.
- Point a cron service at `GET /auto_collect` every 15 minutes during market hours. Without it, prices are only recorded when someone visits.

**Dashboard on Streamlit Community Cloud:** deploy `dashboard.py`. If the API's address changes, update `API_URL` in [api_clients.py](api_clients.py).

## API

| Endpoint | Returns |
|----------|---------|
| `GET /` | Latest prices for every bank, best buy/sell bank, and any outdated quotes. Starts a scrape if the cache is due. Returns 503 while the first scrape after a cold start runs. |
| `GET /signal` | Buy and sell verdicts: today's market price vs the last 30 days |
| `GET /analytics?days=90` | Daily prices, price change, best buy/sell day, bank leaderboard, biggest moves and the 5-day forecast (`days` is 1–365) |
| `GET /history/all` | Today's saved snapshots from MongoDB |
| `GET /history` | Snapshots since the server started (in memory, last 100) |
| `GET /auto_collect` | Starts a background scrape during market hours. Meant for a cron job. |
| `GET /keepalive` | Health check |

## Configuration

Settings live in [config.py](config.py):

| Setting | Default | What it does |
|---------|---------|--------------|
| `STALE_HOURS` | 3 | A quote this many hours behind the newest one is left out of best buy/sell |
| `SIGNAL_DAYS` | 30 | How many past days the buy/sell verdict compares against |
| `SIGNAL_MIN_DAYS` | 5 | Days of history needed before a verdict is shown |
| `OUTLIER_PCT` | 10 | A quote this % away from the other banks is treated as a glitch |
| `FORECAST_LOOKBACK` | 30 | Days of history the forecast line is fitted to |

## Tests

```bash
python test_app.py
```

Covers quote-time parsing for every bank, outdated-quote handling, the non-blocking background scrape, the buy/sell verdict, analytics, the glitch filter, the forecast and the biggest-moves logic. No database or network access is needed.

## Project structure

```
gold_tracker/
├── app.py          # Flask API: scraping, caching, signal, analytics, forecast
├── scrapers.py     # One scraper per bank, plus quote-time parsing
├── database.py     # MongoDB reads and writes
├── cache.py        # In-memory price cache and Malaysia time
├── config.py       # Bank URLs, request headers and tunable settings
├── dashboard.py    # Streamlit entry point
├── components.py   # Dashboard sections: price cards, decision cards, charts, analytics, news
├── api_clients.py  # Calls to the API and Google News
├── styles.py       # Dark and light theme CSS
└── test_app.py     # Tests
```

## Disclaimer

Prices are scraped from public bank pages and can be delayed or wrong. Verdicts and forecasts are based on past prices only. This is not financial advice. Always check the bank's own rate before you trade.
