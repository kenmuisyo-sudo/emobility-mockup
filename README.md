# Bekye E-Mobility Management System — UI Mockup

Interactive React + Vite mockup based on `EMobility_System_Writeup.md` and `logs.txt`.

## Run locally

```bash
cd emobility-mockup
npm install
npm run dev
```

Open the URL shown in the terminal (usually http://localhost:5173).

## What's included

### Module 1 — Battery Swapping
- **New Swap**: 5-field transaction form with barcode scan simulation, live KES calculation (550 base, 60/40 split per logs)
- **Swap Ledger**: Full audit table matching log columns
- **Station Reports**: Daily/weekly/monthly aggregates, multi-station director view, electricity deduction
- **Payouts**: Weekly/fortnightly dealer payout mock

### Module 2 — Unit Sales
- Sales pipeline (inquiry → post-delivery)
- Cash sales (M-Pesa, bank, partial payments)
- Credit partners & workflow statuses
- NTSA reconciliation

### Module 3 — Service & Parts
- Warranty tracking & sample claims
- Internal / external spare parts
- Job cards
- Inventory with low-stock alerts

### Administration
- RBAC levels 1–6 (switch role in top bar)
- System settings (pricing, security, backups, mobile)

## Build for production preview

```bash
npm run build
npm run preview
```

© 2026 Bekye Investments Ltd. — Mockup only, no backend.
