# Family Budget Tracker

A household debt snowball tracker and forecasting dashboard. Track payoff progress, adjust monthly surplus, and visualize your path to debt-free.

## Features

- **Debt snowball schedule** — Rolling payoff calendar based on smallest-balance-first strategy
- **Interactive surplus slider** — See how changing your monthly budget affects completion date
- **Progress tracking** — Click calendar rows to mark milestones as paid
- **Live KPIs** — Remaining debt, total paid off, estimated completion, and progress percentage
- **Account breakdown** — Visual list of active accounts with balance bars

## Getting Started

Open `index.html` in any modern browser. No build step or dependencies required — Tailwind CSS and Font Awesome load from CDN.

```bash
open index.html
```

Or serve locally:

```bash
python3 -m http.server 8000
# Visit http://localhost:8000
```

## Customizing Data

Edit the `ACCOUNTS` array and constants at the top of the `<script>` block in `index.html`:

- `ACCOUNTS` — Active debt accounts (name and balance)
- `COMPLETED_TOTAL` — Already paid off amount
- `STARTING_PRE_PAYMENT_DEBT` — Original total debt baseline

## License

Private household use.
