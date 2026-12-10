# Registrar price sync report

- Run: `2026-12-10T20:11:05.091Z`
- Dataset: `2026-12-10T20:11:05.091Z`
- Offers: **4253** across **813** TLDs, **10** registrars (previous run: 4253, 0%)
- Verification: Verified 2860 · Snapshot 1131 · Modelled 0 · Unverified 262
- Freshness: Recently verified 2433 · Verification not recent 957 · Stale 601 · Unverified 262
- Oldest evidence date: `2026-05-12`
- Coverage: **incomplete** — 3 sources downloaded successfully but carry no evidence newer than 30 days (ionos, pikkly, opendomaindata); 1 source did not deliver usable data (namecheap); no current quote exists for ionos, squarespace — their figures are historical snapshots.

## Sources

| Source | Tier | Fetch | Attempted | Parsed | Rejected | Published | Retained | Last attempt (UTC) | Last successful fetch (UTC) | Newest evidence | Previous | New evidence? | Evidence state |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| porkbun | Verified | ok | 915 | 541 | 374 | 541 | 0 | 2026-12-10 20:11:05Z | 2026-12-10 20:11:05Z | 2026-12-10 20:11:05Z | 2026-12-09 18:24:11Z | yes | current |
| dynadot | Verified | ok | 828 | 630 | 198 | 630 | 0 | 2026-12-10 20:11:05Z | 2026-12-10 20:11:05Z | 2026-12-10 20:11:05Z | 2026-12-09 18:24:11Z | yes | current |
| gandi | Verified | ok | 856 | 761 | 95 | 761 | 0 | 2026-12-10 20:11:05Z | 2026-12-10 20:11:05Z | 2026-12-10 20:11:05Z | 2026-12-09 18:24:11Z | yes | current |
| hover | Verified | ok | 518 | 501 | 17 | 501 | 0 | 2026-12-10 20:11:05Z | 2026-12-10 20:11:05Z | 2026-12-10 20:11:05Z | 2026-12-09 18:24:11Z | yes | current |
| ionos | Verified | kept-previous | 0 | 427 | 0 | 427 | 427 | 2026-12-10 20:11:05Z | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | no | **frozen** |
| namecheap | Verified | kept-previous | 0 | 0 | 0 | 0 | 0 | 2026-12-10 20:11:05Z | — | — | — | no | no data |
| bestdomainregistrars | Snapshot | ok | 2637 | 2589 | 48 | 1218 | 0 | 2026-12-10 20:11:05Z | 2026-12-10 20:11:05Z | 2026-12-08 | 2026-12-08 | no | current |
| pikkly | Snapshot | ok | 3329 | 3232 | 97 | 174 | 0 | 2026-12-10 20:11:05Z | 2026-12-10 20:11:05Z | 2026-11-10 | 2026-11-10 | no | **frozen** |
| opendomaindata | Snapshot | ok | 605 | 593 | 12 | 1 | 0 | 2026-12-10 20:11:05Z | 2026-12-10 20:11:05Z | 2026-05-12 | 2026-05-12 | no | **frozen** |

## Registrars

| Registrar | Offers | Current | Stale | Undated | Newest evidence | Oldest evidence | Evidence state | Sources |
|---|---|---|---|---|---|---|---|---|
| Cloudflare Registrar (`cloudflare`) | 389 | 225 | 164 | 0 | 2026-11-30 | 2026-08-04 | aging | bestdomainregistrars, pikkly |
| Dynadot (`dynadot`) | 634 | 630 | 4 | 0 | 2026-12-10 20:11:05Z | 2026-11-10 | current | dynadot, pikkly |
| Gandi (`gandi`) | 767 | 762 | 5 | 0 | 2026-12-10 20:11:05Z | 2026-11-10 | current | bestdomainregistrars, gandi, pikkly |
| GoDaddy (`godaddy`) | 195 | 195 | 0 | 0 | 2026-11-23 | 2026-11-23 | aging | bestdomainregistrars |
| Hover (`hover`) | 502 | 501 | 1 | 0 | 2026-12-10 20:11:05Z | 2026-11-10 | current | hover, pikkly |
| IONOS (`ionos`) | 427 | 0 | 427 | 0 | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | **frozen** | ionos |
| Namecheap (`namecheap`) | 274 | 274 | 0 | 0 | 2026-11-23 | 2026-11-23 | aging | bestdomainregistrars |
| Porkbun (`porkbun`) | 541 | 541 | 0 | 0 | 2026-12-10 20:11:05Z | 2026-12-10 20:11:05Z | current | porkbun |
| Spaceship (`spaceship`) | 262 | 262 | 0 | 0 | 2026-12-08 | 2026-12-08 | current | bestdomainregistrars |
| Squarespace Domains (`squarespace`) | 262 | 0 | 0 | 262 | 2026-11-11 | 2026-05-12 | no data | bestdomainregistrars, opendomaindata |

## Sources that downloaded but delivered no new evidence

These sources were read successfully and their payload was accepted, but nothing inside it is newer than 30 days. The workflow being green does not mean these prices are current.

- **ionos** — newest evidence 2026-11-10 12:58:16Z, previous 2026-11-10 12:58:16Z, 427 published rows.
- **pikkly** — newest evidence 2026-11-10, previous 2026-11-10, 174 published rows.
- **opendomaindata** — newest evidence 2026-05-12, previous 2026-05-12, 1 published rows.

## Registrars with no current quote

Every published figure for these registrars is older than the stale threshold or undated, so the site shows their prices as historical snapshots and never as the current best price.

- **IONOS** — 427 offers, newest evidence 2026-11-10 12:58:16Z, sources: ionos.
- **Squarespace Domains** — 262 offers, newest evidence 2026-11-11, sources: bestdomainregistrars, opendomaindata.

## Sources needing attention

- ionos (kept-previous)
- namecheap (kept-previous)

## Significant price changes (>20%)

| Registrar | TLD | Field | Previous | Current | Change |
|---|---|---|---|---|---|
| dynadot | .shop | register | 1.49 | 2.29 | +53.7% |
| dynadot | .forum | register | 2.99 | 1.5 | -49.8% |
| dynadot | .top | register | 3.02 | 1.55 | -48.7% |
| dynadot | .click | register | 1.99 | 1.5 | -24.6% |
| dynadot | .pro | register | 3.79 | 3 | -20.8% |

## Summary

4253 offers across 813 TLDs and 10 registrars. 2860 (67%) were read directly from the registrar's own published price list; 1131 come from openly licensed dated snapshots; 0 are policy-derived; 262 cannot be dated. 601 offers (14%) are older than 30 days and are shown as stale. Oldest evidence: 2026-05-12. Coverage: incomplete — 3 sources downloaded successfully but carry no evidence newer than 30 days (ionos, pikkly, opendomaindata); 1 source did not deliver usable data (namecheap); no current quote exists for ionos, squarespace — their figures are historical snapshots. Sources not fully refreshed: ionos (kept-previous), namecheap (kept-previous).
