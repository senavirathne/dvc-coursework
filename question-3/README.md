# Question 3 · Reported hate incidents across U.S. jurisdictions

| File | Use |
| --- | --- |
| [Q3_Hate_Incident_Reports.twbx](Q3_Hate_Incident_Reports.twbx) | Editable Tableau dashboard and worksheets with an embedded 51-row Hyper extract |
| [Q3_Findings.pptx](Q3_Findings.pptx) | Six-slide policy and research briefing with speaker notes and editable charts |
| [hate_crimes.csv](data/hate_crimes.csv) | The coursework data with blank cells preserved, for reproducing checks |

## Explore the dashboard

Open the packaged workbook in **Tableau Desktop Public Edition** and select the **Hate incident reports** dashboard tab.

- **Measure for rank and relationships** switches between the FBI annual average and the SPLC ten-day series. The ranking panel sorts the paired jurisdictions from the highest selected rate to the lowest. Scroll to see the full list.
- **Jurisdictions** switches between all available jurisdictions and states only. This recalculates the sample size and both Pearson correlations when D.C. is removed.
- The comparison scatterplot shows the two sources together for each jurisdiction with both reported rates. Click a mark to highlight its jurisdiction across the charts. Hover for the underlying values. The three labeled cases are D.C., New Jersey and Iowa.

## Data preparation and method

The supplied spreadsheet contains 51 unique jurisdiction names, covering the 50 states and D.C. I checked the data rows against FiveThirtyEight’s published CSV, typed income as a whole number and kept Gini and the rates as decimals. The extract preserves every source row and blank. [FiveThirtyEight data and codebook](https://github.com/fivethirtyeight/data/tree/master/hate-crimes)

| Field | Definition and coverage |
| --- | --- |
| FBI | Average annual hate crimes reported to the FBI per 100,000 residents, 2010–2015. Hawaii is missing. |
| SPLC | Reports per 100,000 residents, November 9–18, 2016. Hawaii, North Dakota, South Dakota and Wyoming are missing. |
| Median household income | Median income in 2016 U.S. dollars. All 51 values are present. |
| Gini index | Income inequality in 2015 on a 0–1 scale. All 51 values are present. |
| Noncitizen share | Three blanks in Maine, Mississippi and South Dakota. This field is outside the analysis. |

The **Selected reported rate** calculation responds to the source parameter. **Paired reporting sample** keeps jurisdictions with both rate values for the comparison and rank views. **Selected reporting sample** uses the available rate for the relationship views. Both apply the D.C. parameter. The summary view uses Tableau’s `CORR` calculation with one row per jurisdiction, so each jurisdiction has equal weight and no level-of-detail expression is needed. [Tableau aggregate functions](https://help.tableau.com/current/pro/desktop/en-us/functions_all_categories.htm#aggregate-functions)

## Findings

1. **Rankings differed across sources.** Spearman’s ρ was 0.44 across 47 paired jurisdictions. New Jersey ranked 3rd in the FBI series and 45th in the SPLC series. Iowa ranked 45th and 8th, respectively. D.C. had the highest rate in both.
2. **Median household income had a modest positive association with both reported rates.** Pearson’s r was 0.32 for the FBI and 0.35 for SPLC. Among states only, the coefficients were 0.24 and 0.29.
3. **The relationship with income inequality was sensitive to D.C.** The Gini correlations were 0.42 for the FBI and 0.33 for SPLC with D.C. included. Among states only, they were 0.06 and −0.11.

The FBI and SPLC observations cover different periods and reporting channels. The SPLC report includes harassment and intimidation. Reporting coverage and willingness to report may affect patterns. These are historical, jurisdiction-level associations and cannot establish causation or identify individual risk. [FBI reporting by jurisdiction](https://ucr.fbi.gov/hate-crime/2015/topic-pages/jurisdiction_final), [SPLC Ten Days After report](https://www.splcenter.org/sites/default/files/com_hate_incidents_report_final.pdf)

## Verify and publish to Tableau Public

1. Open the `.twbx` in Tableau Desktop Public Edition. In **Hate incident reports**, check that both dropdowns and the jurisdiction highlighting respond. The summary should match these values.

   | Measure | Jurisdictions | n | Gini r | Income r |
   | --- | --- | ---: | ---: | ---: |
   | FBI annual average | Include D.C. | 50 | 0.42 | 0.32 |
   | FBI annual average | States only | 49 | 0.06 | 0.24 |
   | SPLC 10-day reports | Include D.C. | 47 | 0.33 | 0.35 |
   | SPLC 10-day reports | States only | 46 | −0.11 | 0.29 |

2. Return to **FBI annual average** and **Include D.C.** With the dashboard selected, choose **Server → Tableau Public → Save to Tableau Public**, sign in, and save as **Reported hate incidents across U.S. jurisdictions**. [Tableau Public publishing instructions](https://help.tableau.com/current/pro/desktop/en-us/publish_workbooks_tableaupublic.htm)
3. Open the published dashboard in a private browser window to verify it loads and the controls work without signing in. Copy the published link and add it to **Try it in Tableau** on slide 6. Submit the slide deck and packaged `.twbx` working file.

The extract and reported statistics were verified locally. The workbook still needs a desktop visual check and publication on the Tableau Public profile.

## Attribution

Source data compiled by FiveThirtyEight and distributed under CC BY 4.0. This coursework copy preserves the original fields, values and missing observations. The CSV export, Tableau dashboard and analysis were prepared for Question 3. [Dataset](https://github.com/fivethirtyeight/data/tree/master/hate-crimes), [original license notice](https://github.com/fivethirtyeight/data/blob/master/README.md), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
