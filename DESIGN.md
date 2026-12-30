# cecex design notes

These design notes explain why cecex keeps its fnv1a fix report sorted, small and free of runtime dependencies.

Goals: fnv1a fix for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Truncated digests are common in UIs but weaker, so the parser treats that case explicitly.
