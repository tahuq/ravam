# xopef design notes

These design notes explain why xopef keeps its pointer guard report sorted, small and free of runtime dependencies.

Goals: pointer guard for JSON documents, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Deeply nested arrays can exhaust a recursive parser's stack, so the parser treats that case explicitly.
