# Talzin Jobs

**A job-market engine. You give it a job title and a country. It tells you how hiring for that job is doing right now, where it is likely to be in the next months, which similar jobs are doing better, and how exposed the job is to AI.**

This repository shows what the engine does, what it returns, and how it was tested. The engine itself (code, tests and data pipeline) is handed over on purchase.

---

## What your company gets

Ask the engine one question: *"data scientist, Germany"*. It answers with a structured result (JSON). In plain words:

| You learn | Example answer for "data scientist, Germany" |
|---|---|
| **How hiring is doing now** | Job ads are 27% below early 2020 and 15% below a year ago |
| **Which way it is moving** | Down 9% over the last 6 months, and the fall is steady, not noise |
| **How it ranks** | Compared with every other job group in the same country |
| **What to expect next** | Over the next 3 months, demand will most likely stay within ±12% of today |
| **Similar jobs doing better** | e.g. economists (+3% in 6 months), with how closely their skills match |
| **AI exposure** | High: more exposed than 94% of jobs; 6% of German job ads now mention AI, and rising |
| **Warnings** | If the underlying data was renamed or broke, the answer says so |

It understands job titles in **English, German, French, Spanish, Italian and Dutch**, including real-world forms such as "Senior Data Scientist (m/w/d)".

It covers **10 countries**: the United States, the United Kingdom, Germany, France, Canada and Australia in detail (about 40 job groups each), plus Spain, Ireland, Italy and the Netherlands at whole-market level. The data is refreshed from the latest published job-ad figures.

## What a company can do with it

- **Job platforms:** show users whether the job they are searching for is growing or shrinking, and suggest similar jobs with better demand to add to their search.
- **Career and CV tools:** tell users how exposed their job is to AI and which nearby roles share their skills.
- **Recruiters and HR teams:** see which job groups are heating up or cooling down, country by country.
- **Market reports and newsletters:** publish real numbers every month instead of opinions.

## How far you can trust it

We test the engine the strict way. Before any test, we lock the test plan with a digital fingerprint so it cannot be changed after seeing results. Each final test runs once only.

- **The readings ("how hiring is doing now") are measurements**, taken directly from published job-ad data and checked by automated tests.
- **The ranges ("what to expect next") are honest.** In a one-shot test on 2026 data that the engine had never seen, the real outcome landed inside the "90% likely" range 95% of the time at 3 months and 89% at 6 months.
- **We do not claim a crystal ball.** In that same test, none of our forecasting models beat the simple rule "demand stays where it is" for whole job groups over 3–6 months. So the engine gives an honest range around today's level instead of a guess dressed up as a prediction. The full results, including this one, are in `RESULTS.md`.

## What is in this repository

| File | What it contains |
|---|---|
| `OUTPUT_FORMAT.md` | Every field the engine returns, with its meaning and units |
| `examples/` | Real answers for 60 common job titles across 10 countries, plus native-language titles |
| `RESULTS.md` | Every test result, with confidence ranges, including the failures |
| `PREREGISTRATION.md` | The fingerprints of each locked test plan, so results can be checked |
| `TESTS.md` | The list of automated tests the engine passes |
| `SOURCES_AND_LICENCES.md` | Where the data comes from, and confirmation it can be used commercially |
| `LIMITS.md` | What the engine does not do yet |
| `ROADMAP.md` | What it gains when connected to a company's own data |

## Handover

On purchase you receive the full engine: the code, all automated tests, the data pipeline and documentation. It runs as a Python function or a command-line tool and returns the format described in `OUTPUT_FORMAT.md`. Ongoing data research and updates are available as a separate service.

Contact: Foivos Anastasiadis
