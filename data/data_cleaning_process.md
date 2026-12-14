# Data Cleaning & Reconciliation Process — Financial Risk EWS

> [!NOTE]
> This document details the reproducible, script-driven data cleaning, normalization, and forensic reconciliation pipeline powering the **Financial Risk Early Warning System (EWS)** across **20 U.S. banks** and **1,190 bank-quarters (`Q1 2008 – Q4 2022`)**. Zero manual Excel edits are used; every transformation is scripted in Python and verified by **31 automated tests**.

---

## 1. End-to-End Cleaning Architecture

```mermaid
flowchart TD
    R1["FFIEC CDR Call Reports<br/>(60 Quarterly Bulk ZIPs)"] --> S1["Stage 01b: Physical Staging<br/>(01b_unzip_ffiec.py)"]
    R2["Yahoo Finance & Historical CSVs<br/>(20 Tickers + Delisted)"] --> S3["Stage 03: Market & Fed Cleaning<br/>(03_transform_market_data.py)"]
    R3["FRED Fed Funds Rate<br/>(DFF Daily Series)"] --> S3

    S1 --> S2["Stage 02: Loan Sector Cleaning<br/>(02_extract_transform_ffiec.py)"]
    S1 --> S4["Stage 04: Financial Extraction & Recovery<br/>(04_extract_financials.py)"]

    S2 --> C1["fact_loan_sectors.csv<br/>(1,190 rows · 16 sectors + Unearned)"]
    S4 --> C2["fact_financials.csv<br/>(1,190 rows · 22 MDRM metrics)"]
    S3 --> C3["fact_daily_market.csv (74,525 rows)<br/>dim_macro_fed_rates.csv"]

    C1 --> S5["Stage 05: MySQL Star Schema Loader<br/>(05_load_to_mysql.py)"]
    C2 --> S5
    C3 --> S5

    S5 --> S6["Stage 06: Risk Engine & SQL Views<br/>(06_calculate_risk_metrics.py)"]
    S6 --> QA["Automated QA Gate<br/>(31/31 Tests: test_etl_qa + test_risk_metrics_qa)"]
```

---

## 2. Stage-by-Stage Data Cleaning Procedures

### Stage 01b — Physical Archive Extraction (`01b_unzip_ffiec.py`)
* **Problem:** 60 raw FFIEC Call Report `.zip` archives (~490 MB compressed / ~2.7 GB extracted) contain dozens of unrelated regulatory schedules and inconsistent filename formatting across 2008–2022.
* **Cleaning Action:**
  * Parses quarter dates deterministically from archive filenames (`MMDDYYYY`) via `parse_date()`.
  * Extracts only the 5 required schedules (`RC`, `RI`, `RC-C`, `RC-R`, `RC-O`) once into `data/raw/ffiec_extracted/`, avoiding repeated in-memory decompression.

---

### Stage 02 — Loan Portfolio Normalization & Reconciliation (`02_extract_transform_ffiec.py`)
* **Entity Resolution (`IDRSSD` Filtering):** Filters all Call Report rows strictly by permanent Federal Reserve `IDRSSD` identifiers from [banks.csv](file:///d:/Projects/EWS/EWS_SourceCode/config/banks.csv), resolving bank rebrandings and FDIC certificate mergers (e.g., NYCB / Flagstar).
* **Multi-Series MDRM Fallback (`get_val`):** Dynamically checks both consolidated (`RCFD*`) and domestic-only (`RCON*`) series across all 16 Schedule RC-C loan sectors (Construction, Farmland, 1–4 Family Residential, Multifamily, CRE, Depository/Nondepository Institutions, C&I, Agriculture, Credit Cards, Auto, Other Consumer, Foreign Gov, Municipal, Leases, All Other).
* **Unearned Income Accounting Fix (`RCFD2123` / `RCON2123`):**
  * *Issue:* In 266 bank-quarters, the sum of the 16 gross loan sectors did not match net `Total_Loans` (`RCFD2122`).
  * *Fix:* Explicitly extracted **Unearned Income on Loans** (`RCFD2123`) as a contra-asset and enforced the regulatory accounting identity:
    $$\text{Gross\_Total\_Loans} - \text{Unearned\_Income} \equiv \text{Total\_Loans}$$
    verified to **`<= $1K`** tolerance with **0 violations** across all 1,190 bank-quarters (`test_09`).
* **Deduplication & Physical Sorting:** Aggregates at `(Date, Bank_ID, Bank_Name, IDRSSD)` and sorts identically to `fact_financials.csv` (`Date, Bank_ID`).

---

### Stage 03 — Market Equity & Macro Rate Cleaning (`03_transform_market_data.py`)
* **Numeric String Sanitization (`clean_numeric`):** Strips currency symbols, commas, `%` signs, and shorthand volume suffixes (`K`, `M`, `B`) from Investing.com / Kaggle historical CSVs; casts malformed strings to `NaN`.
* **Schema Harmonization:** Uppercases and trims column headers (`DATE`, `OPEN`, `HIGH`, `LOW`, `CLOSE`, `VOLUME`) across heterogeneous sources (Yahoo Finance vs. Investing.com vs. Kaggle).
* **Delisted / "Zombie" Bank Truncation:** Trims post-seizure OTC penny-stock trading strictly at FDIC takeover dates (`SIVB` `2023-03-09`, `SBNY` `2023-03-10`, `FRCB` `2023-04-28`) using `last_trading_date` in [banks.csv](file:///d:/Projects/EWS/EWS_SourceCode/config/banks.csv), and tags `Price_Basis` (`raw` vs. `adjusted`).
* **OHLC Integrity & Null Removal:** Drops rows missing `Date` or `Close` and enforces `High >= Low`, producing **74,525** clean daily market records alongside continuous daily FRED Effective Federal Funds Rate (`DFF`) observations.

---

### Stage 04 — Financial Statement Extraction & Forensic Recovery (`04_extract_financials.py`)
* **Unified Multi-Prefix MDRM Scanner (`get_val`):** Scans candidate prefixes (`RCFD`, `RCON`, `RCOA`, `RCFN`, `RCFA`, `RIAD`), strips literal `%` artifacts introduced in 2015 FFIEC filings, and standardizes percentage ratios to decimal scale.
* **FASB 160 Noncontrolling Interest Recovery (`RCFD3000`):**
  * *Issue:* Omitting minority interest caused 221 balance-sheet identity discrepancies.
  * *Fix:* Extracted `Noncontrolling_Interest` (`3000`) and enforced:
    $$\text{Total\_Assets} \equiv \text{Total\_Liabilities} + \text{Total\_Equity} + \text{Noncontrolling\_Interest}$$
    verified to **`<= 0.1%`** tolerance with **0 violations** across all 1,190 bank-quarters (`test_08`).
* **Domestic vs. Foreign Deposit Decomposition (`RCON2200` & `RCFN2200`):** Explicitly separates domestic deposits from foreign/offshore deposits (which are 100% uninsured by statute), validating `Total_Deposits == Domestic_Deposits + Foreign_Deposits` (`test_21`).
* **Structural NULL Preservation (Zero-Fill Elimination):**
  * **Pre-2015 Basel III CET1:** `CET1_Ratio_Pct` did not exist before Basel III phase-in; stored as **`NaN` (`NULL`)** rather than `0.0` so averages are never poisoned.
  * **Pre-Filing Uninsured Deposits:** Silvergate (`SI` pre-2018) and Western Alliance (`WAL` pre-2011) did not report `Uninsured_Deposits`; zero placeholders converted to **`NaN` (`NULL`)**.
  * **First Republic (`FRC`) Charter Gap:** Retained only active charter quarters (`50` quarters instead of padding `10` phantom inactive rows), yielding **1,190** exact bank-quarters (`19 × 60 + 50`).
* **YTD-to-Quarterly Income De-Accumulation (`Net_Income` & `Net_Interest_Income`):**
  * FFIEC Schedule `RI` reports cumulative Year-to-Date (YTD) income that resets in Q1 (`03-31`).
  * Grouped by `(IDRSSD, Year)` and subtracted the prior quarter's YTD value (`Quarterly = YTD - Prev_YTD` for Q2–Q4) to recover true standalone quarterly earnings.
* **Merger Deduplication:** Deduplicates records by `(Date, Bank_ID, Bank_Name, IDRSSD)` via `.max()`.

---

### Stage 05 — Relational Warehouse Hygiene (`05_load_to_mysql.py`)
* **Safe NULL Casting (`clean_nan`):** Converts Python `NaN` / `inf` cleanly to SQL `NULL` before parameterized `executemany()` inserts.
* **Macroeconomic Era Standardization (`get_era`):** Maps all quarters into 5 chronologically ordered monetary regimes (`GFC (2008-2009)`, `ZIRP & Recovery (2010-2015)`, `Rate Normalization (2016-2019)`, `COVID Deposit Surge (2020-2021)`, `Inflation & Rate Shock (2022)`).
* **Cohort Label Accuracy:** Standardized Tier 4 from `"Mega G-SIB"` to **`"Large National Bank"`** (`JPM`, `BAC`, `WFC`, `PNC`, `USB`) since PNC and U.S. Bancorp are not designated G-SIBs.

---

### Stage 06 — Risk Engine, SQL Views & Semantic Model Cleaning (`06_calculate_risk_metrics.py` & Power BI)
* **Cartesian Explosion Fix (`vw_powerbi_loan_concentration`):** Refactored the SQL view to `LEFT JOIN` a pre-aggregated subquery for `(K2, K3, K4)`, reducing inflated rows from `647,360` back to **19,040** (`1:1` with `fact_loan_balances`, verified by `TC-AN-07`).
* **Missing-Indicator Transparency (`Indicators_Available`):** Exposed `Indicators_Available` (`0–8`) in `vw_powerbi_bank_risk_wide` alongside 10 raw `$K` balance-sheet columns so every bank-quarter's data completeness is auditable.
* **Power BI / DAX Hygiene:**
  * Replaced implicit ratio sums (`57502.4%` bug) with explicit **dollar-weighted & RWA-weighted DAX measures** (`DIVIDE(SUM(num), SUM(den))`).
  * Resolved latest-quarter snapshot measures via `MAX(<fact_view>[quarter_id])` instead of `MAX(dim_quarter[quarter_id])` so `2023` daily-market dates never produce `--` blanks on quarterly financial KPIs.

---

## 3. Summary Table of Major Cleaning Fixes & Proving Tests

| Issue / Anomaly Found | Root Cause | Cleaning Resolution | Proving Automated Test |
| :--- | :--- | :--- | :--- |
| **221 Balance Sheet Imbalances** | Missing minority interest under FASB 160 | Extracted `RCFD3000` (`Noncontrolling_Interest`) | `test_08` (`<= 0.1%`, 0 violations) |
| **266 Loan Sector Mismatches** | Unaccounted RC-C Line 10 Unearned Income | Extracted `RCFD2123` (`Unearned_Income`) | `test_09` (`<= $1K`, 0 violations) |
| **2015 Capital Ratio Cast Failures** | FFIEC injected literal `%` strings in RC-R | Regex `%` strip + numeric decimal cast | `test_04` / `test_10` |
| **Pre-2015 CET1 & Pre-2018 Uninsured Zeros** | Missing filings zero-filled during ingestion | Enforced structural `NaN` (`NULL`) + `Indicators_Available` | `test_11` / `test_12` |
| **Cumulative YTD Income Distortion** | FFIEC Schedule `RI` accumulates Q1→Q4 | Subtracted prior quarter YTD within `(IDRSSD, Year)` | `test_06` |
| **Post-Seizure Penny Stock Noise** | Yahoo/OTC feeds kept trading after FDIC seizure | Truncated daily prices at `last_trading_date` | `test_13` |
| **34× Loan View Cartesian Explosion** | Direct join of `fact_loan_balances` to 34 metrics | Pre-aggregated subquery on `(K2, K3, K4)` (`19,040` rows) | `TC-AN-07` (`0` discrepancy) |
| **Implicit Ratio Sums & `--` KPI Blanks** | Implicit Power BI sums & `2023` `dim_quarter` dates | Weighted DAX measures + fact-view `MaxQ` scoping | `31/31` Suite + Power BI QA |

---

## 4. Automated Verification Gate

Every cleaning stage is verified programmatically via:
```powershell
python -m unittest discover -s EWS_SourceCode\tests
```
* **`tests/test_etl_qa.py`:** **22 / 22 PASSED** (portability, cohort integrity, accounting identities, loan reconciliation, structural NULLs, OHLC bounds, MySQL schema/row counts).
* **`tests/test_risk_metrics_qa.py`:** **9 / 9 PASSED** (`34` catalog metrics, `40,460` metric rows, `1,190` wide rows, `19,040` loan view rows, SVB Q4-2022 ground-truth benchmarks, bounds `[0, 100]`, tier separation).
