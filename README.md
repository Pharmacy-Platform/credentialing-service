# credentialing-service

Provider credentialing API: NPI and name in; state licenses, DEA, exclusions, proof, and monitoring out.

Callers are clinic-app, Fizy Health, pharmacy-partners, EPCS evidence, and later external integrators. The DEA RDA file and board evidence stay inside this service.

Estate map and cross-app rules live in [Pharmacy-Platform/pharmacy-platform](https://github.com/Pharmacy-Platform/pharmacy-platform).

## Status

Research and site inventory first. Application code starts after `docs/site-research/` has a flow for every license group and jurisdiction we support.

## Layout

| Path | Purpose |
| --- | --- |
| `docs/planning/PLAN.md` | High-level build plan |
| `docs/planning/LICENSE_TYPE_GROUPS.md` | How prescribing types map to boards and national sources |
| `docs/planning/CAPTCHA_HANDLING.md` | Captcha families and PyPasser / browser stack notes |
| `docs/site-research/` | Per-state flows, screenshots, field maps |
| `prompts/SITE_RESEARCH_PARALLEL.md` | Paste into a chat to run parallel site research subagents |
| `api/openapi.yaml` | HTTP contract (stub until handlers exist) |

## Local research

Use real browsers against official board sites. Synthetic names only in screenshots committed to the repo. See `.cursor/rules/site-research.mdc`.