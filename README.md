# Fit.ly Customer Churn Analysis

**What is driving customers away from a subscription fitness app, and what can the business do about it?**

This project is the practical case study I completed for the **DataCamp Data Analyst Professional Certification**. I cleaned and combined three messy data sources, analysed churn across engagement, support and plan type, defined a KPI for the business to monitor, and presented recommendations to a non-technical leadership audience.

> **Key insight:** customers didn't leave because they had a problem. They left because they **waited too long for it to be fixed**. 88% of customers who waited more than 12 hours for a support ticket churned, compared with 4% of everyone else.

---

## Business problem

Fit.ly is a subscription-based fitness app. Churn had been rising for two quarters while customer acquisition costs were increasing. Leadership asked for:

1. A clear picture of **what is driving churn**, looking at engagement, support activity and plan type.
2. A **metric** the business can monitor going forward.
3. **Practical recommendations** for the next quarter.

## Data

Three CSV files, each built independently by a different team (fictional data provided by DataCamp for the exam):

| File | Rows | Content |
|---|---|---|
| `da_fitly_account_info.csv` | 400 | Customer ID, email, state, plan, price and churn flag |
| `da_fitly_customer_support.csv` | 918 | Support tickets: time, channel, topic, resolution time, state and comments |
| `da_fitly_user_activity.csv` | 445 | App events: read article, watch video, track workout, share workout |

## Data validation and cleaning

Every column was checked against a validation rule: missing values, data types, valid ranges, duplicates and IDs matching across tables. **Problems were fixed rather than deleted.**

| Issue found | How it was fixed |
|---|---|
| `customer_id` format (`C10000`) didn't match `user_id` (`10000`) in the other tables | Removed the prefix and converted to integer so the tables can be joined |
| `churn_status` column had a different name and blanks for active customers | Renamed to `churn` and filled blanks with `N` (only cancelled subscriptions are flagged) |
| Support `state` contained `0`/`1` instead of US states | Filled with each customer's billing state from the account table |
| Ticket times recorded in Pacific time | Standardised to UTC to match the activity log |
| 39 tickets with a missing channel (`-`) | Relabelled as `unknown`; the tickets were kept |
| Free-text `comments` contained GDPR "right to be forgotten" requests | Converted into a `gdpr_request` flag |

**Compliance decision:** 43 customers requested deletion of their data, so they were excluded from all three tables before the analysis. Final dataset: **357 customers, 781 tickets and 401 app events**.

## Key findings

### 1. Slow support resolution is the strongest driver of churn

Customers whose tickets were always resolved within 12 hours churned at 0–4%. Customers who waited more than 12 hours, even once, churned at **88%**, and every customer who waited more than 24 hours churned. The number, topic and channel of tickets made much less difference.

![Churn rate by longest ticket resolution time](images/03_churn_by_resolution_time.png)

### 2. Engagement protects against churn

38% of customers had no app activity, and 52% of them churned. Only **1%** of customers who tracked a workout churned, compared with 36% of those who never did.

![Churn rate by app activity and feature use](images/04_churn_by_engagement.png)

### 3. Plan type matters less than support and engagement

Free users churn the most (38%) and Pro users the least (19%). But on every plan, customers who waited more than 12 hours churned at 78–97%, while those who didn't churned at 0–7%.

![Churn rate by plan and support experience](images/05_churn_by_plan_and_support.png)

### 4. The drivers compound

| | Never waited >12 h | Waited >12 h |
|---|---|---|
| **Active in app** | 2% churn | 71% churn |
| **No app activity** | 11% churn | **97% churn** |

*Note: these are correlations, not proven causation, but the effect is large and consistent across every plan.*

## Metric to monitor

**Primary KPI: % of support tickets resolved within 12 hours.**

Churn is a lagging indicator: by the time it shows up, the customer is gone. This KPI is a leading indicator that the support team controls directly, and 12 hours is exactly where churn jumps in the data.

- **Baseline:** 74.1% (579 of 781 tickets)
- **Target:** 95% or more, reviewed weekly, with an alert below 90%

![KPI baseline by month](images/06_kpi_baseline_by_month.png)

## Recommendations

1. **Commit to resolving 95% of tickets within 12 hours**, with extra capacity at peak times and escalation for any ticket still open after 8 hours.
2. **Rescue customers after a slow ticket** with a personal follow-up and a retention offer.
3. **Build a first-week workout-tracking habit** through onboarding and nudges, and re-engage customers inactive for 30 days.
4. **Engage and upgrade Free users** with the same nudges plus a Pro trial, the lowest-churn plan.

## Repository structure

```
fitly-churn-analysis/
├── fitly_churn_analysis.ipynb     # Full analysis: validation, cleaning, EDA, KPI
├── data/                          # The three raw CSV files
├── images/                        # Charts used in the report and this README
├── presentation/                  # Slides for leadership (PDF and PowerPoint)
└── requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook fitly_churn_analysis.ipynb
```

## Tools

Python · pandas · NumPy · Matplotlib · seaborn · Jupyter

## Author

**Eduardo Zarate** — Mechatronics Engineer transitioning into data analysis, with a background in industrial instrumentation.
