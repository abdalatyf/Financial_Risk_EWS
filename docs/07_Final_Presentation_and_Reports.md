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

The final **15-minute DEPI defense presentation** is built in the official DEPI template (`#047954`, `#0FAB7D`, `#336EA8`, `#D7B119`) and structured into **14 storytelling slides** (adding an Outline, a strong Opening Hook, a Key Findings Summary before the Wireframe, and a dedicated Limitations slide):

| Slide | Section | Presenter | Focus & Key Evidence |
| :-: | :--- | :--- | :--- |
| **01** | **Cover** | Abdalatyf | *Financial Risk EWS* · Retrospective Case Study (1,190 Bank-Quarters, Cut-off Q4 2022) · Mentor & Supervisor · `Dec 12, 2026`. |
| **02** | **Presentation Outline** | Abdalatyf | 5-Act storytelling roadmap connecting Hook → Findings → UX → Data/Backtest → Team & Limitations. |
| **03** | **The Hook** | Hazem | *"How did a bank with 15.26% CET1 collapse in 48 hours?"* (`15.26% → 1.65%`, `94.4%` uninsured, `$228.5B` HTM losses). |
| **04** | **Project Idea** | Hazem | Blind spot, Dual-Sided EWS (`L1/L3` + Asset Valuation `S1, S3, C6`), single 4-tier scale (`<45 / 45–59.9 / 60–79.9 / >=80`) + fatal boosts; `34` catalog metrics, `8` in composite. |
| **05** | **Key Findings Summary** | Hazem / Abdalatyf | 4 headline KPIs (`$4,023.7B` domestic uninsured / `$4,611.1B` consolidated, `$228.5B` HTM losses, `4/4 RED`, `0/660` sound peers vs `7.3%` High-Stress) handing off to the 9-screen UI. |
| **06** | **Project Wireframe** | M. Lotfy | Unified `1920 × 1080` 9-screen Power BI wireframe + 4-step diagnostic user journey (`01 → 09`). |
| **07** | **End Users + Features** | M. Kamel | Personas (Bank Examiners, ALCO/CROs, Equity Analysts) mapped to core features (`1 to 5 quarters` ahead of failure/wind-down). |
| **08** | **Data Structure** | Abdalatyf | MySQL Star Schema (`1,190` bank-quarters, `FRC` 50q), 4-tier cohort (`Large National Banks`), tolerances (`<= 0.1% test_08`, `<= $1K test_09`). |
| **09** | **Languages + Frameworks** | Abdalatyf | `Python 3.12`, `SQL`, `DAX`, `Pandas/NumPy`, `MySQL`, `Power BI`, `Figma`, `FFIEC CDR`, `FRED`, `Yahoo Finance`, parameterized queries. |
| **10** | **Live Backtest & QA** | Ibrahim / Omar | 4-casualty table (`1st Ever RED`, `Final Run`, `Lead`, `Total RED / Q4 Score`), `31/31` QA tests, `0/660` sound peers vs `22/300 (7.3%)` High-Stress. |
| **11** | **Deliverables & Schedule** | Abdalatyf | Milestones 1–4 (`16 Oct → 04 Dec 2026`), Docs `01–07`, Python ETL, 9-Page BI & GitHub/ZIP artifacts. |
| **12** | **Project Team + Roles** | All | 6-member team (no personal IDs/emails), Lotfy & Hazem updated roles, Power BI screen ownership (`Ibrahim 01/02/08`, `Kamel 03/04/09`, `Omar 05/06/07`). |
| **13** | **Limitations & Caveats** | Hazem / Abdalatyf | Small sample (`n=4`), retrospective hindsight grouping, ~30-day FFIEC lag, chronic flags (`FRC`/`SBNY`), bank-level vs BHC, no AOCI opt-out flag. |
| **14** | **Thank You & Citations** | Abdalatyf | Official citations (FFIEC CDR, FDIC PCA & Failure Records, FRED `DFF`, Yahoo Finance) & GitHub URL. |

#### Anticipated Panel Questions & Prepared Defense Answers
* **Q1: Why did you stop the quarterly financial panel at Q4 2022 rather than March 2023?**
  * *Defense:* To mathematically prove **predictive early warning power** and completely eliminate **hindsight bias**. Because our model signals `SVB` as Critical/RED in `2022-Q3` (2 quarters early) and flags all 4 casualties by `2022-Q4` using only pre-collapse filings, we prove the crisis was detectable months before the March 2023 run.
* **Q2: Why not use a Machine Learning black-box model (e.g. Random Forest or XGBoost)?**
  * *Defense:* In regulatory bank supervision and financial litigation, models must be fully **explainable and audit-proof**. Regulators cannot enforce capital actions based on opaque weights. Our scoring model relies on transparent accounting ratios traced directly to FFIEC MDRM Call Report lines.
* **Q3: How do you justify modifying regulatory Tier 1 capital when banks had an official AOCI opt-out?**
  * *Defense:* The regulatory opt-out was an accounting concession, not economic solvency. During a deposit run (`L3 > 1.0x`), HTM bonds cannot be held to maturity—they must be sold at fair market value, wiping out capital (`SVB C6 = 1.65%`).

---

### 7.4 Video Demonstration

A dedicated repository directory is reserved for the project's **4-minute Video Demonstration** (walking through the Executive Infographic, automated `31/31` QA suite, MySQL Star Schema, and interactive 9-screen Power BI dashboard):

* **GitHub Video Demo Folder:** [https://github.com/abdalatyf/Financial_Risk_EWS/tree/main/video](https://github.com/abdalatyf/Financial_Risk_EWS/tree/main/video)
* **Local Recording Guide:** `DEPI_R5_Submission/06_Video_Demo_Script_AR.md`

