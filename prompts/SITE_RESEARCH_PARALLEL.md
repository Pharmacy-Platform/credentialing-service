# Prompt: parallel board site research

Paste everything below the line into a **new** Agent chat rooted at `credentialing-service`. The parent agent orchestrates subagents; it does not browse fifty states itself.

---

You are running **Phase 0 site inventory** for the credentialing-service repository. Read `docs/planning/PLAN.md`, `LICENSE_TYPE_GROUPS.md`, and `docs/site-research/README.md` before starting.

## Objective

Produce complete documentation under `docs/site-research/<group>/<ST>/` for every row in `docs/site-research/WORK_QUEUE.md` that is still `pending`, plus national tasks. When finished, every jurisdiction we care about has `FLOW.md`, `FIELDS.md`, and screenshots (synthetic providers only), and `ISSUES.md` lists anything blocked.

## Concurrency

- Run at most **10** subagents in parallel (`Task` tool, `subagent_type`: `explore` or `generalPurpose`, `model`: thorough).
- When one subagent **completes**, start the **next** `pending` task from the queue so active count stays at 10 until the queue is empty.
- Assign each subagent **exactly one** queue row: either `(group, state)` or one `_national` slug.

## Each subagent must

1. Mark its row `in_progress` in `WORK_QUEUE.md` with a short assignee note (chat id or task id).
2. Read `docs/planning/LICENSE_TYPE_GROUPS.md` for the group's ordering types.
3. Find an **NPPES** test provider for that state and profession (public API only). Record NPI and search fields used in `FLOW.md`; no PHI in git beyond what already appears on the public board result.
4. Open the **official** board lookup URL in a browser. Navigate through search, captcha (if any), results table, and detail page.
5. Save screenshots under `docs/site-research/<group>/<ST>/screenshots/` as `01-search.png`, `02-results.png`, `03-detail.png`. If screenshots contain a real person's face or home address, redact or regenerate with a more synthetic case and do not commit sensitive shots (placeholders are OK if blocked).
6. Write `FLOW.md` from `_templates/FLOW.md`: full click path, captcha identification, **PyPasser** module from `docs/planning/CAPTCHA_HANDLING.md`, disambiguation when multiple matches, and table-vs-detail behavior.
7. Write `FIELDS.md` from `_templates/FIELDS.md`: every license-related column and label, especially **license number**, **status**, **issue** and **expiration** dates, discipline, and compact/prescribing flags.
8. If the state does not license that profession, add `NOT_LICENSED.md` and set queue status `n/a`.
9. On captcha failure, WAF loop, login wall, or terms forbidding automation: append a structured entry to `docs/site-research/ISSUES.md` and set status `blocked`.
10. Mark the row `done` (or `blocked` / `n/a`) in `WORK_QUEUE.md`.

## Subagent prompt template

When spawning, include verbatim:

```
Full Repository Path: C:\Users\s\OneDrive\Desktop\credentialing-service
Task: Site research for license group "{group}" in state "{state}" (or national "{slug}").

Follow docs/site-research/README.md and prompts/SITE_RESEARCH_PARALLEL.md for this repository.
Deliver FLOW.md, FIELDS.md, screenshots, WORK_QUEUE.md update, and ISSUES.md if blocked.
Use NPPES to pick a practice-location-matched provider for disambiguation examples.
Identify captcha type and PyPasser handler per CAPTCHA_HANDLING.md.
Document multiple-match tie-breakers and table row click behavior.
```

## Order of work

1. All `_national` rows first.
2. Then high-volume prescribing states: TX, CA, FL, NY, PA, IL, OH, GA, NC, MI (all groups).
3. Remaining `(group, state)` in any order until queue empty.

## Parent agent completion criteria

- `WORK_QUEUE.md` has no `pending` or `in_progress` rows except those intentionally deferred.
- `ISSUES.md` captures every `blocked` item with enough detail for counsel and engineering.
- Summarize counts: done, blocked, n/a, and list top captcha types found.

Do not write production Go adapters in this run. Research and documentation only.