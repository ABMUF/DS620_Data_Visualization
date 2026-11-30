# Saudi POS Insights - editable Power BI project

[Repository overview](../../README.md) | [Model notes](../../docs/PowerBI_Model_Notes.md) | [Saved PBIX](../DS620_POS_Project.pbix)

## Entry point and structure

Open `DS620_POS_Project.pbip` in Power BI Desktop. Keep it next to `DS620_POS_Project.Report/` and `DS620_POS_Project.SemanticModel/`; their relative project references remain intact.

The repository's saved dashboard is `../DS620_POS_Project.pbix`. The authoritative fixed input workbook is `../../data/DS620_POS_Source.xlsx`. The academic report and presentation are in `../../reports/` and `../../presentation/`; screenshot evidence is in `../../screenshots/`.

## Configure the input

The `POS_Source_File` parameter in the text model uses the generic example path `C:\DS620_Data-Visualization-\data\DS620_POS_Source.xlsx`, not a private author-specific path. In **Transform data > Home > Manage Parameters**, replace it with the actual full local path of the repository's `data/DS620_POS_Source.xlsx`. Select **Close & Apply**, then **Refresh**.

The input worksheet is `POS_Raw` and the Excel table is `POS_Data`. The same workbook feeds the national, city, and main-sector queries. No Python, R, live portal, or cloud credential is needed for this local-workbook workflow.

The local data cache (`cache.abf`) and user-local `localSettings.json` files are excluded from version control. A fresh PBIP checkout therefore needs data loaded. The model definitions, measures, report pages, navigation, and transformations are included. Use the saved PBIX for the existing dashboard snapshot.

## Read-only query definitions

| File under `DS620_POS_Project.SemanticModel/DAXQueries/` | Purpose |
| --- | --- |
| `01 Baseline.dax` | National, city, and sector baseline measures |
| `02 City and Period.dax` | Riyadh measures, titles, and insight for December 2025 |
| `03 Sector Insight.dax` | Scope, value, and insight with Others selected |
| `04 Model Metadata.dax` | Measure definitions and relationship-inspection guidance |

These are query definitions, not logs of successful executions. The [reproduction guide](../../docs/REPRODUCIBILITY.md) lists full-period benchmarks. The [model notes](../../docs/PowerBI_Model_Notes.md) document the 31 measures, unit conversions, relationships, selection behavior, and source reconciliation differences.

## Navigation and interpretation

The report follows **Overview > Cities > Sectors**. Month selection is synchronized across the three pages. Category selectors operate on the corresponding city or sector fact table. Clear slicers applies to current-page slicers and the synchronized Month selection, not all filter-pane settings or every selected chart mark.

National, city, and main-sector totals must not be added together. City shares use the official national denominator for the same selected dates. The sector trend is the sum of main categories, not the national series. Others is excluded only from the named-sector leader ranking. Monthly buckets use week-start dates and have partial boundary months.

## Saving changes

Edit through Power BI Desktop and retain the associated report/model folders when saving the PBIP. Save a separate PBIX when distributing an updated dashboard snapshot. The repository's original uploaded PBIX is not rewritten by this packaging step.
