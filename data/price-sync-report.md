# Registrar price sync report

- Run: `2026-12-07T16:14:26.481Z`
- Dataset: `2026-12-07T16:14:26.481Z`
- Offers: **4253** across **813** TLDs, **10** registrars (previous run: 4253, 0%)
- Verification: Verified 2860 · Snapshot 1131 · Modelled 0 · Unverified 262
- Freshness: Recently verified 2433 · Verification not recent 1394 · Stale 164 · Unverified 262
- Oldest evidence date: `2026-05-12`
- Coverage: **incomplete** — 1 source downloaded successfully but carries no evidence newer than 30 days (opendomaindata); 4 sources did not deliver usable data (ionos, namecheap, bestdomainregistrars, pikkly); no current quote exists for squarespace — their figures are historical snapshots.

## Sources

| Source | Tier | Fetch | Attempted | Parsed | Rejected | Published | Retained | Last attempt (UTC) | Last successful fetch (UTC) | Newest evidence | Previous | New evidence? | Evidence state |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| porkbun | Verified | ok | 915 | 541 | 374 | 541 | 0 | 2026-12-07 16:14:26Z | 2026-12-07 16:14:26Z | 2026-12-07 16:14:26Z | 2026-12-06 13:56:06Z | yes | current |
| dynadot | Verified | ok | 828 | 630 | 198 | 630 | 0 | 2026-12-07 16:14:26Z | 2026-12-07 16:14:26Z | 2026-12-07 16:14:26Z | 2026-12-06 13:56:06Z | yes | current |
| gandi | Verified | ok | 856 | 761 | 95 | 761 | 0 | 2026-12-07 16:14:26Z | 2026-12-07 16:14:26Z | 2026-12-07 16:14:26Z | 2026-12-06 13:56:06Z | yes | current |
| hover | Verified | ok | 518 | 501 | 17 | 501 | 0 | 2026-12-07 16:14:26Z | 2026-12-07 16:14:26Z | 2026-12-07 16:14:26Z | 2026-12-06 13:56:06Z | yes | current |
| ionos | Verified | kept-previous | 0 | 427 | 0 | 427 | 427 | 2026-12-07 16:14:26Z | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | no | aging |
| namecheap | Verified | kept-previous | 0 | 0 | 0 | 0 | 0 | 2026-12-07 16:14:26Z | — | — | — | no | no data |
| bestdomainregistrars | Snapshot | ok | 2637 | 2589 | 48 | 1218 | 0 | 2026-12-07 16:14:26Z | 2026-12-07 16:14:26Z | 2026-11-30 | 2026-11-30 | no | aging |
| pikkly | Snapshot | ok | 3329 | 3232 | 97 | 174 | 0 | 2026-12-07 16:14:26Z | 2026-12-07 16:14:26Z | 2026-11-10 | 2026-11-10 | no | aging |
| opendomaindata | Snapshot | ok | 605 | 593 | 12 | 1 | 0 | 2026-12-07 16:14:26Z | 2026-12-07 16:14:26Z | 2026-05-12 | 2026-05-12 | no | **frozen** |

## Registrars

| Registrar | Offers | Current | Stale | Undated | Newest evidence | Oldest evidence | Evidence state | Sources |
|---|---|---|---|---|---|---|---|---|
| Cloudflare Registrar (`cloudflare`) | 389 | 225 | 164 | 0 | 2026-11-30 | 2026-08-04 | aging | bestdomainregistrars, pikkly |
| Dynadot (`dynadot`) | 634 | 634 | 0 | 0 | 2026-12-07 16:14:26Z | 2026-11-10 | current | dynadot, pikkly |
| Gandi (`gandi`) | 767 | 767 | 0 | 0 | 2026-12-07 16:14:26Z | 2026-11-10 | current | bestdomainregistrars, gandi, pikkly |
| GoDaddy (`godaddy`) | 195 | 195 | 0 | 0 | 2026-11-23 | 2026-11-23 | aging | bestdomainregistrars |
| Hover (`hover`) | 502 | 502 | 0 | 0 | 2026-12-07 16:14:26Z | 2026-11-10 | current | hover, pikkly |
| IONOS (`ionos`) | 427 | 427 | 0 | 0 | 2026-11-10 12:58:16Z | 2026-11-10 12:58:16Z | aging | ionos |
| Namecheap (`namecheap`) | 274 | 274 | 0 | 0 | 2026-11-23 | 2026-11-23 | aging | bestdomainregistrars |
| Porkbun (`porkbun`) | 541 | 541 | 0 | 0 | 2026-12-07 16:14:26Z | 2026-12-07 16:14:26Z | current | porkbun |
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

## Significant price changes (>20%)

| Registrar | TLD | Field | Previous | Current | Change |
|---|---|---|---|---|---|
| dynadot | .nyc | register | 5.5 | 26.97 | +390.4% |
| dynadot | .realty | register | 19.99 | 96.52 | +382.8% |
| dynadot | .biz | register | 1.5 | 6.65 | +343.3% |
| dynadot | .sucks | register | 53.45 | 213.15 | +298.8% |
| dynadot | .design | register | 3 | 10.92 | +264% |
| dynadot | .health | register | 3 | 10.92 | +264% |
| dynadot | .bot | register | 14.2 | 50 | +252.1% |
| porkbun | .bot | register | 14.93 | 52.01 | +248.4% |
| dynadot | .hot | register | 13.06 | 43.02 | +229.4% |
| dynadot | .deal | register | 9.85 | 32.32 | +228.1% |
| porkbun | .hot | register | 12.87 | 41.71 | +224.1% |
| porkbun | .deal | register | 9.78 | 31.41 | +221.2% |
| dynadot | .fast | register | 7.71 | 24.29 | +215% |
| porkbun | .fast | register | 7.72 | 23.69 | +206.9% |
| dynadot | .bar | register | 0.99 | 2.99 | +202% |
| dynadot | .forum | register | 0.99 | 2.99 | +202% |
| dynadot | .help | register | 0.99 | 2.99 | +202% |
| dynadot | .my | register | 0.99 | 2.99 | +202% |
| dynadot | .now | register | 10.92 | 32.32 | +196% |
| porkbun | .now | register | 10.81 | 31.41 | +190.6% |
| dynadot | .free | register | 11.45 | 32.32 | +182.3% |
| dynadot | .talk | register | 11.45 | 32.32 | +182.3% |
| dynadot | .moi | register | 7.71 | 21.62 | +180.4% |
| dynadot | .spot | register | 7.71 | 21.62 | +180.4% |
| porkbun | .free | register | 11.33 | 31.41 | +177.2% |
| porkbun | .talk | register | 11.33 | 31.41 | +177.2% |
| porkbun | .moi | register | 7.72 | 21.11 | +173.4% |
| porkbun | .spot | register | 7.72 | 21.11 | +173.4% |
| dynadot | .property | register | 19.99 | 53.72 | +168.7% |
| dynadot | .club | register | 1.5 | 4 | +166.7% |
| dynadot | .diy | register | 1.99 | 4.99 | +150.8% |
| dynadot | .food | register | 1.99 | 4.99 | +150.8% |
| dynadot | .lifestyle | register | 1.99 | 4.99 | +150.8% |
| dynadot | .living | register | 1.99 | 4.99 | +150.8% |
| dynadot | .you | register | 7.71 | 18.94 | +145.7% |
| porkbun | .you | register | 7.72 | 18.54 | +140.2% |
| dynadot | .click | register | 0.99 | 1.99 | +101% |
| dynadot | .rest | register | 0.99 | 1.99 | +101% |
| dynadot | .love | register | 4.99 | 8.78 | +76% |
| dynadot | .locker | register | 3.5 | 5.57 | +59.1% |

_…and 1 more._

## Summary

4253 offers across 813 TLDs and 10 registrars. 2860 (67%) were read directly from the registrar's own published price list; 1131 come from openly licensed dated snapshots; 0 are policy-derived; 262 cannot be dated. 164 offers (4%) are older than 30 days and are shown as stale. Oldest evidence: 2026-05-12. Coverage: incomplete — 1 source downloaded successfully but carries no evidence newer than 30 days (opendomaindata); 4 sources did not deliver usable data (ionos, namecheap, bestdomainregistrars, pikkly); no current quote exists for squarespace — their figures are historical snapshots. Sources not fully refreshed: ionos (kept-previous), namecheap (kept-previous).
