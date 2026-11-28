# Customer Segmentation for Online Retail

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-clustering-orange)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

Customer segmentation for an online retailer using **RFM analysis** (Recency, Frequency, Monetary) and **K-Means**, validated against **Gaussian Mixture** and **Mean Shift** clustering.

The notebook is fully documented: every step has a markdown explanation of what it does and why.

![Customer segments in RFM space](images/segments_3d.png)

---

## Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Results](#results)
- [Customer Segments](#customer-segments)
- [Business Insights](#business-insights)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)

---

## Overview

The raw data has one row per invoice line, so clustering it directly would segment *transactions*, not *customers*. This project aggregates the data to **one row per customer** and clusters them on three behavioural features:

| Feature | Meaning | Better when |
|---|---|---|
| **Recency** | Days since the customer's last purchase | Lower |
| **Frequency** | Number of distinct invoices | Higher |
| **Monetary** | Total amount spent | Higher |

Identifier columns (`InvoiceNo`, `StockCode`, `CustomerID`, `Description`) are **not** label-encoded or used as features. They carry no numeric meaning, and distance-based algorithms would treat arbitrary integer codes as if they did.

## Dataset

[Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail): a transactional dataset containing all transactions between 01/12/2010 and 09/12/2011 for a UK-based, registered, non-store online retailer. The company mainly sells unique all-occasion gifts, and many of its customers are wholesalers.

| Column | Description |
|---|---|
| `InvoiceNo` | Invoice number (prefix `C` = cancellation) |
| `StockCode` | Product code |
| `Description` | Product name |
| `Quantity` | Units per transaction |
| `InvoiceDate` | Date and time of the transaction |
| `UnitPrice` | Price per unit |
| `CustomerID` | Customer identifier |
| `Country` | Customer country |

After cleaning, the analysis covers **4,338 customers** and about **8.9M** in revenue.

## Methodology

1. **Data cleaning**: drop rows without `CustomerID`, cancelled invoices, non-positive `Quantity`/`UnitPrice`, and duplicates; create `TotalPrice = Quantity × UnitPrice`.
2. **RFM feature engineering**: aggregate to one row per customer.
3. **Exploratory analysis**: distributions, skewness, outliers, correlations.
4. **Transformation**: `log1p` to reduce skewness, then `StandardScaler`.
5. **Choosing k**: Elbow (WCSS), Silhouette, Calinski-Harabasz and Davies-Bouldin for k = 2 to 10.
6. **K-Means** with k = 4.
7. **Cluster profiling**: average R/F/M, customer share and revenue share per cluster, then business naming.
8. **Validation**: comparison with Gaussian Mixture (components chosen by BIC) and Mean Shift (bandwidth estimated with `estimate_bandwidth`), using the Adjusted Rand Index to measure agreement with K-Means.

Cluster labels are stored separately and never added back into the feature matrix, so there is no label leakage.

## Results

| Method | Clusters | Silhouette | Calinski-Harabasz | Davies-Bouldin | ARI vs K-Means |
|---|---|---|---|---|---|
| **K-Means** | 4 | **0.335** | **3328.5** | **1.016** | 1.000 |
| Gaussian Mixture | 4 | 0.176 | 2170.5 | 1.708 | 0.429 |
| Mean Shift | 5 | 0.245 | 645.6 | 1.042 | 0.101 |

*Silhouette and Calinski-Harabasz: higher is better. Davies-Bouldin: lower is better.*

| Cluster ID | Segment |
|---|---|
| 0 | Low Value |
| 1 | Champions |
| 2 | New Customer |
| 3 | Regular (Slipping) |

![Customer segments](images/segments_3d.png)

**Reading the results**

- K-Means scores best on all three internal metrics, so it is used as the final model.
- Gaussian Mixture finds the same number of groups but only partially agrees with K-Means (ARI 0.43).
- Mean Shift finds 5 clusters and a different structure (ARI 0.10).
- Internal metrics naturally favour K-Means, which directly optimises compact clusters. The final choice therefore also rests on how interpretable the segments are for the business.

## Customer Segments

| Segment | Customers | Recency (days) | Frequency | Avg. Monetary | % Customers | % Revenue |
|---|---|---|---|---|---|---|
| **Champions** | 717 | 11.9 | 13.7 | 8,033 | 16.5% | **64.8%** |
| **Regular (Slipping)** | 1,171 | 68.2 | 4.1 | 1,813 | 27.0% | 23.9% |
| **New** | 863 | 19.9 | 2.0 | 518 | 19.9% | 5.0% |
| **Low value / Lost** | 1,587 | 186.5 | 1.3 | 352 | 36.6% | 6.3% |

![Cluster averages relative to the overall average](images/segment_heatmap.png)

## Business Insights

- **Champions** are 16.5% of customers but generate **64.8%** of revenue. They are recent, frequent and high-spending: protect them with loyalty rewards and priority service.
- **Regular (Slipping)** customers contribute almost a quarter of revenue (23.9%), but their recency (about 2 months) shows they are starting to drift away. They already have a purchasing habit, so re-engaging them is cheaper and more likely to succeed than winning new customers. They should be the **first retention priority**.
- **New** customers bought recently (about 20 days ago) but only about twice, and spend little. This is the moment where habits form, so they deserve **targeted offers** that encourage a second and third purchase before they lose interest.
- **Low value / Lost** customers are over a third of the base but only 6.3% of revenue, and have not bought in about 6 months. A low-cost win-back campaign is enough.

### Recommended Actions

| Priority | Segment | Goal | Suggested actions |
|---|---|---|---|
| 1 | **Regular (Slipping)** | Stop them from drifting away | Personalised "we miss you" reminders, offers on products they already bought, loyalty points or rewards for their next order, time-limited discounts |
| 2 | **New** | Turn first purchases into a habit | Welcome and second-purchase offers, product bundles, follow-up messages in the first weeks, free shipping above a small threshold |
| 3 | **Champions** | Keep them and grow their value | Early access to new products, VIP service, referral rewards |
| 4 | **Low value / Lost** | Recover cheaply | Low-cost win-back emails, no heavy discounts |

**Why these two first?** Regular and New customers sit in the middle of the lifecycle: they are active enough to respond, but not yet loyal. Moving a **New** customer towards **Regular**, and keeping a **Regular** customer from sliding towards **Lost**, is where marketing effort has the most room to change revenue.

**How to measure success:** repeat-purchase rate for New customers, change in recency for Regular customers, and the share of customers who move up a segment after each campaign (ideally tested against a control group).

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/customer-segmentation-online-retail.git
cd customer-segmentation-online-retail
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Data

The dataset is already included in the repository as `Online Retail.csv`. The original source is linked in the [Dataset](#dataset) section.

### 4. Run the notebook

```bash
jupyter notebook customer-segmentation-rfm.ipynb
```

Check that the path in the loading cell points to `Online Retail.csv`, then run all cells.

If you get a `UnicodeDecodeError` while reading the CSV, add `encoding='ISO-8859-1'` to `pd.read_csv`.

The final table is exported to `customer_segments.csv` (one row per customer with RFM values, cluster and segment name).

## Project Structure

```
customer-segmentation-online-retail/
├── customer-segmentation-rfm.ipynb   # full analysis with explanations
├── Online Retail.csv                 # dataset
├── customer_segments.csv             # output: customers with their segments
├── requirements.txt                  # Python dependencies
├── images/                           # figures used in this README
│   ├── segments_3d.png
└── README.md
```

## Tech Stack

- **Python**: pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **Machine learning**: scikit-learn (K-Means, Gaussian Mixture, Mean Shift, PCA)
