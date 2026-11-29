# Run prompt (paste every time you want a call)

Short version:

```
run Gemini-TradingAgents on BTC-USD, size it with TimesFM vol and give me the entry, stop, targets and size
```

Full version, if you want to control every step:

```
Run the desk on <SYMBOL> 4h. Paper only.

Run the subagents in order and show each hand-off as one line:
neon_brain > hydrogen_backtest > argon_committee > timesfm_vol > carbon_judge

Stop at the first FAIL and tell me which seat stopped it and why.

If Carbon says GO or GO SMALLER:
- run the hard-rule check and paste its output
- save the report to reports/
- write the TradingView Pine script with entry, stop, T1 and T2
- start a paper Trade Watch: every 4h close print last price, open R, distance to stop and to T1

Never place a live order. Never invent a price.
```
