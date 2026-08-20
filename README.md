# Day 9 — Processed E-commerce Dataset

## Overview
This project builds a clean, merged, feature-enriched e-commerce dataset from three
source tables — **Orders**, **Customers**, and **Products** — using Pandas.

## Files
| File | Description |
|---|---|
| `Day9_Processed_Ecommerce_Dataset.ipynb` | Main Jupyter notebook with all processing steps |
| `Orders.csv` | Source orders data (order id, date, customer/product refs, quantity, price, sales, rating, payment method) |
| `Customers.csv` | Source customer master data (customer id, name) |
| `Products.csv` | Source product master data (product id, name, category, base price) |
| `Processed_Ecommerce_Dataset.csv` | Final processed/merged output dataset |

## What the notebook does
1. **Load** the three CSVs with `pandas.read_csv()`.
2. **Merge** `Orders` with `Customers` and `Products` using `merge()` on their respective ID columns.
3. **Concat** — splits the merged data by region and recombines with `pd.concat()`; also demonstrates appending a summary row via `concat()`.
4. **DateTime operations** — converts `Order_Date` to `datetime`, extracts year, month name, day, day-of-week, and a weekend flag.
5. **`apply()`-based feature engineering**:
   - `Discount_Amount` — rupee value of the discount
   - `Revenue_Tier` — Low / Medium / High based on `Total_Sales`
   - `Rating_Label` — Poor / Average / Good / Excellent based on `Rating`
   - Title-cased, cleaned `Customer_Name`
6. **Organizes** the result into a clean final column order.
7. **Exports** the final dataset to `Processed_Ecommerce_Dataset.csv`.

## How to run
```bash
pip install pandas numpy
jupyter notebook Day9_Processed_Ecommerce_Dataset.ipynb
```

## Author
Supratim — B.Tech CSE (AI-ML), Brainware University
