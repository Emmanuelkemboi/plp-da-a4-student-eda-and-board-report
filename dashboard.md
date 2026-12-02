# Duka Electronics — Live Looker Studio Dashboard

- **Public Dashboard Link:** [View Duka Electronics H1 2026 Looker Studio Dashboard](https://lookerstudio.google.com/reporting/REPLACE-WITH-YOUR-PUBLIC-REPORT-ID)

> **Setup Note:** Upload `duka_sales.csv` to [Looker Studio](https://lookerstudio.google.com), create a calculated field `Revenue = quantity * unit_price`, add scorecards, a monthly time-series trend, branch/product breakdowns, and Branch + Product filter controls, set sharing to **Anyone with the link can view**, paste your public link above, and save two screenshots into `figures/dashboard_overview.png` and `figures/dashboard_filtered.png`.

## Dashboard Components Included
- **Executive Scorecards:** H1 Total Revenue (`KES 71.79M`), Total Orders (`1,000`), Total Units Sold (`3,012`), and Average Order Value (`KES 71,793`).
- **H1 Monthly Trend:** Monthly line chart tracking revenue from January to June 2026 (`Apr` peak at `KES 13.52M`, `Jun` at `KES 10.90M`).
- **Product & Branch Breakdowns:** Horizontal bar charts comparing revenue and order counts across products (`Laptop`, `Tablet`, `Phone`, `Headphones`, `Charger`) and branches (`Nairobi`, `Mombasa`, `Nakuru`, `Kisumu`, `Eldoret`).
- **Interactive Filter Controls:** Date range selector plus drop-down filter controls for **Branch**, **Product**, and **Channel**.

## Dashboard Screenshots

### 1. Executive Overview (Scorecards, Monthly Trend & Breakdowns)
![Looker Studio Dashboard Overview](figures/dashboard_overview.png)

### 2. Interactive Filter Controls Applied
![Looker Studio Dashboard Filtered View](figures/dashboard_filtered.png)
