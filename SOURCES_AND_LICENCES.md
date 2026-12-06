# Sources and licences

All inputs are open data. Every answer carries an `attribution` list; whoever displays the engine's outputs must show
the attributions below. "Commercial" = whether outputs derived from the source may be sold, with attribution.

## Sources used

| Source | Used for | Coverage | Frequency / history | Licence | Commercial |
|---|---|---|---|---|---|
| **Indeed Hiring Lab Job Postings Index** (public GitHub repository `hiring-lab/job_postings_tracker`) | The demand panel: every radar field and the expected ranges. Total postings and "new postings" (up to 7 days old), seasonally adjusted, index 100 = 2020-02-01 | Sector indices (Indeed occupational sectors) for AU, CA, DE, FR, GB, US; all-jobs indices for those six plus ES, IE, IT, NL | Daily, from 2020-02-01, refreshed weekly. Real-time vintages from the repository's git history, last used 2026-11-17 (data through 2026-11-13) | CC BY 4.0 (stated in the repository README) | Yes, with attribution |
| **Indeed Hiring Lab AI tracker** (public GitHub repository of Hiring Lab) | Country AI-mention share in postings | AU, CA, DE, FR, GB, IE, IT, NL, US (no ES) | Daily from 2019; usable vintages 2024-04 .. 2026-11-17 (data through 2026-10-31) | CC BY 4.0 (README "License" section) | Yes, with attribution |
| **O*NET 30.1 Database** (Skills, Knowledge, Work Activities; importance scale) | Skill profiles for `similar_roles` (skill-overlap scores) | 894 O*NET-SOC occupations, 109 elements | Static release | CC BY 4.0 | Yes, with the attribution and disclaimer below |
| **ESCO -> O*NET-SOC 2019 crosswalk** (O*NET Resource Center) | Linking ISCO-08 families to O*NET profiles | 2,900+ ESCO occupations | Static | CC BY 4.0 | Yes |
| **ESCO / ISCO-08 occupation labels** (European Commission) | Job title -> ISCO-08 family (fallback after the curated map) | EU languages, plus O*NET titles | Static | European Commission reuse policy (Decision 2011/833/EU; CC BY 4.0 equivalent) | Yes |
| **ILO-NASK refined global GenAI exposure index 2025** (Gmyrek et al. 2025, ILO Working Paper 140) | `ai_exposure` and the sector mean exposure | 427 of 436 ISCO-08 4-digit families, global | Published May 2025 | CC BY 4.0 | Yes, as an adaptation with the disclaimer below |
| **US BLS Occupational Employment and Wage Statistics (OEWS)**, national, 2003-2024 | v1 secondary annual check only. Not used in any delivered output | US, 22 SOC major groups | Annual | US government work, public domain | Yes |

The curated title map (six languages), the hand-curated ISCO-08 -> Indeed sector map, the sector rename record and the
series-break record are original work delivered with the engine.

## Required attribution text

The engine's own `attribution` list carries short forms of these (see any example). Where outputs are displayed in a
product, the fuller wording below is recommended; the ESCO and ILO sentences are those publishers' standard forms.

> Indeed Hiring Lab Job Postings Index (CC BY 4.0) and Indeed Hiring Lab AI tracker (CC BY 4.0). Source: Indeed Hiring
> Lab.

> Includes information from the O*NET 30.1 Database by the U.S. Department of Labor, Employment and Training
> Administration (USDOL/ETA), used under CC BY 4.0; modified by Talzin (mapped to ISCO-08, aggregated, correlated).
> USDOL/ETA has not approved, endorsed or tested these modifications.

> ESCO, European Commission. This service uses the ESCO classification of the European Commission.

> ILO-NASK GenAI exposure index (Gmyrek et al. 2025, ILO Working Paper 140), CC BY 4.0. This is an adaptation of an
> original work by the ILO; the adaptation is not endorsed by the ILO.

If OEWS figures are ever shown: "Source: U.S. Bureau of Labor Statistics, Occupational Employment and Wage Statistics."

## Notes for a commercial user

- CC BY 4.0 allows commercial use, adaptation and redistribution, provided attribution is given, the licence is
  indicated and changes are noted. It grants no trademark rights: outputs must not suggest that Indeed, the US
  Department of Labor, the European Commission or the ILO endorse the product.
- The engine has no data source without a commercial-use path. Without the Indeed data there would be no demand
  readings at all: it is the only open occupation-level postings panel used.
- Indeed revises its history (seasonal re-estimation; a method change in November 2024; sector renames on 2025-07-29
  and 2025-08-07). The engine stores which vintage each reading came from. Indeed logs changes on its data portal,
  which refused automated access (HTTP 401) and was not worked around; the renames were reconstructed from the
  repository history (RESULTS.md).

## Considered and not used

| Source | Why not used (yet) |
|---|---|
| Eurostat job vacancy statistics | By industry, not occupation |
| Eurostat EU-LFS employment by ISCO-08 2-digit | Employment rather than postings, quarterly, survey noise and a 2021 series break; best next source for EU breadth |
| US BLS JOLTS / CES | By industry, not occupation |
