# Order-to-Payment Data Reconciliation & Exception Report

![Power BI](https://img.shields.io/badge/Tool-Power%20BI%20Desktop-F2C811?logo=powerbi&logoColor=000000)
![DAX](https://img.shields.io/badge/Language-DAX-0078D4)
![Domain](https://img.shields.io/badge/Focus-MIS%20%7C%20Operations%20%7C%20PMO%20Reporting-1E3A5F)
![License](https://img.shields.io/badge/License-MIT-green.svg)

![Order-to-Payment Data Reconciliation & Exception Report Preview](dashboard_overview.jpg)

> **Note:** Replace `dashboard_overview.jpg` with your final exported Power BI Desktop canvas screenshot after verifying all reconciled KPI values and formatting rules listed in [`docs/pre_publish_qa_checklist.md`](docs/pre_publish_qa_checklist.md).

---

## 1. Business Problem

In order-to-payment operations, mismatches between expected net revenue and settled payouts create revenue leakage, delayed escalations, and manual spreadsheet-checking bottlenecks. This **Power BI** reporting solution centralizes payment exception tracking into one executive view so Operations, MIS, and Finance teams can:

* Track core order volume, expected net value, total leakage, and leakage ratio at a glance.
* Separate routine discrepancies from high-priority exceptions (`Monetary Exceptions`, `L3 Escalations`, and `Batch Short Credit`).
* Monitor monthly leakage trends against expected revenue to flag spike periods early.
* Break down leakage across `issue_type` categories to prioritize root-cause recovery.

---

## 2. Architecture & Data Model

* **Reporting Tool:** Microsoft Power BI Desktop
* **Formula Layer:** DAX (Data Analysis Expressions)
* **Canvas Layout:** 1280 × 720 (16:9 standard executive dark-navy 3-row grid)
* **Core Tables:**
  * `dim_date` — Calendar dimension powering monthly trend analysis (`Month`).
  * `recon_exceptions` — Exception-level reconciliation table containing `exception_type` and `issue_type` fields.

---

## 3. KPIs & Dashboard Visuals

### Row 1 — Core Financial KPIs
| KPI Measure | Purpose |
| :--- | :--- |
| **Total Orders** | Total volume of reconciled orders |
| **Expected Net** | Expected net value across orders |
| **Total Leakage** | Total unreconciled revenue leakage |
| **Leakage %** | Leakage expressed as a percentage of Expected Net |

### Row 2 — Exception Breakdown KPIs
| KPI Measure | Purpose |
| :--- | :--- |
| **Monetary Exceptions** | Count of monetary-category exceptions from `recon_exceptions[exception_type]` |
| **L3 Escalations** | High-priority Level-3 escalation count/tracking |
| **Batch Short Credit** | Short-credit exception tracking across settlement batches |

### Row 3 — Analytical Charts
* **Expected Net and Total Leakage by Month (Clustered Column Chart)** — Compares `Expected Net` and `Total Leakage` across `dim_date[Month]` to surface spike months and seasonal shifts.
* **Total Leakage by `issue_type` (Donut Chart)** — Distributes `Total Leakage` across exception categories in `recon_exceptions[issue_type]` so teams focus on the highest-impact causes first.

See [`dax/measures.dax`](dax/measures.dax) for documented DAX formulas and [`docs/dashboard_layout_spec.md`](docs/dashboard_layout_spec.md) for the exact `1280 × 720` pixel grid coordinates.

---

## 4. Operational Value & MIS Use Cases

* **Standardized Exception Monitoring:** Consolidates reconciliation KPIs into a single repeatable reporting layer instead of ad-hoc spreadsheet reviews.
* **Escalation Triage:** Gives PMO and Operations leads dedicated cards for `Monetary Exceptions`, `L3 Escalations`, and `Batch Short Credit`.
* **Root-Cause Prioritization:** Links monthly trend visibility with `issue_type` share so recovery teams address the largest leakage drivers first.

---

## 5. Repository Structure

```text
Order-to-Payment-Reconciliation-Report/
├── README.md                              # Project documentation & visual preview
├── dashboard_overview.jpg                 # Dashboard preview image
├── LICENSE                                # MIT License
├── .gitignore                             # Excludes temp files, raw private exports & OS clutter
├── dax/
│   └── measures.dax                       # Documented DAX measure reference & safe-zero patterns
├── docs/
│   ├── dashboard_layout_spec.md           # Exact 1280x720 3-row grid pixel specs & styling guide
│   └── pre_publish_qa_checklist.md        # Data accuracy & visual QA checklist before publishing
├── powerbi/
│   └── PUT_YOUR_PBIX_AND_PDF_HERE.txt     # Add your .pbix & exported .pdf report here
└── data/
    └── PUT_YOUR_EXTRACTED_DATA_HERE.txt   # Add cleaned/sample CSV, XLSX, or SQL files here
```

---

## 6. How to View & Run Locally

1. **Quick Preview (No Software Needed):** View `dashboard_overview.jpg` above or open the exported PDF inside `powerbi/` once added.
2. **Interactive Report:**
   * Download the `.pbix` file from `powerbi/`.
   * Open it in **Microsoft Power BI Desktop**.
   * Point the data source path to the extracted files inside `data/` (if prompted) and click **Refresh**.

> **Data Privacy Note:** Never commit confidential, production, or customer-identifiable payment files to a public repository. Use anonymized or sample datasets only.

---

## 7. Next Enhancements (Optional)

* Add interactive slicers for **Date Range / Month**, **Exception Type**, and **Issue Type**.
* Add a drill-through **Exception Details Table** page for line-item audit reviews.
* Publish an anonymized summary of verified **Key Findings** (top `issue_type` contributor and peak leakage month) right beneath Section 4 once final reconciliation numbers are confirmed.

---

**Author:** Nishant Kumar  
**GitHub:** [https://github.com/Nishant27203](https://github.com/Nishant27203)
