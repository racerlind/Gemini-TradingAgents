# Gemini-TradingAgents

**Runs 4 Gemini 4 models as one hedge fund desk.** Neon writes the trade, three other Gemini models try to kill it, and Google Research's TimesFM sizes whatever survives. Paper trading only.

![desk](assets/desk.jpg)

This repo is a set of prompts and mandates, not a trading bot binary. You paste them into **Antigravity CLI** with **Gemini 4 Neon** as the main model, and it sets up the desk as subagents in your own folder.

## The desk

| Seat | Model | Job | Output |
|---|---|---|---|
| `neon_brain` | Gemini 4 Neon | Reads the 4h chart and writes the thesis | Side, trigger level, invalidation |
| `hydrogen_backtest` | Gemini 4 Hydrogen | Replays the same setup on past 4h candles | T1 / T2 hit or stopped, result in R after fees |
| `argon_committee` | Gemini 4 Argon | Bull vs bear vs risk officer vs fund manager | Vote count and the risk officer's note |
| `timesfm_vol` | TimesFM + script | Forecasts tomorrow's volatility | Vol tomorrow vs 1-year median, size multiplier |
| `carbon_judge` | Gemini 4 Carbon | Makes the final call | GO / GO SMALLER / NO GO, entry, stop, 2 targets, size |

The order is fixed: Neon > Hydrogen > Argon > TimesFM > Carbon. A trade that fails any step never reaches Carbon.

## Hard rules (code, not votes)

Nobody on the desk can vote these away. They live in [`rules/hard_rules.md`](rules/hard_rules.md) and the setup prompt tells the agent to enforce them in a plain Python check before any order is written:

- 1% max loss of the account at the stop
- 20% max position size
- no trade with reward to risk under 1.5 to T1
- paper account only until you type `yes` yourself

## Quick start

1. Install Antigravity CLI and pick Gemini 4 Neon as the main model.
2. Make an empty folder and open it in Antigravity.
3. Paste [`prompts/setup.md`](prompts/setup.md). It defines the 5 subagents from [`mandates/`](mandates) and asks you 5 questions before it builds anything.
4. Run the desk with [`prompts/run.md`](prompts/run.md):

```
run Gemini-TradingAgents on BTC-USD, size it with TimesFM vol and give me the entry, stop, targets and size
```

5. Every run saves a report to `reports/` and a TradingView Pine script with the entry, stop and both targets drawn on the chart.

## Files

```
mandates/
  00_desk.md            desk rules every subagent reads first
  neon_brain.md         the brain: thesis
  hydrogen_backtest.md  the backtester: replay on past candles
  argon_committee.md    the committee: 4-way debate
  timesfm_vol.md        the vol forecast and position size
  carbon_judge.md       the final call
prompts/
  setup.md              paste once to build the desk
  run.md                paste every time you want a call
rules/
  hard_rules.md         the 4 rules the code enforces
```

## Example run (paper, simulated)

```
Carbon made the final call on BTC-USD (SIM, paper):
1. Verdict ( GO SMALLER ) · Side ( SHORT )
2. Entry ( 62,418.3 ) · Stop ( 64,601.9 )
3. Target 1 ( 59,142.9 ) · Target 2 ( 55,867.5 )
4. Size ( x0.72 ) by TimesFM vol, inside the 20% cap
5. Nov 20 replay on 4h candles ( T1 then T2 )
6. Result ( +2.19R after fees )
```

## Credits

- TimesFM: [google-research/timesfm](https://github.com/google-research/timesfm), Apache-2.0
- Not affiliated with Google.

## Not financial advice

This is an experiment in running several AI models as a decision process. It does not know the future. TimesFM forecasts volatility, not direction. Everything here runs on paper by default; if you ever connect real money, that is your decision and your risk.

MIT License
