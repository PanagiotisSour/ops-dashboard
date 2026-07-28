# Ops Dashboard

Mockup of an operational dashboard for damage / final-invoice monitoring
in a car-subscription business. Two views:

- **Daily operations** — 7-day rolling KPIs, monthly trends, this-week
  panels for damage-type movement and bill-band distribution.
- **Initiatives & pilots** — traffic-light tracking of pilots against
  baseline and target, with treatment-vs-control columns that populate
  when each pilot launches.

Static single-file HTML, no framework. All KPI values derived from real
source data; targets and pilot-outcome cells are honestly labelled as
`pilot-measured` or `not launched`.

**Live:** [dashboard →](https://panagiotis-sourilas.github.io/ops-dashboard/)
