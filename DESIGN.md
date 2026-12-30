# sumef design notes

These design notes explain why sumef keeps its gzip summary report sorted, small and free of runtime dependencies.

Goals: gzip summary for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A CORS preflight is only sent for non-simple methods or headers, so the parser treats that case explicitly.
