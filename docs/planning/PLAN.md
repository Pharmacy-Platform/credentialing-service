# Credentialing service plan

## Goal

One Go service on Cloud Run with its own Postgres database and Google Cloud projects (staging first). A provider submits name and NPI. The service returns licenses, expirations, DEA matches, OIG/SAM screening, stored proof, and webhooks before expiration.

Paid vendor APIs (FSMB PDC, Baton) are out of scope. Source fees target $0; cost is our infrastructure and browser workers.

## Phases

### Phase 0 — Site inventory (current)

- Split prescribing license types into research groups (`LICENSE_TYPE_GROUPS.md`).
- For each group and state (50 states + DC), document the official lookup: URL, search fields, result shape, captcha, disambiguation, and every license field on the proof page.
- Store under `docs/site-research/<group>/<ST>/`.
- Track blockers in `docs/site-research/ISSUES.md`.
- Run research with `prompts/SITE_RESEARCH_PARALLEL.md` (up to 10 concurrent subagents).

### Phase 1 — Foundation

- OpenAPI and migrations for providers, checks, licenses, evidence, monitors.
- NPPES lookup, OIG LEIE ingest, SAM exclusions ingest.
- DEA RDA nightly ingest (file never exposed to callers).
- Staging project and Cloud SQL.

### Phase 2 — Adapters

- Prefer official bulk files and APIs where they exist.
- One Go package per board site (or per state portal) for live lookup + screenshot.
- Python sidecar or worker only where PyPasser / Playwright stack is required; Go orchestrates.
- Rate limits per site.

### Phase 3 — API and monitoring

- `POST /v1/providers/checks`, background workers, proof storage.
- Expiration webhooks (90, 60, 30, 15, 10, 5, 3, 2, 1 days) with recheck.
- Nursys e-Notify for enrolled nurses.

### Phase 4 — Callers

- Fizy Health, clinic-app, EPCS evidence attachment, pharmacy-partners proxy.

## Non-goals (for now)

- Exposing the DEA file or selling credentialing as a data product.
- Growing this logic inside fizy-meds, EPCS, or pharmacy.

## Rules of engagement

- Counsel reviews automated board access before production traffic.
- No patient or real provider PHI in git, logs, or fixtures.
- Board terms and robots policies are recorded in each state's `FLOW.md`.