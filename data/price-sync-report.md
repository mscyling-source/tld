# Registrar price sync report

- Run: `2027-01-01T13:11:05.938Z`
- Dataset: `2027-01-01T13:11:05.938Z`
- Offers: **4255** across **814** TLDs, **10** registrars (previous run: 4255, 0%)
- Verification: Verified 2862 · Snapshot 1131 · Modelled 0 · Unverified 262
- Freshness: Recently verified 1805 · Verification not recent 1124 · Stale 1064 · Unverified 262
- Oldest evidence date: `2026-05-12`
- Coverage: **incomplete** — 2 sources downloaded successfully but carry no evidence newer than 30 days (ionos, opendomaindata); 3 sources did not deliver usable data (dynadot, namecheap, bestdomainregistrars); no current quote exists for godaddy, ionos, namecheap, squarespace — their figures are historical snapshots.

## Sources

| Source | Tier | Fetch | Attempted | Parsed | Rejected | Published | Retained | Last attempt (UTC) | Last successful fetch (UTC) | Newest evidence | Previous | New evidence? | Evidence state |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| porkbun | Verified | ok | 921 | 543 | 378 | 543 | 0 | 2027-01-01 13:11:05Z | 2027-01-01 13:11:05Z | 2027-01-01 13:11:05Z | 2026-12-31 12:42:28Z | yes | current |
| dynadot | Verified | kept-previous | 0 | 630 | 0 | 630 | 630 | 2027-01-01 13:11:05Z | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | 2026-12-23 11:48:59Z | no | aging |
| gandi | Verified | ok | 857 | 762 | 95 | 762 | 0 | 2027-01-01 13:11:05Z | 2027-01-01 13:11:05Z | 2027-01-01 13:11:05Z | 2026-12-31 12:42:28Z | yes | current |
| hover | Verified | ok | 517 | 500 | 17 | 500 | 0 | 2027-01-01 13:11:05Z | 2027-01-01 13:11:05Z | 2027-01-01 13:11:05Z | 2026-12-31 12:42:28Z | yes | current |
| ionos | Verified | kept-previous | 0 | 427 | 0 | 427 | 427 | 2027-01-01 13:11:05Z | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | no | **frozen** |
| namecheap | Verified | kept-previous | 0 | 0 | 0 | 0 | 0 | 2027-01-01 13:11:05Z | — | — | — | no | no data |
| bestdomainregistrars | Snapshot | ok | 2637 | 2589 | 48 | 1217 | 0 | 2027-01-01 13:11:05Z | 2027-01-01 13:11:05Z | 2026-12-17 | 2026-12-17 | no | aging |
| pikkly | Snapshot | ok | 3343 | 3247 | 96 | 175 | 0 | 2027-01-01 13:11:05Z | 2027-01-01 13:11:05Z | 2026-12-27 | 2026-12-27 | no | current |
| opendomaindata | Snapshot | ok | 605 | 593 | 12 | 1 | 0 | 2027-01-01 13:11:05Z | 2027-01-01 13:11:05Z | 2026-05-12 | 2026-05-12 | no | **frozen** |

## Registrars

| Registrar | Offers | Current | Stale | Undated | Newest evidence | Oldest evidence | Evidence state | Sources |
|---|---|---|---|---|---|---|---|---|
| Cloudflare Registrar (`cloudflare`) | 389 | 225 | 164 | 0 | 2026-12-17 | 2026-08-04 | aging | bestdomainregistrars, pikkly |
| Dynadot (`dynadot`) | 634 | 630 | 4 | 0 | 2026-12-23 11:48:59Z | 2026-12-23 | aging | dynadot, pikkly |
| Gandi (`gandi`) | 768 | 768 | 0 | 0 | 2027-01-01 13:11:05Z | 2026-12-27 | current | gandi, pikkly |
| GoDaddy (`godaddy`) | 195 | 0 | 195 | 0 | 2026-11-23 | 2026-11-23 | **frozen** | bestdomainregistrars |
| Hover (`hover`) | 501 | 501 | 0 | 0 | 2027-01-01 13:11:05Z | 2026-12-27 | current | hover, pikkly |
| IONOS (`ionos`) | 427 | 0 | 427 | 0 | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | **frozen** | ionos |
| Namecheap (`namecheap`) | 274 | 0 | 274 | 0 | 2026-11-23 | 2026-11-23 | **frozen** | bestdomainregistrars |
| Porkbun (`porkbun`) | 543 | 543 | 0 | 0 | 2027-01-01 13:11:05Z | 2027-01-01 13:11:05Z | current | porkbun |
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
| porkbun | .feedback | register | 9.27 | 309.47 | +3238.4% |
| gandi | .forum | register | 1.99 | 57.37 | +2782.9% |
| gandi | .bar | register | 2.99 | 85.43 | +2757.2% |
| gandi | .rest | register | 1.99 | 42.88 | +2054.8% |
| gandi | .help | register | 1.99 | 42.19 | +2020.1% |
| porkbun | .forum | register | 1.54 | 31.41 | +1939.6% |
| porkbun | .bar | register | 2.57 | 52.01 | +1923.7% |
| gandi | .lat | register | 1.99 | 38.38 | +1828.6% |
| gandi | .lol | register | 1.99 | 38.38 | +1828.6% |
| porkbun | .help | register | 1.54 | 26.26 | +1605.2% |
| porkbun | .rest | register | 1.54 | 26.26 | +1605.2% |
| gandi | .my | register | 2.99 | 47.52 | +1489.3% |
| porkbun | .my | register | 2.37 | 28.63 | +1108% |
| gandi | .ceo | register | 9.99 | 89.68 | +797.7% |
| gandi | .monster | register | 1.99 | 17.86 | +797.5% |
| gandi | .click | register | 1.99 | 17.56 | +782.4% |
| porkbun | .dealer | register | 257.98 | 2060.25 | +698.6% |
| porkbun | .inc | register | 257.98 | 2060.25 | +698.6% |
| porkbun | .click | register | 1.54 | 10.81 | +601.9% |
| gandi | .diy | register | 4.99 | 34.99 | +601.2% |
| gandi | .food | register | 4.99 | 34.99 | +601.2% |
| gandi | .lifestyle | register | 4.99 | 34.99 | +601.2% |
| gandi | .living | register | 4.99 | 34.99 | +601.2% |
| hover | .space | register | 4.99 | 34.99 | +601.2% |
| porkbun | .diy | register | 4.63 | 31.41 | +578.4% |
| porkbun | .food | register | 4.63 | 31.41 | +578.4% |
| porkbun | .lifestyle | register | 4.63 | 31.41 | +578.4% |
| porkbun | .living | register | 4.63 | 31.41 | +578.4% |
| porkbun | .locker | register | 5.66 | 31.41 | +454.9% |
| porkbun | .xin | register | 2.37 | 12.87 | +443% |
| gandi | .love | register | 9.99 | 38.38 | +284.2% |
| porkbun | .onl | register | 3.09 | 10.76 | +248.2% |
| gandi | .realty | register | 99.99 | 324.07 | +224.1% |
| porkbun | .realty | register | 93.2 | 288.88 | +210% |
| porkbun | .vip | renewal | 5.15 | 15.96 | +209.9% |
| porkbun | .vip | transfer | 5.15 | 15.96 | +209.9% |
| gandi | .eu | register | 5.99 | 16.61 | +177.3% |
| gandi | .to | register | 51.99 | 138 | +165.4% |
| porkbun | .love | register | 8.75 | 23.17 | +164.8% |
| gandi | .email | register | 3.99 | 9.99 | +150.4% |

_…and 100 more._

## Summary

4255 offers across 814 TLDs and 10 registrars. 2862 (67%) were read directly from the registrar's own published price list; 1131 come from openly licensed dated snapshots; 0 are policy-derived; 262 cannot be dated. 1064 offers (25%) are older than 30 days and are shown as stale. Oldest evidence: 2026-05-12. Coverage: incomplete — 2 sources downloaded successfully but carry no evidence newer than 30 days (ionos, opendomaindata); 3 sources did not deliver usable data (dynadot, namecheap, bestdomainregistrars); no current quote exists for godaddy, ionos, namecheap, squarespace — their figures are historical snapshots. Sources not fully refreshed: dynadot (kept-previous), ionos (kept-previous), namecheap (kept-previous).
