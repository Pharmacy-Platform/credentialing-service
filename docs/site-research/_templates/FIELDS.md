# {Group} — {State} — field map

Map every value shown on the license proof page to the credentialing API model.

## Identity

| UI label | Example | Our field | Type | Notes |
| --- | --- | --- | --- | --- |
| | | | | |

## License

| UI label | Example | Our field | Type | Notes |
| --- | --- | --- | --- | --- |
| License number | | `license_number` | string | |
| License type | | `license_type` | string | |
| Status | | `status` | enum | map raw → `active` \| `inactive` \| `expired` \| `suspended` \| `unknown` |
| Issue date | | `issued_at` | date | |
| Expiration date | | `expires_at` | date | |
| Discipline / actions | | `discipline_summary` | string | |

## Secondary tables (if any)

Document extra tabs or sections (CE, malpractice, compact, prescribing authority).

## Normalization

- Date format on site:
- Status tokens: