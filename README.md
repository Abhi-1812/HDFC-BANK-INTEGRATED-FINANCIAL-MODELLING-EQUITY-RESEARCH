# HDFC Bank Integrated Financial Modelling & Equity Research

![Excel](https://img.shields.io/badge/Excel-Financial_Model-217346?logo=microsoftexcel&logoColor=white)
![PowerPoint](https://img.shields.io/badge/PowerPoint-Equity_Research_Deck-B7472A?logo=microsoftpowerpoint&logoColor=white)
![Status](https://img.shields.io/badge/Status-Portfolio_Project-12385E)

## Executive Summary

This repository contains a rebuilt, source-linked financial model and equity research presentation for HDFC Bank. The workbook combines audited historical financials, H1 FY27 reported performance, explicit Bear / Base / Bull assumptions, a residual income valuation, a justified price-to-book cross-check, and reconciliation checks.

The principal historical correction is the FY25 consolidated profit bridge. Profit attributable to HDFC Bank shareholders is ₹70,792.25 crore after deducting non-controlling interest once from profit before minority interest of ₹73,440.17 crore. The rebuild also separates consolidated forecast inputs from standalone operating disclosures.

The valuation output is highly assumption-sensitive. At the base assumptions of 14% cost of equity and 5% terminal growth, residual income value is ₹340.18 per share and justified P/B value is ₹315.62 per share, versus the NSE close of ₹876.45 on 18 December 2026. These are model outputs, not a price target or investment recommendation.

## Project Highlights

- Reconstructed the consolidated FY25 PAT bridge and corrected the NCI treatment.
- Added FY26 audited and H1 FY27 reported financials, with reporting period and consolidation scope identified.
- Built explicit Bear / Base / Bull earnings scenarios through FY29E.
- Valued the bank using residual income and justified P/B methods, with two-way cost of equity / terminal growth sensitivity.
- Included 52 workbook QA checks; the final delivered workbook recorded 52 passing checks and zero stored formula-error values.
- Documented forecast assumptions, dated market reference, official source links, model limitations, and recommended next research steps.

## Methodology

The forecast starts from reported consolidated figures through H1 FY27. FY27 H2 and FY28–FY29 assumptions are analyst estimates, not HDFC Bank guidance. Base-case drivers include NII, other income, operating expense, provisions, advances and deposits. Tax and non-controlling-interest assumptions are derived from the latest reported H1 FY27 period.

The valuation uses a residual income framework and justified P/B cross-check. The base case assumes 14% cost of equity and 5% terminal growth. Forecast ROE is below cost of equity, which results in negative residual income and modeled values below the dated market reference. The sensitivity table reflects that model mechanic; it should not be read as a general rule about how valuation responds to rates.

## 10-Slide Presentation

1. Cover and project scope
2. Q2 FY27 snapshot and standalone KPIs
3. FY25 audited PAT bridge correction
4. H1 FY27 operating and provision bridge
5. Bear / Base / Bull PAT scenarios
6. Base-case drivers and RBI context
7. Scenario valuation versus dated market price
8. Residual income sensitivity
9. Workbook architecture and control checks
10. Priority upgrades for an equity research sample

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
| [Reserve Bank of India MPC decision](https://rbi.org.in/scriptS/BS_PressReleaseDisplay.aspx?prid=64116) | 4 Dec 2026 | Repo-rate context; not mechanically translated into NIM |

## Repository Structure

```text
HDFC_Bank_Equity_Research_GitHub_Project/
├── README.md
├── HDFC_Bank_Equity_Research_Rebuild.xlsx
├── HDFC_Bank_Equity_Research_Rebuild.pptx
└── assets/
    └── images/
        ├── slide-01.png
        ├── slide-02.png
        ├── slide-03.png
        ├── slide-04.png
        ├── slide-05.png
        ├── slide-06.png
        ├── slide-07.png
        ├── slide-08.png
        ├── slide-09.png
        └── slide-10.png
```

## Repo Contents

- **Excel workbook:** rebuilt financial model, assumptions, forecast scenarios, valuation and checks.
- **PowerPoint deck:** 10-slide summary of the thesis framework, key corrections, scenarios and valuation.
- **Slide images:** PNG exports corresponding to each deck slide for GitHub previews.
- **Sources:** official filing, investor presentation, exchange quote and RBI links are listed above and in the workbook.

## Assumptions and Limitations

- Forecast values are analyst estimates and are not company guidance.
- The scenario model does not include a full repricing-bucket ALM / NIM engine, regulatory capital forecast, or detailed liquidity model.
- RBI policy-rate context is disclosed but not mechanically converted into a bank-specific earnings impact because repricing betas are not modeled.
- Residual income and justified P/B values depend on cost of equity, terminal growth, forecast ROE and the period/scope consistency of inputs.
- This is an educational portfolio project, not investment advice and not a guarantee of recruiting outcomes.

## Author

**Abhinav Dubey**

---

*Prepared as an independent equity research and financial modelling portfolio project.*
