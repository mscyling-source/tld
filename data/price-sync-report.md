# Registrar price sync report

- Run: `2026-12-31T12:42:28.964Z`
- Dataset: `2026-12-31T12:42:28.964Z`
- Offers: **4255** across **814** TLDs, **10** registrars (previous run: 4255, 0%)
- Verification: Verified 2821 · Snapshot 1172 · Modelled 0 · Unverified 262
- Freshness: Recently verified 1764 · Verification not recent 1165 · Stale 1064 · Unverified 262
- Oldest evidence date: `2026-05-12`
- Coverage: **incomplete** — 2 sources downloaded successfully but carry no evidence newer than 30 days (ionos, opendomaindata); 3 sources did not deliver usable data (dynadot, namecheap, bestdomainregistrars); no current quote exists for godaddy, ionos, namecheap, squarespace — their figures are historical snapshots.

## Sources

| Source | Tier | Fetch | Attempted | Parsed | Rejected | Published | Retained | Last attempt (UTC) | Last successful fetch (UTC) | Newest evidence | Previous | New evidence? | Evidence state |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| porkbun | Verified | ok | 921 | 543 | 378 | 543 | 0 | 2026-12-31 12:42:28Z | 2026-12-31 12:42:28Z | 2026-12-31 12:42:28Z | 2026-12-30 12:15:38Z | yes | current |
| dynadot | Verified | kept-previous | 0 | 630 | 0 | 630 | 630 | 2026-12-31 12:42:28Z | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | no | aging |
| gandi | Verified | ok | 814 | 721 | 93 | 721 | 0 | 2026-12-31 12:42:28Z | 2026-12-31 12:42:28Z | 2026-12-31 12:42:28Z | 2026-12-30 12:15:38Z | yes | current |
| hover | Verified | ok | 517 | 500 | 17 | 500 | 0 | 2026-12-31 12:42:28Z | 2026-12-31 12:42:28Z | 2026-12-31 12:42:28Z | 2026-12-30 12:15:38Z | yes | current |
| ionos | Verified | kept-previous | 0 | 427 | 0 | 427 | 427 | 2026-12-31 12:42:28Z | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | no | **frozen** |
| namecheap | Verified | kept-previous | 0 | 0 | 0 | 0 | 0 | 2026-12-31 12:42:28Z | — | — | — | no | no data |
| bestdomainregistrars | Snapshot | ok | 2637 | 2589 | 48 | 1217 | 0 | 2026-12-31 12:42:28Z | 2026-12-31 12:42:28Z | 2026-12-17 | 2026-12-17 | no | aging |
| pikkly | Snapshot | ok | 3343 | 3247 | 96 | 216 | 0 | 2026-12-31 12:42:28Z | 2026-12-31 12:42:28Z | 2026-12-27 | 2026-12-27 | no | current |
| opendomaindata | Snapshot | ok | 605 | 593 | 12 | 1 | 0 | 2026-12-31 12:42:28Z | 2026-12-31 12:42:28Z | 2026-05-12 | 2026-05-12 | no | **frozen** |

## Registrars

| Registrar | Offers | Current | Stale | Undated | Newest evidence | Oldest evidence | Evidence state | Sources |
|---|---|---|---|---|---|---|---|---|
| Cloudflare Registrar (`cloudflare`) | 389 | 225 | 164 | 0 | 2026-12-17 | 2026-08-04 | aging | bestdomainregistrars, pikkly |
| Dynadot (`dynadot`) | 634 | 630 | 4 | 0 | 2026-12-23 11:48:59Z | 2026-12-23 | aging | dynadot, pikkly |
| Gandi (`gandi`) | 768 | 768 | 0 | 0 | 2026-12-31 12:42:28Z | 2026-12-27 | current | gandi, pikkly |
| GoDaddy (`godaddy`) | 195 | 0 | 195 | 0 | 2026-11-23 | 2026-11-23 | **frozen** | bestdomainregistrars |
| Hover (`hover`) | 501 | 501 | 0 | 0 | 2026-12-31 12:42:28Z | 2026-12-27 | current | hover, pikkly |
| IONOS (`ionos`) | 427 | 0 | 427 | 0 | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | **frozen** | ionos |
| Namecheap (`namecheap`) | 274 | 0 | 274 | 0 | 2026-11-23 | 2026-11-23 | **frozen** | bestdomainregistrars |
| Porkbun (`porkbun`) | 543 | 543 | 0 | 0 | 2026-12-31 12:42:28Z | 2026-12-31 12:42:28Z | current | porkbun |
| Spaceship (`spaceship`) | 262 | 262 | 0 | 0 | 2026-12-17 | 2026-12-17 | aging | bestdomainregistrars |
| Squarespace Domains (`squarespace`) | 262 | 0 | 0 | 262 | 2026-11-11 | 2026-05-12 | no data | bestdomainregistrars, opendomaindata |

## Sources that downloaded but delivered no new evidence

These sources were read successfully and their payload was accepted, but nothing inside it is newer than 30 days. The workflow being green does not mean these prices are current.

- **ionos** — newest evidence 2026-11-10 12:58:16Z, previous 2026-11-10 12:58:16Z, 427 published rows.
- **opendomaindata** — newest evidence 2026-05-12, previous 2026-05-12, 1 published rows.

## Registrars with no current quote

Every published figure for these registrars is older than the stale threshold or undated, so the site shows their prices as historical snapshots and never as the current best price.

- **GoDaddy** — 195 offers, newest evidence 2026-11-23, sources: bestdomainregistrars.
- **IONOS** — 427 offers, newest evidence 2026-11-10 12:58:16Z, sources: ionos.
- **Namecheap** — 274 offers, newest evidence 2026-11-23, sources: bestdomainregistrars.
- **Squarespace Domains** — 262 offers, newest evidence 2026-11-11, sources: bestdomainregistrars, opendomaindata.

## Sources needing attention

- dynadot (kept-previous)
- ionos (kept-previous)
- namecheap (kept-previous)

## Significant price changes (>20%)

| Registrar | TLD | Field | Previous | Current | Change |
|---|---|---|---|---|---|
| gandi | .pics | register | 1.99 | 38.38 | +1828.6% |
| gandi | .pro | register | 3.99 | 30.77 | +671.2% |
| gandi | .alsace | register | 10.99 | 53.09 | +383.1% |
| gandi | .paris | register | 16.99 | 52 | +206.1% |
| gandi | .property | register | 59.99 | 149.78 | +149.7% |

## Summary

4255 offers across 814 TLDs and 10 registrars. 2821 (66%) were read directly from the registrar's own published price list; 1172 come from openly licensed dated snapshots; 0 are policy-derived; 262 cannot be dated. 1064 offers (25%) are older than 30 days and are shown as stale. Oldest evidence: 2026-05-12. Coverage: incomplete — 2 sources downloaded successfully but carry no evidence newer than 30 days (ionos, opendomaindata); 3 sources did not deliver usable data (dynadot, namecheap, bestdomainregistrars); no current quote exists for godaddy, ionos, namecheap, squarespace — their figures are historical snapshots. Sources not fully refreshed: dynadot (kept-previous), ionos (kept-previous), namecheap (kept-previous).
