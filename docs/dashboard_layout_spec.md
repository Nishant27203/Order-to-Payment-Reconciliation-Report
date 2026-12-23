# Dashboard Layout Specification (1280 × 720 Canvas)

Standard 16:9 Power BI Desktop executive layout using a **3-row grid** with uniform `24 px` left/right outer margins, `16 px` top/bottom outer margins, and `16 px` gaps between every visual.

## Grid Wireframe

```text
+-------------------------------------------------------------------+
|  Reconciliation & Leakage Overview (Title Banner)                 |
+---------------+---------------+---------------+-------------------+
| Total Orders  | Expected Net  | Total Leakage | Leakage %         |
+---------------+---------------+---------------+-------------------+
| Monetary Exceptions   | L3 Escalations        | Batch Short Credit|
+---------------------------------------+---------------------------+
|                                       |                           |
|   Expected Net and Total Leakage      |   Total Leakage           |
|   by Month (Column Chart — ~62%)      |   by issue_type           |
|                                       |   (Donut Chart — ~38%)    |
|                                       |                           |
+---------------------------------------+---------------------------+
```

## Exact Pixel Coordinates

Open **Format → General → Properties** for each visual and apply these **Size** and **Position** values:

| Visual | X (Horizontal) | Y (Vertical) | Width (W) | Height (H) |
| :--- | :---: | :---: | :---: | :---: |
| Title Text Box (`Insert → Text box`) | 24 | 16 | 1232 | 52 |
| **Total Orders** (KPI Card) | 24 | 84 | 296 | 100 |
| **Expected Net** (KPI Card) | 336 | 84 | 296 | 100 |
| **Total Leakage** (KPI Card) | 648 | 84 | 296 | 100 |
| **Leakage %** (KPI Card) | 960 | 84 | 296 | 100 |
| **Monetary Exceptions** (KPI Card) | 24 | 200 | 400 | 92 |
| **L3 Escalations** (KPI Card) | 440 | 200 | 400 | 92 |
| **Batch Short Credit** (KPI Card) | 856 | 200 | 400 | 92 |
| **Expected Net & Total Leakage by Month** (Column) | 24 | 308 | 756 | 396 |
| **Total Leakage by `issue_type`** (Donut) | 796 | 308 | 460 | 396 |

## Styling Guidelines

* **Canvas Theme:** Dark navy background (Power BI `Design → Theme gallery`).
* **Title Banner:** Transparent text box, crisp white `18–20 pt` bold font (`Segoe UI` or `DIN`).
* **KPI Cards:** Rounded corners (`8 px`), clean hierarchy (Row 1 slightly taller than Row 2), minimal borders.
* **Clustered Column Chart:** Cool blue/teal for `Expected Net`, coral/amber/muted red for `Total Leakage`; legend at **Top left**; subtle horizontal gridlines; X-axis showing `Month` only from `dim_date` (Year/Quarter removed).
* **Donut Chart:** Legend at **Bottom center** with full category names (no truncation); detail labels formatted as **Data value + percent of total**.
