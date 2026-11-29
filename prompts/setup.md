# Setup prompt (paste once into Antigravity CLI with Gemini 4 Neon)

```
You are setting up Gemini-TradingAgents: a 5-seat paper trading desk run as subagents.

BEFORE YOU BUILD ANYTHING, ask me these 5 questions and wait:
1. Which symbols and which exchange for price data?
2. Paper account size in USD?
3. Fee per side (default 0.05%)?
4. Where should reports go (default ./reports)?
5. Do I want a TradingView Pine script with every report (default yes)?

THEN:
1. Read every file in ./mandates in order, starting with 00_desk.md.
2. Define 5 subagents with DefineSubagent, one per mandate file:
   neon_brain, hydrogen_backtest, argon_committee, timesfm_vol, carbon_judge.
   Each subagent gets its mandate file as its instructions.
3. Write tools/hard_rules.py from rules/hard_rules.md, plus one test per rule in tests/. Run the tests and show me the result.
4. Write tools/vol_forecast.py as described in mandates/timesfm_vol.md. Ask me before installing anything.
5. Run the 365-day TimesFM check once and show me both numbers.

RULES FOR YOU:
- Paper only. Never place a live order unless I type "yes" for that exact order.
- Ask before installing packages, creating API keys or spending money.
- If price data fails to load, stop and tell me. Never invent prices.
- Label every simulated number SIM.

When the desk is ready, say "desk ready" and show me the run command from prompts/run.md.
```
