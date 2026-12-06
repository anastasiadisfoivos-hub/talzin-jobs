# Roadmap

## 1. Where real prediction can come from: the buyer's own data

Three versions of forecasting models built on public data have now been tested; none passed its held-out test
(beating "no change" at both 3 and 6 months), and the last one failed a pre-registered, one-shot exam. The public signal (national sector indices,
published weekly) appears to be close to exhausted for direction calls. New predictive power has to come from data the
public indices do not contain. A job platform's own data are the most direct candidate:

| Platform data | What it could add |
|---|---|
| Daily posting counts the platform collects, by exact title and city | Counts rather than indices, at title and city level, earlier than Indeed's weekly release, for every country the platform covers (including countries Indeed does not publish, such as GR); Indeed remains the cross-check |
| Application -> interview rates by title, city and seniority | A signal the public data cannot give: how competitive a market is, not just how many postings it has. Shifts in conversion may lead shifts in postings |
| Users' searched and targeted titles over time | Supply-side interest per title, to set against posting demand |
| The titles users actually type | A real title taxonomy learned from use, and an independent test set for title matching |

Proposed form: a research engagement under the same discipline as the exam (written plan hashed before any scoring,
one look at held-out data, no data after the origin, failures reported). A model is delivered as a forecast only after
it beats "no change" on a held-out period it has never seen; until then the expected range stays the product.

## 2. Monthly forward ranges, published with hashes

Because past data are public, the credible evidence from now on is ranges published before their outcomes exist:

- Each month, after Indeed's last weekly release of the month, rebuild the radar and the expected ranges and freeze
  the range table. Send its sha256 (and, if wanted, the table) to the buyer or a public repository on the day it is made,
  so the timestamp does not depend on Talzin. The first table (origin 2026-11-30) has sha256
  `cad177bb7d3e27ef5f289f3d0e2a805191cbe3c86f08c121cd01516c464a0b57`.
- When each target month is published, score the table: the share of outcomes inside the 50% and 90% ranges (target
  0.50 and 0.90) and the interval score against no change. Report every month, including misses.
- The same tables can carry any candidate model's forecasts alongside, scored the same way. A model graduates into the
  product only after a pre-registered forward record beats "no change".

## 3. Other improvements

- Build an independent, externally labelled title test set in the six languages.
- Ask Indeed Hiring Lab for its change log (sector renames, dropped sectors, the series breaks found here), so breaks
  can be confirmed rather than inferred.
- Revisit the relative outlook (role vs market) only with new data.
