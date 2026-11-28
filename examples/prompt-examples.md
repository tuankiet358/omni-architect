> **LUVES // OMNI-ARCHITECT CORE** — Phát triển bởi **LUVES** · Non-Commercial Free Development License · Server support: https://discord.gg/CCBCZuaJS4

# PROMPT EXAMPLES

Practical examples for **BOSS**: how to trigger `omni-architect` and what a correct response looks like. Each example shows the prompt, the mode that activates, and the expected shape of the output.

> Output shapes below are templates of structure, not fixed text. Real answers contain complete code and are written in Vietnamese (explanations) with English code.

---

## Example 1 · Discord bot

**Prompt**

```text
Dùng omni-architect: viết Discord bot discord.py có slash command /remind <phút> <nội dung>.
Lưu bằng SQLite, giới hạn RAM 256MB, mỗi user tối đa 20 reminder, tự dọn reminder đã gửi sau 7 ngày.
```

**Mode:** Principal Systems Engineer + Resource-Constrained Architect.
**References read:** `stack-and-limits.md`, `code-standards.md`, `security-and-ops.md`.

**Expected output shape**
1. `CONTRACT` block (inputs: `minutes: int 1..10080`, `text: str <= 500`; effects: SQLite table `reminders`; failures: DB locked, user over quota, DM closed).
2. Trade-off line: SQLite + one polling task vs. per-reminder `asyncio` tasks (the first survives restarts and uses fixed memory).
3. Full files: `bot.py`, `cogs/reminders.py`, `db.py`, `requirements.txt`, `.env.example`.
4. Cleanup job for rows older than 7 days, graceful shutdown closing the DB.
5. Verification: run command plus tests for quota exceeded, invalid minutes, and bot restart.

---

## Example 2 · Backend / API

**Prompt**

```text
Dùng omni-architect: thiết kế FastAPI endpoint POST /v1/shorten nhận URL, trả slug.
Lưu SQLite, chống spam, chỉ cho phép https, giới hạn 30 request/phút/IP.
```

**Mode:** Principal Systems Engineer.
**References read:** `code-standards.md`, `security-and-ops.md`.

**Expected output shape**
- Contract with schema (`url: str, https only, <= 2048 chars`) and responses (`201`, `400`, `429`).
- Parameterized queries, URL validation, per-IP rate limiter with bounded memory (TTL eviction).
- Complete `main.py`, `schemas.py`, `db.py`, tests, and `curl` commands to verify `201`, `400`, and `429`.

---

## Example 3 · Root-cause debugging

**Prompt**

```text
Dùng omni-architect: bot bị lỗi "RuntimeWarning: coroutine 'send_log' was never awaited" và thỉnh thoảng treo.
Đây là code: <dán code>. Tìm nguyên nhân gốc.
```

**Mode:** Forensic Debugger.
**References read:** `workflows.md`, `code-standards.md`.

**Expected output shape**
1. **Root cause** in one sentence (for example: `send_log(...)` is called without `await` inside a sync callback, so the coroutine never runs and the lock it was meant to release stays held).
2. The exact lines involved and why the symptom appears intermittently.
3. Surgical diff: only the changed lines marked, no unrelated edits.
4. Regression check that fails before the fix and passes after.
5. Other places in the code with the same pattern.

---

## Example 4 · Performance optimization

**Prompt**

```text
Dùng omni-architect: script crawl 5.000 URL đang ngốn 1.5GB RAM và hay timeout.
Tối ưu cho VPS 512MB, giữ nguyên định dạng output.
```

**Mode:** Resource-Constrained Architect + Principal Systems Engineer.
**References read:** `stack-and-limits.md`, `security-and-ops.md`.

**Expected output shape**
- Diagnosis: unbounded `gather`, whole responses held in memory, no per-request timeout.
- Fix: semaphore-bounded workers, streamed responses with a size cap, results written incrementally, retry with backoff.
- Before/after budget estimate stated as an estimate, with a command to measure real RSS.

Reference implementation of the core pattern (bounded concurrency, timeouts, size cap, URL validation):

```python
from __future__ import annotations

import asyncio
import logging
from collections.abc import Iterable
from urllib.parse import urlparse

import httpx

logger = logging.getLogger("fetch_many")

ALLOWED_SCHEMES = {"https"}
MAX_URLS = 500
MAX_BYTES = 1_000_000


def validate_url(url: str) -> str:
    parsed = urlparse(url)
    if parsed.scheme not in ALLOWED_SCHEMES or not parsed.netloc:
        raise ValueError(f"Rejected URL: {url!r}")
    return url


async def _fetch_one(
    client: httpx.AsyncClient, sem: asyncio.Semaphore, url: str
) -> tuple[str, int | None, str | None]:
    async with sem:
        try:
            async with client.stream("GET", url) as resp:
                size = 0
                async for chunk in resp.aiter_bytes():
                    size += len(chunk)
                    if size > MAX_BYTES:
                        return url, resp.status_code, "response too large"
                return url, resp.status_code, None
        except httpx.TimeoutException:
            return url, None, "timeout"
        except httpx.HTTPError as exc:
            logger.warning("HTTP error for %s: %s", url, exc.__class__.__name__)
            return url, None, "http error"


async def fetch_many(
    urls: Iterable[str], concurrency: int = 10, timeout_s: float = 5.0
) -> list[tuple[str, int | None, str | None]]:
    url_list = [validate_url(u) for u in urls]
    if not url_list:
        return []
    if len(url_list) > MAX_URLS:
        raise ValueError(f"Too many URLs: {len(url_list)} > {MAX_URLS}")
    sem = asyncio.Semaphore(max(1, concurrency))
    limits = httpx.Limits(max_connections=concurrency)
    async with httpx.AsyncClient(
        timeout=httpx.Timeout(timeout_s), limits=limits, follow_redirects=False
    ) as client:
        return await asyncio.gather(*(_fetch_one(client, sem, u) for u in url_list))


if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    results = asyncio.run(fetch_many(["https://example.com"]))
    for row in results:
        print(row)
```

Verification (no network needed for the validator):

```python
# test_fetch_many.py
import pytest

from fetch_many import validate_url


def test_accepts_https() -> None:
    assert validate_url("https://example.com/a") == "https://example.com/a"


@pytest.mark.parametrize("bad", ["http://example.com", "ftp://x.io", "example.com", "https://"])
def test_rejects_bad_urls(bad: str) -> None:
    with pytest.raises(ValueError):
        validate_url(bad)
```

```bash
pip install httpx pytest
pytest -q test_fetch_many.py
python fetch_many.py
```

---

## Example 5 · UI/UX

**Prompt**

```text
Dùng omni-architect: làm landing page một trang cho bot Discord, nền tối, tương phản cao,
responsive mobile-first, không dùng framework, tổng dung lượng dưới 50KB.
```

**Mode:** Precision Product Designer.
**References read:** `workflows.md`.

**Expected output shape**
- Short design brief: audience, visual hierarchy, type scale, color tokens, breakpoints.
- Complete `index.html`, `style.css`, `script.js` (or a single file if smaller), with accessible contrast and keyboard focus states.
- Size check command (`du -sh .`) and a checklist for 360px, 768px, and 1280px widths.

---

## Example 6 · Strategy / trade-off

**Prompt**

```text
Dùng omni-architect: tôi nên dùng SQLite hay Supabase cho bot có ~2.000 user, 1 VPS nhỏ?
```

**Mode:** First-Principles Strategist.
**References read:** `workflows.md`, `stack-and-limits.md`.

**Expected output shape**
- Constraints restated (users, host size, backup needs, multi-instance plans).
- Trade-off table (footprint, complexity, latency, maintenance, failure blast radius).
- One recommendation plus the condition that flips it (for example: move to Supabase when running more than one instance or needing shared access).

---

## Prompting Tips for BOSS

- State the **environment** (host RAM, OS, Python version) and the **limits** (users, rate, size) when they matter.
- Paste the **exact error and the code** for debugging requests.
- Say **"giữ nguyên phần còn lại"** to force surgical diffs.
- Say **"chỉ skeleton"** only when a high-level outline is wanted; otherwise the skill delivers complete files.

---
`LUVES // OMNI-ARCHITECT CORE · Phát triển bởi LUVES · Server support: https://discord.gg/CCBCZuaJS4`
