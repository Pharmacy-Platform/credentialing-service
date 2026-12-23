# Captcha and bot protection

Automation uses a real browser first. Identify what each site uses, then choose a handler. Primary open-source stack: [PyPasser](https://github.com/xHossein/PyPasser) (MIT) and/or [playwright-captcha](https://github.com/techinz/playwright-captcha).

Record the choice in each state's `FLOW.md` under **Captcha**.

## PyPasser modules (reference)

| Site pattern | PyPasser target | Browser needed? |
| --- | --- | --- |
| reCAPTCHA v2 checkbox / audio | `recaptcha_v2` | Yes (Patchright / Playwright) |
| reCAPTCHA v3 | `recaptcha_v3` | No (HTTP; score not guaranteed) |
| Cloudflare Turnstile | `cloudflare_turnstile` | Yes |
| Cloudflare interstitial ("Just a moment") | `cloudflare_interstitial` | Yes |
| GeeTest v4 | `geetest_v4` | No |
| Image / custom | Document; may need site-specific CV or manual queue |

Also note Imperva/Incapsula on Nursys and similar WAFs in `ISSUES.md`; PyPasser may need proxy + stealth browser (Camoufox, Patchright).

## Policy

- Prefer official bulk download or API when the board publishes one (no captcha).
- Document terms of use URL in `FLOW.md`.
- If a site forbids automated access and offers no bulk file, record in `ISSUES.md` and keep the adapter out of production until counsel approves.

## Wiring (later)

- Go worker calls a small Python `tools/browser-worker` via HTTP or Cloud Run job when `FLOW.md` marks `handler: pypasser`.
- One captcha solve per session; reuse cookies for the result page and screenshot.