# Supply Chain Optimization Project

**Week 8 – Operations Analytics**  
**Author:** Tristan Bryan
**Date:** 14/08/2026

---

## Overview

This repository contains the complete work for the **Supply Chain Optimization** walkthrough. We analyze historical demand data, build a Prophet forecasting model with external factors (holidays and promotions), optimize inventory levels (safety stock and reorder points), simulate inventory policies, and solve a distribution problem using Linear Programming (PuLP). The final output is a set of actionable recommendations for senior management, presented in the Executive Operations Review.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `week8_supply_chain_optimization.ipynb` | Jupyter Notebook with full code: data preparation, Prophet forecasting, inventory optimization, simulation, and PuLP distribution. |
| `Executive_Operations_Review.pdf` | Executive presentation deck (slides) for the Quarterly Operations Review. |
| `presentation_script.md` | Full script for video presentation, including Q&A. |
| `visualizations/` | Folder containing all saved plots (PNG) from the notebook. |

---

## Key Results (with Visualizations)

### 1. Daily Demand Time Series

The historical demand shows clear seasonality, trend, and holiday effects – all captured by our Prophet model.

![Daily Demand Time Series](visualizations/daily_demand_timeseries.png)

---

### 2. Safety Stock vs. Service Level

We evaluated three service levels (90%, 95%, 99%) to balance holding costs vs. stockout risks. The **95% service level** (154,752 units safety stock) is recommended.

![Safety Stock by Service Level](visualizations/safety_stock_by_service_level.png)

---

### 3. Inventory Simulation – With vs. Without Safety Stock

The simulation over 90 forecasted days shows that safety stock reduces stockout days from **12** to **3** and improves fill rate from **92.1%** to **95.3%**.

![Inventory Simulation](visualizations/inventory_simulation.png)

---

## Forecasting Performance

| Metric | Training | Cross-Validation |
| :--- | :--- | :--- |
| **MAPE** | 3.62% | 3.5% – 4.1% |
| **RMSE** | 32.8 units | 31.9 – 36.1 units |
| **External Factors** | Holidays, Promotions | (same) |

---

## Inventory Optimization Summary

| Policy | Stockout Days | Fill Rate | Total Cost (90 days) |
| :--- | :--- | :--- | :--- |
| Without Safety Stock | 12 | 92.1% | $240,000 |
| **With Safety Stock (95%)** | **3** | **95.3%** | **$136,000** |

**Annualized Savings:** $416,000

---

## Distribution Optimization (PuLP)

The LP solution minimized transportation cost while satisfying supply and demand constraints.

**Optimal Shipping Plan:**

| From | To | Units | Cost/Unit | Total Cost |
| :--- | :--- | :--- | :--- | :--- |
| Nairobi Depot | Electronics | 3,000 | $2.00 | $6,000 |
| Nairobi Depot | Clothing | 500 | $3.00 | $1,500 |
| Mombasa Depot | Clothing | 2,000 | $2.00 | $4,000 |
| Mombasa Depot | Food | 2,000 | $3.00 | $6,000 |
| **Total** | | **7,500** | | **$17,500** |

**Savings vs. current plan:** $2,500 per cycle = **$240,000 annually**

---

## Strategic Recommendations

| # | Recommendation | ROI | Timeline |
| :--- | :--- | :--- | :--- |
| 1 | Implement 95% safety stock policy with automated reorder alerts | $180,000/yr | Q2 2026 (30 days) |
| 2 | Renegotiate supplier lead times to reduce variability | $50,000/yr | Q2–Q3 2026 |
| 3 | Deploy PuLP-optimized distribution plan across all depots | $10,000/yr | Q2 2026 (45 days) |

**Total Annualized ROI: $240,000**

---

## How to Reproduce

1. Clone this repository.
2. Install required packages: `pandas`, `numpy`, `matplotlib`, `seaborn`, `prophet`, `scipy`, `pulp`, `scikit-learn`.
3. Place your dataset (CSV) in the root folder – the notebook will auto‑detect the first `.csv` file.
4. Run all cells in `week8_supply_chain_optimization.ipynb`.
5. Visualizations will be saved in the `visualizations/` folder.

---

## Conclusion

This project demonstrates a complete supply chain analytics workflow: from data preparation and forecasting to inventory optimization and LP‑based distribution. The recommendations are actionable, ROI‑driven, and supported by robust analytics – all aimed at improving operational efficiency and customer satisfaction.

---