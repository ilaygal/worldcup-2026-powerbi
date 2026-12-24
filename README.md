# World Cup 2026 Power BI Dashboard

A four-page Power BI report that asks one question: **could a simple model beat the bookmakers at the 2026 World Cup?** It covers all 104 matches and compares four forecasters: a naive baseline, Elo ratings, the bookmaker market, and a blend of Elo and market.

**The answer is no.** The bookmaker market was the most accurate at 63.5%. The blended model reached 62.5%.

![Overview page](screenshots/1-overview.jpg)

## Pages

**Model comparison:** accuracy, log loss and Brier score per model, and how accuracy changes with the model's confidence.

![Model comparison page](screenshots/2-model-comparison.jpg)

**Match explorer:** every match with each model's prediction, filtered by stage and model.

![Match explorer page](screenshots/3-match-explorer.jpg)

**Value bets:** 98 bets the model flagged as underpriced. They returned -1.7%, so there was no edge.

![Value bets page](screenshots/4-value-bets.jpg)

## Data model

`Matches` is the lookup table, with one-to-many relationships to `Predictions` (104 matches × 4 models) and `ValueBets`, joined on `MatchID`.

Example measures:

```dax
Accuracy = AVERAGE ( Predictions[Correct] )

Market Accuracy = CALCULATE ( [Accuracy], Predictions[Model] = "Bookmaker market" )

Cumulative Profit =
VAR d = MAX ( Matches[Date] )
RETURN
    CALCULATE (
        [Total Profit (units)],
        FILTER ( ALL ( Matches[Date] ), Matches[Date] <= d )
    )
```

## Files

| Path | What it is |
|---|---|
| `dashboard/WorldCup2026.pbix` | The report, with data included |
| `dashboard/WorldCup2026.pbip` and folders | The same report as a Power BI project (TMDL model, PBIR report) |
| `data/WorldCup2026_PowerBI_Data.xlsx` | Source data |

## Opening the report

The report uses the PBIR format. If an older Power BI Desktop refuses to open it, turn on **Options > Preview features > Store reports using enhanced metadata format (PBIR)** and restart.

To refresh the data, first point the source at your copy of the Excel file in **Transform data > Data source settings**.

## Limitations

This is one tournament, and the later rounds have only a few matches each, so differences between models by stage are mostly noise. The forecasts are a backtest made after the tournament, using only information available before each kick-off.

The model behind the forecasts, with the full analysis, is in [wc2026-match-model](https://github.com/ilaygal/wc2026-match-model). Built with AI-assisted development (Claude).
