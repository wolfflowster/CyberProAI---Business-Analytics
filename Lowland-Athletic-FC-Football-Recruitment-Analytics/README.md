# Lowland Athletic FC | Football Recruitment Analytics

**End-to-end Data Analytics & Business Intelligence project**  
CyberProAI Data Analytics — Team 2 | 2026

`Python` · `Pandas` · `Statistics` · `Power BI` · `DAX` · `Data Modeling`

## Project Deliverables

- [Executive Summary (PDF)](Deliverables/Lowland_Athletic_FC_Summary.pdf)
- [Project Presentation (PDF)](Deliverables/Lowland_Athletic_FC_Presentation.pdf)
- [Jupyter Notebook](Lowland_Athletic_FC.ipynb)
- [Power BI Dashboard (PBIX)](Lowland_Athletic_FC.pbix)

## 1. Executive Summary

Lowland Athletic FC is a fictional football club seeking to strengthen its attacking squad within a **€25 million recruitment budget**. The sporting ambition is to find an affordable striker capable of scoring 30 goals per season.

This project develops a data-driven recruitment framework combining historical player performance, market valuations, league comparisons, age-related value dynamics, and multi-criteria candidate evaluation.

**Primary recommendation: Tawanda Maswanhise**, with an estimated market value of €5 million, leaving €20 million of nominal budget capacity for additional recruitment opportunities.

None of the final 15 shortlisted players scored 30 goals in their latest evaluated season. The recommendation therefore represents a strategic compromise rather than a confirmed solution to the 30-goal target.

![Executive Overview](Screenshots/01_Executive_Overview.png)

## 2. Business Questions

**Main question:** How can Lowland Athletic FC identify undervalued players and allocate its €25 million recruitment budget effectively?

1. How does market value relate to goals, assists, and playing time across positions and age groups?
2. Which leagues offer comparable observed sporting output at lower market valuations?
3. At what ages do player valuations peak, and when should the club consider resale opportunities?

## 3. Data Sources

Source: Transfermarkt datasets (`transfermarkt-datasets`), identified in the project notebook as **CC0 1.0**. Performance data covers 2022 onward; historical valuations and transfers cover 2020 onward. The valuation cutoff used in the final recruitment analysis is **12 June 2026**.

| Dataset | Records | Description |
|---|---:|---|
| `players.csv` | 50,149 | Player profiles and positions |
| `clubs.csv` | 796 | Club information |
| `competitions.csv` | 65 | Competition metadata |
| `games_2022_onward.csv` | 31,593 | Match information |
| `appearances_2022_onward.csv` | 591,247 | Goals, assists, minutes and appearances |
| `player_valuations_2020_onward.csv` | 336,011 | Historical market valuations |
| `transfers_2020_onward.csv` | 101,562 | Transfer history |

The 65 competition records include competitions other than domestic leagues. The comparative league analysis focuses on 14 leagues.

## 4. Technical Stack

| Area | Tools and methods |
|---|---|
| Data preparation | Python, Pandas, NumPy |
| Statistical analysis | SciPy, Statsmodels, correlation and regression analysis |
| Visualization | Matplotlib, Seaborn |
| Development | Jupyter Notebook |
| Business intelligence | Power BI Desktop, Power Query, DAX |
| Data modeling | Dimension and fact tables, shared dimensions, reporting aggregates |
| Data exchange | CSV, ZIP, PBIP, PBIX |

## 5. Analytical Workflow

```text
Raw Transfermarkt datasets
          |
          v
Data quality assessment and cleaning
          |
          v
Analytical data model
          |
          v
Exploratory and business analysis
          |
          v
Recruitment screening and common eligibility criteria
          |
          v
Pareto analysis, weighted ranking and sensitivity analysis
          |
          v
Business recommendations
          |
          v
CSV export and Power BI semantic model
          |
          v
Interactive recruitment dashboard
```

### Data preparation and modeling

- Validate identifiers, missing values, duplicates, and relationships.
- Establish player, competition, match, and date dimensions and analytical fact tables.
- Aggregate player performance at appropriate player-season and competition levels.
- Align historical valuations with performance dates to avoid using future valuations in historical comparisons.
- Document data coverage and model limitations.

### Exploratory and statistical analysis

- Analyze goals, assists, playing time, and per-90-minute performance.
- Compare market value and sporting output across positions and age groups.
- Evaluate league-level value-for-money indicators and adjusted valuation differences.
- Examine age-related valuation peaks and within-player annual valuation changes.
- Assess robustness through alternative analytical specifications.

### Recruitment screening

Two complementary approaches are combined: reference-profile similarity and statistical performance-based screening. Candidates are compared using harmonized eligibility rules:

- Centre-forward position and club competition performance.
- Age of 30 or younger.
- Positive estimated market value not exceeding €25 million.
- At least 900 minutes in the evaluated season.
- Valuation freshness within 180 days of the cutoff.
- Performance freshness within 365 days of the valuation date.
- Latest eligible season per player.

The resulting candidates are assessed using Pareto efficiency, weighted comparative scoring, sensitivity analysis, and multi-season performance history.

## 6. Key Findings

- Market valuation is associated with multiple performance and player characteristics; scoring alone does not explain valuation.
- The Netherlands, Portugal, Belgium, and Türkiye are priority markets for further scouting.
- Denmark, Scotland, and Ukraine provide additional markets for investigation.
- Age-related valuation patterns suggest reviewing attacker resale opportunities around ages 26–27, rather than assuming a universal optimal selling age.
- Estimated market value is a screening proxy, not a confirmed transfer price.

### Recruitment results

| Metric | Result |
|---|---:|
| Recruitment budget | €25M |
| Common eligible players | 359 |
| Combined shortlist | 15 |
| Pareto-efficient candidates | 7 |
| Finalists | 5 |
| Shortlisted players with 30+ goals in latest evaluated season | 0 |

Pareto efficiency and weighted finalist selection are complementary assessments, not successive nested filters.

### Weighted evaluation

| Criterion | Weight |
|---|---:|
| Goals per 90 minutes | 25% |
| Goal contributions per 90 minutes | 10% |
| Qualifying seasons | 25% |
| Age | 15% |
| Market value | 15% |
| Performance freshness | 10% |

The score is a comparative decision-support measure, not a predictive model. Four weighting scenarios assess the sensitivity of candidate rankings to recruitment priorities.

## 7. Final Recruitment Recommendation

| Candidate | Age | Latest goals | Goals/90 | Estimated value | Weighted score | Nominal budget remaining |
|---|---:|---:|---:|---:|---:|---:|
| Troy Parrott | 24 | 28 | 0.84 | €25M | 73.33 | €0M |
| Ayase Ueda | 27 | 26 | 0.73 | €17M | 68.00 | €8M |
| **Tawanda Maswanhise** | **23** | **18** | **0.61** | **€5M** | **64.67** | **€20M** |
| Alexander Sørloth | 30 | 20 | 0.64 | €18M | 61.83 | €7M |
| Gamid Agalarov | 25 | 10 | 0.48 | €1.5M | 61.67 | €23.5M |

**Primary target — Tawanda Maswanhise:** a balance of affordability, recent scoring improvement (5 to 18 goals), and development potential. His short qualifying performance history introduces uncertainty.

**Performance-focused alternative — Troy Parrott:** the highest weighted score and strongest latest scoring output among the finalists, but his estimated valuation consumes the entire budget.

**Alternative — Ayase Ueda:** strong recent scoring output and a longer qualifying performance history, with €8 million of nominal budget capacity remaining.

These figures use estimated market values and exclude wages, agent fees, and other transaction costs. Final decisions require professional scouting and negotiation.

## 8. Power BI Dashboard

The interactive five-page report integrates the Python analysis with Power BI semantic modeling, dynamic measures, and filtering.

### Page 1 — Executive Overview

Management-level KPIs, screening results, strategic recommendations, and budget implications. See the executive summary screenshot above.

### Page 2 — Player Performance & Value

Interactive player exploration using season, league, position, age, market value, and playing time filters, supported by dynamic KPIs and comparative visualizations.

![Player Performance and Value](Screenshots/02_Player_Performance_and_Value.png)

### Page 3 — League & Age Analysis

League efficiency, adjusted market valuation differences, age-related valuation patterns, and recruitment market priorities.

![League and Age Analysis](Screenshots/03_League_and_Age_Analysis.png)

### Page 4 — Recruitment Strategy

Pareto-efficient candidates, weighted scores, sensitivity rankings, finalist season history, and recruitment alternatives.

![Recruitment Strategy](Screenshots/04_Recruitment_Strategy.png)

### Page 5 — Player Profile & Performance History

Individual player exploration across all positions, including player details, seasonal performance, total minutes, goals, assists, goal contributions per 90 minutes, historical market valuations, and a radar chart comparing the selected player with the positional median. Drill-through enables player-specific investigation from the recruitment report.

**Coverage note:** Player profiles include all recorded competitions, including national team matches, whereas recruitment screening uses club competitions only. Consequently, player-profile totals may differ from the recruitment metrics. Select an individual player to populate the profile visuals.

![Player Profile and Performance History](Screenshots/05_Player_Profile_and_Performance_History.png)

### Semantic Model

The model combines shared player and competition dimensions with detailed analytical tables and independent pre-aggregated reporting tables. Complex analytical calculations remain in Python, while Power BI supports dynamic aggregation and interactive exploration.

The semantic model was extended to support individual player profiles, historical valuations, positional comparisons, and drill-through.

## 9. Project Structure

Repository layout (selected files and directories):

```text
Lowland-Athletic-FC-Football-Recruitment-Analytics/
├── README.md
├── Lowland_Athletic_FC.ipynb
├── Lowland_Athletic_FC.pbix
├── Deliverables/
│   ├── Lowland_Athletic_FC_Summary.pdf
│   └── Lowland_Athletic_FC_Presentation.pdf
├── PowerBI_Data/
│   ├── Dimensions/
│   ├── Executive_Overview/
│   ├── Player_Performance/
│   ├── League_and_Age/
│   ├── Recruitment_Strategy/
│   └── export_manifest.csv
├── Lowland_PowerBI_Design_v3/
│   ├── Lowland.pbip
│   ├── Lowland.Report/
│   ├── Lowland.SemanticModel/
│   ├── README.md
│   ├── DATA_SOURCES_PLAYER_PAGE.md
│   └── Data/
│       ├── Player_Performance/
│       └── Source/
└── Screenshots/
    ├── 01_Executive_Overview.png
    ├── 02_Player_Performance_and_Value.png
    ├── 03_League_and_Age_Analysis.png
    ├── 04_Recruitment_Strategy.png
    └── 05_Player_Profile_and_Performance_History.png
```

The notebook exports 41 analytical datasets (74.26 MB in the recorded run), an export manifest, and `PowerBI_Data.zip`. The final Power BI report uses a separate prepared reporting dataset in `Lowland_PowerBI_Design_v3/Data/`. The intermediate exports and final reporting tables are retained separately; the notebook alone does not regenerate the complete PBIP report.

## 10. How to Run

### Python analysis

1. Clone or download the repository.
2. Install the Python dependencies:

   ```bash
   pip install jupyter pandas numpy matplotlib seaborn scipy statsmodels
   ```

3. Obtain the seven source CSV files listed in Section 3 and place them alongside the notebook, using the exact filenames shown there. The notebook uses relative input paths.
4. Launch Jupyter from the project directory:

   ```bash
   jupyter notebook
   ```

5. Open `Lowland_Athletic_FC.ipynb` and select **Restart Kernel and Run All Cells**.
6. Review the outputs and the generated `PowerBI_Data/` directory and ZIP archive.

### Power BI report

1. Open `Lowland_Athletic_FC.pbix` in Power BI Desktop for the saved report, or open `Lowland_PowerBI_Design_v3/Lowland.pbip` to work with the project source.
2. To refresh the data, open Power Query and update the `DataFolder` parameter to the absolute path of the local `Lowland_PowerBI_Design_v3/Data/` directory.
3. Select **Close & Apply**, then **Refresh**.
4. Explore the five pages using the available slicers and Reset Filters buttons.

The report uses Import mode. The player profile opens without populated player-specific visuals until a player is selected. Keep the final reporting CSV files and PBIP project folders together when relocating the project.

## 11. Validation and Limitations

- Data availability, identifiers, relationships, and analytical outputs were checked during notebook development.
- Power BI import, rendering, slicers, dynamic KPIs, player-specific history filtering, reset functionality, all five visible report pages, the player profile radar chart, and drill-through were manually tested in the updated PBIP project.
- A comprehensive independent audit of all DAX measures and model relationships was not conducted.
- Competition coverage, valuation freshness, historical data availability, and limited player histories constrain comparisons.
- Observational associations and adjusted valuation differences do not establish causality or guarantee transfer savings.
- Market valuations are estimates; actual fees, wages, contracts, injuries, and tactical compatibility require additional investigation.
- The analysis does not predict that any candidate will score 30 goals in a future season.

## 12. Future Development

- Incorporate expected goals (xG) and advanced performance indicators.
- Add injury history, contract duration, wages, and actual transfer costs.
- Evaluate tactical fit and cross-league performance transferability.
- Develop and validate predictive performance and market valuation models.
- Automate the preparation of final reporting tables and report refresh workflows.

## 13. Credits and Data Attribution

Developed as a team capstone project for the CyberProAI Data Analytics program, 2026.

Football data: Transfermarkt, via `transfermarkt-datasets` (CC0 1.0 as documented in the source notebook). Lowland Athletic FC is a fictional club used for educational analysis. This project is not affiliated with Transfermarkt or the football clubs and players analyzed.

---

**Project outcome:** a transparent recruitment decision-support framework that connects data quality, statistical analysis, business judgment, and interactive reporting to balance sporting ambition with financial constraints.
