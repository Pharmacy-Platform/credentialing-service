# License type groups

Splitting by **who runs the board website** and **which search portals share one adapter**. Clinic ordering types come from fizy-meds `AllowedLicenseTypes`; research groups collapse types that use the same state portal.

## Research groups

| Group folder | Ordering types | Typical issuer | Notes |
| --- | --- | --- | --- |
| `physician` | MD, DO | State medical board, osteopathic board | Some states split MD vs DO (separate URLs — document both in `FLOW.md`) |
| `physician-assistant` | PA | Medical board or PA-specific board | Often same portal as physician; still a separate research task |
| `advanced-practice-nurse` | NP, APRN, FNP | State nursing board + Nursys | Document state site and Nursys QuickConfirm coverage; 14 states APRN gaps on Nursys |
| `registered-nurse` | RN | State nursing board + Nursys | May share portal with APN group |
| `dental` | DMD/DDS | Dental board | |
| `podiatry` | DPM | Podiatry board | |
| `optometry` | OD | Board of optometry | |
| `naturopathic` | ND | Naturopathic board | Mark `n/a` where state does not license ND |
| `veterinary` | DVM, VMD | Veterinary board | Treat VMD as DVM |

Types in ordering but not a separate group yet: `VDM` (alias handling), `OTHER` (manual follow-up).

## National sources (`docs/site-research/_national/`)

| Slug | Source | Use |
| --- | --- | --- |
| `nppes` | CMS NPPES API | Disambiguation: name, credential, practice address, taxonomy |
| `dea-rda` | DEA RDA periodic file | Registration numbers (internal only) |
| `oig-leie` | OIG LEIE | Exclusions |
| `sam-exclusions` | SAM.gov API | Exclusions |
| `nursys-e-notify` | NCSBN e-Notify | Nurse monitoring (post-enrollment) |
| `nursys-quickconfirm` | NCSBN QuickConfirm | Multi-state nurse lookup (captcha) — under `advanced-practice-nurse/_national/` |

## NPI test provider selection (research)

For each `(group, state)` task:

1. Query NPPES for an active provider with taxonomy matching the group, **primary practice location in that state**, and a **distinct** name (avoid "John Smith" without extra filters).
2. Record only: NPI, synthetic display name used in docs, city, credential — not full DOB or home address unless the board search requires it.
3. If no suitable NPI, use the board's published example name or mark `blocked` in `WORK_QUEUE.md`.

## Disambiguation fields to document

- Last, first, middle, suffix
- License number (when known from NPPES other-identifier or secondary search)
- NPI (if the board accepts it)
- City, ZIP, county
- Specialty or profession dropdown value
- School or graduation year (if required)
- SSN last four (if required — flag for counsel; do not store in git)

## Result shapes to document

- Single profile page
- Search results **table** → which column links to detail
- Multiple matches → tie-break order
- PDF-only or print view
- Status vocabulary (active, inactive, expired, suspended, probation)