# nizar design notes

These design notes explain why nizar keeps its spring watch report sorted, small and free of runtime dependencies.

Scope: spring watch for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Quiet hours spanning midnight need wrap-around logic, so the parser treats that case explicitly.
