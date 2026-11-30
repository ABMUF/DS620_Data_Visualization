# Reproducing Saudi POS Insights

[Project overview](../README.md) | [Model notes](PowerBI_Model_Notes.md) | [Editable project](../powerbi/project/START_HERE.md)

## Input and software

The fixed input is [`data/DS620_POS_Source.xlsx`](../data/DS620_POS_Source.xlsx): worksheet `POS_Raw`, Excel table `POS_Data`, five fields, and 14,168 source records. The analysis covers 39 observed weekly start dates from 29 June 2025 to 22 March 2026. The workbook-based Power BI workflow has no Python, R, or live-portal dependency.

Use a compatible Power BI Desktop version to open the dashboard or editable project. Use a PDF reader, Word-compatible software, or PowerPoint-compatible software for the companion documents.

## Saved dashboard

Open [`powerbi/DS620_POS_Project.pbix`](../powerbi/DS620_POS_Project.pbix). This is the submitted saved dashboard. Navigate through Overview, Cities, and Sectors. In Desktop editing mode, button actions may require Ctrl+click.

## Reconnect and refresh

Set `POS_Source_File` to the full local path of `data/DS620_POS_Source.xlsx` through **Transform data > Home > Manage Parameters**, then select **Close & Apply** and **Refresh**. Do not rename the `POS_Data` table or the source fields.

The source path in the text-based PBIP is a generic example (`C:\DS620_Data-Visualization-\data\DS620_POS_Source.xlsx`) rather than a team member's private machine path. It must be adjusted to the actual download location. The saved PBIX is preserved unchanged; its source path can likewise be reconnected through the parameter.

The text project does not include the local `cache.abf` or user-local `localSettings.json`. On a new computer, open the PBIP, set the source parameter, and load the data. Do not interpret an initially empty model cache as an empty source workbook.

## Page controls

The Month (week-start) slicers share the date selection across pages. City and Sector selectors belong to their corresponding analytical pages. Clear slicers clears the current page's slicers, including its synchronized Month selection; it does not clear all Filters-pane settings or every chart-selection state. Deselect a selected chart mark, or click a blank area of that chart, to clear that chart selection.

All-city cards represent all 61 city categories and round to 100.00% of national value. Main-sector totals include 19 categories and can differ from the official national series. Named-sector leader text excludes Others only from that ranking. Week-start-month grouping is not exact calendar-month spending.

## Baseline values

| Metric | Expected full-period value |
| --- | ---: |
| National POS value | SAR 547.514908 billion |
| National transactions | 8.980716 billion |
| National average ticket | SAR 60.97 |
| Riyadh national-value share | 34.39% |
| Riyadh + Jeddah national-value share | 48.24% |
| Main-sector POS value | SAR 546.574143 billion |

These values are the workbook benchmarks documented by the project. The baseline applies with no date or category restrictions. The supplied screenshots show the full-period All-selection state; they are not a runtime test log for every filter combination or a refresh execution.

## Model and query sources

The [`SemanticModel`](../powerbi/project/DS620_POS_Project.SemanticModel/) folder contains TMDL definitions, transformations, relationships, measures, and four read-only DAX query files. Their contents are definitions, not recorded query results. The [model notes](PowerBI_Model_Notes.md) document calculations, units, and source reconciliation differences.

Keep the PBIP entry point next to its Report and SemanticModel folders. Preserve internal relative references. Report JSON and model files are versionable text; PBIX and Office deliverables are binary artifacts.

## File integrity

Workbook SHA-256:

```text
ce4756054356d6bd84649c3dd832108ff42ff93ed4c2cee47c27e0320339f75a
```

[`SHA256SUMS.txt`](../SHA256SUMS.txt) records the prepared package's file hashes. It excludes itself to avoid circular hashing. Git text normalization can alter line-ending bytes in text files; the original PBIX, workbook, Office documents, and screenshots are preserved byte-for-byte.

## References for operation

- [Power BI Desktop projects](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview)
- [Semantic-model folder and local cache behavior](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-dataset)
