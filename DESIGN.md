# hurog design notes

These design notes explain why hurog keeps its vary stats report sorted, small and free of runtime dependencies.

Goals: vary stats for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Vary: Origin is needed when the allowed origin depends on the request, so the parser treats that case explicitly.
