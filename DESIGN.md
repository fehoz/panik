# panik design notes

These design notes explain why panik keeps its footnote sort report sorted, small and free of runtime dependencies.

Scope: footnote sort for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trailing double spaces create hard line breaks that editors often strip, so the parser treats that case explicitly.
