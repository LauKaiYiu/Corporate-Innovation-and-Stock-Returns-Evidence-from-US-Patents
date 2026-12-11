# Corporate Innovation and Stock Returns (2011–2019)


## Question

Does corporate innovation create shareholder value and predict future stock returns in U.S. equities, and does the market price patent influence or merely patent volume? Specifically, this study examines:

1. Whether firms that produce more patents earn higher future stock returns.
2. Whether firms that produce more influential (citation-weighted) patents earn higher future stock returns, including within the same industry.
3. Whether U.S. stock prices fully incorporate innovation information or misprice patent quality over a 12-month forward window.

---

## Data Source

This study combines historical records from three databases accessed via **Wharton Research Data Services (WRDS)** for fiscal years **2011–2019** (with CRSP return windows extending into **2021** to measure 12-month forward returns from month $t+4$ to $t+15$ after fiscal year-end):

* **WRDS US Patents (`wrdsapps_patents`):** Patent grants, forward citations, and Compustat linking tables (`uspatents_meta`, `uspatents_citations`, `uspatents_gvkey_linking`).
* **Compustat Fundamentals Annual (`comp.funda`):** Firm accounting fundamentals and controls, including total assets (`at`), operating income after depreciation (`oiadp`), R&D expenditure (`xrd`), common equity (`ceq`), fiscal year-end price (`prcc_f`), shares outstanding, and SIC industry codes.
* **CRSP Monthly Stock & Index Files (`crsp.msf`, `crsp.msi`, `crsp.ccmxpf_lnkhist`):** Monthly stock returns and value-weighted market returns (`vwretd`), linked via the CRSP-Compustat Merged table.

After data filtering and return-window construction, the sample contains **40,330 firm-year observations** across the panel (**40,050** observations with non-missing 2-digit SIC codes for industry fixed effects, and **14,727** patenting firm-year observations for quintile portfolio sorting).

> **Data Notice:** Licensed WRDS/Compustat/CRSP datasets and tutorial case files are not included in this repository; only reproducible R code, rendered HTML output, and analytical summaries are published here.

---

## Methods

All data queries, cleaning, joins, portfolio sorts, regressions, and visualizations were implemented in **R** (`dplyr`, `lubridate`, `ggplot2`, `knitr`, `stargazer`) and **R Markdown**:

* **Right-Truncation Adjustment:** Patent forward citations were normalized by the mean forward citations of patents granted in the same grant-year cohort before aggregating to the firm-year level (`total_adj_cites`), and log-transformed (`ln_adj_cites`, `ln_patents`) alongside asset-scaled intensity ratios (`cites_per_at`, `pat_per_at`).
* **12-Month Forward Abnormal Returns:** Monthly market-adjusted returns ($R_{i,m} - R_{vwretd,m}$) were summed over months $t+4$ to $t+15$ after fiscal year-end to avoid look-ahead bias and calculate 12-month Cumulative Abnormal Returns (`CAR`).
* **Stage 1 — Univariate Portfolio Sorting:** Among the 14,727 active-patenting firm-years, firms were sorted annually into quintiles by citation-weighted patent intensity (`cites_per_at`) and asset-scaled patent quantity (`pat_per_at`), testing mean CARs and long-short (`Q5 - Q1`) spreads using Welch's two-sample $t$-test.
* **Stage 2 — Multivariate OLS Regressions:** Four nested regression models were estimated across the panel controlling for firm size (`size`), book-to-market (`bm`), return on assets (`roa`), R&D intensity (`rd_int`), year fixed effects, and 2-digit SIC industry fixed effects.

---

## Main Findings

* **Citation-Weighted Influence Drives Long-Short Spreads:** In the univariate quintile sort on patent influence (`cites_per_at`), top-quintile (`Q5`) patenting firms earned a mean 12-month future CAR of **+5.60%** compared to **-0.51%** in `Q1`, producing a statistically significant **+6.10%** long-short spread (Welch $t = 3.77$, $p = 0.00016$).
* **Patent Quality Persists Within Industries:** While patent quantity (`ln_patents`) and R&D intensity (`rd_int`) lost statistical significance once 2-digit SIC industry fixed effects were added in the full regression model (`N = 40,050`), citation-weighted patent influence (`ln_adj_cites`) remained positive and statistically significant at the 5% level ($ eta = 0.011$, $p < 0.05$).
* **Economic Takeaway:** Markets appear to underreact to patent quality relative to simple patent counts or expensed R&D, pointing to gradual incorporation of technical influence alongside higher volatility and limits to arbitrage in top-innovating firms.
