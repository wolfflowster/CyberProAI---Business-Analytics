## Project Progress Report — English Version for Word
## Lowland Athletic FC_Team_2
Transfer Market Analytics
Interim Analytical Progress Report
**Project Objective**
The project aims to develop a data-driven player recruitment strategy for Lowland Athletic FC, a mid-table European football club operating within a EUR 25 million transfer budget. The primary practical objective is to identify centre-forwards capable of scoring at least 30 goals per season, determine cost-effective recruitment markets, and investigate age-related market value dynamics.
**1. Data Loading & Inspection**
1.1. Load Datasets
Seven Transfermarkt datasets were loaded to establish the analytical foundation for player performance, club characteristics, competitions, matches, historical market valuations, and transfer analysis.
1.2. Dataset Dimensions
The scope of the analysis was established, covering 50,149 players, 796 clubs, 65 competitions, 31,593 matches, 591,247 appearance records, 336,011 market valuation records, and 101,562 transfer records.
1.3. Column Names & Data Types
Dataset structures, column names, and data types were examined to identify essential analytical variables and fields requiring additional processing or standardization.
1.4. Primary & Foreign Keys
Potential primary, foreign, and composite keys were identified to establish record uniqueness, support accurate dataset integration, and prepare the analytical data model.
1.5. Review Initial Relationships Between Datasets
Potential relationships between the source datasets were investigated, and an initial relationship structure was developed, considering differences in table granularity and potential record duplication risks.
**2. Data Cleaning & Quality Assessment**
2.1. Identify Missing Values
Missing values were assessed across all seven datasets, and field-specific treatment strategies were established according to the business objectives. Market values were missing for 17.19% of player records, while transfer fees were missing for 30.32% of transfer records.
2.2. Detect Duplicate Records
Full-row duplicates and potential key uniqueness were examined. No exact duplicates were detected, while 80 repeated player-date transfer combinations were retained because they could represent sequential transfer operations occurring on the same day.
2.3. Check Invalid and Inconsistent Data
Numerical, temporal, financial, and categorical inconsistencies were investigated, including anomalous values and cross-dataset identifier validation. Thirty-seven of 49 missing dates of birth were recovered, while five missing competition identifiers and substantial historical club reference inconsistencies were identified.
2.4. Validate Data Formats and Data Types
Date formats were standardized, and numerical and categorical data types were validated to support accurate calculations, temporal analysis, and dataset integration.
2.5. Document Data Quality Issues
A data quality issue log containing 16 identified issues was created, documenting their business implications, analytical decisions, and recommended handling strategies.
**3. Data Modeling**
3.1. Define Fact and Dimension Tables
Source datasets were classified according to their analytical purpose, table granularity was established, and a conceptual fact and dimension structure was developed.
3.2. Define Table Relationships
Primary and foreign keys, referential integrity, and historical club identifiers were validated. Identified inconsistencies resulted in restrictions on direct club relationships to prevent incorrect historical attribution.
3.3. Build the Analytical Data Model
An analytical data model consisting of five dimension tables, four fact tables, and nine active logical relationships was developed. Dedicated date and game dimensions were created, together with a surrogate key for transfer records.
3.4. Validate the Data Model
Key uniqueness, referential integrity, table granularity, filter propagation paths, and alignment with the business questions were validated. Eight model limitations were documented to support appropriate interpretation of subsequent analytical findings.
**4. Exploratory Data Analysis (EDA)**
4.1. Define the EDA Objectives
An analytical methodology was established to investigate relationships between player performance, market value, age, playing position, and league affiliation while maintaining the EUR 25 million budget and the minimum 30-goal seasonal recruitment requirement.
4.2. Analyze Player Performance
Absolute and normalized performance indicators were calculated, while playing-time thresholds, season attribution, data completeness, and historical league affiliation were investigated. Among 2,161 centre-forwards, 1,042 players met the minimum 900-minute requirement, and the seasonal analysis identified 28 player-season observations involving 15 unique players who scored at least 30 goals.
4.3. Analyze Market Value Distribution
A total of 336,011 historical market valuations were examined to assess valuation distributions, update frequency, and player affordability. Among 4,918 centre-forwards with available valuations, 2,209 players had market values within the EUR 25 million budget and valuations no older than 180 days relative to the latest valuation date in the dataset.
4.4. Analyze Performance-to-Value Relationships
Historical player performance was matched with market valuations to investigate cost efficiency, performance consistency, age and position differences, data coverage sensitivity, and within-season valuation changes. A preliminary shortlist of six centre-forwards with observed 30-goal seasons and latest available market values within the budget was established, together with three retrospective early-acquisition opportunities before substantial market value appreciation.
Additional statistical analysis of 14,357 player-season observations revealed that total goal contributions and total goals demonstrated the strongest Spearman correlations with market value among centre-forwards, reaching 0.52 and 0.48, respectively.
4.5. Analyze Performance Across Competitions
Fourteen domestic leagues were evaluated using descriptive statistics, multivariable regression, eight robustness scenarios, and an analysis of 80 observed cross-league transitions. The Netherlands, Portugal, Belgium, and Türkiye emerged as primary scouting markets due to their robust adjusted valuation advantages, while Denmark was identified as an additional opportunity requiring greater caution because of its smaller analytical sample.
Preliminary Business Results
Indicator	Result
Source datasets analyzed	7
Documented data quality issues	16
Analytical model tables	9
Active logical relationships	9
Players with observed 30+ goal seasons	15
Preliminary candidates within the budget	6
Retrospective early-acquisition opportunities	3
Domestic leagues analyzed	14
Primary scouting markets	4
Additional promising scouting markets	1
Robustness scenarios evaluated	8
Observed cross-league transitions analyzed	80
Median scoring retention after league transitions	103.24%
The findings demonstrate substantial market valuation differences among players with comparable observed characteristics and provide an analytical foundation for a targeted, cost-effective recruitment strategy.
However, all six shortlisted candidates satisfying the historical scoring requirement and latest available valuation budget were aged 33 or above. This introduces additional performance sustainability risks and supports further investigation of age-related market value dynamics and emerging centre-forwards.
Remaining Analytical Stages
4.6. Analyze Age and Market Value Dynamics
The next stage will investigate market value development throughout players' careers, identify the age associated with peak market valuations, and estimate potentially optimal acquisition and selling periods.
4.7. Identify Emerging and Potentially Undervalued Centre-Forwards
An additional shortlist of younger players with strong performance potential and opportunities for market value appreciation will be developed to support a long-term recruitment strategy.
**5. Business Recommendations & Final Decision**
The analytical findings will be consolidated to evaluate potential recruitment candidates, assess associated risks, recommend budget allocation priorities, and develop a final player acquisition strategy.
**6. Power BI Dashboard**
An interactive analytical dashboard will be developed to support player performance evaluation, market valuation analysis, league recruitment efficiency, age-related market value dynamics, and candidate comparison.
**Current Project Status: Sections 1–4.5 have been completed. Section 4.6 represents the next analytical stage.**
