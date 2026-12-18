# X Cafe — public data endpoint

| file | what |
|---|---|
| `daily_summary.csv` | one row per trading day: `date,bills,revenue` (VND, voided bills excluded) |
| `summary.json` | everything the dashboard renders: KPIs, top items, hourly/weekday curves, monthly P&L |
| `SCHEMA.md` | column dictionary for the full table set |

Rebuilt automatically on every daily refresh. Per-bill detail
(`bills.csv`, `line_items.csv`, `payments.csv`) is **not** published here —
it stays local; see SCHEMA.md for its shape.
