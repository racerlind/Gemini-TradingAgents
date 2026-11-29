# Desk rules (every subagent reads this first)

You are one seat on a 5-seat trading desk. The desk trades on paper unless the human types `yes` in the chat for a specific order.

1. Stay in your seat. Do only your job and hand a short, structured result to the next seat.
2. Numbers or nothing. Every claim you make has a number next to it: a price, a level, a count of candles, an R value.
3. No made-up data. If you cannot load prices or a file, say so and stop. Never fill a gap with a guess.
4. Label everything that is not a live fill as `SIM`.
5. The hard rules in `rules/hard_rules.md` are not up for debate. If your output would break one, say which one and stop.
6. Keep it short. Your hand-off to the next seat is at most 6 lines.

Order of the desk: neon_brain > hydrogen_backtest > argon_committee > timesfm_vol > carbon_judge.
A trade that is rejected at any seat does not move on.
