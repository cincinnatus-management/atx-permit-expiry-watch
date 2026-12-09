# Austin permit expiry watch

Static ledger of **active City of Austin construction permits that are about to expire, grouped by the contractor firm named on each permit**.

Live: https://cincinnatus-management.github.io/atx-permit-expiry-watch/

- `index.html` — top 20 firms by expiring permits, with per-firm pages
- `firms/<slug>.html` / `firms/<slug>.md` — one list per firm
- `data.json` / `data.js` — machine-readable summary

## Source and rule
- Data: City of Austin *Issued Construction Permits* open-data feed, dataset `3syk-w9eu` (keyless).
- Expiry rule (City of Austin Development Services): a permit expires 180 days after activation if no on-site inspection has been performed; a passing or failed inspection extends it 180 days. The permit holder receives an auto-generated notice 30 days before expiry (Austin Build + Connect manual, 2024).
- This is a reading of the City's feed, not the City's system of record. Renewals or inspections posted after the pull are not reflected.
- **This is a static snapshot (prepared 2026-12-08T14:22:05Z). Nothing refreshes it.** The City moves expiry dates without notice; within a day of the pull, one firm's 18 permits had moved from 2026-12-15 to 2027-06-06. Check the City's feed for the current date before acting on any row.

## Regenerate
`build_public_ledger.py` (in the staging dir) rebuilds `public/` from a fresh pull; copy into the repo root and push. Pages deploys from the default branch root.

Maintained by Cincinnatus Management LLC, 12060 Trotwood Dr, Austin, TX 78753-6967.
