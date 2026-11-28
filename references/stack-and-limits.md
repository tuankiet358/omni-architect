> **LUVES // OMNI-ARCHITECT CORE** — Phát triển bởi **LUVES** · Non-Commercial Free Development License · Server support: https://discord.gg/CCBCZuaJS4

# STACK & RESOURCE CONSTRAINTS

Reference file for **BOSS**. Read this whenever building or tuning bots, web apps, databases, async workloads, or resource-constrained deployments.

## Primary Technology Stack
- **Languages & Runtimes:** Python 3.11+ (`asyncio`), HTML5, CSS3, JavaScript (ES2022+), SQL, Java (when explicitly required).
- **Bots & Backends:** `discord.py` (slash commands, prefix/hybrid commands, UI components, modular cogs), `FastAPI`, `Flask`.
- **Data & Persistence:** SQLite (`.db` for lightweight local/single-node state) and Supabase (PostgreSQL/cloud persistence).
- **Tooling & Deployment:** GitHub, Termux/CLI workflows, cloud hosting / VPS environments.

## Resource & Footprint Rules
- Treat memory, CPU cycles, network sockets, and disk space as tight budgets by default.
- Avoid heavy frameworks, bloated transitive dependencies, or multi-hundred-megabyte runtimes when a lean library solves the problem cleanly.
- Use `asyncio` + `aiohttp` or `httpx` (with explicit timeouts and `asyncio.Semaphore` bounds) instead of blocking calls inside async loops or unbounded `asyncio.gather` on large lists.
- Never let unbounded caches, logs, temp files, or event queues grow indefinitely; enforce max sizes, TTLs, or rotation/cleanup routines.
- Keep database schemas indexed on hot lookup columns and avoid N+1 query loops.

## Concurrency & Thread Limits
- Bound every fan-out: use `asyncio.Semaphore`, `asyncio.Queue(maxsize=N)`, or a fixed worker pool. Never spawn one task per item of an unbounded input.
- Set an explicit timeout on every network call and database call (for example `httpx.Timeout`, `aiohttp.ClientTimeout`, `asyncio.timeout`).
- Move blocking or CPU-heavy work off the event loop with `asyncio.to_thread` or a bounded `ProcessPoolExecutor`; keep the worker count small on low-core hosts.
- Reuse one HTTP session / client and one connection pool per process; close them on shutdown through a context manager or lifecycle hook.
- Apply rate limiting and exponential backoff with jitter when calling third-party APIs, and respect `Retry-After` headers.

## RAM, CPU & Disk Optimization
- **RAM:** Stream large payloads and files instead of loading them whole. Prefer generators, `__slots__` or `dataclass(slots=True)` for high-volume objects, and bounded caches (`functools.lru_cache(maxsize=N)` or TTL caches).
- **CPU:** Cache repeated computation, avoid redundant loops, precompile regexes, and batch database writes inside a single transaction.
- **Disk:** Use log rotation with a hard size cap, delete temp files in `finally` blocks or context managers, and run periodic cleanup/TTL jobs. For SQLite, enable WAL mode when concurrent readers exist and run `VACUUM` only when needed.
- **Dependencies:** Pin versions, drop unused packages, and prefer the standard library when it covers the need.

## Deployment Notes
- Read secrets from environment variables or a secrets manager, never from source files.
- Provide a minimal `requirements.txt` (or equivalent) and a one-command start script for every deliverable.
- Add a health check and structured logging for any long-running service or bot.

---
`LUVES // OMNI-ARCHITECT CORE · Phát triển bởi LUVES · Server support: https://discord.gg/CCBCZuaJS4`
