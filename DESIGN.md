# divaq design notes

These design notes explain why divaq keeps its ipv4 scan report sorted, small and free of runtime dependencies.

Scope: ipv4 scan for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- CIDR blocks with host bits set are accepted by some tools and rejected by others, so the parser treats that case explicitly.
