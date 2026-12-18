# P2P Lending Portfolio & Collection Risk Dashboard

Interactive data analytics portfolio dashboard showcasing lending portfolio health, delinquency/DPD distribution, acquisition channel risk, and collection vendor recovery performance.

🔗 **Live Dashboard:** [https://marioprabawa.github.io](https://marioprabawa.github.io)

## Dataset Overview
- **Rows / Period:** 10,000 synthetic loan transactions (Jan 2025 – Nov 2026)
- **Total Principal:** Rp 112.67B
- **Key Features:** Disbursement seasonality, risk grade (A–E), DPD buckets, acquisition channel risk, and collection vendor recovery rates.
- **Data Cleaning Note:** Intentionally includes ~1% missing `credit_score` values (`NaN`) to demonstrate data validation handling prior to visualization.

## Tech Stack
- **Data Generation & Analysis:** Python (`pandas`, `numpy`)
- **Frontend & Visualization:** HTML5, Tailwind CSS, Chart.js
- **Hosting:** GitHub Pages
