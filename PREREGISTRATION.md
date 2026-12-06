# Pre-registration, freeze and exam record

Every version of the engine was evaluated under a written plan whose sha256 was recorded before any of that version's
forecasts were scored. Plans are append-only: a change is added as a dated amendment, never edited in place. No plan
has an amendment. All hashes below are SHA-256. The plan, v3 exam-plan and freeze-record hashes were re-computed from
the files on 2026-12-05 and match the recorded values (the exam program re-verified the freeze record on 2026-12-06); the title test-set, exam forecast and v1 exam-plan hashes
are copied from the plans and freeze records.

## Hashes

| Document | sha256 | What it fixes |
|---|---|---|
| PLAN_JOBS1.md | `91ecb9070eb949942424dfefe6bccd94e7ae8792470b5118ee59662400fcd772` | v1: data vintage, 14-day publication lag, targets, origins (burn-in / tuning 2022-2023 / held-out 2024), three candidates with fixed hyperparameters, intervals, label bands, metrics, selection rule, pass bar, OEWS secondary check |
| PLAN_JOBS2.md | `2886df1ec58dcf10d0d003c3eac390e8f3503c3cc8669f0391f05cee74d7340e` | v2: real-time vintage rule, tuning 2022-2024 / held-out 2025, three candidates fixed a priori, conformal intervals, relative outlook and its product rule, pass bar, title test set hash |
| v2 title test set | `fe06b2141cc8e9654edf115707507cef013ec3afd402921ab213e32bd2e3605c` | The 120 labelled titles, hashed before the title map was written |
| PLAN_JOBS3.md | `d95bb8f6d1687741418d6eb038bb66c9ffa716aa82876092fe949db305c1138a` | v3: radar field definitions, the only allowed model inputs, P1 and P2, adaptive conformal intervals, the rule that 2025 origins are never scored, tuning evaluation, selection rule, the 2026 exam bar |
| EXAM_PLAN_JOBS3.md | `0910058b710c3c230147a69720ef37d81b89a3991d7948fda8c2e87a56a4082b` | What is examined (P2 is the only candidate the verdict applies to), how truth is computed, the bar, how and when the exam runs |
| FROZEN_JOBS3.json | `d257c9cf80579c61f3195503e6f63e6371d96e3cc27942c4b94d134b5fd69daf` | Freeze record (2026-12-05T18:48:46Z, status "UNPROVEN — FOUNDER DECIDES WHETHER TO EXAMINE"): the hash of 49 files, i.e. every code, config, data and forecast file the exam depends on, plus the Indeed vintage commit `97122c6d…` and AI-tracker commit `ce09d2ec…` |
| v3 frozen exam forecasts | `0cd37ec0ba3b11dfea670f69952d231c2f30b80bcc8a7c441f3566b74f8ffd02` | 6,552 forecast rows at origin 2025-12-31: 278 units x h 3/6/9/12 x (P2, P1, no-change), absolute and relative, each with its 50% and 90% intervals. These are the forecasts the exam scored (the examples of the first package carried this hash) |
| FROZEN_JOBS1.json | `caab3c14d8df69dcdb84bc702ce670800d0df4162c34a5780067752f95b91409` | v1 freeze record (2026-12-05T17:34:01Z, status NOT PASSED), 44 file hashes |
| v1 frozen exam forecasts | `174d0ce58da5b0f466c5232f631c5ad5dc2b133b949262dc59ff78fea6cea731` | v1 C2 forecasts at origin 2025-12-31 (1,112 rows), kept for the record; that model did not pass |
| EXAM_PLAN_JOBS1.md | `3d3f86e99e335ca550804fcd4a6778980ae5121f387fb4fb84f89bc8d0532a13` | v1 exam plan (not run) |

v2 did not pass, so per its plan nothing was frozen for an exam.

## The exam run (2026-12-06)

| Item | Value |
|---|---|
| Run time (UTC) | 2026-12-06T01:15:55Z, by the founder, with the explicit founder flag |
| Frozen record verified before fetching | FROZEN_JOBS3.json `d257c9cf80579c61f3195503e6f63e6371d96e3cc27942c4b94d134b5fd69daf` (first log entry, event `hashes_verified`) |
| Truth | Indeed data published by the run, last day 2026-11-13 |
| Result file (EXAM_RESULT_JOBS3.json) | `0c57ae1382d9690d638116a3cbeaf8ab761b258e7617bb1463e13bde4da4147d` |
| Report (EXAM_REPORT_JOBS3.md) | `b6ca547eaa6b00c595cbb1dd29840c5f70d3278d4e13efd8cd6788220e57d16c` |
| Hash-chained log (exam_log_JOBS3.jsonl, 2 entries) | file `320fb49ce8844b9dd1fd591d98348252bf15be62d1ca3e576ff99f0d843893c4`; entry 1 `ef7cc4018e12942fa6694eda07ebc7dc1385c419c319c7ae3a73dfdd9cdad1b3` (hashes verified), entry 2 `6f538f3924b8562d6998e90daba53b0f29ce530bd28cd6629c480d61363b5dea` (completed, pass = false, result hash as above) |
| Verdict | NOT PASS for P2, the pre-registered model (RESULTS.md) |
| Second run | Refused by the program; never attempted |

After the exam, the 2026 data window was opened for the job engine. The delivered expected-range file at origin
2026-11-30 has sha256 `cad177bb7d3e27ef5f289f3d0e2a805191cbe3c86f08c121cd01516c464a0b57`; every answer carries it in
`outlook.ranges_file_sha256`.

## The discipline

1. **Plan before score.** Each plan was written and hashed after looking only at data shapes and counts, and before
   any forecast of that version was scored. What earlier versions had already revealed is disclosed at the top of each
   later plan (for example, v3 states that its tuning period had been seen by v1 and v2 and that its
   candidates were designed with that knowledge).
2. **One look at held-out data.** Selection uses tuning origins only; the chosen candidate is scored once on held-out
   origins. The v2 held-out scorer refuses a second run (tested).
3. **Data time lock.** Every dated row passes through a time-lock module. Nothing dated 2026-01-01 or later is loaded,
   printed, stored or used. Each origin sees only the data vintage published by that date (the git history of Indeed
   Hiring Lab's public repositories); later revisions are invisible to it. Tests run on synthetic repositories that
   contain 2026 commits and prove the 2026 data are never materialised. (Lifted for the job engine after the exam was taken.)
4. **One-shot exam program.** The v3 exam runner refuses to run without an explicit founder flag and environment
   variable; verifies every hash in FROZEN_JOBS3.json before fetching anything; never imports the engine or refits
   anything (it reads only the frozen forecasts); refuses without spending its shot while June 2026 is incomplete in
   the fetched data; writes a result and a report; appends to a hash-chained log; and refuses any second run. Each of
   these refusals is tested on a synthetic setup. It was run once with the real flag, by the founder, on
   2026-12-06 (above).

## Disclosed incidents

- v2: one command attempted to read the column names of a v1 exam-named file; the permission check refused it
  before anything was opened. Consequence: the v1 delivery script was never run in v2.
- v3: in a tree-less clone of the AI-tracker repository, git itself lazily fetched the root directory listing (file
  names and object ids only) of the newest, 2026-dated commit, because the date-reading commands used compute a diff.
  An audit showed no 2026 data blob was ever downloaded, and the engine code never read that listing. The lock was
  changed to commands that do not trigger the fetch, and a test now proves the 2026 tree stays absent. The radar
  rebuilt under the fixed lock was identical to the stored one.
- v3: the first radar build missed older AI-tracker file names and misread one vintage's day-first dates. Found
  and fixed before any forecast was scored; logged as a replacement.

## What this proves to an outsider, and what it does not

The hashes show that the plans, code, data and forecasts have not changed since they were recorded. They do not by
themselves prove *when* they were recorded: the records are local files, with no third-party timestamp. As of today
(2026-12-05, when this was first written), Indeed had already published data for most of 2026, so anyone could in principle have built forecasts
that "predict" it.

The exam therefore mattered mainly to the engine's owner, and it was reported as it came out: a fail. For an outside
buyer, the strongest evidence will be
**forward forecasts published with an independent timestamp from now on**: for example, sending the buyer (or a public
repository) the sha256 of each month's forecast table on the day it is made, and scoring it when the target months
arrive. A buyer can receive the hashes above now and check the files against them at handover.
