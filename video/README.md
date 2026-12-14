# Project Video Demonstration — Financial Risk EWS

**GitHub Folder:** https://github.com/abdalatyf/Financial_Risk_EWS/tree/main/video  
**Track:** DEPI Round 5 — Professional Data Analyst (`Group BNS5_DAT3_S1`)

This folder hosts the recorded **~4-minute Video Demonstration** for the **Financial Risk Early Warning System (EWS)** graduation project.

## Video Walkthrough Outline
1. **Executive Overview & Crisis Paradox (`0:00 – 0:35`):** Summary of the March 2023 regional banking crisis across `1,190` bank-quarters (`Q1 2008 – Q4 2022`, no 2023 data used in scoring).
2. **Data Pipeline, Star Schema & QA Suite (`0:35 – 1:25`):** Modular Python ETL ingestion (`FFIEC Call Reports`, `FRED`, `Yahoo Finance`), MySQL Star Schema (`6` dimensions, `3` facts, `4` views), and live execution of the **`31 / 31`** automated test suite.
3. **Power BI Executive Suite — Screens 01 & 02 (`1:25 – 2:25`):** Systemic risk heatmap across 20 banks (`$4,023.7B` domestic / `$4,611.1B` consolidated uninsured deposits; `$228.5B` aggregate HTM losses) and Funding Vulnerability Map (`L1 >= 60%`, `L3 >= 1.0x`).
4. **Capital Illusion, Empirical Backtest & Deep Dive — Screens 04, 08 & 09 (`2:25 – 3:15`):** Pre-tax HTM-adjusted Tier 1 capital (`SVB C6 = 1.65%` vs `15.26%` bank-level CET1), `4 / 4` casualties flagged RED (`1 to 5 quarters` ahead of failure/wind-down), `0.0%` (`0 / 660`) RED bank-quarters among `11` sound peers, and the 16-KPI Bank Deep Dive view.
5. **Governance, Limitations & Repository (`3:15 – 4:00`):** Feature-branch team workflow, explicit methodological limitations, and repository tour.

## Upload Reminder
* Place the final `.mp4` recording (recommended: `Financial_Risk_EWS_Demo.mp4`, `1920 × 1080`, `30 fps`) in this folder.
* Note on file size: GitHub browser uploads support files up to **25 MB**; pushing via Git CLI (`git push origin main`) supports files up to **100 MB**.
