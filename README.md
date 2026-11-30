# Manual Forex Backtest Record

Keep a reproducible record of simulated trades and avoid charging the same cost twice.

- [Blank CSV](backtest-record-template.csv)
- [Worked CSV with fictional trades](backtest-record-example-simulated.csv)
- [Free backtest cost calculator](https://backtestworkflow.com/backtest-resources/?utm_source=github&utm_medium=referral&utm_campaign=backtest_cost_kit)

Open a copy in Excel, Sheets or LibreOffice. Start a new run ID when rules or assumptions change. Record the instrument, data provider, timezone, timeframe and account currency. Commission and slippage fields are round trip. Use `costs_already_in_gross` to record which charges your report already includes.

The two sample trades are fictional. At 0.10 lots and USD 10 per pip per full lot, a one-pip spread costs USD 1. In row one, $5.00 − $1.00 spread − $0.70 commission − $0.20 slippage gives $3.10 net. Row two already includes spread, so only $0.90 is subtracted from its reported result.

The CSV contains no spreadsheet formulas. Adapted by Backtest Workflow Lab from its [manual backtest record](https://backtestworkflow.com/backtest-resources/). [CC BY 4.0](LICENSE.md).
