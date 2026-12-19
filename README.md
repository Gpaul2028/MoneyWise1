# MoneyWise — Pocket Money and Savings Tracker

MoneyWise helps students track pocket money and expenses, see where their money goes, and plan savings toward a dated goal. Its evolving bank artwork makes savings progress visible, while the dashboard brings account balances and spending insights together.

**Live app:** https://gpaul2028.github.io/MoneyWise1/  
**Public source code:** https://github.com/Gpaul2028/MoneyWise1

## Features

- Five sections: My bank, Manage Money, Activity, Budget, and Insights.
- Savings goal with a name, rupee target, target date, progress indicator, and evolving bank illustration.
- Current balance across accounts, total money received, total spent, and savings balance.
- Add pocket money, record expenses with categories, and transfer funds between accounts. Savings can receive money through transfers.
- Persistent browser storage, so entries remain after refresh without an account or server-side database.
- Activity history with category filters, search, sorting, and entry editing/deletion controls.
- Insights for monthly spending, category totals and shares, and the last seven days of spending.
- Budget planner that estimates how long available funds last at a chosen daily expense rate, and calculates a daily saving target from an amount and timeframe.
- Custom accounts, categories, and category limits.
- JSON backup and restore.
- Dark and light themes, responsive layouts, keyboard support, and reduced-motion preferences.

## Screenshots

<!-- Screenshot section intentionally left for project screenshots. Add image files here when available. -->

## Tools and libraries

- **OpenAI Codex / ChatGPT** — AI-assisted coding and UI iteration.
- **HTML5, CSS3, and browser JavaScript (ES modules)** — app structure, styling, and client-side behavior.
- **Python standard library** — local development server in `app.py`; no Python packages required.
- **Node.js built-in test runner** — runs the ledger unit tests with `npm test`.
- **Google Fonts** — Manrope and DM Mono fonts, loaded from Google Fonts.
- **Git and GitHub** — source control and public repository.
- **GitHub Pages** — static hosting for the live app.

The app uses no JavaScript framework or runtime package dependencies.

## Run locally

Requirements: Python 3.10 or later.

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Run:

   ```powershell
   python app.py
   ```

   If needed, use `py app.py` or `python3 app.py`.
4. Visit http://127.0.0.1:8000.
5. Stop the server with **Ctrl+C**.

To use a different port in PowerShell:

```powershell
$env:MONEYWISE_PORT = "8080"
python app.py
```

Then visit http://127.0.0.1:8080.

## Run tests

Install Node.js 18 or later, then run:

```powershell
npm test
```

## Data and privacy

MoneyWise stores account and transaction data in the current browser's local storage. There is no login, backend, or cross-device syncing. Each visitor using the live link gets separate browser data. Clearing browser storage removes local entries, so export a JSON backup to keep them.

Use fictional/sample information in demonstrations. Do not put passwords, API keys, real personal information, or private transaction backups in this public repository.

## Project files

- `index.html` — app pages and dialogs.
- `app.js` — rendering, validation, local storage, accounts, goals, and transactions.
- `ledger.js` — pure balance, filtering, sorting, and savings calculations.
- `app.py` — local static-file server.
- `*.css` — page layouts, responsive styles, themes, and bank artwork.
- `assets/moneywise-logo.png` — app logo.
- `tests/ledger.test.js` — JavaScript unit tests.
- `package.json` — test script.

## License

No license is specified. Ask the repository owner before reusing or redistributing the code.

