# Output format: `talzin.jobs/4.0`

One call, `predict_v4(title, country, choice=None, as_of=None)`, returns one JSON object. The command-line tool takes
the same arguments (`title`, `country`, optional `--choice N`, optional `--as-of YYYY-MM-DD`) and prints
the same object. A full real answer is in `examples/predict_data_scientist_DE.json`.

## Conventions and units

| Convention | Meaning |
|---|---|
| `*_pct` | Percent change, computed from a log change x as 100 x (exp(x) - 1), rounded to 0.1 |
| `*_log` | Natural-log change (0.01 is about 1%) |
| `*_pct_points` | Difference of two percentages, in percentage points |
| Index | Indeed Hiring Lab Job Postings Index, seasonally adjusted, 100 = 2020-02-01 |
| R(t) | 28-day mean of the index ending at day t (at least 20 days present) |
| Step | 28 days. "1m", "3m", "6m" momentum = 1, 3 and 6 steps |
| Month mean M(m) | Calendar-month mean of the index (the quantity the expected range is about) |
| `as_of` | The radar origin used: the last month end on or before the requested date, between 2021-03-31 and 2026-11-30. Default and latest: 2026-11-30 (Indeed data through 2026-11-13) |

## Countries

AU, CA, DE, FR, GB (alias UK), US: answered at sector level (country x Indeed occupational sector).
ES, IE, IT, NL: answered at all-jobs level. Any other code: `status: not_offered`.

## Top level

| Field | Type | Meaning |
|---|---|---|
| `schema` | string | `talzin.jobs/4.0` |
| `query.title`, `query.country` | string | As requested (country normalised, UK -> GB) |
| `query.as_of` | date | The radar origin actually used |
| `status` | string | `ok`; `not_offered` (country not covered, or no data published for it by `as_of`); `no_match` (title matched no occupation). Non-ok answers carry `reason` |
| `attribution` | list of strings | Required source attributions. Must be shown wherever outputs are displayed |

## `job` — title resolution

| Field | Meaning |
|---|---|
| `isco` | ISCO-08 4-digit occupation family |
| `title` | Family name in the query's country language where available |
| `title_en` | Family name in English |
| `match_source` | How it matched, e.g. `curated map (de)` or the ESCO-label fallback |
| `choice` | Index of the chosen candidate in `choices` |
| `choices[]` | Candidate families `{isco, title}`. When a title is ambiguous, call again with `choice=N` |

## `unit` — which demand series answers the query

| Field | Meaning |
|---|---|
| `country` | Country code |
| `sector` | Indeed occupational sector, or `ALL` (the country's all-jobs index) |
| `scope` | Plain-language scope, e.g. `country x Indeed occupational sector`, or `country all-jobs index (no Indeed sector fits this occupation)` |
| `mapping` | "hand-curated ISCO-08 → Indeed sector map (Talzin)" |

## `radar` — measurement layer (always served)

`radar.kind` states that every field is a measurement of what was published by `as_of`, never a forecast.
`radar.data_through` is the last day present in the Indeed data vintage published by `as_of`.
`radar.series_flags` lists data notes for the unit (see "Series flags" below); empty for most units.

### `radar.unit`

| Field | Unit | Definition |
|---|---|---|
| `level_vs_feb2020_pct` | % | R at the last visible day vs index 100 (2020-02-01) |
| `level_vs_12m_ago_pct` | % | R now vs R 364 days earlier |
| `momentum_1m_pct`, `momentum_3m_pct`, `momentum_6m_pct` | % | Change in R over 1, 3, 6 steps of 28 days |
| `acceleration_log` | log | Change over the last 3 steps minus change over the 3 steps before |
| `tendency.label` | category | `consistent rise`, `consistent fall` or `no consistent tendency` |
| `tendency.direction_consistency` | share 0-1 | Share of the last six 28-day steps pointing the same way as the 6-step change |
| `tendency.speed_consistency_t` | t-statistic | Mean step / (standard deviation of steps / sqrt 6) |
| `tendency.definition` | text | Consistent = at least 5 of 6 steps the same way and the t-statistic at least 2 in absolute value |
| `vs_country_market.momentum_3m_minus_market_log`, `..._6m_...` | log | The unit's 3- and 6-step change minus the country all-jobs change. Null for `ALL` units |
| `rank_in_country.rank_by_6m_momentum`, `of`, `percentile` | rank, count, 0-1 | Rank among the country's sectors by 6-step momentum (1 = strongest) |
| `volatility_28d_steps_log` | log | Standard deviation of the last six 28-day steps |
| `cross_country.comovers` | text | Top 3 other-country units by same-month correlation of monthly changes, with r |
| `cross_country.leaders` | text | Other-country units whose change 1-3 months earlier correlates at r >= 0.6 with this unit's change (and more than at lag 0) |
| `cross_country.n_leaders` | count | Number of leaders (0-3) |
| `cross_country.lead_pending_log` | log | Change the leaders have already made, scaled by the lagged regression slope; 0 if no leader |
| `cross_country.window_months` | months | Correlation window (last 36 complete months from 2021-01) |
| `ai_exposure_sector_mean` | score 0-1 | ILO 2025 GenAI exposure averaged over the ISCO families mapped to this sector |

### `radar.country_market`

| Field | Unit | Definition |
|---|---|---|
| `all_jobs.level_vs_feb2020_pct`, `level_vs_12m_ago_pct`, `momentum_3m_pct`, `momentum_6m_pct`, `tendency` | % / category | As above, for the country's all-jobs index |
| `new_postings_flow.new_vs_total_vs_feb2020_pct` | % | Indeed "new postings" index (postings up to 7 days old) divided by the total postings index, relative to February 2020. Indeed publishes indices, not counts, so this is a flow-to-stock ratio, not a literal share |
| `new_postings_flow.new_postings_3m_pct` | % | 3-step change of the new-postings index |
| `new_postings_flow.new_vs_total_change_3m_log` | log | 3-step change of the flow-to-stock ratio |
| `ai_mention_share.status` | string | `ok`, or a reason (not published before 2024-04; ES not covered) |
| `ai_mention_share.share_of_postings_pct` | % of postings | Share of the country's Indeed postings mentioning AI terms, 28-day mean |
| `ai_mention_share.change_6m_pct_points` | pp | Change vs the 28 days ending 168 days earlier |
| `ai_mention_share.data_through` | date | Last day in the AI-tracker vintage used |

## `similar_roles`

| Field | Meaning |
|---|---|
| `status` | `ok` or a reason (none for all-jobs units) |
| `rule` | O*NET skill overlap >= 0.80, a different Indeed sector, at most 2 per sector, top 5 |
| `roles[].isco`, `title_en` | The adjacent occupation |
| `roles[].skill_overlap` | 0-1, similarity of O*NET Skills, Knowledge and Work Activities importance profiles |
| `roles[].unit_sector` | The sector series that answers for that role |
| `roles[].level_vs_feb2020_pct`, `momentum_6m_pct`, `tendency` | That sector's radar reading. No forecast filter is applied |
| `roles[].series_flags` | Present when that sector is flagged; a break withholds its level (and its 6-month readings if the break is within the last 6 steps) |

### Series flags

| Field | Meaning |
|---|---|
| `type` | `series break` or `series renamed` |
| `dates` / `date` | Break dates, or the Indeed release in which the sector was renamed |
| `previous_name` | Renamed sectors: the name before the rename (published numbers identical under both names) |
| `note` | Plain-language explanation |

For a unit with a series break, `radar.unit` also carries `withheld_fields` (every field whose window spans the last
break is `null`), `series_restart` (the last break date) and `change_since_series_restart_pct` (the 28-day mean now vs
the first 28 days after the break; latest origin only).

## `ai_exposure`

| Field | Meaning |
|---|---|
| `status` | `ok` or `missing` (family not scored by the ILO 2025 index) |
| `level` | Band (low / medium / high) |
| `percentile` | Percentile of the 2025 score among scored families |
| `score` | ILO-NASK 2025 GenAI exposure score, 0-1 |
| `ilo_2023_percentile` | Percentile in the earlier ILO 2023 index |
| `definition`, `scope`, `source` | Technical potential of GenAI to perform the occupation's tasks; global; task-based. Not a forecast of job loss |

## `outlook` — expected range (calibrated; no model forecast)

Served at the latest origin (2026-11-30) only. For an earlier `as_of` the block says `not served for as_of ...`.

| Field | Meaning |
|---|---|
| `kind` | "expected range around no change (calibrated), not a model forecast" |
| `statement` | "Talzin's 2026 exam showed no model beat 'no change' for 3–6-month sector demand; these ranges were calibrated." |
| `centre` | No change: the current level (28-day mean ending on `radar.data_through`) |
| `band_method` | Adaptive conformal intervals of the no-change method; chosen because its exam coverage at 3 and 6 months was the closest to 50% / 90% of the three bands tested |
| `origin`, `data_through` | 2026-11-30; 2026-11-13 |
| `ranges_file_sha256` | sha256 of the range table the numbers come from (published as a forward record, ROADMAP.md) |
| `exam` | `run_utc`, `verdict`, `what_it_showed`, `coverage_50_90_of_each_band` (exam coverage of the no-change band and of the two model bands, at 3 and 6 months) |
| `ranges.h3`, `ranges.h6` | The range at 3 and 6 months, see below |

Each range object:

| Field | Unit | Definition |
|---|---|---|
| `target_month` | YYYY-MM | Month whose mean level the range is about (origin month + h) |
| `range50_pct`, `range90_pct` | % [low, high] | Change of M(target month) vs the current level that falls inside the 50% / 90% band. Symmetric in log terms around 0 |
| `label` | text | "expected to stay within ±X%", X = the larger side of the 90% range, rounded |
| `label_detail` | text | Which range and month the label refers to |
| `uncertainty` | category | `wide uncertainty` if the 90% half-width exceeds the median over all units at that horizon, else `narrow uncertainty` |
| `uncertainty_rule` | text | The rule, with the median value |
| `band_note` | text | Only when a series break lies inside the 12-month volatility window that scales the band |

There is no `rising` / `falling` label, no median forecast and no relative (role vs market) outlook.

## Example (abridged, from `examples/predict_data_scientist_DE.json`)

```json
{
 "schema": "talzin.jobs/4.0",
 "query": {"title": "data scientist", "country": "DE", "as_of": "2026-11-30"},
 "status": "ok",
 "job": {"isco": "2120", "title_en": "Mathematicians, actuaries and statisticians"},
 "unit": {"country": "DE", "sector": "Data & Analytics", "mapping": "hand-curated ISCO-08 → Indeed sector map (Talzin)"},
 "radar": {
  "data_through": "2026-11-13",
  "series_flags": [{"type": "series renamed", "date": "2025-07-29", "previous_name": "Mathematics"}],
  "unit": {"level_vs_feb2020_pct": -27.1, "level_vs_12m_ago_pct": -14.9, "momentum_6m_pct": -8.9,
           "tendency": {"label": "consistent fall"}}
 },
 "outlook": {
  "statement": "Talzin's 2026 exam showed no model beat 'no change' for 3–6-month sector demand; these ranges were calibrated.",
  "ranges": {"h6": {"target_month": "2027-05", "range50_pct": [-4.5, 4.7], "range90_pct": [-13.5, 15.6],
                    "label": "expected to stay within ±16%", "uncertainty": "narrow uncertainty"}}
 }
}
```

## Other outputs (delivered with the engine)

| Output | Contents |
|---|---|
| Radar state table | One row per origin x unit, 2021-03 .. 2026-11 (each origin from the release published by then) |
| Range table | Origin 2026-11-30, 279 units x h 3/6, with the 50% and 90% bands (sha256 in every answer) |
| Rename record and break record | The sector-name history with the evidence for each rename; the detected series breaks |
| Batch JSON Lines and compact CSV | One answer per title x country; see `examples/demo_batch_compact.csv` |
| Market summary | One row per unit: radar headline, flags and expected ranges; see `examples/market_summary.csv` |
