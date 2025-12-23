# Project Info

**Project:** Marketplace Sales Data Analysis for 2023

**Goals:**

1. To understand how to optimize the product assortment
2. To develop recommendations for working with the customer base

**Data:** Data is available via API (we need to analyze period: 2023-01 — 2023-12).

**Tools:** Python, pandas, numpy, matplotlib, seaborn, plotly.

**Key results:** 

1. Product assortment
	- High-revenue unstable products (>30% of assortment) — analyze seasonality and stimulate off-season sales.
	- High-revenue stable products (15% of assortment) — continue expanding this group.
	- Stable low-revenue products (>10% of assortment) — ensure year-round availability and review pricing strategy.
2. Customer base
	- Customers who ordered once and did not return (almost 20%, >170 000 clients) — retain them by collecting feedback and conducting marketing activities.
	- Frequent high-revenue clients with last order 2–4 months ago (6.4%, >55 000 clients) — move them into the most valuable group (8.4%, >72 000 users) by encouraging purchases through current promotions.
	- Frequent recent customers with low revenue (6.1%, >52 000 clients) — increase their average order value by recommending related products from mid- and high-price segments.

*Detailed analysis and visualizations are available in the notebook.*

# Project Structure

- *project.ipynb* — the main Jupyter Notebook file with the full analysis, code and explanations
- *requirements.txt* – a list of required libraries used in the analysis


# How to open locally

1. Clone or download the repository.

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Open project.ipynb in Jupyter Notebook and run all cells.