# Big Data Supply Chain Analytics Project (Databricks + PySpark)

This repository contains a Databricks Notebook project using **Apache Spark (PySpark)** to perform end-to-end big data analytics on a supply chain dataset. The project covers **data collection, data preprocessing, exploratory data analysis (EDA), visualisation**, and documented findings.

## Project Objectives
- Use Databricks + PySpark to process a large CSV dataset efficiently
- Clean and prepare the raw data (data types, missing values, outliers, transformations)
- Perform EDA using descriptive statistics, correlation, and visualisations
- Summarise interesting findings based on the dataset

## Dataset
This project used the **DataCo Smart Supply Chain** dataset from Kaggle:

https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis

> Note: The raw dataset CSV is not included in this repository due to size/licensing.  
> Please download it from Kaggle and upload it into Databricks (DBFS / FileStore) before running the notebook.

## How to Run (Databricks)
1. Upload the dataset CSV into Databricks (DBFS/FileStore).
2. Import the notebook (`dataco_supply_chain_analytics.ipynb`) into your Databricks workspace.
3. Update the dataset path in the notebook cell (if needed).
4. Run all cells.

---

# Project Showcase (HTML)

The full project (Databricks Notebook export) is provided as an HTML file:

- `supply_chain_analytics.html`

**Important limitation:** GitHub README cannot natively display a full interactive HTML notebook inside the README itself (scripts/iframes are blocked).  
So the HTML cannot be embedded directly “in place” inside this README, but you can still view it using one of the methods below.

## Recommended: View the HTML via GitHub Pages
1. Create a folder named `docs/` and move the HTML file into it:
   - `docs/supply_chain_analytics.html`
2. Go to **Settings → Pages**
3. Under **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: `main`
   - Folder: `/docs`
4. Your HTML will be available at:
   `https://<your-username>.github.io/<repo-name>/supply_chain_analytics.html`

## Alternative: View locally
- Download `supply_chain_analytics.html`
- Open it in your browser

---

## Files
- `supply_chain_analytics.html` — Full project showcase (HTML export)
- `dataco_supply_chain_analytics.ipynb` — Jupyter Notebook source
