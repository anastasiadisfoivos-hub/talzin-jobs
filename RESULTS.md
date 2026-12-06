# Results

Four versions were built. Three failed their held-out tests, including the one-shot 2026 exam of the pre-registered
v3 model, run on 2026-12-06. Every result is reported here. What the engine now delivers (the radar and a
calibrated expected range) follows from what the exam showed.

## The 2026 exam (Talzin exam, Dec 2026): NOT PASS

Run by the founder at 2026-12-06T01:15:55Z, once, with the exam program frozen on 2025-12-05 (hashes in
PREREGISTRATION.md). Truth: Indeed data published by the run (last day 2026-11-13). The verdict applies to the chosen,
pre-registered model P2 only. Bar (h=3 AND h=6): (a) MAE improvement over no-change with the 90% CI above 0; (b) WIS
ratio below 1; (c) 50% coverage in [0.45, 0.55] and 90% coverage in [0.85, 0.95].

The exam table, verbatim (abs = absolute outlook; rel = role minus country market; "persistence" = no change):

| kind | h | method | units | MAE | improvement vs no-change [90% CI] | WIS ratio | cov50 | cov90 |
|---|---|---|---|---|---|---|---|---|
| abs | 3 | P1 | 266 | 0.0542 | -0.0018 [-0.0032, -0.0004] | 1.027 | 0.53 | 0.96 |
| abs | 3 | P2 | 266 | 0.0539 | -0.0016 [-0.0032, -0.0001] | 1.034 | 0.51 | 0.94 |
| abs | 3 | persistence | 266 | 0.0524 | +0.0000 [+0.0000, +0.0000] | 1.000 | 0.50 | 0.95 |
| abs | 6 | P1 | 266 | 0.0920 | +0.0039 [+0.0017, +0.0061] | 0.965 | 0.41 | 0.88 |
| abs | 6 | P2 | 266 | 0.0967 | -0.0008 [-0.0027, +0.0011] | 1.007 | 0.42 | 0.86 |
| abs | 6 | persistence | 266 | 0.0959 | +0.0000 [+0.0000, +0.0000] | 1.000 | 0.44 | 0.89 |
| abs | 9 | P1 | 266 | 0.1073 | -0.0016 [-0.0056, +0.0026] | 1.026 | 0.27 | 0.77 |
| abs | 9 | P2 | 266 | 0.1040 | +0.0017 [-0.0007, +0.0044] | 0.975 | 0.45 | 0.86 |
| abs | 9 | persistence | 266 | 0.1058 | +0.0000 [+0.0000, +0.0000] | 1.000 | 0.53 | 0.91 |
| rel | 3 | P1 | 256 | 0.0440 | -0.0000 [-0.0007, +0.0006] | 0.998 | 0.54 | 0.93 |
| rel | 3 | P2 | 256 | 0.0462 | -0.0023 [-0.0039, -0.0007] | 1.081 | 0.58 | 0.96 |
| rel | 3 | persistence | 256 | 0.0439 | +0.0000 [+0.0000, +0.0000] | 1.000 | 0.55 | 0.94 |
| rel | 6 | P1 | 256 | 0.0701 | -0.0005 [-0.0020, +0.0010] | 1.009 | 0.41 | 0.87 |
| rel | 6 | P2 | 256 | 0.0728 | -0.0032 [-0.0055, -0.0008] | 1.048 | 0.46 | 0.90 |
| rel | 6 | persistence | 256 | 0.0696 | +0.0000 [+0.0000, +0.0000] | 1.000 | 0.42 | 0.88 |
| rel | 9 | P1 | 256 | 0.0871 | -0.0030 [-0.0051, -0.0007] | 1.037 | 0.33 | 0.80 |
| rel | 9 | P2 | 256 | 0.0844 | -0.0004 [-0.0028, +0.0021] | 1.006 | 0.43 | 0.83 |
| rel | 9 | persistence | 256 | 0.0841 | +0.0000 [+0.0000, +0.0000] | 1.000 | 0.38 | 0.80 |

Not scorable yet (target month incomplete): h=12. Frozen units missing from the exam-time data: 12 (sectors Indeed
renamed or stopped publishing).

Checks for P2, verbatim:

```
Checks: {'a_h3_mae_improvement_ci_above_0': False, 'b_h3_wis_ratio_below_1': False, 'c_h3_cov50_in_45_55': True, 'c_h3_cov90_in_85_95': True, 'a_h6_mae_improvement_ci_above_0': False, 'b_h6_wis_ratio_below_1': False, 'c_h6_cov50_in_45_55': False, 'c_h6_cov90_in_85_95': True}
```

Reading of the table:

- P2 (chosen) is worse than no change at h=3 (MAE improvement -0.0016, CI below 0) and not better at h=6
  (-0.0008, CI spans 0). WIS ratio above 1 at both. **NOT PASS.**
- P1 beat no change at h=6 (+0.0039 [+0.0017, +0.0061], WIS 0.965) but not at h=3. It was not the chosen model; by
  the pre-registered rules a non-chosen model's result does not count, and choosing it now would be cherry-picking.
- The no-change bands held their stated coverage: 0.50 / 0.95 at h=3 and 0.44 / 0.89 at h=6 (absolute outlook).

## What the engine delivers after the exam

**Expected range.** Centre = no change (the current level). Band = the adaptive conformal intervals of the no-change
method, chosen by the rule "exam coverage at h=3 and h=6 closest to 0.50 / 0.90" (sum of absolute gaps: no change
0.117, P2 0.173, P1 0.210). The band algorithm and its constants are exactly the exam's: for every origin up to
2025-12-31 the delivered pipeline reproduces the frozen no-change bands exactly (60,604 rows, largest difference 0).
It then continues through 2026 with the same coverage feedback.

| Expected range at origin 2026-11-30 (279 units) | 3 months (to 2027-02) | 6 months (to 2027-05) |
|---|---|---|
| Median 90% half-width | ±17% | ±23% |
| Narrowest / widest 90% half-width | ±8% / ±94% | ±11% / ±139% |
| Units labelled narrow / wide uncertainty | 140 / 139 | 140 / 139 |

Coverage of the 2025-12-31 bands by unit type, against the current data (a diagnostic, not a second exam): sector
units 0.50 / 0.95 (h=3) and 0.44 / 0.89 (h=6); the 10 all-jobs units 0.5 / 0.8 at both horizons (only 10 units).

## Data checks in this version

**Indeed's July 2025 sector renaming.** Indeed's change log is on its data portal, which refused automated access
(HTTP 401); its repository README and its sector examples file (last updated 2024-08-29) do not mention the change.
The change was therefore reconstructed from the repository history (61 weekly releases, 2025-07-22 .. 2026-11-17,
six sector countries) by comparing published sector names and numbers:

| Release | Old name | New name | Countries | Published numbers (old vs new, 66 months) |
|---|---|---|---|---|
| 2025-07-29 | IT Operations & Helpdesk | IT Infrastructure | AU CA DE FR GB US | identical (corr of monthly changes 1.000) |
| 2025-07-29 | Information Design & Documentation | IT Systems & Solutions | AU CA DE FR GB US | identical |
| 2025-07-29 | Mathematics | Data & Analytics | AU CA DE GB US | identical |
| 2025-08-07 | IT Infrastructure | IT Infrastructure, Operations & Support | AU CA DE FR GB US | near-identical (DE revised: corr 0.985) |

Rule applied: splice only where Indeed says the definition is the same. Indeed says nothing, so nothing is spliced.
No splice is needed either: every answer is read from the latest release, in which each current sector carries its
own history back to 2020-02-01. Answers on these sectors carry a "series renamed" flag (17 units). Separately, Indeed
drops sectors from and re-adds them to its published set from time to time (listed in the engine's rename record);
a sector not currently published is not served.

**Series breaks (the GB Nursing reading).** GB Nursing's name never changed. Its series falls in two one-week steps:
-22% against the GB market in the week to 2024-07-14 and -28% in the week to 2025-04-14, 10 to 17 times the typical
weekly move, absent from GB all-jobs and not documented by Indeed. A reading that spans such a step compares two
different series. Rule (an engineering rule, set after looking at the current data): a break is a 7-day move against
the country's all-jobs index of at least 0.20 log (about 22%), at least 8 robust standard deviations, followed by a
level shift of at least 0.20 in the same direction, from July 2021 on. Result: 19 breaks in 13 of 269 sector series
(AU Nursing, Pharmacy, Veterinary; CA Banking & Finance; DE Real Estate; FR Cleaning & Sanitation, Real Estate; GB
Childcare, Loading & Stocking, Medical Technician, Nursing, Veterinary; US Accounting). For those units the series is
restarted after the last break and every radar field whose window spans it is withheld (and listed in the answer).

**The ten most extreme level readings at 2026-11-30 (vs February 2020):**

| Unit | Level as published | At 2025-12-31 | Finding |
|---|---|---|---|
| AU Cleaning & Sanitation | +266% | +188% | gradual (2021-22 boom, high since); no break; kept |
| GB Nursing | -69% | -67% | two series breaks; level withheld, series restarted |
| AU Logistic Support | +197% | +131% | gradual; kept |
| AU Loading & Stocking | +184% | +172% | gradual; kept |
| DE Dental | +165% | +90% | gradual; kept |
| AU Food Preparation & Service | +143% | +120% | gradual; kept |
| GB Customer Service | -58% | -46% | gradual decline since 2022; kept |
| AU Personal Care & Home Health | +132% | +169% | gradual; kept |
| AU Dental | +123% | not published then | gradual; kept |
| GB Media & Communications | -54% | -47% | gradual decline since 2022; largest weekly move not persistent; kept |

Two extreme readings of the previous package are no longer published by Indeed: FR Personal Care & Home Health
(+363% at 2025-12-31) and GB Beauty & Wellness (-57%).

---

# Evaluation history (unchanged record of the earlier versions)

## Common definitions

- Unit: country x Indeed occupational sector, or country x all-jobs.
- Target: y_h = log(mean of the index in month origin+h) - log(28-day mean of the index at the last visible day).
  0.01 is about 1%.
- No-change baseline (persistence): y_hat = 0.
- MAE: mean absolute error of y_h per origin, averaged over origins. "Improvement" = no-change MAE - model MAE
  (positive = better than no-change).
- Direction accuracy: share of (unit, origin) where the 3-class label (rising / steady / falling; band 0.03, 0.05,
  0.06, 0.08 at h = 3, 6, 9, 12) matches the realised label.
- Coverage: share of outcomes inside the 50% and 90% intervals (ideal 0.50 and 0.90).
- WIS ratio: weighted interval score (median plus 50% and 90% intervals) of the model divided by that of no-change
  with its own intervals; below 1 is better.
- 90% CIs: moving-block bootstrap over origins (block 3, 2000 draws, seed 20251231). Targets overlap between monthly
  origins, so these CIs are optimistic.

---

## v1: single-vintage backtest (FAILED at 3 months)

Data: one Indeed vintage (published 2025-12-16) for all history, so the backtest saw revised values not available in
real time. Burn-in 2021-03..2021-12; tuning origins 2022-01..2023-12 (24); held-out origins 2024-01..2024-12 (12).
Candidates: C1 quantile gradient boosting, C2 pooled ridge, C3 boosting median + empirical intervals. Baselines:
no-change, seasonal naive, damped trend.

Selection (mean WIS ratio over h = 3, 6 on tuning): C1 0.750, C2 0.731, C3 0.733 -> **C2 chosen**. The damped-trend
baseline beat every candidate on tuning (WIS ratio 0.747 at h=3, 0.627 at h=6) but was not selectable under the plan.

**Held-out bar:** beat no-change at h=3 and h=6 with the 90% CI of the MAE improvement above 0, and 50/90 coverage
within 45-55 / 85-95 at both.

| Held-out 2024 (C2, chosen) | h=3 | h=6 |
|---|---|---|
| No-change MAE | 0.0707 | 0.1051 |
| C2 MAE | 0.0661 | 0.0886 |
| MAE improvement [90% CI] | +0.0045 [-0.0011, +0.0120] **fail** | +0.0165 [+0.0025, +0.0277] pass |
| Coverage 50 / 90 | 0.49 / 0.90 pass | 0.53 / 0.89 pass |
| WIS ratio | 1.036 | 1.038 |
| Direction accuracy (no-change) | 0.46 (0.28) | 0.54 (0.28) |

Verdict: **NOT PASSED** (h=3 CI includes 0). Nothing frozen as passed.

Other held-out rows, for context (MAE improvement [90% CI], WIS ratio):

| Method | h=3 | h=6 | h=12 (11 origins) |
|---|---|---|---|
| Damped trend | +0.0008 [-0.0063, +0.0094], 1.10 | +0.0057 [-0.0054, +0.0154], 1.10 | +0.0226 [+0.0174, +0.0286], 1.05 |
| C1 boosting | +0.0081 [-0.0042, +0.0238], 0.96 | +0.0219 [+0.0007, +0.0399], 0.91 | +0.0309 [+0.0146, +0.0546], 0.96 |
| C2 ridge (chosen) | +0.0045 [-0.0011, +0.0120], 1.04 | +0.0165 [+0.0025, +0.0277], 1.04 | +0.0281 [+0.0187, +0.0423], 1.77 |

C1's 50% intervals covered only 0.36 / 0.34 at h=3 / h=6; C2's 12-month intervals covered 0.17 / 0.61 (far too narrow).

Secondary check (US BLS OEWS, 22 occupation groups, annual, held-out target years 2019-2024): no method beat
no-change (damped -0.0034 [-0.0093, +0.0019]; ridge -0.0022 [-0.0145, +0.0084]).

---

## v2: real-time vintages (FAILED held-out 2025)

Change: each origin sees only the Indeed vintage published by that date (58 vintages; publication lag 3-33 days,
median 9). Normalised split-conformal intervals. Tuning origins 2022-01..2024-12 (36); held-out 2025 origins with
complete truth (h=3: 8 origins, h=6: 5, h=9: 2). Candidates: K1 damped trend, K2 shrunk ensemble (0.4 damped + 0.4
ridge + 0.2 x 0), K3 ridge with mean-reversion limits. R = plain ridge reference.

Selection (mean WIS ratio h = 3, 6 on tuning): K1 0.938, **K2 0.871**, K3 0.981 -> K2 chosen.

Tuning looked good:

| Tuning 2022-2024, K2 | h=3 | h=6 |
|---|---|---|
| MAE improvement [90% CI] | +0.0068 [+0.0021, +0.0102] | +0.0149 [+0.0052, +0.0238] |
| WIS ratio | 0.903 | 0.839 |
| Coverage 50 / 90 | 0.58 / 0.94 | 0.60 / 0.95 |

**Held-out 2025, scored once:**

| Held-out 2025 | h=3 MAE improvement [90% CI] | h=3 WIS ratio | h=6 MAE improvement [90% CI] | h=6 WIS ratio |
|---|---|---|---|---|
| No-change MAE | 0.0611 | 1.000 | 0.0890 | 1.000 |
| K1 damped | -0.0109 [-0.0117, -0.0085] | 1.156 | -0.0179 [-0.0179, -0.0092] | 1.142 |
| **K2 (chosen)** | **-0.0020 [-0.0032, -0.0003]** | **1.023** | **-0.0028 [-0.0028, +0.0031]** | **0.994** |
| K3 | -0.0036 [-0.0040, -0.0021] | 1.036 | -0.0028 [-0.0029, +0.0007] | 0.996 |
| R ridge | -0.0040 [-0.0044, -0.0024] | 1.040 | -0.0035 [-0.0035, +0.0003] | 1.002 |

K2 coverage 50/90: 0.43 / 0.83 (h=3), 0.42 / 0.81 (h=6); at h=12 (tuning windows) 0.83 / 0.99.

Verdict: **NOT PASSED; 9 of 10 checks failed.** No model beat no-change at h=3 or h=6 on 2025. Relative outlook
(role vs country market): every model was worse than "gap unchanged" on tuning and on held-out. Nothing frozen.

Title matching (120-title test set, 20 each in en, de, fr, es, it, nl, labelled and hashed before the map was
written): earlier lookup 0.95 accepted / 0.79 exact; curated map 1.00 / 1.00. The 1.00 is by construction: every test
title is literally in the map (same author). A 30-title variant set (written after the map, not independent): earlier
lookup 0.90, curated map 0.967.

---

## v3: radar + prediction layer (examined 2026-12-06: NOT PASS; tuning evidence below)

Change: an explicit measurement layer (the radar) from real-time vintages, adding consistency of trend, cross-country
leaders, new-postings flow and AI-mention share. The prediction layer may use radar fields only. Intervals: adaptive
conformal (Gibbs and Candès 2021), gamma 0.05. 2025 origins are never scored (2025 was spent by v2).

Candidates: **P1** = 0.5 x pooled ridge on the 21 radar fields; **P2** = damped 3-month trend applied only when the
radar tendency is consistent, plus 0.5 x the change cross-country leaders have already made (no fitted parameter).

Selection (mean WIS ratio h = 3, 6 on tuning): P1 0.895, P2 0.902 -> **P2 chosen** (within 0.02 and simpler).

**Tuning origins 2022-01..2024-12 (36). Weak, in-sample-of-design evidence: the candidates were designed knowing
v1/2 results on these same origins. Not a pass.**

Absolute outlook:

| Tuning | h=3 | h=6 | h=9 | h=12 |
|---|---|---|---|---|
| No-change MAE | 0.0733 | 0.1156 | 0.1550 | 0.1942 |
| P2 MAE improvement [90% CI] | +0.0061 [+0.0032, +0.0089] | +0.0105 [+0.0049, +0.0168] | +0.0160 [+0.0097, +0.0245] | +0.0206 [+0.0133, +0.0313] |
| P2 WIS ratio | 0.914 | 0.890 | 0.856 | 0.885 |
| P2 coverage 50 / 90 | 0.57 / 0.94 | 0.57 / 0.94 | 0.61 / 0.96 | 0.69 / 0.98 |
| P2 direction accuracy (no-change) | 0.39 (0.27) | 0.37 (0.25) | 0.34 (0.21) | 0.33 (0.21) |
| P1 MAE improvement [90% CI] | +0.0050 [-0.0008, +0.0088] | +0.0103 [-0.0019, +0.0208] | +0.0005 [-0.0229, +0.0251] | -0.0255 [-0.0617, +0.0176] |
| P1 WIS ratio | 0.943 | 0.847 | 0.860 | 1.095 |

h=12 tuning windows reach 2025 months (stated). P2's 50% intervals are somewhat too wide on tuning (0.57 vs 0.50).

Relative outlook (role minus country market): both candidates are worse than "gap unchanged" at every horizon
(P2 MAE improvement h=3 -0.0062 [-0.0083, -0.0035], h=6 -0.0095 [-0.0125, -0.0059]). The product therefore shows
"no reliable relative call" at every horizon.

Leave-one-country-out (P1 refitted without the country it predicts; pooled MAE):

| | h=3 | h=6 |
|---|---|---|
| No-change | 0.0733 | 0.1156 |
| P1 in-sample | 0.0683 | 0.1053 |
| P1 leave-one-country-out | 0.0698, improvement CI [-0.0031, +0.0076] | 0.1085, improvement CI [-0.0065, +0.0190] |
| P2 (no fitted parameter) | 0.0673 | 0.1051 |

P2 per country at h=6 (MAE, P2 vs no-change): AU 0.128 vs 0.129, CA 0.115 vs 0.124, DE 0.071 vs 0.082, FR 0.115 vs
0.124, GB 0.126 vs 0.144, US 0.071 vs 0.086, IE (36 rows) 0.078 vs 0.098. ES, IT and NL enter the data only from
July 2025 and have no tuning evidence.

Diagnostics (not used for selection, MAE change vs full model, 90% CI): removing P2's lead term (gate only) worsens
MAE by +0.0016 [+0.0007, +0.0029] at h=3 and +0.0031 [+0.0017, +0.0049] at h=6; removing the consistency gate (lead
only) worsens it by +0.0023 [+0.0004, +0.0035] and +0.0056 [+0.0021, +0.0092]. In P1, removing the consistency
fields worsens MAE (h=6: +0.0016 [+0.0008, +0.0025]); removing the flow or AI-share fields slightly improves it
(h=6: -0.0021 [-0.0034, -0.0007] and -0.0004 [-0.0006, 0.0000]), so those new inputs have not shown predictive value.

**The bar P2 had to pass on the 2026 exam (it did not; see the top of this file)** (pre-registered, absolute outlook, h=3 AND h=6): (a) MAE improvement over
no-change > 0 with the 90% cluster-bootstrap CI lower bound > 0; (b) WIS ratio < 1; (c) 50% coverage in [0.45, 0.55]
and 90% coverage in [0.85, 0.95]. v2's chosen model met (a) and (b) on tuning and then failed 2025. A fail is a
real possibility and will be reported as such.

---

## Radar sanity cases (no forecasting claim)

Readings as the radar would have shown them at each origin, from the data published by that date. Level = vs February
2020; momentum in %; tendency from the last six 28-day steps; rank by 6-month momentum among the country's sectors.

### US, Software Development

| Origin | Data through | Level | vs 12m ago | 3m mom. | 6m mom. | Tendency | t | Rank |
|---|---|---|---|---|---|---|---|---|
| 2022-03-31 | 2022-03-25 | +128.2% | +104.3% | +5.5% | +28.7% | consistent rise | 3.7 | 1/47 |
| 2022-06-30 | 2022-06-24 | +117.1% | +60.5% | -3.9% | -0.3% | none | 0.0 | 14/47 |
| 2022-09-30 | 2022-09-16 | +79.1% | +5.1% | -17.4% | -20.6% | consistent fall | -3.1 | 45/47 |
| 2022-12-31 | 2022-12-09 | +44.6% | -30.3% | -19.3% | -33.3% | consistent fall | -18.9 | 47/47 |
| 2023-03-31 | 2023-03-24 | +4.7% | -53.7% | -23.6% | -38.0% | consistent fall | -7.6 | 47/47 |
| 2023-06-30 | 2023-06-23 | -11.5% | -58.9% | -13.9% | -34.6% | consistent fall | -4.3 | 47/47 |
| 2023-09-30 | 2023-09-22 | -21.0% | -54.8% | -8.0% | -21.9% | consistent fall | -2.9 | 47/47 |
| 2023-12-31 | 2023-12-15 | -26.7% | -48.0% | -7.2% | -14.6% | consistent fall | -3.8 | 47/47 |
| 2024-03-31 | 2024-03-22 | -27.5% | -30.7% | -1.6% | -5.9% | consistent fall | -2.1 | 18/46 |
| 2024-06-30 | 2024-06-21 | -30.7% | -22.0% | -4.1% | -6.5% | consistent fall | -2.4 | 14/45 |
| 2025-12-31 | 2025-12-12 | -32.4% | -0.2% | +3.8% | +4.0% | none | 0.7 | 17/45 |

The radar flagged the 2022 tech-hiring peak as a consistent rise, switched to a consistent fall by September 2022,
ranked software development last of 47 US sectors through 2023, and showed the fall flattening in 2024 and stopping by
late 2025.

### US, all jobs

| Origin | Level | vs 12m ago | 6m mom. | Tendency |
|---|---|---|---|---|
| 2022-03-31 | +58.8% | +46.9% | +10.6% | none |
| 2022-06-30 | +54.8% | +19.5% | -4.8% | consistent fall |
| 2023-06-30 | +29.3% | -16.5% | -12.8% | consistent fall |
| 2024-06-30 | +12.0% | -13.5% | -10.7% | consistent fall |
| 2025-12-31 | +4.5% | -5.6% | -1.5% | none |

Consistent fall from mid-2022 to mid-2024 at every quarterly origin, as postings cooled from the 2022 peak.

### GB, all jobs; GB and US Nursing (selected origins)

| Unit | 2022-03-31 | 2023-06-30 | 2024-06-30 | 2025-12-31 |
|---|---|---|---|---|
| GB all jobs: level / 6m mom. / tendency | +47.9% / +14.9% / none | +13.6% / -22.6% / consistent fall | -0.5% / -13.1% / consistent fall | -19.6% / +3.8% / none |
| GB Nursing: level / 6m mom. / rank | +29.0% / +9.5% / 41 of 49 | +10.2% / -14.4% / 8 of 49 | -6.4% / -1.7% / 5 of 49 | -67.3% / -3.0% / 38 of 49 |
| US Nursing: level / 6m mom. / tendency | +69.9% / +5.5% / none | +52.0% / -10.8% / consistent fall | +25.6% / -10.6% / consistent fall | +12.5% / -2.6% / none |

GB Nursing ranked in the top 10 of 49 sectors by 6-month momentum at several 2022-2024 origins while GB all-jobs was
in a consistent fall. US Nursing followed the overall US decline (consistent fall in 2023-2024) from a higher level.
The GB Nursing level at 2025-12-31 (-67.3%) is far below its mid-2024 reading. Checked in this version: the name
never changed; the series has two undocumented one-week breaks (2024-07-14, 2025-04-14), so the level is not a
like-for-like comparison with February 2020 and is now withheld (see "Data checks" above).
