# Student Performance EDA and Duka Electronics Board Visual Report

## Overview
This repository delivers two applied data analytics engagements:
1. **Engagement 1 — County Education Office EDA (`student_eda.ipynb`):** Analyzes 1,200 student records (`seed=55`) across six Kenyan counties to identify `At Risk` learners (`average_score < 60`), quantify school-type and regional gaps, and provide evidence-based targeting recommendations for a county learner-support programme.
2. **Engagement 2 — Duka Electronics H1 2026 Board Report (`board_report.ipynb` & `dashboard.md`):** Translates H1 2026 retail sales data (`seed=2026`, 1,000 orders) into a mobile-first one-page visual brief (`reports/duka_board_report.png`) and an interactive Looker Studio dashboard.

## How to Run
```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Generate datasets (student_performance.csv and duka_sales.csv)
python generate_data.py

# 3. Open and run student_eda.ipynb and board_report.ipynb from top to bottom
```

## Five Key EDA Insights (Engagement 1)
1. **At Risk Concentration:** Out of 1,200 students, **8.2% (99 learners)** fall in the `At Risk` band (`< 60`), and **94.9% of those `At Risk` learners (94 students) attend Public schools**.
2. **Primary Predictors:** `study_hours` (`r = 0.704`) and `attendance_rate` (`r = 0.359`) show the strongest positive associations with `average_score`, whereas gender shows virtually no difference (`0.19 pts`).
3. **County Patterns:** **Nairobi (`9.2%`)** has the highest share of `At Risk` learners, followed closely by Mombasa (`9.0%`) and Nyeri (`8.9%`), while Turkana has the lowest overall mean score (`70.97`).
4. **Persistent School-Type Gap:** Private school learners outperform Public school learners by **5.55 points** overall (`76.01` vs. `70.46`), and pivot tables confirm this gap persists across every attendance band and every `study_hours` quartile.
5. **Study-Hour Trend:** Linear regression (`np.polyfit`) estimates a slope of **+2.12 points per weekly study hour** (`R² = 0.495`), showing a strong positive association alongside `50.5%` unexplained variance.

## Duka Electronics H1 2026 One-Page Board Report
![Duka Electronics H1 2026 Board Report](reports/duka_board_report.png)

## Board Summary
In the first half of 2026, Duka Electronics generated KES 71.79 million across 1,000 orders and 3,012 units sold, averaging KES 71,793 per basket. Revenue peaked in April at KES 13.52 million before softening 19 percent to KES 10.90 million in June. Sales are heavily concentrated in high-ticket devices: Laptops and Tablets deliver 85 percent of total revenue (KES 60.88 million), whereas Chargers and Headphones account for 37 percent of order volume but under 3 percent of sales because customers buy them standalone. Regionally, Nairobi leads at KES 26.11 million (36 percent), while Eldoret posts the highest average basket (KES 75,591) despite low foot traffic. For the second half of 2026, the board should introduce checkout accessory bundles on every Laptop and Tablet purchase, expand targeted marketing in Eldoret and Kisumu, and accelerate phone-order conversions ahead of peak fourth-quarter demand.
