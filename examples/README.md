# Examples

All answers are as of 2026-11-30 (Indeed data through 2026-11-13; AI-mention data through 2026-10-31). Schema:
OUTPUT_FORMAT.md (`talzin.jobs/4.0`). Every answer's outlook is a calibrated expected range around "no change", not a
forecast of direction.

## `batch/` — 12 answers copied verbatim from the demo batch

The demo batch is 60 common English job titles x 10 countries (600 answers, all `status: ok`). These are the same 12
queries as in the first package, now on current data.

| File | Query | Unit | Level vs Feb 2020 | 6m momentum | Tendency | Flags | AI exposure | 3-month range | 6-month range |
|---|---|---|---|---|---|---|---|---|---|
| 01 | software engineer, DE | Software Development | -51.7% | -9.8% | consistent fall | - | high | ±10%, narrow | ±13%, narrow |
| 02 | project manager, US | Project Management | +18.1% | +10.4% | consistent rise | - | medium | ±8%, narrow | ±11%, narrow |
| 03 | data scientist, US | Data & Analytics | -37.8% | -0.4% | none | series renamed | high | ±10%, narrow | ±14%, narrow |
| 04 | business analyst, CA | IT Systems & Solutions | -14.1% | +1.5% | none | series renamed | medium | ±10%, narrow | ±14%, narrow |
| 05 | medical assistant, AU | Medical Technician | +48.0% | -17.6% | none | - | medium | ±38%, wide | ±53%, wide |
| 06 | data analyst, ES | ALL | +43.5% | -6.6% | none | - | medium | ±15%, narrow | ±20%, narrow |
| 07 | accountant, FR | Accounting | -37.5% | -6.5% | none | - | high | ±12%, narrow | ±16%, narrow |
| 08 | civil engineer, GB | Civil Engineering | +51.4% | +45.5% | consistent rise | - | low | ±28%, wide | ±38%, wide |
| 09 | registered nurse, GB | Nursing | withheld | +7.9% | none | series break | low | ±17%, wide | ±23%, wide |
| 10 | truck driver, IE | ALL | +5.2% | +6.7% | none | - | low | ±18%, wide | ±25%, wide |
| 11 | registered nurse, IT | ALL | +38.0% | -4.9% | none | - | low | ±33%, wide | ±45%, wide |
| 12 | warehouse worker, NL | ALL | +15.0% | -1.6% | none | - | low | ±8%, narrow | ±11%, narrow |

"Within ±X%" is the 90% range; "narrow" / "wide" compares its width with the median over all units. GB Nursing's level
is withheld because its series has two undocumented breaks (RESULTS.md). "series renamed" marks sectors Indeed renamed
in July 2025 with identical numbers.

## `native_language_titles/` — 7 queries in the country's own language

Generated with the same engine and data, to show title resolution in German, French, Spanish, Italian and Dutch,
including gender tags.

| File | Query | Resolved ISCO-08 family | Unit |
|---|---|---|---|
| de_krankenpfleger_DE | Krankenpfleger (m/w/d), DE | 2221 Nursing professionals | Nursing |
| de_berufskraftfahrer_DE | Berufskraftfahrer, DE | 8332 Heavy truck and lorry drivers | ALL (no DE Indeed sector fits) |
| fr_infirmier_FR | Infirmier (H/F), FR | 2221 Nursing professionals | Nursing |
| fr_developpeur_logiciel_FR | Développeur logiciel, FR | 2512 Software developers | Software Development |
| es_auxiliar_administrativo_ES | Auxiliar administrativo, ES | 4110 General office clerks | ALL |
| it_impiegato_amministrativo_IT | Impiegato amministrativo, IT | 4110 General office clerks | ALL |
| nl_klantenservicemedewerker_NL | Klantenservicemedewerker, NL | 4222 Contact centre information clerks | ALL |

## `predict_data_scientist_DE.json`

The reference answer used in the engine's contract tests ("data scientist", DE).

## `demo_batch_compact.csv`

All 600 demo answers, key fields only.

| Column | Meaning |
|---|---|
| title, country, status | Query and result status |
| isco, sector | Resolved occupation family and the answering unit (`ALL` = all-jobs) |
| level_vs_feb2020_pct, momentum_6m_pct, tendency, n_leaders | Radar fields (OUTPUT_FORMAT.md); empty where withheld after a series break |
| series_flags | `series break` / `series renamed`, or empty |
| h3_range90_pct, h3_label, h3_uncertainty, h6_... | The 90% expected range (%), its label and the uncertainty word at 3 and 6 months |

Counts across the 600 answers: uncertainty at 3 months narrow 337 / wide 263; at 6 months
narrow 337 / wide 263. Flags: none 544, series renamed 45, series break
11. Radar tendency: none 538, consistent fall 43, consistent rise
18, withheld 1.

## `market_summary.csv`

One row per unit at 2026-11-30 (279 units: 269 country x sector, 10 all-jobs): level vs February 2020, 12-month change,
6-month momentum, tendency, flags, and the 3- and 6-month expected ranges. A ready-made table for a monthly Job Market
Pulse (attribution: Indeed Hiring Lab).
