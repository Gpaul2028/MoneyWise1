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
   ## My Bank Page(1st stage):
      <img width="502" height="501" alt="image" src="https://github.com/user-attachments/assets/6c47c7d0-e3ca-48dc-9459-c5a025c12bef" />
   ## My Bank Page(2nd stage):
      <img width="485" height="494" alt="image" src="https://github.com/user-attachments/assets/5aee2a27-4d75-4297-8229-28597461d968" />
   ## My Bank Page(3rd Stage):
      <img width="479" height="494" alt="image" src="https://github.com/user-attachments/assets/f3f999ce-0817-4bc7-bb3f-5d7bd29f166b" />
   ## My Bank Page (4th Stage):
      <img width="488" height="490" alt="image" src="https://github.com/user-attachments/assets/55cff3f3-da23-4b7c-9514-a4dc22acfbd5" />
   ## My Bank Page (5th Stage):
      <img width="488" height="493" alt="image" src="https://github.com/user-attachments/assets/3ad794f5-c3ff-45b9-860a-a82fc0145cd6" />
   ## My Bank Page (Completion Button):
      <img width="478" height="492" alt="image" src="https://github.com/user-attachments/assets/03b0055f-1040-40f5-8616-341b5600d6aa" />
   ## Manage Money (Adding Money) Page:
      <img width="470" height="480" alt="image" src="https://github.com/user-attachments/assets/c17a5f61-2f01-4988-a2be-8050ce12d50c" />
   ## Manage Money (Spending Money Page):
      <img width="485" height="492" alt="image" src="https://github.com/user-attachments/assets/a23de576-45f4-4030-a6c3-e8cf195f53b0" />
   ## Manage Money (Managing Accounts):
      <img width="487" height="482" alt="image" src="https://github.com/user-attachments/assets/6f57a680-786b-4eab-93a0-401765dc53c0" />
   ## Activity Page:
      <img width="499" height="486" alt="image" src="https://github.com/user-attachments/assets/c6f1e8ae-ea27-41aa-a916-7cd0990b4168" />
   ## Budget Page:
      <img width="486" height="498" alt="image" src="https://github.com/user-attachments/assets/65a89e50-0eb2-4694-9b97-e6e66ec23acb" />
   ## Insights Page:
      <img width="492" height="388" alt="image" src="https://github.com/user-attachments/assets/1069cc32-340e-4309-a79a-985e141fdbaf" />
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

