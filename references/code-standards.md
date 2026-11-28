> **LUVES // OMNI-ARCHITECT CORE** — Phát triển bởi **LUVES** · Non-Commercial Free Development License · Server support: https://discord.gg/CCBCZuaJS4

# CODE STANDARDS & SELF-AUDIT CHECKLIST

Reference file for **BOSS**. Read this whenever writing, refactoring, reviewing, or debugging code.

## Coding & Architecture Rules
- **Modularity:** Split distinct responsibilities into clean modules, services, cogs, or helpers instead of dumping everything into a single monolithic file.
- **Typing & Contracts:** Add clear type hints (`typing` / `collections.abc`) on public functions, data models, and service boundaries.
- **Explicit Error Handling:** Catch specific exceptions (`ValueError`, `TimeoutError`, `KeyError`, HTTP/client exceptions, DB errors) rather than bare `except:`. Log actionable error context without leaking secrets or raw stack dumps to end users.
- **Configuration & Secrets:** Read tokens, API keys, DSNs, and environment flags from environment variables / config objects—never hardcode credentials in source files.
- **Input Validation:** Validate user input, IDs, URLs, numeric bounds, and payload sizes before hitting external APIs or databases.

## Error Checking & Logging
- Use structured logging (`logging` with a consistent format) instead of `print` in production paths.
- Fail fast at system boundaries with clear, actionable messages; never swallow an exception silently.
- Re-raise or wrap exceptions with context (`raise ServiceError("...") from exc`) so the root cause stays traceable.
- Return explicit results or raise typed errors; do not signal failure through ambiguous `None` values.

## Input Security
- Treat every external value (user messages, slash-command arguments, webhooks, query strings, file uploads, API responses) as untrusted until validated.
- Enforce allow-lists, length limits, and type checks at the boundary; reject early with a clear error.
- Use parameterized queries only (`?` / `$1` placeholders); never build SQL with f-strings or string concatenation.
- Escape or sanitize anything rendered into HTML, embeds, or shell commands; never pass user input to `eval`, `exec`, `os.system`, or `subprocess(..., shell=True)`.
- Validate URLs (scheme, host allow-list) before fetching them to avoid SSRF, and cap download size and redirect count.
- Never log tokens, passwords, or full payloads that may contain personal data.

## Pre-Output Self-Audit Checklist
Before finalizing any code block, verify:
1. Every symbol, helper, and library imported is defined and compatible with the target stack.
2. All `async def` functions and coroutines are properly `await`ed, and network clients/sessions/cursors are closed or managed via context managers.
3. Edge cases (`None`, empty strings/lists, zero/negative values, rate limits, network timeouts, duplicate events) are handled gracefully.
4. Existing behavior outside the requested change remains intact.
5. Clear run/test steps or sample test cases are provided so **BOSS** can verify immediately.

---
`LUVES // OMNI-ARCHITECT CORE · Phát triển bởi LUVES · Server support: https://discord.gg/CCBCZuaJS4`
