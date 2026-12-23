# Registrar price sync report

- Run: `2026-12-23T11:48:59.612Z`
- Dataset: `2026-12-23T11:48:59.612Z`
- Offers: **4254** across **814** TLDs, **10** registrars (previous run: 4254, 0%)
- Verification: Verified 2861 · Snapshot 1131 · Modelled 0 · Unverified 262
- Freshness: Recently verified 2434 · Verification not recent 488 · Stale 1070 · Unverified 262
- Oldest evidence date: `2026-05-12`
- Coverage: **incomplete** — 3 sources downloaded successfully but carry no evidence newer than 30 days (ionos, pikkly, opendomaindata); 1 source did not deliver usable data (namecheap); no current quote exists for godaddy, ionos, namecheap, squarespace — their figures are historical snapshots.

## Sources

| Source | Tier | Fetch | Attempted | Parsed | Rejected | Published | Retained | Last attempt (UTC) | Last successful fetch (UTC) | Newest evidence | Previous | New evidence? | Evidence state |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| porkbun | Verified | ok | 916 | 542 | 374 | 542 | 0 | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | 2026-12-22 12:04:28Z | yes | current |
| dynadot | Verified | ok | 828 | 630 | 198 | 630 | 0 | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | 2026-12-22 12:04:28Z | yes | current |
| gandi | Verified | ok | 857 | 762 | 95 | 762 | 0 | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | 2026-12-22 12:04:28Z | yes | current |
| hover | Verified | ok | 517 | 500 | 17 | 500 | 0 | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | 2026-12-22 12:04:28Z | yes | current |
| ionos | Verified | kept-previous | 0 | 427 | 0 | 427 | 427 | 2026-12-23 11:48:59Z | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | no | **frozen** |
| namecheap | Verified | kept-previous | 0 | 0 | 0 | 0 | 0 | 2026-12-23 11:48:59Z | — | — | — | no | no data |
| bestdomainregistrars | Snapshot | ok | 2637 | 2589 | 48 | 1218 | 0 | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | 2026-12-17 | 2026-12-08 | yes | current |
| pikkly | Snapshot | ok | 3329 | 3232 | 97 | 174 | 0 | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | 2026-11-10 | 2026-11-10 | no | **frozen** |
| opendomaindata | Snapshot | ok | 605 | 593 | 12 | 1 | 0 | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | 2026-05-12 | 2026-05-12 | no | **frozen** |

## Registrars

| Registrar | Offers | Current | Stale | Undated | Newest evidence | Oldest evidence | Evidence state | Sources |
|---|---|---|---|---|---|---|---|---|
| Cloudflare Registrar (`cloudflare`) | 389 | 225 | 164 | 0 | 2026-12-17 | 2026-08-04 | current | bestdomainregistrars, pikkly |
| Dynadot (`dynadot`) | 634 | 630 | 4 | 0 | 2026-12-23 11:48:59Z | 2026-11-10 | current | dynadot, pikkly |
| Gandi (`gandi`) | 768 | 763 | 5 | 0 | 2026-12-23 11:48:59Z | 2026-11-10 | current | bestdomainregistrars, gandi, pikkly |
| GoDaddy (`godaddy`) | 195 | 0 | 195 | 0 | 2026-11-23 | 2026-11-23 | **frozen** | bestdomainregistrars |
| Hover (`hover`) | 501 | 500 | 1 | 0 | 2026-12-23 11:48:59Z | 2026-11-10 | current | hover, pikkly |
| IONOS (`ionos`) | 427 | 0 | 427 | 0 | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | **frozen** | ionos |
| Namecheap (`namecheap`) | 274 | 0 | 274 | 0 | 2026-11-23 | 2026-11-23 | **frozen** | bestdomainregistrars |
| Porkbun (`porkbun`) | 542 | 542 | 0 | 0 | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | current | porkbun |
| Spaceship (`spaceship`) | 262 | 262 | 0 | 0 | 2026-12-17 | 2026-12-17 | current | bestdomainregistrars |
| Squarespace Domains (`squarespace`) | 262 | 0 | 0 | 262 | 2026-11-11 | 2026-05-12 | no data | bestdomainregistrars, opendomaindata |

## Sources that downloaded but delivered no new evidence

These sources were read successfully and their payload was accepted, but nothing inside it is newer than 30 days. The workflow being green does not mean these prices are current.

- **ionos** — newest evidence 2026-11-10 12:58:16Z, previous 2026-11-10 12:58:16Z, 427 published rows.
- **pikkly** — newest evidence 2026-11-10, previous 2026-11-10, 174 published rows.
- **opendomaindata** — newest evidence 2026-05-12, previous 2026-05-12, 1 published rows.

## Registrars with no current quote

Every published figure for these registrars is older than the stale threshold or undated, so the site shows their prices as historical snapshots and never as the current best price.

- **GoDaddy** — 195 offers, newest evidence 2026-11-23, sources: bestdomainregistrars.
- **IONOS** — 427 offers, newest evidence 2026-11-10 12:58:16Z, sources: ionos.
- **Namecheap** — 274 offers, newest evidence 2026-11-23, sources: bestdomainregistrars.
- **Squarespace Domains** — 262 offers, newest evidence 2026-11-11, sources: bestdomainregistrars, opendomaindata.

## Sources needing attention

- ionos (kept-previous)
- namecheap (kept-previous)

## Significant price changes (>20%)

| Registrar | TLD | Field | Previous | Current | Change |
|---|---|---|---|---|---|
| spaceship | .co | register | 15.53 | 4.98 | -67.9% |
| cloudflare | .events | register | 35.2 | 50.2 | +42.6% |
| cloudflare | .events | renewal | 35.2 | 50.2 | +42.6% |
| cloudflare | .ltd | register | 24.2 | 33.2 | +37.2% |
| cloudflare | .ltd | renewal | 24.2 | 33.2 | +37.2% |
| cloudflare | .domains | register | 33.2 | 45.2 | +36.1% |
| cloudflare | .domains | renewal | 33.2 | 45.2 | +36.1% |
| cloudflare | .tennis | register | 50.2 | 65.2 | +29.9% |
| cloudflare | .tennis | renewal | 50.2 | 65.2 | +29.9% |
| cloudflare | .studio | register | 31.2 | 40.2 | +28.8% |
| cloudflare | .studio | renewal | 31.2 | 40.2 | +28.8% |
| cloudflare | .community | register | 35.2 | 44.2 | +25.6% |
| cloudflare | .community | renewal | 35.2 | 44.2 | +25.6% |
| cloudflare | .solutions | register | 24.2 | 30.2 | +24.8% |
| cloudflare | .solutions | renewal | 24.2 | 30.2 | +24.8% |

## Summary

4254 offers across 814 TLDs and 10 registrars. 2861 (67%) were read directly from the registrar's own published price list; 1131 come from openly licensed dated snapshots; 0 are policy-derived; 262 cannot be dated. 1070 offers (25%) are older than 30 days and are shown as stale. Oldest evidence: 2026-05-12. Coverage: incomplete — 3 sources downloaded successfully but carry no evidence newer than 30 days (ionos, pikkly, opendomaindata); 1 source did not deliver usable data (namecheap); no current quote exists for godaddy, ionos, namecheap, squarespace — their figures are historical snapshots. Sources not fully refreshed: ionos (kept-previous), namecheap (kept-previous).
