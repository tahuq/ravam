# tedoq design notes

These design notes explain why tedoq keeps its callout score report sorted, small and free of runtime dependencies.

Scope: callout score for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Setext headings (underlined with === or ---) are easy to miss with a regex, so the parser treats that case explicitly.
