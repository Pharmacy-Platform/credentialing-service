# {Group} — {State} — lookup flow

- **License group:**
- **State:**
- **Official name of board:**
- **Terms / acceptable use URL:**
- **Lookup URL:**
- **Bulk / API alternative:** (none | URL | description)
- **Last verified:** YYYY-MM-DD
- **Researcher:**

## Search inputs

| Field | Required | Example | Notes |
| --- | --- | --- | --- |
| | | | |

## Step-by-step flow

1.
2.
3.

## Captcha and automation

| Item | Value |
| --- | --- |
| Protection | (none / reCAPTCHA v2 / v3 / Turnstile / hCaptcha / custom image / Incapsula) |
| PyPasser module | (see CAPTCHA_HANDLING.md) |
| Browser | (Patchright / Camoufox / none) |
| Proxy required | (yes/no) |
| Session reuse | |

## Disambiguation

When the search returns **multiple** rows:

| Priority | Signal |
| --- | --- |
| 1 | |
| 2 | |

## Screenshots

| Step | File |
| --- | --- |
| Search form | `screenshots/01-search.png` |
| Results list | `screenshots/02-results.png` |
| License detail | `screenshots/03-detail.png` |

## Adapter notes (for Phase 2)

- **Package path:** `internal/board/{group}/{state_lower}/`
- **Rate limit:**
- **Idempotency key:**