# Saudi POS Insights

### DS620 - Data Visualization | Power BI

**A three-page visual story of Saudi point-of-sale activity: national trends, city concentration, and economic sectors.**

**Mansour Alzughaibi and Abdulrahman Almoufti**  
College of Computing and Informatics, Prince Musaid Bin Abdulrahman University  
Semester 1 - 2026/2027 | CRN 11656

[Power BI dashboard](powerbi/DS620_POS_Project.pbix) · [PDF report](reports/DS620_POS_Report.pdf) · [Presentation](presentation/DS620_POS_Presentation.pptx) · [Model notes](docs/PowerBI_Model_Notes.md)

![Saudi POS Insights: national Overview dashboard](screenshots/01_Overview.png)

## Project at a glance

| Scope | Details |
| --- | --- |
| Observation period | 29 June 2025 - 22 March 2026 |
| Observed weeks | 39 |
| Source dataset | 14,168 records and five fields |
| Geographic scope | 60 named cities and the residual Others category |
| Sector scope | 19 main categories, including Others |
| Tool | Microsoft Power BI Desktop |
| Audience | Economic analysts, retail planners, and public-sector decision-makers |

We ask: **How did POS activity vary over time, where was it concentrated, and did value and transaction count identify the same priorities?**

This is a fixed historical snapshot, not a complete calendar year or a live spending monitor. POS activity is not all consumer spending.

## Main findings

| Metric | Full-period result |
| --- | ---: |
| National POS value | SAR **547.514908 billion** |
| National transactions | **8.980716 billion** |
| Average ticket | SAR **60.97** |
| Riyadh's share of national POS value | **34.39%** |
| Riyadh + Jeddah share of national POS value | **48.24%** |
| Highest weekly POS value | SAR **17.016822 billion**, week starting **28 December 2025** |

**Food & Beverages** leads POS value among named sectors, while **Restaurants & Cafe** leads transaction count. The residual **Others** category is excluded only from this named-sector ranking, not from the source data or all-category totals. Source aggregates at national, city, and main-sector levels remain separate; their small reconciliation differences are documented in the [model notes](docs/PowerBI_Model_Notes.md).

## Dashboard story

| Page | Question | Main views |
| --- | --- | --- |
| **Overview** | What is happening nationally? | National KPIs, weekly value/count trends, city comparison, selected-period insight |
| **Cities** | Where is POS activity concentrated? | City ranking, weekly trend, value-volume scatter, scoped KPIs, city insight |
| **Sectors** | Which economic activities drive POS spending? | Main-sector ranking, weekly trend, scatter, week-start-month matrix, sector insight |

### Cities

![Cities page: geographic concentration, scoped KPI cards, and value-volume relationship](screenshots/02_Cities.png)

### Sectors

![Sectors page: named-sector comparisons, weekly trend, and month grouping](screenshots/03_Sectors.png)

The images show the full-period **All**-selection state. Open the PBIX for the interactive report. Month selection is synchronized across pages; City and Sector selectors apply to their respective pages. Clear slicers clears current-page slicers, including the synchronized Month selection, but does not reset every Filters-pane setting or chart selection.

## Files and downloads

| Deliverable | File |
| --- | --- |
| Saved Power BI dashboard | [DS620_POS_Project.pbix](powerbi/DS620_POS_Project.pbix) |
| Editable Power BI project | [Project guide](powerbi/project/START_HERE.md) · [PBIP entry point](powerbi/project/DS620_POS_Project.pbip) |
| Academic report | [PDF](reports/DS620_POS_Report.pdf) · [Word](reports/DS620_POS_Report.docx) |
| Presentation | [PowerPoint](presentation/DS620_POS_Presentation.pptx) |
| Fixed source dataset | [Excel workbook](data/DS620_POS_Source.xlsx) |
| Model and DAX documentation | [PowerBI_Model_Notes.md](docs/PowerBI_Model_Notes.md) |
| Reproduction and operating guide | [REPRODUCIBILITY.md](docs/REPRODUCIBILITY.md) |
| Source attribution and scope | [DATA_SOURCE.md](docs/DATA_SOURCE.md) |
| File-integrity manifest | [SHA256SUMS.txt](SHA256SUMS.txt) |

```text
DS620_Data-Visualization-/
|-- README.md
|-- CITATION.cff
|-- .gitignore
|-- .gitattributes
|-- SHA256SUMS.txt
|-- data/
|   `-- DS620_POS_Source.xlsx
|-- docs/
|   |-- PowerBI_Model_Notes.md
|   |-- REPRODUCIBILITY.md
|   `-- DATA_SOURCE.md
|-- reports/
|   |-- DS620_POS_Report.docx
|   `-- DS620_POS_Report.pdf
|-- presentation/
|   `-- DS620_POS_Presentation.pptx
|-- screenshots/
|   |-- 01_Overview.png
|   |-- 02_Cities.png
|   `-- 03_Sectors.png
`-- powerbi/
    |-- DS620_POS_Project.pbix
    `-- project/
        |-- START_HERE.md
        |-- DS620_POS_Project.pbip
        |-- DS620_POS_Project.Report/
        `-- DS620_POS_Project.SemanticModel/
```

## Open the project

1. Download or clone the **whole repository**, then extract it to a local folder.
2. Open `powerbi/DS620_POS_Project.pbix` in a compatible **Power BI Desktop** release. The PDF and screenshots provide a static alternative.
3. To refresh the data, set **Transform data > Home > Manage Parameters > POS_Source_File** to the full local path of `data/DS620_POS_Source.xlsx`.
4. Select **Close & Apply**, then **Refresh**. Keep the worksheet `POS_Raw`, the Excel table `POS_Data`, and the field names unchanged.

For editable model/report sources, open `powerbi/project/DS620_POS_Project.pbip` and follow its [project guide](powerbi/project/START_HERE.md). Machine-specific caches are not versioned, so the PBIP model needs its source path configured and data loaded on a new computer. The saved PBIX remains the ready-to-open dashboard artifact.

## Interpretation boundaries

- National, city, and sector aggregates describe the same activity at different levels; do **not** add these totals together.
- There is no city-by-sector cross-tabulation, and city totals are not adjusted for population.
- Monthly columns group whole weeks by their **starting date**. June 2025 and March 2026 are partial; these are not exact calendar-month totals.
- Average ticket is a **ratio of totals**, not an unweighted average of weekly averages. Correlation is descriptive, not causal.
- A later download from the source portal can contain revisions or additional observations and is not necessarily the same dataset snapshot.

## Sources, attribution, and contributions

The statistics are published by the **Saudi Central Bank (SAMA)** and distributed through the **KAPSARC Data Portal**. See [data attribution and terms](docs/DATA_SOURCE.md) and the academic report for the project references. The data publisher's terms are distinct from the authors' project materials; no new open-source license is asserted here.

| Team member | Contribution |
| --- | --- |
| **Abdulrahman Almoufti** | Data preparation, Power BI dashboard development, and data analysis |
| **Mansour Alzughaibi** | Academic report writing and presentation preparation |

We acknowledge SAMA and KAPSARC, the academic sources cited in the report, and AI-assisted support for selected DAX expressions, documentation editing, and presentation preparation. [CITATION.cff](CITATION.cff) provides a citation for this project; cite the original statistics separately when using the dataset.
