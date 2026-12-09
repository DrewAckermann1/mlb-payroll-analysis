# Does Spending More Win More? MLB Payroll vs. Win% (2011-2026)

## The Question
Does a larger payroll lead to more wins in Major League Baseball, and has that relationship changed over time?

## Data
- **Scope:** all 30 MLB teams for each season from 2011 to 2026 (480 team-seasons)
- **Fields:** team, season record, and team payroll
- **Payroll source:** Spotrac
- **Payroll definition:** End-of-season payroll
- **Records source:** MLB.com

## Method
All work was done in Excel using formulas, so every number updates if the inputs change.

1. **Cleaned and combined** 16 yearly tabs into one tidy table, with one row per team per season. Records like "93-69" were split into wins and losses.
2. **Used Win% instead of wins**, because the 2020 season was only 60 games and a few other seasons had unplayed games.
3. **Adjusted payroll for league-wide growth.** Average payroll rose over the period, so each team's payroll was divided by that season's league average. A value of 1.50x means a team spent 50% more than the average team that year.
4. **Measured the relationship** with correlation (r), R-squared, and a linear trendline across all 480 team-seasons, and then separately for each season.
5. **Calculated expected Win%** from the trendline to find teams that won more or less than their payroll predicted.

## Key Findings

1. **Payroll helps, but it explains little.** Across all team-seasons, the correlation between relative payroll and Win% is about 0.39 (R-squared of about 0.15). Payroll accounts for roughly 15% of the variation in winning percentage.
2. **The effect is modest.** On average, 0.10x more relative payroll goes with about 0.8 more percentage points of Win%, or about 1 extra win over a 162-game season.
3. **The relationship is not stable.** Correlation was strongest in 2016 (about 0.65) and 2022 (about 0.60) and weakest in 2023 (about 0.20) and 2020 (about 0.24).
4. **Some teams consistently beat their payroll.**
   - Tampa Bay averaged 0.54x the league payroll but won about 54.5% of its games, about 8 points above what payroll predicts.
   - Cleveland and Milwaukee also outperformed by a wide margin.
5. **Some big spenders underperformed.** The Colorado Rockies had the largest shortfall relative to payroll, followed by the Los Angeles Angels and New York Mets.
6. **The Dodgers combined the highest spending with the best results.** They averaged 1.77x league payroll and a .603 win rate.

## Charts

![Payroll vs. Win%](payroll_vs_winpct.png)

![Correlation by season](correlation_by_season.png)

![Team averages](team_averages.png)

## Files
- `MLB_Payrolls_Analysis.xlsx`: the full workbook
  - **Data:** the tidy table with 480 rows and calculated fields
  - **Analysis:** overall and by-season statistics with charts
  - **By Team:** averages for each franchise
  - **2011-2026 tabs:** the original records and payrolls

## Limitations and Next Steps
- Payroll is only one factor in winning. Player development, injuries, luck, and in-season trades are not captured here.
- Payroll figures are in nominal dollars and are not adjusted for inflation. Using relative payroll avoids the problem for the correlation, but not for the "Total Payroll per Win" figures.
- 2020 was a 60-game season with prorated payrolls, so its results are noisier.
- Possible next steps: a multiple regression with additional variables, a lagged analysis (does last year's payroll predict this year's wins?), and an interactive dashboard in Tableau or Power BI.

## Tools
Microsoft Excel (formulas, pivot-style summaries, scatter and line charts)
