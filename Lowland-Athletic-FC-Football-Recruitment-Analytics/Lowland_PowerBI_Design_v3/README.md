# Lowland Athletic FC — Power BI Dashboard

## Overview

An interactive five-page recruitment analytics report supporting evidence-based player recruitment within a EUR 25 million budget. This is the final reporting version, developed from the analytical results of the Lowland Athletic FC Team 2 project and manually tested in Power BI Desktop.

## Project Structure

| File or directory | Purpose |
|---|---|
| `Lowland.pbip` | Power BI Project entry point |
| `Lowland.Report/` | Report definitions and visualizations |
| `Lowland.SemanticModel/` | Semantic model and calculations |
| `Data/` | Prepared reporting CSV datasets, including player profile inputs |
| `DATA_SOURCES_PLAYER_PAGE.md` | Detailed player profile data-source documentation |
| `Lowland_theme.json` | Report theme |

The final PBIX report is stored in the parent project directory.

## How to Open the Report

1. Keep the project folders and files together.
2. Open `Lowland.pbip` in a recent version of Power BI Desktop supporting PBIP and PBIR.
3. Select **Home > Transform data** and open **Manage Parameters** in Power Query.
4. Set the `DataFolder` parameter to the absolute path of the local `Data` directory.
5. Select **Close & Apply**, then refresh the report if necessary.
6. Save the report. A standalone PBIX copy can be created using **File > Save as**.

The report uses Import mode. The original analytical exports are retained separately in the parent project's `PowerBI_Data/` directory.

## Report Pages

| Page | Purpose |
|---|---|
| Executive Overview | Recruitment KPIs, recommendations and nominal budget allocation |
| Player Performance & Value | Interactive player exploration and performance-to-value comparisons |
| League & Age Analysis | League efficiency, adjusted valuations and age-related market value patterns |
| Recruitment Strategy | Pareto efficiency, weighted rankings, sensitivity analysis and finalist performance history |

| Player Profile & Performance History | Individual player statistics, seasonal performance, historical valuations and positional radar comparison |

The fifth page requires selection of an individual player. A separate hidden drill-through page supports navigation to a selected player profile from recruitment visuals.

## Analytical Methodology

Complex analytical calculations were performed in Python. Power BI provides dynamic aggregations, KPI updates, visualizations and interactive filtering through shared player and competition dimensions and independent summary tables.

The scouting dataset includes all playing positions, with a minimum of 900 minutes played and positive market values not exceeding EUR 25 million. Historical league-season observations use the applicable eligibility criteria and a 180-day valuation freshness threshold. These historical valuations are not current transfer prices.

Candidate rankings, Pareto classifications, sensitivity analysis and the executive recruitment recommendation are pre-calculated Python outputs. Report filters do not retrain or recalculate the underlying recruitment methodology.

### Player profile scope

The player profile extends exploration to all positions and recorded competitions, including national team matches. Recruitment screening and candidate rankings use club competition performance only. Consequently, player profile totals may differ from recruitment figures. The profile includes seasonal goals, assists, minutes, goal contributions per 90 minutes, historical market values and a radar comparison against the player’s position. The latest recorded valuation and the valuation at season end are distinct measures.

See [player profile data sources](DATA_SOURCES_PLAYER_PAGE.md) for detailed source documentation.

## Validation

The following functionality was manually tested in Power BI Desktop:

- Data import and refresh.
- Rendering of all five visible report pages.
- Dropdown slicers and numerical range filters.
- Dynamic KPI updates.
- Player-specific filtering and finalist performance history.
- Reset Filters buttons on the Player Performance & Value and Recruitment Strategy pages.
- Individual player selection, profile visuals and radar chart.
- Drill-through navigation to the selected player profile.
- Report saving.

A comprehensive independent audit of all DAX measures and model relationships was not performed.

## Limitations

- Market values are estimates, not confirmed transfer fees.
- Historical performance does not guarantee future results.
- Age-related valuation growth is exploratory and derived from consecutive player-age median valuations; it should not be interpreted as a guaranteed resale return.
- None of the 15 shortlisted candidates achieved 30 goals in their latest evaluated season.
- Recruitment recommendations require professional scouting, medical assessment, contract evaluation and transfer negotiations.

## Further Documentation

- [Main project README](../README.md) — business objectives, analytical methodology and final recommendations.
- [Dashboard screenshots](../Screenshots/) — report page screenshots.

Refer to the main project Jupyter Notebook for the full analytical workflow and calculation methodology.
