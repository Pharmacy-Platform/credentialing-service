# Site research output

Each **license group** has a folder. Inside, each **state** has:

| File | Content |
| --- | --- |
| `FLOW.md` | Step-by-step navigation, URLs, captcha type, PyPasser handler, disambiguation |
| `FIELDS.md` | Every license-related field on the proof view and how it maps to our model |
| `screenshots/` | PNG proof of search form, results, and detail page (gitignored by default; add with synthetic data only) |
| `NOT_LICENSED.md` | Optional — state does not issue this profession |

Copy `../_templates/` when starting a new state folder.

National sources live under `_national/`.

Blockers and open questions: `ISSUES.md` at this directory's root.

Queue status: `WORK_QUEUE.md`.