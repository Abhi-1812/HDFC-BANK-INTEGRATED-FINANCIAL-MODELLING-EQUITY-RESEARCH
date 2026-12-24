# HDFC Bank Integrated Financial Modelling & Equity Research

![Excel](https://img.shields.io/badge/Excel-10--Sheet_Financial_Model-217346?logo=microsoftexcel&logoColor=white)
![PowerPoint](https://img.shields.io/badge/PowerPoint-10--Slide_Equity_Research_Deck-B7472A?logo=microsoftpowerpoint&logoColor=white)
![Status](https://img.shields.io/badge/Status-Portfolio_Project-12385E)

## Executive Summary

This repository contains a rebuilt, source-linked financial model and equity research presentation for **HDFC Bank**. The workbook combines audited historical financials, Q2/H1 FY27 limited-review performance, explicit **Bear / Base / Bull** assumptions, a **CAPM-driven Residual Income valuation**, a **Justified Price-to-Book** cross-check, **executive charts**, and **52 automated reconciliation checks**.

The principal historical correction is the **FY25 consolidated profit bridge**: profit attributable to HDFC Bank shareholders is **₹70,792.25 crore** after deducting non-controlling interest (**₹2,647.92 crore**) once from profit before minority interest of **₹73,440.17 crore**. The rebuild also enforces strict scope separation between consolidated financial statements and standalone banking KPIs (NIM, GNPA, CET1, CRAR).

At the CAPM base cost of equity of **12.20%** (`6.80%` 10Y India G-Sec + `0.90` Beta × `6.00%` India ERP) and **5.0%** terminal growth, base-case Residual Income value is **₹430.97 per share** (Bear: **₹239.94**, Bull: **₹582.87**) and Justified P/B value is **₹394.53 per share**, compared against the dated NSE close of **₹876.45** on 18 December 2026 (`2.22x` opening book value). These outputs are scenario-based model estimates, not a price target or investment recommendation.

## Project Highlights

- **Audited FY25 PAT Reconciliation:** Reconstructed the consolidated FY25 profit bridge, resolving a ₹2,647.92 crore minority-interest double-deduction and flagging an H1 period-wording conflict in HDFC Bank's Q2 FY27 Form 6-K filing.
- **Current Filings & Strict Scope Discipline:** Integrated FY26 audited and Q2/H1 FY27 limited-review consolidated financials while isolating standalone operating/capital disclosures (`3.32%` NIM, `1.11%` GNPA, `17.1%` CET1).
- **Dynamic 3-Statement Linkages:** Built explicit Bear / Base / Bull forecasts through FY29E with Fixed Assets linked to `Capex – D&A`, transparent cash-flow reconciliation, and native executive summary charts.
- **CAPM Bank Valuation & Sensitivity:** Valued HDFC Bank using Residual Income and Justified P/B methods anchored to a **12.20% CAPM Cost of Equity**, with a fully dynamic two-way sensitivity grid (`10.2%–14.2%` CoE × `4%–6%` terminal growth) recalculating both equity charges and discount factors.
- **Automated QA Governance:** Built **52 automated `PASS/FAIL` reconciliation controls** (`Checks` tab) recording **52 / 52 passing checks** and **0 formula errors** across the workbook, backed by a primary-source register (`S1`–`S7`).

## Methodology

The forecast starts from reported consolidated figures through **H1 FY27 (30 Sep 2026)**. FY27 H2 and FY28E–FY29E drivers (NII, other income, operating expenses, provisions, advances, and deposits) are explicit analyst estimates, not HDFC Bank guidance. Tax (`24.95%`) and minority-interest (`4.71%`) ratios are calibrated from H1 FY27 actuals, and Fixed Assets roll forward from `Capex – D&A`.

Valuation uses bank-appropriate equity methods—**Residual Income (RIM)** and **Justified P/B**—rather than Enterprise DCF/WACC. Cost of Equity is derived via CAPM (`12.20%` base). The two-way sensitivity table dynamically updates both the annual equity charge and discount rate across `10.2%–14.2%` CoE and `4%–6%` terminal growth, confirming that higher Cost of Equity consistently reduces intrinsic value (`₹605.76 → ₹430.97 → ₹332.29` at `5%` terminal growth).

## 10-Slide Presentation

1. Cover and project scope
2. Q2 FY27 snapshot and standalone KPIs
3. FY25 audited PAT bridge correction
4. H1 FY27 operating and provision bridge
5. Bear / Base / Bull PAT scenarios
6. Base-case drivers and RBI context
7. Scenario valuation versus dated market price (CAPM 12.20%)
8. Residual income valuation sensitivity
9. Model architecture and control checks
10. Key catalysts, risks and quarterly monitorables

### Slide Gallery

| Slide | Preview | Slide | Preview |
|---|---|---|---|
| 01 | ![Slide 1](assets/images/slide-01.png) | 02 | ![Slide 2](assets/images/slide-02.png) |
| 03 | ![Slide 3](assets/images/slide-03.png) | 04 | ![Slide 4](assets/images/slide-04.png) |
| 05 | ![Slide 5](assets/images/slide-05.png) | 06 | ![Slide 6](assets/images/slide-06.png) |
| 07 | ![Slide 7](assets/images/slide-07.png) | 08 | ![Slide 8](assets/images/slide-08.png) |
| 09 | ![Slide 9](assets/images/slide-09.png) | 10 | ![Slide 10](assets/images/slide-10.png) |

## Official Sources

| Source | Period / publication date | Use in project |
|---|---|---|
| [HDFC Bank consolidated Q2 and H1 FY27 results](https://www.sec.gov/Archives/edgar/data/1144967/000119312526424680/d166042dex99.htm) | Quarter and half year ended 30 Sep 2026; approved 17 Oct 2026 | Latest consolidated results and H1 comparison |
| [HDFC Bank Q2 FY27 earnings presentation](https://www.hdfc.bank.in/content/dam/hdfcbankpws/in/en/pdf/about-us/financial-results/2026-2027/quarter-2/q2fy27-earnings-presentation.pdf) | Q2 FY27 | Standalone operating KPIs, including NIM, GNPA and capital ratios |
| [HDFC Bank audited FY25 consolidated results](https://www.hdfc.bank.in/tamil/content/dam/hdfcbankpws/in/en/pdf/financial-results/2024-2025/quarter-4/financial-results-for-the-quarter-and-year-ended-March-31-2025.pdf#page=9) | Year ended 31 Mar 2025; approved 19 Apr 2025 | Audited FY25 profit bridge and historical reconciliation |
| [HDFC Bank FY25 Annual Report](https://www.hdfc.bank.in/content/dam/hdfcbankpws/in/en/pdf/annual-reports/2024-25/HDFC_Bank_Annual_Report_2024_25-310202.pdf#page=442) | FY2024–25 | Audited annual-report context |
| [NSE HDFC Bank quote](https://www.nseindia.in/get-quote/equity/HDFCBANK/Hdfc-Bank-Ltd) | Market close dated 18 Dec 2026 | ₹876.45 market reference used in valuation comparison |
| [Reserve Bank of India MPC decision](https://rbi.org.in/scriptS/BS_PressReleaseDisplay.aspx?prid=64116) | 4 Dec 2026 | Repo-rate context (`6.00%`); not mechanically translated into NIM |

## Repository Structure

```text
HDFC_Bank_Equity_Research_GitHub_Project/
├── README.md
├── HDFC_Bank_Equity_Research_Rebuild.xlsx
├── HDFC_Bank_Equity_Research_Rebuild.pptx
└── assets/
    └── images/
        ├── slide-01.png
        ├── ...
        └── slide-10.png
```

## Assumptions and Limitations

- Forecast values are analyst estimates and are not HDFC Bank management guidance.
- The model does not include a full repricing-bucket ALM / NIM engine, standalone regulatory RWA/CET1 forecast, or sum-of-the-parts (SOTP) valuation of insurance and AMC subsidiaries.
- RBI policy-rate context (`6.00%` repo) is disclosed without mechanical NIM translation because bank-specific repricing betas are not disclosed.
- This is an independent educational portfolio project and does not constitute investment advice.

## Author

**Abhinav Dubey**  
*Financial Modelling, Equity Research & Business Analytics Portfolio*
