# Registrar price sync report

- Run: `2026-12-08T15:54:07.601Z`
- Dataset: `2026-12-08T15:54:07.601Z`
- Offers: **4253** across **813** TLDs, **10** registrars (previous run: 4253, 0%)
- Verification: Verified 2860 · Snapshot 1131 · Modelled 0 · Unverified 262
- Freshness: Recently verified 2433 · Verification not recent 1394 · Stale 164 · Unverified 262
- Oldest evidence date: `2026-05-12`
- Coverage: **incomplete** — 1 source downloaded successfully but carries no evidence newer than 30 days (opendomaindata); 4 sources did not deliver usable data (ionos, namecheap, bestdomainregistrars, pikkly); no current quote exists for squarespace — their figures are historical snapshots.

## Sources

| Source | Tier | Fetch | Attempted | Parsed | Rejected | Published | Retained | Last attempt (UTC) | Last successful fetch (UTC) | Newest evidence | Previous | New evidence? | Evidence state |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| porkbun | Verified | ok | 915 | 541 | 374 | 541 | 0 | 2026-12-08 15:54:07Z | 2026-12-08 15:54:07Z | 2026-12-08 15:54:07Z | 2026-12-07 16:14:26Z | yes | current |
| dynadot | Verified | ok | 828 | 630 | 198 | 630 | 0 | 2026-12-08 15:54:07Z | 2026-12-08 15:54:07Z | 2026-12-08 15:54:07Z | 2026-12-07 16:14:26Z | yes | current |
| gandi | Verified | ok | 856 | 761 | 95 | 761 | 0 | 2026-12-08 15:54:07Z | 2026-12-08 15:54:07Z | 2026-12-08 15:54:07Z | 2026-12-07 16:14:26Z | yes | current |
| hover | Verified | ok | 518 | 501 | 17 | 501 | 0 | 2026-12-08 15:54:07Z | 2026-12-08 15:54:07Z | 2026-12-08 15:54:07Z | 2026-12-07 16:14:26Z | yes | current |
| ionos | Verified | kept-previous | 0 | 427 | 0 | 427 | 427 | 2026-12-08 15:54:07Z | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | no | aging |
| namecheap | Verified | kept-previous | 0 | 0 | 0 | 0 | 0 | 2026-12-08 15:54:07Z | — | — | — | no | no data |
| bestdomainregistrars | Snapshot | ok | 2637 | 2589 | 48 | 1218 | 0 | 2026-12-08 15:54:07Z | 2026-12-08 15:54:07Z | 2026-11-30 | 2026-11-30 | no | aging |
| pikkly | Snapshot | ok | 3329 | 3232 | 97 | 174 | 0 | 2026-12-08 15:54:07Z | 2026-12-08 15:54:07Z | 2026-11-10 | 2026-11-10 | no | aging |
| opendomaindata | Snapshot | ok | 605 | 593 | 12 | 1 | 0 | 2026-12-08 15:54:07Z | 2026-12-08 15:54:07Z | 2026-05-12 | 2026-05-12 | no | **frozen** |

## Registrars

| Registrar | Offers | Current | Stale | Undated | Newest evidence | Oldest evidence | Evidence state | Sources |
|---|---|---|---|---|---|---|---|---|
| Cloudflare Registrar (`cloudflare`) | 389 | 225 | 164 | 0 | 2026-11-30 | 2026-08-04 | aging | bestdomainregistrars, pikkly |
| Dynadot (`dynadot`) | 634 | 634 | 0 | 0 | 2026-12-08 15:54:07Z | 2026-11-10 | current | dynadot, pikkly |
| Gandi (`gandi`) | 767 | 767 | 0 | 0 | 2026-12-08 15:54:07Z | 2026-11-10 | current | bestdomainregistrars, gandi, pikkly |
| GoDaddy (`godaddy`) | 195 | 195 | 0 | 0 | 2026-11-23 | 2026-11-23 | aging | bestdomainregistrars |
| Hover (`hover`) | 502 | 502 | 0 | 0 | 2026-12-08 15:54:07Z | 2026-11-10 | current | hover, pikkly |
| IONOS (`ionos`) | 427 | 427 | 0 | 0 | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | aging | ionos |
| Namecheap (`namecheap`) | 274 | 274 | 0 | 0 | 2026-11-23 | 2026-11-23 | aging | bestdomainregistrars |
| Porkbun (`porkbun`) | 541 | 541 | 0 | 0 | 2026-12-08 15:54:07Z | 2026-12-08 15:54:07Z | current | porkbun |
| Spaceship (`spaceship`) | 262 | 262 | 0 | 0 | 2026-11-09 | 2026-11-09 | aging | bestdomainregistrars |
| Squarespace Domains (`squarespace`) | 262 | 0 | 0 | 262 | 2026-11-11 | 2026-05-12 | no data | bestdomainregistrars, opendomaindata |

## Sources that downloaded but delivered no new evidence

These sources were read successfully and their payload was accepted, but nothing inside it is newer than 30 days. The workflow being green does not mean these prices are current.

- **opendomaindata** — newest evidence 2026-05-12, previous 2026-05-12, 1 published rows.

## Registrars with no current quote

Every published figure for these registrars is older than the stale threshold or undated, so the site shows their prices as historical snapshots and never as the current best price.

- **Squarespace Domains** — 262 offers, newest evidence 2026-11-11, sources: bestdomainregistrars, opendomaindata.

## Sources needing attention

- ionos (kept-previous)
- namecheap (kept-previous)

## Summary

4253 offers across 813 TLDs and 10 registrars. 2860 (67%) were read directly from the registrar's own published price list; 1131 come from openly licensed dated snapshots; 0 are policy-derived; 262 cannot be dated. 164 offers (4%) are older than 30 days and are shown as stale. Oldest evidence: 2026-05-12. Coverage: incomplete — 1 source downloaded successfully but carries no evidence newer than 30 days (opendomaindata); 4 sources did not deliver usable data (ionos, namecheap, bestdomainregistrars, pikkly); no current quote exists for squarespace — their figures are historical snapshots. Sources not fully refreshed: ionos (kept-previous), namecheap (kept-previous).
