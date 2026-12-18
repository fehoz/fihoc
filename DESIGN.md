# fihoc design notes

These design notes explain why fihoc keeps its window score report sorted, small and free of runtime dependencies.

Goals: window score for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed, so the parser treats that case explicitly.
