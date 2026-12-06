# Limits

Known limits, stated plainly.

## The outlook

- **No forecast of direction.** The 2026 exam (Talzin exam, Dec 2026) showed that no model beat "no change" for
  3-6-month sector demand. The engine therefore does not say whether a market will rise or fall. The expected range is
  centred on today's level; it says how far the level can plausibly move, not which way.
- **Ranges are wide.** The median 90% range is about ±17% at 3 months and ±23% at 6 months; the widest are ±94% and
  ±139% (AU Pharmacy, a very noisy series). That is the honest size of 3-6-month uncertainty in this data, not a
  defect to be tuned away.
- **Calibration is pooled.** The band is calibrated across all units together. In the exam the pooled coverage was on
  target at 3 months (0.50 / 0.95) and slightly low for the 50% band at 6 months (0.44). Individual units can be
  over- or under-covered; the 10 all-jobs units had 8 of 10 outcomes inside their 90% band.
- **"Wide / narrow uncertainty"** is relative: above or at-or-below the median 90% width over all units at that
  horizon. It is not an absolute threshold.
- **Latest origin only.** The expected range is published for the latest month end (2026-11-30). Earlier dates serve
  the radar only.
- **No held-out period is left.** 2022-2024 were used for tuning, 2025 by v2 and 2026 (target months to September)
  by the exam. Further evidence can only come from forward ranges published before their outcomes exist (ROADMAP.md).

## Data and coverage

- **Ten countries.** Sector detail only for AU, CA, DE, FR, GB, US. ES, IE, IT and NL are answered at all-jobs level:
  every occupation in those countries gets the same country-wide reading. Other countries (including GR) are not
  offered.
- **Indeed sector granularity.** Demand is measured per Indeed occupational sector (about 35-50 per country), not per
  job title or city. Different titles in the same sector get the same reading. There is no city or region dimension.
- **Sector fallback.** Where the hand-curated ISCO-08 -> Indeed sector map finds no sector that the country currently
  publishes, the answer falls back to the country's all-jobs index and says so in `unit.scope`.
- **Indeed's published sector set changes.** Indeed drops sectors from and re-adds them to its published files from
  time to time (for example GB Beauty & Wellness and FR Personal Care & Home Health are not published at the latest
  release). A sector that is not currently published is not served.
- **Renamed sectors.** Indeed renamed three sectors on 2025-07-29 and one on 2025-08-07 without documentation that
  could be reached (its data portal refused automated access). The published numbers are identical under both names;
  nothing is spliced, and answers carry a "series renamed" flag.
- **Series breaks.** 13 of 269 sector series contain undocumented one-week jumps of 20% or more against their market
  (GB Nursing is one). Readings that span a break are withheld. The break rule is an engineering rule set after
  looking at the current data, not a statistical test; smaller breaks are not caught, and a genuine sudden shift
  would be treated as a break. When a break lies inside the 12-month window used to scale the range, that range is
  wider than the unit's normal noise (the answer says so).
- **Title resolution is to ISCO-08 families.** Specific titles land in broader families (for example "data scientist"
  -> 2120 Mathematicians, actuaries and statisticians). The 120-title test set scores 1.00 only by construction; there
  is no independent title test set yet.
- **Postings, not hires.** The index measures online postings on Indeed, not vacancies filled, applications or
  employment. It reflects Indeed's coverage in each country.
- **Indices, not counts.** Indeed publishes indices relative to February 2020, so there are no absolute posting
  counts. The new-postings field is a flow-to-stock ratio, not a literal share.
- **Revisions.** Indeed revises history (seasonal re-estimation; a method change in November 2024). The radar at each
  date uses what was published by that date, so readings for past dates can differ from today's revised series.
- **Short histories.** ES, IT and NL enter the data only in July 2025. The AI-mention share starts in April 2024; ES is
  not covered. The AI-mention data run a month behind the postings data (through 2026-10-31).
- **Cross-country leaders** are estimated from 36 monthly changes. With about 270 units, some correlations at r >= 0.6
  will be chance. They are measurements, not predictors: the model that used them failed the exam.

## Interpretation

- **AI exposure** is the technical potential of generative AI to perform an occupation's tasks (ILO, global,
  task-based). It is not a forecast of job loss, and it is the same in every country.
- **Similar roles** are based on skill-profile overlap (O*NET, US-based profiles). They indicate transferable skills,
  not hiring managers' willingness to accept a switch.
- **Relative calls** (role vs market) are not offered: no model has beaten "gap unchanged".
