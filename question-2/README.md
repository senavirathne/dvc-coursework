# Question 2 — Climate conditions and disaster impacts

How do climate conditions and reported disaster impacts differ across countries, and how do those impacts relate to income and economic growth?

## Open the project

1. Clone the repository or download the ZIP and extract it. Keep the `.pbip`, `.Report`, and `.SemanticModel` paths together. Use a short path on Windows, such as `C:\DVC`, to avoid the Windows path-length limit.
2. Open [ClimateEconomy.pbip](ClimateEconomy.pbip) in a current version of [Power BI Desktop for Windows](https://learn.microsoft.com/power-bi/fundamentals/desktop-get-the-desktop).
3. Select **Home → Refresh** to load the included snapshots into the semantic model. The project does not rely on an on-disk Power BI data cache. The default `UseRepositoryData = false` reads the two IMF extracts embedded in the query definitions.
4. Check **Climate trends**, **Income and impacts**, and **Land cover**. The country and region filters apply on each page. Snapshot selectors default to 2024 for income and impacts and 2022 for land cover. Select a country mark to inspect the related view. Use the report navigation buttons or the default page tabs.
5. Use **File → Save as**, choose **Power BI file (`.pbix`)**, and save `Q2_Climate_and_Economy.pbix`. Submit it with the [six-slide findings deck](Q2_Findings.pptx).

The `.pbip` contains the authored report and model. Power BI Desktop builds the `.pbix` once it processes the project.

## Data selection

The annual sample covers Australia, Bangladesh, Brazil, Canada, China, Ethiopia, France, Germany, India, Japan, Kenya, Mexico, Nigeria, the Philippines, South Africa, Sri Lanka, and the United States. It spans six geographic regions and includes economies with a wide range of income levels. A fixed 2000–2024 window provides enough history to compare annual changes and avoids using older years for which disaster coverage may be less comparable. The sample is purposive.

| IMF source | Extract | Role |
|---|---|---|
| [Climate Change Indicators 4.0.1](https://data.imf.org/Datasets/CCI) | [cci_climate_raw.csv](data/cci_climate_raw.csv), 153 series | Climate conditions, reported disasters and people affected, land area, land cover |
| [World Economic Outlook, October 2026](https://data.imf.org/datasets/WEO) | [weo_economic_raw.csv](data/weo_economic_raw.csv), 51 series | GDP per person in constant 2021 PPP dollars, population in millions, real GDP growth in percent |

CCI includes `AMGST_dC`, `NDT_NUM`, `NDF_NUM`, `TAPY_NUM`, and `LA_1000HA` with `NA` (not applicable). The land-cover indicators are `LC_CAII_IX` and `LC_AS_1000HA` with `CA` (climate altering), `LC_TCA_1000HA` with `CR` (climate regulating), and `LC_TBL_1000HA` with `CN` (climate neutral). The extracts retain the specified versions and the 25 annual columns. Source blanks and published zeros are distinct. Series codes are unique.

## Power Query and model

1. `ReadWide` reads the CSV, promotes its header, and limits the query to the declared countries and annual rows. `ClimateWide` and `EconomyWide` apply the indicator and classification choices.
2. `ToAnnualFact` keeps the country key, indicator key, and 25 year columns. It wraps year values before unpivoting so Power Query keeps rows with a null observation. It expands the values, converts nonempty observations to numbers, types year as a whole number, and checks the fact grain for duplicate or missing keys.
3. The facts share `Country` and `Year` dimensions. Separate indicator dimensions carry the IMF labels, classifications, and scales. Relationships filter from dimensions to facts. `Snapshot Year` is disconnected so a single-year comparison can sit beside a trend covering the full period.

```mermaid
flowchart TD
    C[Country] --> CF[Climate Fact]
    C --> EF[Economic Fact]
    Y[Year] --> CF
    Y --> EF
    CI[Climate Indicator] --> CF
    EI[Economic Indicator] --> EF
```

| Check | Expected from the supplied snapshot |
|---|---:|
| Climate fact rows | 3,825 = 17 × 9 × 25 |
| Economic fact rows | 1,275 = 17 × 3 × 25 |
| Nonblank climate observations | 3,594 |
| Nonblank economic observations | 1,275 |
| Duplicate country–indicator–year keys | 0 in each fact |
| Climate annual observation gaps | 12 total disaster, 12 people affected, 54 flood, 17 land area, 34 per land-cover series |

## Measures and findings

- **Climate conditions.** The country-average temperature anomaly was 0.85 °C in 2000–2009 and 1.41 °C in 2015–2024. The average was 1.96 °C in 2024. Each country has equal weight. The series uses a 1951–1980 baseline.
- **Disaster impacts and income.** People affected per 100,000 equals the IMF count divided by (WEO population in millions × 10). The scatter plot shows GDP per person against `log10(1 + rate)` so small and large rates are visible. The table and tooltips show the original rates. Spearman's rank correlation across matched 2024 observations is **−0.80** (17 countries). Bangladesh and the Philippines had about 28,746 and 24,971 reported affected per 100,000, respectively. In 2018, the association was −0.26 across 16 matched countries. Real GDP growth appears in the country table and scatter tooltips.
- **Land cover.** Divide each area indicator by total land area for the same country and year. Japan had about 68.9% tree cover in 2022, compared with 6.9% in South Africa. All 17 countries' climate-altering index values equal 100 in 2015. Compare the index as change from that baseline, and use area shares for levels. Total land area runs through 2023 and the four cover series run through 2022.

A reported disaster count or affected-person count can be missing because the source supplies no observation. The model preserves those gaps. The affected-person series may count effects of multiple events in one year. Exposure, severity, and reporting can influence the association with GDP. WEO identifies population after FY2012/13 for India, 2012 for Nigeria, and 2019 for Kenya as IMF estimates. Those values are kept as published. Review the [WEO data availability notes](https://data.imf.org/Datasets/WEO/Frequently-Asked-Questions) for reporting vintages.

## Publish and refresh in Power BI Service

The Desktop route delivers the `.pbix` required for submission. Use your school or work Power BI account and a workspace you can publish to.

1. Once the two CSVs are available in the public GitHub repository, set **Home → Transform data → Edit parameters → UseRepositoryData** to `true` in Desktop. The web mode reads the two same-name CSVs from the repository's `question-2/data` folder. If prompted for GitHub credentials, choose **Anonymous** and **Public**. Apply the changes, run **Refresh**, and save the `.pbix` again.
2. Select **Home → Publish** and pick the intended Power BI workspace. Open the report in [Power BI Service](https://app.powerbi.com/) and test the filters and comparison-year controls. If the submission requires a separate dashboard item, open a report page in edit mode and use [Pin to a dashboard → Pin live page](https://learn.microsoft.com/power-bi/create-reports/service-dashboard-pin-live-tile-from-report). The full report remains the main navigation experience.
3. In the Service workspace, open the **semantic model → Settings**. Under **Data source credentials** or **Gateway and cloud connections**, use an anonymous cloud connection for `raw.githubusercontent.com`. Select **Refresh now** and verify success in **Refresh history**.
4. Use [scheduled refresh](https://learn.microsoft.com/power-bi/connect-data/refresh-scheduled-refresh) weekly if the workspace offers scheduling. This will pick up replacement extracts after source revisions. The IMF publishes WEO twice a year, in April and October, and revises CCI series on their own release schedules. After a relevant release, replace the two repository files with new IMF extracts using the same rows, columns, scales, and historical period. Verify refresh history and review any findings affected by revisions. Use a refresh after each replacement if the workspace uses on-demand refresh.
5. Submit the `.pbix`, findings deck, and Service link as requested by the course. Capture the report and successful refresh history as deployment evidence if needed.

If your organization has a Fabric-capacity workspace with GitHub integration enabled, you can sync the `main` branch and `question-2` folder into that workspace to create the report and semantic model. Check the two items, configure the data source and run a refresh. Use Desktop to produce the course's `.pbix` file. [Fabric Git integration requirements](https://learn.microsoft.com/fabric/cicd/git-integration/git-get-started)

The repo's data are sourced from the IMF and reproduced for noncommercial academic use. See [IMF copyright and terms](https://www.imf.org/en/About/copyright-and-terms). The cover image was generated for this presentation and depicts an illustrative landscape.
