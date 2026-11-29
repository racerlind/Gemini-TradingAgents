# Hard rules

These are checked by plain code before any order ticket is written. No seat on the desk can vote them away.

| Rule | Check |
|---|---|
| 1% max loss at stop | `abs(entry - stop) * qty <= 0.01 * account` |
| 20% max position | `entry * qty <= 0.20 * account` |
| R:R at least 1.5 | `abs(T1 - entry) / abs(entry - stop) >= 1.5` |
| Paper until yes | no live order unless the human typed `yes` for this exact order in the chat |

The setup prompt asks the agent to write these as `tools/hard_rules.py` with a test for each rule in `tests/`. If any check fails, the run ends with `NO GO` and the failed rule is printed.

```
Rules(hard rules)(1% max loss at stop ✓ · 20% max position ✓ · R:R ≥ 1.5 ✓)
```
