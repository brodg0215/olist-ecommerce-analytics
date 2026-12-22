# Olist E-Commerce Sales, Customer Retention, and Delivery Performance Analysis

This project examines how merchandise sales change over time, how often customers return, and how delivery punctuality relates to review scores across the Brazilian Olist marketplace.

**Status** — The [data audit](notebooks/01_data_audit.ipynb) is complete. Data cleaning is next. PostgreSQL analysis and statistical testing are planned.

## What the audit established

- All 99,441 orders matched one customer record each. The 96,096 distinct underlying customer identifiers support analysis of repeat purchases across orders.
- Eight orders marked delivered lack actual delivery timestamps. Delivery timing metrics must exclude these orders.
- Among 96,478 delivered orders, 646 have no review and 525 have multiple reviews. The satisfaction analysis needs an explicit rule for selecting reviews.

## Reproduce the audit

1. Follow the [data setup instructions](data/README.md).
2. Create and activate a virtual environment in the project root.
3. Install the audit dependencies with `python -m pip install -r requirements.txt`.
4. Open `notebooks/01_data_audit.ipynb` in VS Code with the Jupyter extension, select the virtual environment as the kernel, and run all cells in order.
5. Check for eight CSV summaries in `outputs/tables/data_quality/`.

The submitted notebook reports Python 3.15.2, pandas 3.1.2 and NumPy 2.5.5. The dependency list is unpinned.
