# Ops Dashboard — Damage & Final Invoice

Mockup of a weekly ops dashboard tracking damage charges and final-invoice
outcomes in a car-subscription business.

**Live:** https://panagiotissour.github.io/ops-dashboard/

## What it is

Three tabs:
- **Daily operations** — 6 KPIs on a 7-day rolling window, split into
  return-time (churn, throughput) and FI-time (billing, CSAT) bands.
  Monthly trends underneath, plus a live view of where the billed euros go.
  Opens with a "Last 7 days in a nutshell" summary that reads directly
  from the KPIs.
- **Initiatives & pilots** — traffic-light tracker for three pilots
  (Smart Charge, Soft Landing, Clear Bill). Baseline populated from source
  data; pilot cells populate as each rollout starts.
- **Definitions** — plain-language glossary of every term used on the
  dashboard.

## Who it's for

Ops leadership and the ops team, not analysts. Every metric is named the
way an ops person would say it in a stand-up.

## How it's built

- Single static HTML file, no framework, no build step.
- Deployed to GitHub Pages from `index.html` on `main`.
- All KPI values derived from real source data. Numbers are frozen at the
  time of the mockup, not live.

## In production

- KPIs would auto-refresh every 4h from the data warehouse.
- Pilot tracker cells would be updated weekly in the ops stand-up
  (two numbers per row per week).
- No manual data entry day-to-day. Traffic lights flip automatically once
  pilot cells are populated.

## Known limitations

- Filters in the left sidebar (customer search, date range, damage type,
  hub) are visual only — the mockup does not filter.
- Complaint pipeline degraded partway through the source period (upstream
  data issue); complaint counts are a floor, not the full picture.
- Sparkline heights are comparable within a tile, not across tiles —
  different units (%, €, count, CSAT/5).

## Files

- `index.html` — the entire dashboard.
- `README.md` — this file.
