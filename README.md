# PLP AI Week 2 Assignment: Mama Wanjiku's Duka Sales Analysis

This repository contains the cleaned sales dataset and analysis notebook for Mama Wanjiku's duka over one week of hand-recorded sales (`2026-03-01` to `2026-03-06`).

## Files in This Repository
- `week2_sales.ipynb` — Jupyter notebook with data inspection, cleaning, analysis, visualizations, and insights.
- `clean_sales.csv` — The cleaned dataset ready for reporting or further analysis.

## What Was Cleaned
- Stripped extra spaces and standardized capitalisation in `product` (`Sugar`, `Milk`, `Bread`, `Unga`).
- Dropped the row with a missing `product`.
- Removed `"KES "` from `price` and converted it to an integer.
- Filled the missing `quantity` with the median (`6`) and converted it to an integer.
- Removed 1 duplicate row (`Bread` on `2026-03-06`).
- Converted `date` to datetime format and added `total` (`price * quantity`) and `day` (day of the week).

## Key Results
- **Total Revenue:** KES 5,705 (11 clean transactions)
- **Top Revenue Product:** Unga (KES 1,890)
- **Most Units Sold:** Milk (28 units)
- **Payment Split:** M-Pesa (KES 3,635 / 63.7%) vs. Cash (KES 2,070 / 36.3%)

## 3 Insights for Mama Wanjiku
1. **Unga is her biggest money-maker despite low unit sales.** It generated **KES 1,890** (33.1% of total revenue) from just **9 units**, compared to **28 units** of Milk (**KES 1,680**). Prioritizing Unga stock protects her biggest revenue driver.
2. **M-Pesa drives most of her sales.** Customers paid **KES 3,635** (63.7%) via M-Pesa versus **KES 2,070** (36.3%) in Cash. Keeping her Till/payment details visible and her phone charged ensures digital sales keep flowing.
3. **Daily sales swing sharply mid-week.** Revenue peaked on **Thursday (KES 1,650)** and **Tuesday (KES 1,320)**, while **Wednesday dipped to KES 390**. Restocking perishables like Milk and Bread ahead of busier days and checking what caused Wednesday's drop can help steady her income.

## How to Run
1. Open `week2_sales.ipynb` in Jupyter Notebook, VS Code, or Google Colab.
2. Ensure `pandas`, `numpy`, `matplotlib`, and `seaborn` are installed.
3. Run all cells to reproduce the analysis, generate the 3 charts, and export `clean_sales.csv`.
