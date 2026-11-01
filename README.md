# Asset Dashboard

A local personal asset tracking dashboard for:

- Cash: TWD / USD
- Taiwan stocks and ETFs: valued in TWD
- U.S. stocks and ETFs: valued in USD

## Features

- Fetches the USD/TWD exchange rate from ExchangeRate-API
- Fetches Taiwan stock and ETF quotes from TWSE, trying realtime quotes first and daily trading data as a fallback
- Fetches U.S. stock and ETF quotes from Finnhub
- Calculates each position's TWD value and allocation percentage
- Supports adding, editing quantities or cash amounts, deleting, and drag-and-drop reordering of positions
- Displays total assets in TWD and USD, a holdings allocation doughnut chart, and a stock / ETF / cash allocation bar
- Records daily total-asset snapshots and displays up to one year of history
- Stores holdings and exchange rates in browser local storage, with local file persistence when the PowerShell server is running

## Project Structure

- `index.html`: dashboard layout, asset form, and holding template
- `styles.css`: responsive dark-theme styling
- `app.js`: state, quote fetching, valuation, SVG charts, and user interactions
- `server.ps1`: local HTTP server for static files and the `GET` / `PUT /api/data` endpoint
- `Start App.bat`: Windows launcher for the server and browser

The front end uses plain HTML, CSS, and JavaScript without a framework, package dependencies, or a build step. The optional PowerShell server provides a lightweight local backend; there is no database, login, or broker integration.

## How to Use

1. Double-click `Start App.bat` (recommended on Windows).
2. This starts `server.ps1` and opens `http://localhost:8765/index.html`.
3. On first run, the server auto-creates `data.json` when `/api/data` is requested.
4. Configure a Finnhub API key if you want U.S. stock or ETF quotes (see below).
5. Add your cash, stock, and ETF positions. Enter cash amounts or the number of shares, not Taiwan trading lots.
6. Click **Refresh Data** to sync exchange rates and quotes. Data also refreshes on startup, and a new stock or ETF position fetches its quote when added.
7. Your holdings and exchange rates are saved locally (browser storage + local `data.json` when server mode is active).

## Finnhub Configuration

Create a key at [Finnhub](https://finnhub.io/register), then run the following in your browser's developer console while the dashboard is open:

```javascript
localStorage.setItem(
  "asset-dashboard-api-config",
  JSON.stringify({ finnhubKey: "YOUR_KEY" })
);
```

Click **Refresh Data** afterward. Without a configured key, the app tries Finnhub's `demo` token, which may not return quotes for your symbols. There is currently no API-key settings form.

## Storage and Asset History

- Holdings, cached quotes, and exchange rates are stored under `asset-dashboard-state-v1` in browser local storage.
- In server mode, `data.json` also stores holdings, exchange rates, and the Finnhub configuration. On startup, the file's holdings and exchange rates take precedence over the browser's copy.
- The Finnhub key is stored in plain text locally. Do not share `data.json`; it is excluded from Git by `.gitignore`.
- History is stored separately under `asset-dashboard-asset-history-v1` in browser local storage only, not in `data.json`.
- The history window is the latest **365 local calendar days, including today**. Older snapshots are removed from browser storage when the dashboard loads or updates. Existing snapshots within that window are retained, even when there is less than a year of history.
- Each day has one snapshot: rendering the dashboard adds or updates that day's total TWD asset value. Missing days are not backfilled. The curve requires at least two daily snapshots.
- The percentage shown with the history curve is the change in total asset value, not an investment return adjusted for deposits or withdrawals.
- **Clear Data** clears holdings and exchange rates, but does not erase previous history or the Finnhub configuration. It updates today's snapshot to zero.

## Limitations

- Quote requests are made directly from the browser and depend on the providers' availability, browser CORS policies, and API limits.
- If a quote source is unavailable, the app keeps the latest known price; a position without any price is valued at zero.
- Until an exchange rate is available, USD-denominated positions contribute zero to the TWD total.
- Browser storage belongs to the browser profile and site origin. Clearing it removes history; `data.json` does not back up that history.

## Next Steps

- Upgrade it to a React or Next.js app
- Add import/export for positions
- Add deposit/withdrawal-aware performance tracking and history backup
