# DEPI Graduation Project — Milestone 4
## 7. Final Presentation & Reports

**Track:** Professional Data Analyst (DEPI Round 5)  
**Group ID:** BNS5_DAT3_S1  
**Project Name:** Financial Risk Early Warning System (EWS)  
**Team Leader:** Abdalatyf Ahmed Ibrahim  
**Submission Deadline:** December 04, 2026  

---

### 7.1 User Manual (Operational Guide)

The **Financial Risk Early Warning System (EWS)** executive interface is delivered through a unified **9-page Microsoft Power BI Desktop report** (`1920 × 1080` dark theme) connected to the local MySQL relational data warehouse (`Financial_Risk_EWS_db`).

#### 1. System Navigation & Global Controls
Every dashboard page features a synchronized left control sidebar (`#0F1D2C`) and top-right page navigation strip (`← / HOME / →`):
* **Group Slicer:** Filter across the 4 institution tiers sorted `1 → 4`:
  * *Tier 1:* Crisis Casualties (`SVB`, `SBNY`, `FRC`, `SI`)
  * *Tier 2:* High-Stress Survivors (`PACW`, `WAL`, `CMA`, `ZION`, `NYCB`)
  * *Tier 3:* Regional Peers (`KEY`, `FITB`, `MTB`, `HBAN`, `CFG`, `RF`)
  * *Tier 4:* Large National Banks (`JPM`, `BAC`, `WFC`, `PNC`, `USB`)
* **Macro Era Slicer:** Slice chronologically (`era_order`) across 5 monetary regimes (`GFC (2008-2009)`, `ZIRP & Recovery (2010-2015)`, `Rate Normalization (2016-2019)`, `COVID Deposit Surge (2020-2021)`, `Inflation & Rate Shock (2022)`).
* **Bank Selector & Quarter Range Slicers:** Filter any bank or quarter between `2008-Q1` and `2022-Q4`. Snapshot KPI cards automatically resolve the latest quarter inside the active selection without showing `--` blanks.

#### 2. Screen Guide & Interpreting Early Warning Indicators
* **Screens 01, 02, 08** *(Ibrahim Mosleh)*:
  * **Screen 01 (`Executive Command Center`):** Tracks size-weighted Composite EWS Score, Critical RED Banks (`>= 80`), Total Uninsured Exposure (`$4,023.7B` in `2022-Q4`), Aggregate HTM Losses (`$228.5B`), and the 20-bank **Threat Matrix**.
  * **Screen 02 (`Funding & Run Risk`):** Cross-tabulates `L1` Uninsured Share vs. `L3` Liquidity Fragility Ratio scaled by `Total Assets` with a dashed `60%` High-Risk Zone shaded region and `1.0x` run-insolvency threshold, alongside wholesale/FHLB reliance and deposit velocity (`L4`, `L5`).
  * **Screen 08 (`Composite Model & Backtest`):** Compares `EWS_Composite_Score` against `Traditional Baseline (C1 + P1)`, reports **0 RED quarters across 11 sound peers** (Regional Peers & Large National Banks) alongside the separate High-Stress tier rate (`7.3%`), and presents the **Backtest Lead-Time Validation** table (`dim_failure`, isolated from the Bank slicer via `NoFilter`).
* **Screens 03, 04, 09** *(Mohamed Kamel)*:
  * **Screen 03 (`Securities & Rate Shock`):** Quantifies HTM bond lock-in (`S1`), unrealized HTM/AFS losses (`S2`, `S3`, `S5`), and capital erosion (`C4`, `C5`).
  * **Screen 04 (`Capital Adequacy`):** Benchmarks reported `C1 CET1` / `C2 Tier 1` against mark-to-market `C6` Adjusted Tier 1 capital with PCA `6.0%` and `6.5%` thresholds.
  * **Screen 09 (`Bank Deep Dive`):** Unlocked interactive forensic profile with a clickable Bank Selector table (`bank_name`, `ticker`, `idrssd`, `tier_label`), EWS Alert Badge, and 16 synchronized KPI cards.
* **Screens 05, 06, 07** *(Omar Mohamed)*:
  * **Screen 05 (`Profitability`):** Annualized ROA (`P1`), ROE (`P2`), NII Growth (`P3`), and NII/Assets (`P4`).
  * **Screen 06 (`CRE & Loan Concentration`):** 16-sector RC-C loan breakdown, CRE Share (`K3`), C&I Share (`K2`), and Loan HHI (`K4`).
  * **Screen 07 (`Market & Macro Signals`):** 52-week stock drawdown (`M1`), 60-day volatility (`M2`), and YoY Fed Funds rate shifts (`M3`, pp).

| Metric Name | Calculation Formula | Safe (<45) | Watchlist (45–59.9) | High Stress (60–79.9) | Critical (>=80 / Insolvency) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Composite EWS Score** | 50% Multi-Pillar + 50% Acute Stress + Fatal Boost | $< 45.0$ | $45.0 - 59.9$ | $60.0 - 79.9$ | $\ge 80.0$ *(Imminent Action)* |
| **Liquidity Fragility Ratio (`L3`)** | Consolidated Uninsured Deposits ÷ `(Cash + AFS)` | $< 0.60\text{x}$ | $0.60\text{x} - 1.00\text{x}$ | $1.00\text{x} - 2.50\text{x}$ | $> 1.00\text{x}$ *(Insolvent on Run)* |
| **Adjusted Tier 1 (`C6`)** | `(Tier 1 Capital - HTM Loss)` ÷ RWA | $> 10.0\%$ | $8.0\% - 10.0\%$ | $6.0\% - 8.0\%$ | $< 6.0\%$ *(PCA Undercapitalized)* |
| **HTM Concentration (`S1`)** | HTM Securities ÷ Total Assets | $< 15\%$ | $15\% - 25\%$ | $25\% - 35\%$ | $> 35\%$ *(Severe Duration Lock-in)* |
| **Uninsured Share (`L1`)** | `(Domestic Uninsured + Foreign)` ÷ Total Deposits | $< 40\%$ | $40\% - 60\%$ | $60\% - 75\%$ | $> 75\%$ *(Extreme Flight Sensitivity)* |

---

### 7.2 Technical Documentation & Data Dictionary

#### 1. System Architecture Summary
The system operates on a decoupled **Push-Down Analytical Architecture**:
* **ETL & Processing Layer:** Python 3.11 (`pandas`, `numpy`, `mysql-connector-python`) extracts raw FFIEC Call Report text archives, cleans anomalies (recovering 639 capital ratios and consolidating bank mergers), and computes 31 risk measures.
* **Storage Layer:** MySQL 8.0 relational Star Schema (`Financial_Risk_EWS_db`) consisting of 6 dimension tables and 3 fact tables storing 119,163 rows.
* **Presentation Layer:** Microsoft Power BI Desktop connected to relational tables and pre-aggregated analytical SQL views.

#### 2. Regulatory Data Dictionary (Core Fact Financials)
The warehouse tracks 22 fundamental financial metrics per bank-quarter extracted directly from official FFIEC MDRM series:

| Metric Column Name | FFIEC Schedule | Primary MDRM Code | Description & Accounting Treatment |
| :--- | :---: | :---: | :--- |
| `Total_Assets` | RC | `RCFD2170` | Total assets of the consolidated banking institution ($000s). |
| `Total_Liabilities` | RC | `RCFD2948` | Total liabilities ($000s). |
| `Total_Equity` | RC | `RCFD3210` | Total bank equity capital ($000s). |
| `Noncontrolling_Interest`| RC | `RCFD3000` | Noncontrolling / minority interests in consolidated subsidiaries ($000s). |
| `Cash_Balances` | RC-A | `RCFD0010` | Cash and balances due from depository institutions ($000s). |
| `Total_Securities` | RC | `RCFD1754` | Total held investment securities ($000s). |
| `HTM_Book_Value` | RC-B | `RCFD1754` | Held-to-Maturity amortized book cost ($000s). |
| `HTM_Fair_Value` | RC-B | `RCFD1771` | Held-to-Maturity market fair value ($000s). |
| `AFS_Fair_Value` | RC-B | `RCFD1773` | Available-for-Sale market fair value ($000s). |
| `Total_Loans_Net` | RC | `RCFD2122` | Net loans and leases held for investment ($000s). |
| `Domestic_Deposits` | RC | `RCON2200` | Total deposits in domestic U.S. offices ($000s). |
| `Foreign_Deposits` | RC | `RCFN2200` | Total deposits in foreign offices & offshore branches ($000s) (100% uninsured by law). |
| `Total_Deposits` | RC | `RCFD2200` / `RCON2200+RCFN2200` | Total consolidated domestic and foreign deposits ($000s). |
| `Uninsured_Deposits` | RC-O | `RCON5597` / `RCFD5597` | Estimated uninsured deposits in domestic offices exceeding $250K limit ($000s). |
| `Short_Term_Borrowings`| RC-M | `RCFDB993` + `B995` + `3190` | Federal funds purchased, repurchase agreements, and short-term debt. |
| `Tier1_Capital` | RC-R | `RCFD8274` | Tier 1 regulatory capital ($000s). |
| `CET1_Capital` | RC-R | `RCFDP841` | Common Equity Tier 1 capital ($000s) (active post-2014 under Basel III). |
| `Tier1_Ratio_Pct` | RC-R | `RCFD7206` | Reported Tier 1 risk-based capital ratio (standardized decimal). |
| `CET1_Ratio_Pct` | RC-R | `RCFDP872` | Reported Common Equity Tier 1 ratio (standardized decimal). |
| `Net_Income` | RI | `RIAD4340` | True quarterly net income (converted programmatically from YTD). |
| `Interest_Income` | RI | `RIAD4107` | Total interest income ($000s). |
| `Interest_Expense` | RI | `RIAD4073` | Total interest expense ($000s). |

---

### 7.3 Project Presentation (`design/Financial_Risk_EWS_Final_Presentation.pptx`)

The final **15-minute DEPI defense presentation** is built in the official DEPI template (`#047954`, `#0FAB7D`, `#336EA8`, `#D7B119`) and structured into **11 slides** (covering the 10 mandatory template slides plus a dedicated **Limitations & Methodological Caveats** defense slide):

| Slide | Template Topic | Presenter | Focus & Key Evidence |
| :-: | :--- | :--- | :--- |
| **01** | **Cover** | Abdalatyf | *Financial Risk Early Warning System (EWS)* · Retrospective Case Study (1,190 Bank-Quarters, Cut-off Q4 2022) · Group `BNS5_DAT3_S1` · `Dec 4, 2026`. |
| **02** | **Project Idea** | Hazem | Problem Statement (SVB bank-level `CET1 = 15.26%` vs `12.1%` BHC), HTM vs AOCI mechanism rewrite, Liability/Asset Valuation (`S1, S3, C6`) & single 4-tier EWS (`<45 / 45–59.9 / 60–79.9 / >=80`) + `fatal_boost` rules. |
| **03** | **Project Wireframe** | M. Lotfy | Unified 9-Screen Power BI Architecture Map (`1920 × 1080` layout, synced left sidebar, KPI strip, top-right nav, user journey `01 → 09`). |
| **04** | **End Users + Features** | M. Kamel | Personas (Bank Examiners, ALCO/CROs, Equity Analysts) mapped to 4-tier Threat Matrix, Size-Weighted KPIs, pre-tax `C6` HTM Shock, and 16-KPI Deep Dive. |
| **05** | **Data Structure** | Abdalatyf | MySQL Star Schema (`6` Dims + `3` Facts + `dim_failure` + `4` SQL Views), `1,190` bank-quarters (`FRC` 50q, 19 banks 60q), tolerances (`<= 0.1%` `test_08`, `<= $1K` `test_09`), Large National Banks tier rename. |
| **06** | **Languages + Frameworks** | Abdalatyf | Core Stack (`Python 3.12`, `SQL`, `DAX`), Tools (`Pandas 2.2`, `NumPy 2.1`, `MySQL`, `Power BI Desktop`, `Figma`), Data Feeds (`FFIEC CDR`, `Yahoo Finance`, `FRED`), parameterized queries. |
| **07** | **Live Application + Test** | Ibrahim / Omar | Backtest table showing **First Ever RED**, **Final Unbroken RED Run**, and **Total RED Quarters** (`SVB` 2q, `SBNY` 11q / 21q gap, `SI` 1q wind-down, `FRC` 29q / 41q gap), `0 / 660` RED across 11 sound peers vs `22 / 300 (7.3%)` High-Stress, `31/31` QA tests. |
| **08** | **Deliverables** | Abdalatyf | Complete DEPI Deliverables (Docs `01`–`07`, `README.md`, Python ETL & Risk Engine, MySQL DB, 9-Page Dashboard, GitHub Repo) + 4 Milestone Dates (`16 Oct` → `04 Dec`). |
| **09** | **Project Team + Roles** | All | 6-member team (without personal IDs/emails for public GitHub safety), Lotfy & Hazem updated roles, Power BI screen ownership (`Ibrahim 01/02/08`, `Kamel 03/04/09`, `Omar 05/06/07`). |
| **10** | **Limitations & Caveats** | Hazem / Abdalatyf | Small sample (`n=4` failures), retrospective design & hindsight peer grouping, FFIEC ~30-day filing lag, chronic vs acute flags (`FRC`/`SBNY`), bank-level vs BHC data, no AOCI opt-out flag (`C6` pre-tax HTM-only). |
| **11** | **Thank You & Citations** | Abdalatyf | Full sources (FFIEC CDR Call Reports, FDIC PCA & Failure/Wind-down records, FRED `DFF`, Yahoo Finance) & GitHub URL (`github.com/abdalatyf/Financial_Risk_EWS`). |

#### Anticipated Panel Questions & Prepared Defense Answers
* **Q1: Why did you stop the quarterly financial panel at Q4 2022 rather than March 2023?**
  * *Defense:* To mathematically prove **predictive early warning power** and completely eliminate **hindsight bias**. Because our model signals `SVB` as Critical/RED in `2022-Q3` (2 quarters early) and flags all 4 casualties by `2022-Q4` using only pre-collapse filings, we prove the crisis was detectable months before the March 2023 run.
* **Q2: Why not use a Machine Learning black-box model (e.g. Random Forest or XGBoost)?**
  * *Defense:* In regulatory bank supervision and financial litigation, models must be fully **explainable and audit-proof**. Regulators cannot enforce capital actions based on opaque weights. Our scoring model relies on transparent accounting ratios traced directly to FFIEC MDRM Call Report lines.
* **Q3: How do you justify modifying regulatory Tier 1 capital when banks had an official AOCI opt-out?**
  * *Defense:* The regulatory opt-out was an accounting concession, not economic solvency. During a deposit run (`L3 > 1.0x`), HTM bonds cannot be held to maturity—they must be sold at fair market value, wiping out capital (`SVB C6 = 1.65%`).
