# Browser-log–driven diagnosis and remediation (Vistos bot)

This document records **how we proceed** when the bot misbehaves—especially **login UI not appearing** or **no transition after login / reCAPTCHA**—by grounding fixes in **browser evidence** and file logs, not guesses.

## 1. Goals

- Separate **server-side** failures (503, maintenance HTML, MNE outage) from **client/automation** issues (selectors, navigation barriers, timeouts).
- Preserve a **reproducible audit trail**: console, network-class symptoms, URL, title, visible text, and captures on disk.
- Change code only after a **failure class** is identified from that evidence (see [08_triage_and_success.md](08_triage_and_success.md) sequential rule).

## 2. Artifacts to attach and use

| Source | Path / mechanism | Use in analysis |
|--------|-------------------|-----------------|
| Run log | `new_bot/logs/visa_bot_run_*.log` | Stack order: preflight, `goto`, CAPTCHA, post-login, Questionario. |
| Browser console | Forwarded to Python log when `log_browser_console` is true (`config1.toml`) | `503`, `400`, `net::ERR_TIMED_OUT`, resource URLs. |
| Error bundle | `new_bot/browser_error_reports/<user>_<reason>_<timestamp>.json` (+ `.png`) | `url`, `title`, `visible_text`, `html_snippet`, screenshot. |
| Structured register | `new_bot/logs/error_register.jsonl` (if present) | Searchable JSON lines; `reason`, `error_class`, `triage_hint`. |
| Legacy | `new_bot/debug_screenshots/`, `new_bot/debug_html/` | Extra HTML/PNG on some paths. |

**When reporting an issue:** attach (or zip) the **single run log** covering the failure **and** the matching **browser_error_reports** JSON (+ PNG) for that timestamp, plus the **username** and **proxy line** (redact password segment if sharing outside the secure environment).

## 3. Failure classes (current focus)

### A. Login window / `input[name="username"]` never usable

**Symptoms:** Maintenance title, endless load, timeout, or DOM never contains the field.

**Distinguish:**

- **MNE maintenance / 503** — `title` / body contains *Serviço Indisponível*, *manutenção*; HTTP 503 on resources. *No client-only fix; wait and retry.*
- **Slow navigation / Playwright “waiting for navigation to finish”** — use DOM polling (`wait_for_function`) instead of blocking `wait_for_selector` (already reflected in `visa_bot.py` for login).
- **Wrong or unstable URL** — confirm `https://pedidodevistos.mne.gov.pt/VistosOnline/...` (spelling **Vistos**, not “Vistas”).
- **Proxy / TLS** — preflight timeouts, `ERR_TIMED_OUT`; try another session or proxy; see `_classify_proxy_error()`.

### B. After login and reCAPTCHA: no transition (e.g. Questionario)

**Symptoms:** `href_count=0`, title still *Serviço Indisponível* on `/VistosOnline/`, or `goto` to `/Questionario` → 503 / timeout / session-lost page.

**Distinguish:**

- **Server returns maintenance** on the “authenticated” URL — not a missing click; the portal HTML never appears.
- **Real portal but no link in DOM** — possible SPA delay, A/B layout, or iframe; need HTML/screenshot from bundle.
- **Session cookies rejected on next navigation** — session-lost text; may need stricter same-proxy resume or server recovery.

## 4. Process for the implementing engineer / AI agent

1. **Reproduce or locate** one failed run in `visa_bot_run_*.log` and note exact timestamps.
2. **Open** the corresponding `browser_error_reports/*.json` and screenshot; read `url`, `title`, `visible_text` / snippet.
3. **Classify** using §3; if maintenance/503, document as **external** and stop code churn for that run.
4. If **automation** class: locate the function in `visa_bot.py` (login navigation, `_playwright_continue_after_login_flow`, Questionario helpers) and patch **minimally**; add or tighten logging if the next run still lacks evidence.
5. **Update** [04_error_tracking.md](04_error_tracking.md) if new `reason` values, log paths, or TOML keys are introduced.
6. **Update** [06_future_direction.md](06_future_direction.md) if follow-ups remain (e.g. new selector from a saved HTML).

## 5. Config knobs relevant to investigation

- `log_browser_console` — browser console → file log.
- `browser_error_max_text_chars` / `browser_error_max_html_chars` — bundle size.
- `login_username_total_wait_ms`, MNE maintenance / backoff keys — see `config1.toml` comments.

## 6. Out of scope (until official API exists)

Replacing the **entire** Vistos Online flow with a non-browser channel is not assumed; remediation stays within browser automation and operational constraints (proxy, MNE availability).
