# Supply Chain Delivery Performance Analysis

A data-driven analysis of late deliveries, profit risk, and predictive prevention across a global e-commerce platform.

**Author:** Ayushi Mishra
**Analysis Period:** 2015 – 2018
**Dataset Size:** 160,000+ global orders

---

## 📌 Overview

Actual shipping times frequently deviate from scheduled delivery windows, eroding customer trust, reducing order profitability, and preventing the company from making reliable delivery commitments at checkout.

This project quantifies that problem, isolates its root causes, and builds a machine learning model to flag high-risk orders **before they leave the warehouse**.

## 🚨 The Core Crisis

| Metric | Value |
|---|---|
| Total Orders | ~168,000 |
| Late Deliveries | ~94,000 |
| **Late Delivery %** | **54.71%** |
| On-Time Delivery % | 45.29% |
| Total Profit | $3.4M |
| **Profit at Risk** | **$2.1M** |
| 90th Percentile Delay | 3 Days |
| Average Order Profit | $22.00 |

Over half of all orders miss their delivery window — this is the default customer experience, not an exception.

## 🎯 Objectives

1. Quantify the financial impact of delivery delays on profitability.
2. Identify the operational bottlenecks (region, department, shipping mode) driving late deliveries.
3. Build a predictive model to flag at-risk orders at the point of purchase.
4. Deliver actionable, data-driven recommendations to improve on-time delivery rates.

## 🔍 Key Findings

- **Shipping Mode is the primary culprit** — First Class shipping has a **100% delay rate**; Standard Class sits at 39%.
- **The issue is systemic, not local** — all global regions cluster between 55%–59% delay rates (Central Africa highest at 58.7%).
- **No segment is spared** — Consumer, Corporate, and Home Office customers see nearly identical delay rates.
- **The margin paradox** — mean profit per order stays flat ($20–$23) regardless of delivery outcome, meaning delay costs aren't yet priced into margins — a hidden operational drain.
- **Seasonal spikes** in August, September, and December point to inadequate peak-capacity planning.
- **Weekend order backlogs** (Sunday/Monday) and **midday/evening order surges** correlate with the highest delay rates.
- **Payment friction matters** — orders stuck in "Payment Review" or "Pending Payment" status heavily correlate with downstream delivery delays.

## 🤖 Predictive Model

A **Random Forest Classifier** was trained on order-placement features available at checkout: Scheduled Days, Category, Customer Segment, Department, Region, Shipping Mode, Month, and Hour.

- **Class imbalance** handled via **SMOTE** (Synthetic Minority Over-sampling Technique) on the training set.
- **High-cardinality categoricals** handled via **Frequency Encoding**.

| Metric | Score |
|---|---|
| Accuracy | 74% |
| Precision | 78% |
| Recall | 75% |

The model correctly flags 3 out of 4 late orders before they occur, with a low false-positive rate.

## ✅ Strategic Recommendations

1. **Immediate Shipping Audit** — halt/overhaul First Class carrier contracts until the 100% failure rate is resolved; default high-risk orders to Standard Class in the interim.
2. **Automated Financial Escalation** — auto-alert on any order stuck in Payment Review/Pending Payment for over 2 hours.
3. **Seasonal Capacity Planning** — build a surge-capacity blueprint for staffing and carriers ahead of August, September, and December.
4. **Predictive Alert Deployment** — integrate the Random Forest model into checkout to flag high-risk orders in real time.
5. **Continuous Model Evolution** — retrain quarterly; incorporate carrier transit data, weather, and warehouse utilization to push recall above 80%.

## 📁 Project Contents

| File | Description |
|---|---|
| `Supply_Chain_Analysis.ipynb` | Full analysis notebook — data cleaning, EDA, bottleneck detection, and model training |
| `Supply_Chain_Delivery_Performance_Report.docx` | Formatted business report summarizing findings and recommendations |
| `README.md` | This file |

## 🛠️ Tech Stack

- **Python** — pandas, NumPy for data processing
- **scikit-learn** — Random Forest Classifier, model evaluation
- **imbalanced-learn** — SMOTE for class balancing
- **Matplotlib / Seaborn** — exploratory visualizations

## ▶️ How to Run

```bash
pip install pandas numpy scikit-learn imbalanced-learn matplotlib seaborn jupyter
jupyter notebook Supply_Chain_Analysis.ipynb
```

## 📊 Bottom Line

The data points to a **systemic, process-driven fulfillment gap** — not a catastrophic or isolated infrastructure failure. That makes it fixable: correcting First Class shipping, resolving front-end payment friction, and improving seasonal capacity planning — paired with the predictive model at checkout — can convert a meaningful share of the $2.1M in at-risk profit into protected, reliable revenue.