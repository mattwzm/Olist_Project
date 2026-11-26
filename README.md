# Delivery Performance and Customer Satisfaction Analysis

## Project Overview

This project investigates the relationship between delivery delays and customer satisfaction using the Olist Brazilian E-Commerce dataset.

The objective is to transform raw transactional data into a structured analytical dataset and identify actionable insights through statistical analysis and visualization.

## Dataset

Brazilian E-Commerce Public Dataset by Olist

Source: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The project uses two datasets:

- `olist_orders_dataset.csv` — 99,441 records
- `olist_order_reviews_dataset.csv` — 99,224 records

The final analytical dataset contains 95,824 orders.

## How to Run

1. Use Python 3.12 or later.
2. Install dependencies with `pip install -r requirements.txt`.
3. Download the dataset from the Kaggle link above.
4. Place the two required CSV files in `data/raw/`.
5. Open `notebooks/project.ipynb` and run all cells from the notebooks directory.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Jupyter Notebook

## Data Processing Workflow

1. **Data Ingestion** — Load raw CSV files.
2. **Data Quality Assessment** — Inspect data types, missing values, duplicate keys, and inconsistent records.
3. **Data Cleaning** — Handle missing delivery dates and aggregate multiple reviews associated with the same order.
4. **Data Transformation** — Convert timestamps into datetime objects and calculate delivery date differences.
5. **Data Integration** — Merge order and review datasets using order IDs.
6. **Feature Engineering** — Generate delivery status, delay categories, and review classification features.
7. **Data Analysis** — Calculate business metrics, perform correlation analysis, and conduct hypothesis testing.
8. **Data Visualization** — Visualize delivery performance and customer satisfaction patterns.

## Key Results

| Metric | On Time | Late |
|---|---:|---:|
| Order Count | 89,443 | 6,381 |
| Average Review Score | 4.29 | 2.27 |
| Positive Review Rate | ~83% | ~27% |
| Negative Review Rate | ~9% | ~62% |

**Statistical Analysis**

- Overall Spearman correlation: −0.176
- Late-order Spearman correlation: −0.402
- Welch's t-test: p < 0.001

## Business Implications

The results suggest that delivery reliability is strongly associated with customer satisfaction.

Potential business applications include automated delivery monitoring, early detection of at-risk orders, and improved delivery date estimation.

## Future Improvements

- Modularize the data processing workflow into reusable Python scripts.
- Implement automated data quality validation.
- Store processed data in a relational database.
- Develop a scheduled data processing pipeline.
- Incorporate additional variables to investigate potential confounding factors.

## Conclusion

This project demonstrates an end-to-end exploratory data processing and analysis workflow, from raw data inspection and transformation to statistical analysis and business recommendations.