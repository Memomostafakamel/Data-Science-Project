# E-commerce sales and exchange rates

**Research question:** How do exchange rate fluctuations (GBP against USD and EUR) and regional differences affect order size and international revenue for a UK online retailer?

CS414 Introduction to Data Science · Faculty of Computers & Information, Tanta University · December 2026
**Team IS4-T005:** Abdelraouf, Nada Mofreh, Hagar Mahmoud, Mariam Mostafa, Ziad, Lojain, Nada Saleh

> Lines marked **TODO** need the real value from your notebook or folder. Replace them, then delete this note.

---

## 1. Data sources and licences

| # | Source | What we use | Size | Access | Licence |
|---|--------|-------------|------|--------|---------|
| A | UCI **Online Retail** (CSV) | Invoice, product, quantity, price, customer, country | 541,909 rows × 8 columns | https://archive.ics.uci.edu/dataset/352/online+retail (TODO: confirm link) | CC BY 4.0 |
| B | **Frankfurter** API (exchange rates, based on European Central Bank rates) | Daily GBP to USD and GBP to EUR | 374 calendar days | https://frankfurter.dev (TODO: paste the exact endpoint used in the notebook) | TODO: check the terms on the Frankfurter site and write them here |
| C | **World Bank** API (country list, JSON) | Region and income level per country | one response, all countries | https://api.worldbank.org/v2/country?format=json (TODO: confirm the exact URL used) | TODO: confirm (World Bank open data is normally CC BY 4.0) |

Retail data period: 1 Dec 2010 to 9 Dec 2011 (53 weeks). The shop prices everything in GBP.

API calls are made **per date range, never per row**, and every response is saved under `data/raw/`, so the notebook re-runs without calling the APIs again.

## 2. How the sources are merged

1. **Date key:** `InvoiceDate` is parsed and each row is joined to the exchange rate of its own day. Weekends and holidays get the last trading day's rate (forward-fill) and are flagged.
2. **Country key:** names are harmonised (EIRE → Ireland, RSA → South Africa, USA → United States) before joining the World Bank table.
3. **Safety checks:** left joins are validated as many-to-one and the row count is asserted unchanged.

Result of the merge: 541,909 rows × 16 columns.

## 3. Pipeline (one notebook, six steps)

| Step | What happens | Output |
|------|--------------|--------|
| 1. Integrate | Load the CSV and both APIs, harmonise keys, merge | merged file |
| 2. Clean | Audit, types, text, duplicates, regex, outliers | cleaned file and audit tables |
| 3. Missing values | Visualise, test deletion, compare imputers, flag | file with no missing values |
| 4. Explore | Products, time, countries, customers | descriptive summaries |
| 5. Test | Correlations and hypothesis tests | results table |
| 6. Visualise and assess | Six charts, then ethics review | figures folder |

Each step saves a file that the next step reads. All random operations use **seed 42**.

## 4. Main results (details in the report)

| Question | Test | Result |
|----------|------|--------|
| Weekly USD rate and invoice count | Spearman | rho = −0.26, p = 0.069, not significant |
| Weekly EUR rate and invoice count | Spearman | rho = 0.02, p = 0.90, not significant |
| Invoice value across 6 regions | Kruskal-Wallis | H = 10.36, p = 0.066, not significant |
| UK vs international invoice value | Mann-Whitney U | p < 0.001, effect size 0.22: significant, weak (median $623 vs $475) |

## 5. How to run

**Requirements:** Python 3 (TODO: version, for example 3.11) and the packages in `requirements.txt`.

```bash
# 1. unzip the project folder, then from inside it:
python -m venv .venv
# Windows: .venv\Scripts\activate      macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt

# 2. open the notebook
jupyter notebook notebook.ipynb        # TODO: use the real notebook file name
```

Then choose **Kernel → Restart Kernel and Run All Cells**. Every cell runs top to bottom with relative paths only. The raw data and the saved API responses are already in `data/raw/`, so no internet connection or API key is needed. (TODO: if any API needs a key, say here which environment variable to set.)

**Google Colab:** upload the `data/` folder into the session (do not mount Google Drive), then Runtime → Restart session and run all.

## 6. Project folder

```
project-name/
  README.md           this file
  requirements.txt    package versions
  notebook.ipynb      the analysis (TODO: real name)
  report.pdf          the final report
  data/raw/           the data exactly as fetched, never edited
  data/processed/     what the pipeline produces
  figures/            the six charts (TODO: confirm the folder name)
```

## 7. Cleaning decisions in one place

- Duplicates removed: 5,268 exact duplicates (541,909 → 536,641 rows).
- Outliers are **flagged and capped, not deleted** (IQR rule; upper limits: Quantity 26 units, UnitPrice £8.45). Revenue results use the original values.
- **CustomerID** is missing in 25.2% of rows: kept, set to 0, with a `CustomerID_missing` flag.
- Missing **UnitPrice** (capped copy): median imputation chosen after comparing mean, median and KNN (k = 5) on values we hid on purpose.
- 503 rows have no World Bank region or income level: set to `Unknown` and left out of the regional test.

## 8. Limitations

One retailer and one year; exchange rates moved within a narrow band; the Christmas season and the time trend can confound correlations; prices are in GBP, so buyers abroad saw no local price change in this data; some regions have very few invoices.

## 9. Ethics note

CustomerID links purchases over a year for 4,372 customers, so the report shows aggregates only. Our own decisions can add bias: setting CustomerID to 0 hides UK (27% missing) and Hong Kong (100% missing) customers from customer-level analysis, capping Quantity and UnitPrice understates bulk and premium buyers, and the `Unknown` region leaves 503 rows out of the regional test. Every decision has a flag column, so it can be checked or reversed.

## 10. AI use

AI tools were used as assistants and are listed, with what we changed and how we verified it, in the AI-Use Log appendix of the report. Code written with AI help is marked `# AI-assisted` in the notebook.
