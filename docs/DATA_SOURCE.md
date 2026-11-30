# Data source, attribution, and interpretation

[Project overview](../README.md) | [Workbook](../data/DS620_POS_Source.xlsx) | [Academic report](../reports/DS620_POS_Report.pdf)

## Original sources

- **Publisher:** Saudi Central Bank (SAMA), *Weekly point of sale transactions*: https://sama.gov.sa/en-US/Statistics/Indices/pages/pos.aspx
- **Dataset host:** KAPSARC Data Portal, *Detailed point of sale transactions by sector and city*: https://data.kapsarc.org/explore/dataset/detailed-point-of-sale-transactions-by-sector-and-city/
- **Source terms:** https://www.sama.gov.sa/en-us/pages/privacypolicy.aspx

The submitted project documentation records the portal's **Public Domain** license label, SAMA attribution, and a metadata modification date of **3 September 2026**. This date is not the observation period. Source terms and attribution apply to the underlying statistics; a public repository does not by itself establish an additional license for the report, dashboard, or presentation.

## Fixed analytical snapshot

| Property | Value |
| --- | --- |
| Input file | `data/DS620_POS_Source.xlsx` |
| Worksheet | `POS_Raw` |
| Excel table | `POS_Data` |
| Source fields | `Starting date`, `Indicator`, `Sectors`, `City`, `value` |
| Original records | 14,168 |
| Date coverage | 29 June 2025 - 22 March 2026 |
| Observed weeks | 39 |

The workbook is the reproducible input. The portal can change independently of this repository. National, city, and main-sector aggregates are separate descriptions of the same POS activity and are not additive to one another. POS activity is not all consumer spending.

## Usage boundaries

The data do not provide a city-by-sector cross-tabulation. City comparisons are not population-adjusted. The matrix groups whole weeks by the week-start month; June 2025 and March 2026 have partial coverage. Residual categories and reconciliation differences are retained rather than silently removed or forced to balance.

The [model notes](PowerBI_Model_Notes.md) explain data quality, transformations, units, aggregation levels, and all documented DAX measures. The [report](../reports/DS620_POS_Report.pdf) contains the academic references and interpretation of the results.
