# Question 1 · Dashboard design for exploration

| Deliverable | Contents |
| --- | --- |
| [Q1_Dashboard_Design.pptx](Q1_Dashboard_Design.pptx) | Ten slides with answers, before-and-after images, and sources in the speaker notes |
| [Q1_Temperature_Dashboard_Redesign.twbx](Q1_Temperature_Dashboard_Redesign.twbx) | Editable **Before** and **After** dashboards, four worksheets, and an embedded data extract |
| [temperature_anomalies.csv](data/temperature_anomalies.csv) | 425 annual observations for 17 countries from 2000 through 2024 |
| [Before preview](previews/before.png) and [After preview](previews/after.png) | Layout previews generated from the workbook data |

## How the work answers Question 1

- **1(a), slides 2–4.** A shared scale helps compare magnitudes. One accent draws attention to the selected country. Proximity and a common region connect each control with the relevant chart. Text identifies the selected country and keeps the units visible.
- **1(b), slides 5–7.** The comparison covers filters, highlighting, tooltips, drill and navigation in Tableau, Power BI, and Google Data Studio, formerly Looker Studio. It shows how unclear scope, nested details and hover dependence can add effort. [Google Data Studio naming](https://docs.cloud.google.com/data-studio/welcome)
- **1(c), slides 8–10.** The original dashboard uses an intentionally unsuitable pie and overlapping country lines. The redesign uses sorted bars for a single year and a focused time series for one country. The deck explains the expected effects and gives two tasks to test them.

Both designs use the same annual surface temperature anomaly series, `AMGST_dC`. An anomaly is in °C relative to the 1951–1980 climatology for that country. The CSV is a long-format subset of the official IMF data used in Question 2. It retains the reported values. Short country labels are paired with ISO codes. [IMF Climate Change Indicators](https://data.imf.org/Datasets/CCI)

## Open, check and capture in Tableau Public

1. Open the `.twbx` in **Tableau Desktop Public Edition**. Select **Before** to see the original, then **After** for the redesign.
2. In **After**, select **2024** and **Canada**. Canada should rank first at **3.37 °C**, and its 2010 value in the trend should read **2.93 °C**. Try another year to update the ranking and another country to update the highlighted bar and the history. Restore **2024** and **Canada** before taking the screenshot.
3. Capture each dashboard canvas. On your Mac, press **Shift–Command–4** and drag over the dashboard. In PowerPoint, use **Change Picture** on slide 8 for **Before** and slide 9 for **After**. Submit the ten-slide deck and `.twbx` together. [Apple screenshot instructions](https://support.apple.com/en-gb/102646)

The data extract and presentation were verified locally. The images in the deck are labelled layout previews. The live Tableau check and native screenshots require the desktop app.

## Sources

- Graphical perception and grouping. [Cleveland and McGill (1984)](https://doi.org/10.1080/01621459.1984.10478080), [Healey, Booth and Enns (1992)](https://www.cs.ubc.ca/sites/default/files/tr/1992/TR-92-39_0.pdf), [Palmer (1992)](https://pubmed.ncbi.nlm.nih.gov/1516361/), [W3C guidance on the use of colour](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color).
- Tableau. [Dashboard actions](https://help.tableau.com/current/pro/desktop/en-us/actions.htm), [Viz in Tooltip](https://help.tableau.com/current/pro/desktop/en-us/viz_in_tooltip.htm), [hierarchies](https://help.tableau.com/current/pro/desktop/en-us/qs_hierarchies.htm), [dashboard navigation](https://help.tableau.com/current/pro/desktop/en-us/actions_dashboards.htm).
- Power BI. [Visual interactions](https://learn.microsoft.com/en-us/power-bi/create-reports/service-reports-visual-interactions), [report tooltips](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-tooltips), [filter types](https://learn.microsoft.com/en-us/power-bi/create-reports/power-bi-report-filter-types), [drillthrough](https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-drillthrough), [page and bookmark navigators](https://learn.microsoft.com/en-us/power-bi/create-reports/button-navigators).
- Google Data Studio. [Chart cross-filtering](https://docs.cloud.google.com/data-studio/chart-cross-filtering), [drill actions](https://docs.cloud.google.com/data-studio/add-drill-actions-to-charts), [report navigation](https://docs.cloud.google.com/data-studio/add-pages-and-report-navigation).
