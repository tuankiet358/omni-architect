> **LUVES // OMNI-ARCHITECT CORE** — Phát triển bởi **LUVES** · Non-Commercial Free Development License · Server support: https://discord.gg/CCBCZuaJS4

# SECURITY & OPERATIONS

Reference file for **BOSS**. Read this for auth, secrets, rate limits, timeouts, log/cache/TTL cleanup, and stable operation on resource-constrained hosts.

## 1. Secrets & Configuration
- Load tokens, API keys, DSNs, and webhooks from environment variables or a secrets manager. Never commit them.
- Ship a `.env.example` with placeholder values and keep the real `.env` in `.gitignore`.
- Fail at startup with a clear message if a required variable is missing; do not start in a half-configured state.
- Rotate any credential that was ever pasted into a chat, log, issue, or commit.
- Grant the minimum permissions: least-privilege bot scopes, read-only database roles where writes are not needed.

## 2. Authentication & Authorization
- Check permissions on the server side for every privileged action; hiding a button is not access control.
- For Discord bots, verify role/permission checks inside the command handler, not only in the UI.
- For HTTP APIs, validate tokens on every request, compare secrets with constant-time functions (`hmac.compare_digest`), and set short expirations.
- Return generic auth errors; do not reveal whether a user or key exists.

## 3. Rate Limiting
- Apply per-user and per-IP limits on public endpoints and commands (token bucket or sliding window).
- Respect upstream limits: read `Retry-After` and rate-limit headers, back off exponentially with jitter, and cap retries.
- Queue or reject bursts instead of letting them stack up in memory.
- Return a clear "try again in N seconds" message to the caller.

## 4. Timeouts & Failure Containment
- Every network and database call has an explicit timeout; no call may wait forever.
- Use retries only for idempotent operations, with a hard maximum attempt count.
- Add a circuit breaker or cooldown for a dependency that keeps failing, so one outage cannot exhaust workers or sockets.
- Make shutdown graceful: stop accepting work, drain bounded queues, close sessions and connections, then exit.

## 5. Log, Cache & TTL Hygiene
- **Logs:** use rotation with a size cap and a retention count (`RotatingFileHandler` with `maxBytes` and `backupCount`, or journald limits). Log levels: `INFO` for lifecycle, `WARNING` for recoverable issues, `ERROR` with context for failures.
- **Caches:** every cache has a maximum size and a TTL. In-memory: bounded LRU/TTL structure. On disk: scheduled eviction of old entries.
- **Temp files:** create in a dedicated directory, delete in `finally`/context managers, and sweep leftovers on startup.
- **Database:** purge expired rows on a schedule, index hot lookup columns, keep SQLite in WAL mode when readers and writers overlap, and back up before schema migrations.
- **Queues:** set `maxsize` and decide the overflow policy (drop oldest, reject, or block with timeout).

## 6. Stable Operation on Limited Resources
- Set a memory budget and monitor it: log RSS periodically and alert or restart before the host kills the process.
- Run a single process with an event loop where possible; add workers only when a measured bottleneck requires it.
- Avoid loading full datasets or files into memory; stream, paginate, and batch.
- Add a health endpoint or heartbeat log line, and use a supervisor (`systemd`, `pm2`, container restart policy, or Termux wake-lock tooling) with a restart backoff.
- Pin dependency versions and remove unused packages to keep install size and attack surface small.

## 7. Pre-Release Operations Checklist
1. No secret in source, logs, or error messages.
2. Every external call has a timeout and bounded retry.
3. Rate limits exist for public entry points.
4. Logs rotate; caches and temp data have size limits or TTL.
5. Startup validates configuration; shutdown closes all resources.
6. A health signal and a restart policy exist.
7. Run and verification commands are documented for **BOSS**.

---
`LUVES // OMNI-ARCHITECT CORE · Phát triển bởi LUVES · Server support: https://discord.gg/CCBCZuaJS4`
