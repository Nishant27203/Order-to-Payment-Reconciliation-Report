# Pre-Publish QA Checklist

Run through these checks in **Power BI Desktop** before exporting your final PDF and screenshot to GitHub:

## 1. Measure & Calculation Verification
- [ ] Confirm `Expected Net`, `Total Leakage`, and `Monetary Exceptions` do not inadvertently return identical totals (verify table relationships, filter context, and aggregation fields).
- [ ] Verify `Leakage %` uses `DIVIDE([Total Leakage], [Expected Net], 0)` and is explicitly formatted as **Percentage (`0.00%`)** in **Measure tools**.
- [ ] Check `L3 Escalations` and `Batch Short Credit` so empty categories display `0` rather than `--` (using `COALESCE(..., 0)` or `+ 0`).
- [ ] Cross-check the **Donut Chart** (`Total Leakage by issue_type`) total against the **Total Leakage** KPI card and confirm no many-to-many join is double-counting rows.
- [ ] Verify that the sum of all monthly bars in **Expected Net & Total Leakage by Month** matches the Row 1 KPI totals.

## 2. Visual & Copy Polish
- [ ] Confirm legend labels contain clean business names only (no color names in parentheses).
- [ ] Confirm no truncated axis labels, clipped donut callouts (`152...`), or cut-off legend entries (`MISS...`, `PARTI...`, `SHOR...`).
- [ ] Ensure consistent currency symbol formatting across KPI cards, column chart Y-axis, and donut labels (or no symbol consistently if unit-agnostic).

## 3. Export & GitHub Upload Steps
- [ ] Save final `.pbix` (`Ctrl + S`) into `powerbi/Order-to-Payment-Reconciliation.pbix`.
- [ ] Export static preview via **File → Export → Export to PDF** into `powerbi/Order-to-Payment-Reconciliation.pdf`.
- [ ] Capture a clean screenshot of **only the Power BI report canvas** (`Win + Shift + S`) and replace `dashboard_overview.jpg` at the repo root.
- [ ] Extract your cleaned CSV/XLSX/SQL files (not `.zip`) into `data/`.
- [ ] Verify every file stays under GitHub's **25 MB** web upload limit.
