# Online Retail Sales: Data Quality, EDA and Interactive Dashboard

Coursework submission for **Data Visualisation and Communication**.

This project analyses the *Online Retail* dataset, which holds about 541,000 transactions from a UK-based online gift wholesaler (1 December 2010 to 9 December 2011). It cleans the data, explores sales across time, products, countries and customers, and provides an interactive dashboard so that managers can explore the results themselves.

---

## Files

| File | Description |
|---|---|
| `Online_Retail_Analysis.ipynb` | Main Jupyter notebook: data-quality assessment, cleaning, EDA, interactive dashboard and conclusions. Submitted with all outputs already shown. |
| `Online_Retail_Analysis.html` | Static HTML export of the notebook, for reading without Jupyter. The dashboard widgets do not respond in this copy, but static snapshots of the dashboard are included. |
| `Online_Retail_1.xlsx` | Input dataset (one sheet, 541,909 rows, 8 columns). It is **not changed** by the notebook. |
| `online_retail_raw.pkl` | Cache file created automatically on the first run, so later runs load in seconds. It can be deleted safely. |
| `README.md` | This file. |

## Requirements

- Python 3.9 or later
- Jupyter Notebook, JupyterLab or VS Code with the Jupyter extension
- Python packages:

```bash
pip install pandas numpy openpyxl matplotlib seaborn plotly ipywidgets
```

| Package | Used for |
|---|---|
| pandas, numpy | Loading, cleaning and aggregating the data |
| openpyxl | Reading the Excel file |
| matplotlib, seaborn | Static charts in the EDA section |
| plotly | Interactive charts and the world map in the dashboard |
| ipywidgets | Dashboard controls (sliders, country list, reset button) |

## How to run

1. Put `Online_Retail_Analysis.ipynb` and `Online_Retail.xlsx` in the **same folder**.
2. Open the notebook in Jupyter (`jupyter notebook` or `jupyter lab`) or in VS Code.
3. Choose **Run All** (*Kernel → Restart & Run All* in Jupyter).
4. Scroll to **Section 5** to use the dashboard.

> If the data file has a different name or location, change `DATA_PATH` in the first cell of Section 1.1.

## Notebook structure

| Section | Content |
|---|---|
| Executive summary | Main findings in five bullet points |
| 1. Setup | Libraries, chart style, data loading |
| 2. Data quality assessment | Structure and data types, missing values, duplicates, cancellations, invalid quantities and prices, non-product codes, outliers, data limitations |
| 3. Data cleaning and preparation | Eight cleaning rules with business justification, a cleaning log, derived variables, automatic validation checks |
| 4. Exploratory data analysis | Descriptive statistics and 11 static charts (line, heatmap, bar, Pareto curve, histogram, box plot, scatter), each with the reason for the chart choice and an interpretation |
| 5. Interactive dashboard | Purpose, layout and design choices, the live dashboard, and two static snapshots |
| 6. Conclusions | Conclusions, recommendations, limitations and references |

## Cleaning summary

| Step | Rule | Rows removed |
|---|---|---|
| 1 | Convert data types (CustomerID to text, InvoiceDate to datetime) and tidy text | 0 |
| 2 | Remove exact duplicate rows | 5,268 |
| 3 | Separate cancellations ("C" invoices) and bad-debt adjustments ("A" invoices) | 9,254 |
| 4 | Remove lines with quantity ≤ 0 or price ≤ 0 | 2,510 |
| 5 | Remove non-product codes (postage, fees, manual adjustments, samples, vouchers) | 2,373 |
| 6 | Remove purchases later cancelled in full (matched on customer, product and quantity) | 2,805 |
| 7 | Keep orders with no customer ID, labelled "Guest" | 0 |
| 8 | Keep remaining large orders (genuine wholesale purchases) | 0 |

**Result:** 519,699 clean sales lines (95.9% of the raw rows), 19,648 orders, £9.82m revenue.

**Derived variables:** `LineTotal`, `OrderValue`, `YearMonth`, `Date`, `DayOfWeek`, `Hour`, `Market` (UK / International), `Product` (one clean name per stock code), `CustomerType` (Registered / Guest).

## Using the dashboard

| Control | What it does |
|---|---|
| **Date range** | Selects the months to include |
| **Market / country** | "All countries", "United Kingdom only", "International only", or any mix of individual countries (hold Ctrl/Cmd to select several) |
| **Min order value £** | Keeps only orders (whole invoices) worth at least this amount |
| **Products to show** | Number of products in the top-products chart (5–20) |
| **Reset filters** | Returns every control to its default |

The dashboard shows KPI cards (revenue, orders, average order value, registered customers, units), a monthly trend chart, top products, top countries, an order-value histogram and a world map. Hover over any chart for exact values, drag to zoom, and double-click to reset the zoom.

## Notes and limitations

- **Interactivity:** the dashboard is interactive only inside a running Jupyter kernel.
- **World map:** the map needs an internet connection to load the country shapes.
- **December 2011:** this month covers only 1–9 December.
- **Revenue only:** there is no cost or margin data, so all results are based on revenue.
- **Guest orders:** orders without a customer ID (about 15% of revenue) are excluded from customer-level analysis.

## Data source

Chen, D. (2015) *Online Retail* [Dataset]. UCI Machine Learning Repository. Available at: https://doi.org/10.24432/C5BW33
