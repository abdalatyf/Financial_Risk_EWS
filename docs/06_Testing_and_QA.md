# DEPI Graduation Project — Milestone 4
## 6. Testing & Quality Assurance Report

**Track:** Professional Data Analyst (DEPI Round 5)  
**Group ID:** BNS5_DAT3_S1  
**Project Name:** Financial Risk Early Warning System (EWS)  
**QA & Testing Lead:** Abdalatyf Ahmed Ibrahim (Team Leader, Lead Data Architect & Lead QA Auditor)  
**Execution Date:** October 29, 2026  
**Test Suite Status:** 🟢 **30 / 30 Tests Passed (100% Pass Rate in 1.9s)**  

---

### 6.1 Test Plan & QA Methodology

The Quality Assurance strategy for the Financial Risk EWS applies a multi-tier verification methodology ensuring that data extraction, transformation, and relational modeling meet enterprise and academic standards:

```
ETL & Database QA Architecture:
├── 1. Code Portability & Environment Security (Tests 01-02, 19-20)
│   ├── No hardcoded filesystem drive paths (dynamic BASE_DIR)
│   ├── Entity coverage (20 unique banks, 4 risk tiers)
│   └── Secret isolation (.env ignored, .env.example sanitized)
├── 2. Structural & Mathematical Integrity (Tests 03-09, 18, 21)
│   ├── Exact bank-quarter alignment (1,190 active rows across facts)
│   ├── Structural NULL handling (Basel III CET1 pre-2015, SI/WAL uninsured)
│   ├── Balance sheet identity (Assets = Liabilities + Equity + NCI)
│   ├── Deposit decomposition (Total = Domestic + Foreign)
│   └── Loan sector gross/net reconciliation (< 2% unearned variance)
├── 3. Market & Macro Data Quality (Tests 10-12)
│   ├── Physical OHLC bounding (Low <= Open/Close <= High)
│   ├── Delisted zombie trading truncation at official resolution dates
│   └── Continuous Federal Funds Rate coverage without gaps
└── 4. Relational Database & Forensic Validation (Tests 13-17)
    ├── MySQL Star Schema existence (all 9 tables)
    ├── Foreign key referential integrity (zero orphan records)
    ├── Dimensional enrichment (tier, tier_label, era)
    └── Forensic benchmark verification against SVB Q4-2022 Call Report
```

---

### 6.2 Automated Test Execution Results (`tests/test_etl_qa.py`)

All tests are implemented in Python's standard `unittest` framework and run non-destructively against the local repository and database:

| Test ID | Category | Test Scenario & Verification Objective | Expected Outcome | Actual Outcome | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **TC-01** | Portability | Scan `src/etl/*.py` for hardcoded drive letters (`D:\`, `C:\`). | Zero hardcoded paths | 0 hardcoded paths found | 🟢 **PASS** |
| **TC-02** | Configuration | Validate `config/banks.csv` integrity and tier coverage. | 20 banks, 4 unique tiers | 20 banks, 4 tiers (1 to 4) | 🟢 **PASS** |
| **TC-03** | CSV Alignment | Verify active row counts between financial and loan facts. | Exactly 1,190 rows each | 1,190 rows in both CSVs | 🟢 **PASS** |
| **TC-04** | Primary Key Join | Compare `(Date, IDRSSD)` primary key sets between fact tables. | 100% identical key sets | 100% match (1,190 keys) | 🟢 **PASS** |
| **TC-05** | Deduplication | Assert zero duplicate `(Date, IDRSSD)` keys in fact tables. | 0 duplicate keys | 0 duplicates found | 🟢 **PASS** |
| **TC-06** | Data Quality | Verify pre-Basel III `CET1_Ratio_Pct` is stored as `NaN` not `0.0`. | 0 zeros pre-2014 | 0 zeros (470 valid nulls) | 🟢 **PASS** |
| **TC-07** | Data Quality | Verify SI (2008–17) and WAL (2008–10) missing uninsured deposits are `NaN`. | 0 zeros where deposits exist | 0 zeros (40 SI, 12 WAL nulls)| 🟢 **PASS** |
| **TC-08** | Accounting | Validate Balance Sheet identity: $\text{Assets} = \text{Liab} + \text{Equity} + \text{NCI}$. | Discrepancy $< 0.1\%$ | Exactly 0 violations (100% balance) | 🟢 **PASS** |
| **TC-09** | Regulatory Loan Identity | Assert $\text{Gross\_Total\_Loans} == \sum(\text{16 Sectors})$ and $\text{Gross} - \text{Unearned} == \text{Total Loans}$. | 0 violations across 1,190 rows | Exactly 0 violations (100% balance) | 🟢 **PASS** |
| **TC-10** | Market Bounds | Check physical OHLC ordering: $\text{Low} \le \text{Open/Close} \le \text{High}$. | 0 bound violations | 0 violations in 74,525 rows | 🟢 **PASS** |
| **TC-11** | Market Halts | Check delisted banks (`SIVB`, `SBNY`, `FRCB`, `PACW`) stop at cutoff. | Max trade date $\le$ cutoff | All 4 banks strictly cut off | 🟢 **PASS** |
| **TC-12** | Macro Rates | Validate Federal Reserve DFF series continuity. | $\ge 4,000$ rows, 0 nulls | 5,844 rows, 0 nulls | 🟢 **PASS** |
| **TC-13** | Database | Verify presence of all 9 Star Schema tables in MySQL. | 9 tables present | 9 tables verified present | 🟢 **PASS** |
| **TC-14** | Dimensionality | Verify `dim_bank` contains `tier` and `tier_label` for all 20 banks. | 20 rows, non-null tiers | 20 rows, all tiers populated | 🟢 **PASS** |
| **TC-15** | Dimensionality | Verify `dim_quarter` contains macro `era` classifications. | $\ge 4$ unique eras, 0 nulls | 5 unique eras, 0 nulls | 🟢 **PASS** |
| **TC-16** | Referential | Assert zero orphan foreign keys in fact tables. | 0 orphan records | 0 orphans in all 3 facts | 🟢 **PASS** |
| **TC-17** | Forensic | Verify SVB Q4-2022 matches official Call Report filings. | Assets \$209B, HTM \$91B, Uninsured \$151B, Foreign \$13.9B | Exact matches ($\Delta < 0.1\%$) | 🟢 **PASS** |
| **TC-18** | Accounting | Verify YTD-to-quarterly net income conversion is non-monotonic. | Q4 $\ne \sum(\text{Q1–Q4})$ | True quarterly verified | 🟢 **PASS** |
| **TC-19** | DevOps | Validate `setup_and_run.bat` portability. | Exists, 0 drive hardcodes | File present and portable | 🟢 **PASS** |
| **TC-20** | Security | Validate `.env` git exclusion and `.env.example` sanitization. | `.env` ignored, dummy pass | Password protected | 🟢 **PASS** |
| **TC-21** | Deposit Math | Verify deposit decomposition: $\text{Total} == \text{Domestic} + \text{Foreign}$. | 0 violations across 1,190 rows | 0 violations (max diff $0.0$) | 🟢 **PASS** |
| **TC-22** | Physical CSV Alignment | Verify `fact_financials.csv` and `fact_loan_sectors.csv` have identical row-for-row alignment on disk. | Row N Date, Bank_ID, IDRSSD match 100% | 1,190 / 1,190 identical rows | 🟢 **PASS** |

---

### 6.3 Bug Reports & Remediations Log

During this Quality Assurance review cycle, 9 specific technical and data defects were identified, audited, and resolved:

#### Bug #1: Hardcoded File Path in `01_extract_market_api.py`
* **Severity:** High (DevOps / Portability)
* **Description:** Line 7 used `r"D:\Projects\EWS\EWS_SourceCode\..."`, which caused immediate runtime failure on team members' machines.
* **Resolution:** Replaced with dynamic relative resolution:  
  `BASE_DIR = os.path.dirname(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))`

#### Bug #2: Outdated PacWest Ticker Mapping in `01_extract_market_api.py`
* **Severity:** Medium (Market Data Integrity)
* **Description:** PacWest was mapped to `"BANC"`, pulling Banc of California post-merger price history rather than historical PacWest quotes.
* **Resolution:** Updated ticker entry to `"PACW"` aligned with the manual investing.com historical dataset.

#### Bug #3: Phantom Inactive Rows for First Republic Bank (`FRC`)
* **Severity:** High (Data Alignment)
* **Description:** FRC did not operate under an independent charter from 2008-Q1 to 2010-Q2. `04_extract_financials.py` generated 10 all-zero placeholder rows, causing row count mismatch (1,200 vs 1,190 in loans).
* **Resolution:** Added `if total_assets == 0.0: continue` check, dropping the 10 inactive quarters and perfectly synchronizing both fact tables to 1,190 active rows.

#### Bug #4: Structural Zero-Fill Poisoning on Pre-Basel III CET1
* **Severity:** High (Econometric Validity)
* **Description:** CET1 capital ratios did not exist before Basel III implementation (2014–2015). Call Reports filled empty fields with `0.0`, dragging down bank averages.
* **Resolution:** Replaced pre-2015 zeros with `np.nan` (`NULL` in MySQL), recovering 470 valid structural nulls.

#### Bug #5: Structural Zero-Fill on SI & WAL Uninsured Deposits
* **Severity:** High (Risk Metric Validity)
* **Description:** Silvergate (2008–2017) and Western Alliance (2008–2010) were exempt from filing Schedule RC-O memo 1. Zeros in uninsured deposits created false 0% fragility ratios.
* **Resolution:** Replaced missing uninsured deposits with `np.nan` for those specific exemption periods.

#### Bug #6: Missing Dimensional Attributes in MySQL Schema (`dim_bank`)
* **Severity:** Medium (Power BI Modeling)
* **Description:** `05_load_to_mysql.py` created `dim_bank` without `tier` and `tier_label`, preventing Power BI developers from slicing by bank vulnerability groups.
* **Resolution:** Added `tier INT` and `tier_label VARCHAR(50)` to `dim_bank` schema and populated directly from `config/banks.csv`.

#### Bug #7: Missing Macroeconomic Era in `dim_quarter`
* **Severity:** Low (Analytical Usability)
* **Description:** Quarters had no temporal grouping, requiring complex DAX grouping in Power BI.
* **Resolution:** Added `era VARCHAR(50)` attribute mapping each quarter to its macroeconomic regime (GFC, ZIRP, Normalization, COVID Surge, Rate Shock).

#### Bug #8: Cohort Table Inconsistency in `README.md`
* **Severity:** Low (Documentation)
* **Description:** The README cohort table omitted Regions Bank (RF) in Tier 3, reporting only 19 institutions.
* **Resolution:** Added Regions Bank to Tier 3, restoring the 20-bank cohort documentation.

#### Bug #9: Database Password Environment Variable Mismatch
* **Severity:** Medium (DevOps Onboarding)
* **Description:** README instructed teammates to define `DB_PASSWORD`, but scripts read `MYSQL_PASSWORD`.
* **Resolution:** Synchronized README instructions to `MYSQL_PASSWORD` matching `.env.example`.

#### Bug #10: Loan Sector Unearned Income Reconciliation & Physical CSV Sorting
* **Severity:** Medium (Regulatory Accounting & Usability)
* **Description:** In 266 bank-quarters, the sum of the 16 discrete RC-C loan sectors did not equal `Total_Loans` due to Schedule RC-C Line 10 Unearned Income (`RCFD2123`), and `fact_financials.csv` and `fact_loan_sectors.csv` were sorted under different ordering keys (`Bank_ID, Date` vs `Date, Bank_Name`), creating an apparent visual mismatch when inspected side-by-side in Excel.
* **Resolution:** Extracted `Unearned_Income` (`RCFD2123`) explicitly, added `Gross_Total_Loans` and `Unearned_Income` to `fact_loan_sectors.csv`, enforced $\text{Gross\_Total\_Loans} - \text{Unearned\_Income} \equiv \text{Total\_Loans}$ with 0 violations across all 1,190 quarters, and synchronized physical on-disk sorting to `(Date, Bank_ID)`.

#### Bug #11: Analytical View Cartesian Explosion on Loan Concentration (`vw_powerbi_loan_concentration`)
* **Severity:** Critical (Database Performance & Metric Accuracy)
* **Description:** In the initial analytical view definition, `fact_loan_balances` was joined directly to `fact_risk_metrics` without metric filtering or subquery aggregation. Because `fact_risk_metrics` contains 34 metric records per bank-quarter, each of the 16 loan sector records was multiplied 34 times, causing a Cartesian explosion from 19,040 rows to 647,360 rows and inflating total loan balances in Power BI by 34x.
* **Resolution:** Refactored `vw_powerbi_loan_concentration` to `LEFT JOIN` a pre-aggregated subquery isolating the 3 loan concentration metrics (`K2`, `K3`, `K4`). This restored the view to exactly 19,040 rows (1:1 with `fact_loan_balances`), eliminated loan balance multiplication, and reduced query latency by 95%.

---

### 6.4 Quantitative Risk Analytics QA Test Suite (`test_risk_metrics_qa.py`)

A secondary automated test suite validates the quantitative analytics engine, metric integrity, and Power BI SQL views:

| Test ID | Test Category | Validation Target | Pass Criteria | Status |
| :--- | :--- | :--- | :--- | :---: |
| **TC-AN-01** | Dimension Metadata | `dim_risk_metric` Completeness | Exactly 34 official Hazem metrics defined with non-empty attributes | **PASS** |
| **TC-AN-02** | Relational Star Schema | `fact_risk_metrics` Cardinality | Exactly 40,460 rows ($1,190 \times 34$) in MySQL & CSV | **PASS** |
| **TC-AN-03** | Wide Analytical Dataset | `fact_quarterly_risk_wide.csv` | Exactly 1,190 rows, 45 columns, sorted by `Date, Bank_ID` | **PASS** |
| **TC-AN-04** | SQL Analytical Views | 4 Power BI Analytical Views | Exact expected row counts (1,190 / 1,190 / 19,040 / 74,525) | **PASS** |
| **TC-AN-05** | Ground Truth Benchmarks | SVB Q4-2022 Forensic Targets | LFR $\approx 4.30$, C6 $\approx 1.65\%$, S1 $\approx 43.69\%$, L1 $\approx 94.36\%$, EWS $\ge 80$ (RED) | **PASS** |
| **TC-AN-06** | Mathematical Bounds | Composite EWS Score Bounds | All scores strictly in $[0, 100]$, alert levels strictly in GREEN/YELLOW/AMBER/RED | **PASS** |
| **TC-AN-07** | Relational Consistency | Loan View Balance Sum Integrity | $\sum(\text{View Loan Amount}) \equiv \sum(\text{Fact Loan Balances})$ ($0$ discrepancy) | **PASS** |
| **TC-AN-08** | Early Warning Lead Time | Supervisory Lead Time Horizon | SVB triggers critical **RED** alert by Q3 2022 ($\ge 2$ quarters ahead of crisis) | **PASS** |
| **TC-AN-09** | Systemic Generalization | 2022-Q4 Tier Separation Benchmark | 4 Casualties RED ($\ge 80$), 5 Survivors AMBER ($60-80$), G-SIBs Safe/Watchlist ($<60$) | **PASS** |

---

### 6.5 Power BI Semantic Model, DAX & PBIR Layout QA

In addition to the 31 Python/MySQL pipeline tests, all **9 standardized PBIR pages** underwent comprehensive schema, semantic-model, visual-geometry, and DAX calculation verification:

| QA Check Area | Scope Verified | Final Result |
| :--- | :--- | :---: |
| **PBIR Schema & Formatting Validation** | All 9 pages, `visualContainer/2.14.0`, valid visual enums (`rectangleRounded`, combo secondary `valueAxis`), valid filter configs, textbox height floor (`>= 34px`) | **0 Errors** |
| **Visual Layout & Overlap Audit** | All **210 visuals** across `1920 × 1080` canvases checked for bounding-box containment and zero overlap | **210 Visuals · 0 Overlaps** |
| **Semantic Model Binding Audit** | All **152 column & measure bindings** cross-checked against `.tmdl` schemas (`0` `HierarchyLevel`, `0` implicit ratio `Sum`s, `0` daily count bugs) | **152 Verified · 0 Defects** |
| **Global Slicer Sync & Navigation** | Cross-page slicer sync (`Sync_Group`, `Sync_Era`, `Sync_Bank`, `Sync_Quarter`) + valid top-right `Prev / HOME / Next` targets across Pages `01`–`09` | **9/9 Pages Synced** |

#### Power BI & DAX Bug Remediations Log (Bugs #12–#17)

* **Bug #12 — Implicit Ratio Summation (`57502.4%` & Table `Sum of C1/L3`):** Replaced implicit averages/sums on ratio columns with explicit dollar-weighted and RWA-weighted DAX measures (`DIVIDE(SUM(numerator), SUM(denominator))`) backed by 10 raw balance-sheet columns in `vw_powerbi_bank_risk_wide`.
* **Bug #13 — `--` Blanks on Quarter Slicer Changes & `All` Selection:** Eliminated hardcoded `2022-Q4` visual filters and updated all 31 snapshot measures in `_Measures.tmdl` to resolve `MaxQ = MAX(<fact_view>[quarter_id])` rather than `MAX(dim_quarter[quarter_id])`, preventing `2023-Q4` daily-market dates from blanking quarterly financial KPIs.
* **Bug #14 — Locked Page 09 (`09 - Bank Deep Dive`):** Removed the static SVB + `2022-Q4` page filter so examiners can interactively select any bank and quarter across all 16 metric cards.
* **Bug #15 — Scatter Reference Lines Ignored & Equal Dot Sizing:** Fixed missing `"expr"` wrappers, added `"selector": {"id": "0"}` and `"shadeColorMatchStroke": false` on `xAxisReferenceLine` (`60%` High-Risk Zone) / `y1AxisReferenceLine` (`1.0x`), added semantic `Group_Color_Hex` fills, and bound `KPI_Total_Assets_Latest` to bubble `Size`.
* **Bug #16 — Truncated `HOME` Pill & Combo Secondary Axes:** Fixed invalid `roundedRectangle` `tileShape`, widened the `HOME` navigation pill (`76px`), raised compact label heights above the `34px` floor, and migrated combo-chart secondary axes to valid `valueAxis` `sec*` properties.
* **Bug #17 — Silvergate `2008–2010` Score Saturation Audit:** Audited Silvergate `2008–2010` components in `fact_quarterly_risk_wide.csv`, confirming real saturation from elevated wholesale borrowings (`F1` `46.4%–57.0%`) and CRE share (`K3` `48.1%–60.4%`), and exposed `Indicators_Available` (`0–8`) in `vw_powerbi_bank_risk_wide` for full missing-indicator transparency.

---

### 6.6 Quality Certification & Readiness Sign-Off

The entire data engineering, quantitative risk analytics, MySQL warehouse, and 9-page Power BI semantic pipeline has achieved **100% compliance** across all **31 automated Python tests** (22 ETL + 9 Analytics), **PBIR schema & geometry checks (`0` errors, `210` visuals, `0` overlaps)**, and **empirical backtesting** (`4/4` casualties flagged RED ahead of collapse, **`0.0%`** false-alarm rate across all 11 control peers).

* **Lead QA Auditor:** Abdalatyf Ahmed Ibrahim (Student ID: 21169162 — Team Leader, Lead Data Architect & Lead QA Auditor)
* **Lead Financial Modeler:** Hazem Taha Hosny (Student ID: 21154651)
* **Lead UI/UX Designer & Storyboard:** Mohamed Lotfy Makram (Student ID: 21080880)
* **Power BI Team:** Ibrahim Mosleh Ibrahim (21167200 — Screens `01, 02, 08`), Mohamed Kamel Farouk (21035035 — Screens `03, 04, 09`), Omar Mohamed Abdulwahab (21172370 — Screens `05, 06, 07`)
* **Approved by:** Abdalatyf Ahmed Ibrahim (Team Leader)
