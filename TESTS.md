# Tests

The test suites ship with the engine on purchase. This file lists every test by name and what it checks.

**Latest run: 2026-12-06, all suites re-run from a clean state (no bytecode, no pytest cache).**

| Suite | Tests | Result |
|---|---|---|
| v1 | 22 | 22 passed |
| v2 | 21 | 21 passed |
| v3 | 30 | 29 passed, 1 failed as expected (see below) |
| v4 | 17 | 17 passed |
| **Total** | **90** | **89 passed, 1 expected failure** |

The one v3 failure is `test_real_runner_refuses_without_founder_flag`. It was written before the exam and asserts,
besides the refusal itself, that no exam result file exists yet. The founder has since run the exam, so the result file
exists and that assertion fails. The refusal part of the test still holds: without the founder flag the runner refused
and wrote nothing. The test is part of a frozen suite and is left unedited.

Tests of v1 to v3 that involve the 2026 cutoff use synthetic data or synthetic git repositories containing 2026 commits, so they
prove the guards work without touching real 2026 data.

## v1 (22)

### Time lock (`test_time_lock`)

| Test | Checks |
|---|---|
| test_filter_drops_2026_and_undated_rows | Rows dated 2026 or later, and rows with no date, are dropped |
| test_parse_csv_bytes_filters_before_returning | Filtering happens inside the parser, before any caller sees the rows |
| test_assert_clean_raises_on_2026_row | A frame containing a 2026 row raises a time-lock violation |
| test_store_clean_refuses_dirty_frame | Nothing containing post-cutoff rows can be written to disk |
| test_load_clean_refuses_stored_file_with_2026_rows | A stored file containing post-cutoff rows is refused on load |
| test_forbidden_paths_refused | Paths inside protected folders (for example the exam folder) are refused by the data loader |
| test_visible_at_respects_lag_and_cutoff | At an origin, only data older than the publication lag and before the cutoff is visible |
| test_git_vintage_after_cutoff_refused_and_rows_filtered | A data vintage committed after the cutoff is refused; rows after the cutoff inside an allowed vintage are filtered |
| test_real_stored_data_is_clean | The real stored panel holds no row after the cutoff |

### Panel and backtest (`test_panel_backtest`)

| Test | Checks |
|---|---|
| test_features_and_forecasts_ignore_data_after_v | Changing data after the last visible day leaves features and forecasts unchanged |
| test_target_is_month_mean_over_base | The target is the log of the target-month mean over the 28-day base |
| test_empirical_interval_pool_uses_only_realised_past | Interval residual pools use only outcomes realised by the origin |

### Delivery (`test_predict`)

| Test | Checks |
|---|---|
| test_forecast_file_shape | The production forecast table has every unit and horizon |
| test_predict_data_scientist_de | Contract test of the full answer for "data scientist", DE |
| test_adjacent_rule_holds | Adjacent roles respect the skill-overlap threshold and the per-sector cap |
| test_country_handling | Uncovered countries return not_offered; UK maps to GB; all-jobs countries return an ALL unit |

### Exam gate (`test_founder_gate`)

| Test | Checks |
|---|---|
| test_refuses_without_flag | The exam runner refuses without its explicit flag |
| test_refuses_without_env_or_wrong_value | It refuses without the founder environment variable, or with a wrong value |
| test_refuses_on_hash_mismatch_and_logs_without_fetching | Any frozen-file hash mismatch stops it before any download, and the refusal is logged |
| test_synthetic_run_then_one_shot_refusal | A synthetic exam runs once; a second run is refused |
| test_log_chain_detects_tampering | Editing any entry of the hash-chained log is detected |
| test_program_never_refits | The runner's source imports no engine or model-fitting code |

## v2 (21)

### Time lock on real-time vintages (`test_time_lock_v2`)

| Test | Checks |
|---|---|
| test_list_vintages_drops_2026_commits_by_utc_date | Commits dated 2026 (UTC) are excluded from the vintage list |
| test_author_date_in_2026_is_excluded_too | A commit is excluded if either its commit or author date is in 2026 |
| test_vintage_as_of_and_refusal_after_cutoff | The vintage at an origin is the last one published by that day; dates after the cutoff are refused |
| test_reading_a_2026_commit_is_refused_before_any_blob_access | Reading an excluded commit fails before any file content is accessed |
| test_allowed_vintages_load_and_2026_blob_is_never_materialised | Allowed vintages load; the 2026 file content never reaches disk |
| test_rows_after_cutoff_inside_a_blob_are_dropped_at_parse | Post-cutoff rows inside an allowed file are dropped at parse |
| test_store_and_path_guards | Storage and path guards refuse post-cutoff data and forbidden paths |
| test_real_v2_repository_holds_no_commit_after_cutoff | The real data repository contains no commit after the cutoff |

### Engine (`test_engine2`)

| Test | Checks |
|---|---|
| test_value_columns_across_vintage_formats | Every historical column format of the Indeed files is read to the same index |
| test_vpanel_month_complete_only_if_last_day_visible | A month counts as complete only when its last day is visible in that vintage |
| test_k3_limits_mean_reversion_and_magnitude | Candidate K3's two caps on mean reversion and size hold |
| test_conformal_quantile_is_finite_sample_corrected | Conformal quantiles use the finite-sample correction |
| test_relative_points_subtract_country_market | Relative outlooks equal the unit forecast minus the country-market forecast |
| test_intervals_use_only_truths_visible_in_the_origin_vintage | Interval calibration uses only outcomes visible in the origin's vintage |
| test_selection_and_pass_rules | The pre-registered selection and pass rules are implemented as written |
| test_heldout_scoring_refuses_a_second_look | The held-out scorer refuses to run twice |

### Titles and delivery (`test_titles_predict`)

| Test | Checks |
|---|---|
| test_testset_hash_matches_the_plan | The title test set still matches the hash recorded in the plan |
| test_gender_tags_and_core_titles | Gender tags ("(m/w/d)", "(H/F)"), accents and seniority words are normalised |
| test_known_jobs1_errors_are_fixed | Title errors found in v1 resolve correctly |
| test_map_has_no_conflicting_duplicates_and_falls_back | The curated map has no conflicting entries; unknown titles fall back to the ESCO-label lookup |
| test_predict_v2_contract | Contract test of the v2 answer object |

## v3 (30)

### Time lock, AI tracker (`test_time_lock_v3`)

| Test | Checks |
|---|---|
| test_ai_vintages_drop_2026_commits | 2026 commits of the AI tracker are excluded |
| test_renamed_files_and_day_first_dates_and_2026_row_dropped | Older AI-tracker file names are found, day-first dates are read correctly, 2026 rows are dropped |
| test_2026_commit_tree_and_blob_never_materialised | Neither the directory listing nor any file of a 2026 commit reaches disk |
| test_why_git_show_is_avoided_it_fetches_the_2026_tip_tree | Documents the mechanism behind the disclosed incident: the avoided git command would fetch the 2026 listing; the command used does not |
| test_reading_excluded_commits_is_refused_before_git_access | Reading an excluded commit fails before git is called |
| test_normalise_dates | Day/month order is decided from the data; undecidable dates are refused |
| test_store_guard_refuses_2026_rows | Nothing with 2026 rows can be stored |
| test_real_ai_clone_allowed_vintages_end_before_2026 | The real AI-tracker vintages used all end before 2026 |
| test_stored_radar_holds_nothing_after_its_origin | Each stored radar row contains no data dated after its origin |

### Radar (`test_radar3`)

| Test | Checks |
|---|---|
| test_marble_consistent_rise_and_noise | A steady synthetic rise is labelled "consistent rise"; noise is labelled "no consistent tendency" |
| test_lead_detected_across_countries_only | A planted lead is found only from other-country units |
| test_flow_and_ai_share | New-postings flow and AI-share fields equal hand-computed values on synthetic data |

### Prediction layer (`test_prediction_layer3`)

| Test | Checks |
|---|---|
| test_plan_hash_matches | PLAN_JOBS3.md still matches its recorded hash |
| test_p1_inputs_are_radar_fields_and_p2_uses_radar_only | Both candidates use radar fields only |
| test_p2_rule | P2 equals its written formula |
| test_scoring_refuses_2025 | The scorer refuses to score 2025 origins |

### Intervals (`test_aci3`)

| Test | Checks |
|---|---|
| test_aci_q_edges | Quantile edge cases (level 0, level above 1, median) |
| test_aci_widens_when_errors_drift_up | Adaptive intervals widen when errors grow |
| test_aci_has_no_look_ahead | Interval updates use only outcomes realised by the origin |

### Delivery (`test_predict_v3`)

| Test | Checks |
|---|---|
| test_contract_data_scientist_de | Contract test of the full answer for "data scientist", DE |
| test_earlier_as_of_serves_radar_only_and_2026_refused | An earlier as-of date serves the radar of that time with no prediction; a 2026 date is refused; an uncovered country returns not_offered |

### Freeze and exam gate (`test_freeze3`, `test_founder_gate_v3`)

| Test | Checks |
|---|---|
| test_every_frozen_hash_verifies | All 49 hashes in the freeze record match the files |
| test_real_runner_refuses_without_founder_flag | The real exam runner refuses without the founder flag |
| test_refuses_without_flag | Refusal without the flag (synthetic setup) |
| test_refuses_without_env_or_wrong_value | Refusal without, or with a wrong, founder environment variable |
| test_refuses_on_hash_mismatch_and_logs_without_fetching | Any hash mismatch stops the run before download, and is logged |
| test_refuses_too_early_without_spending_the_shot | Before June 2026 is complete in the data, the runner refuses and the one shot is not used |
| test_synthetic_run_then_one_shot_refusal | A synthetic exam runs once; a second run is refused |
| test_log_chain_detects_tampering | Tampering with the hash-chained log is detected |
| test_program_never_refits | The runner contains no engine import and no model fitting |

## v4 (17)

### Output contract (`test_contract4`)

| Test | Checks |
|---|---|
| test_contract_data_scientist_de | Contract of the full answer for "data scientist", DE: schema 4.0, current as-of, sector, mapping text, outlook statement, h3 and h6 ranges, attribution |
| test_reference_example_matches_engine | The shipped reference example equals a fresh engine answer |
| test_demo_batch_all_ok_and_labels_well_formed | 600/600 demo answers are ok; every label reads "expected to stay within ±X%" and every uncertainty is wide or narrow |
| test_other_statuses_and_earlier_as_of | Uncovered countries return not_offered; an earlier as-of serves the radar of that time and no range |

### Honest range (`test_honest_range4`)

| Test | Checks |
|---|---|
| test_no_model_centre_and_no_direction_words | No prediction block, no median or point forecast, no rising / falling / steady wording in any outlook |
| test_centre_is_no_change_and_band_symmetric_in_log | Every 50% and 90% range contains 0, the 90% range contains the 50% range, ranges are symmetric in log terms, and X in the label is the larger side of the 90% range |
| test_band_method_is_the_best_calibrated_in_the_exam | The band method is the one whose exam coverage was closest to nominal, and the pipeline reproduces the exam's bands exactly up to 2025-12 |
| test_choose_band_method_on_synthetic_result | The selection rule picks the best-calibrated band on a synthetic result |
| test_uncertainty_word_follows_the_stated_rule | "wide" / "narrow" follow the median rule for every unit and horizon |

### Renames and series breaks (`test_series4`)

| Test | Checks |
|---|---|
| test_rename_map_july_2025 | The three 2025-07-29 renames (identical numbers) and the 2025-08-07 rename are recorded; nothing is spliced; no flagged unit uses a retired name |
| test_no_retired_name_served_and_rename_flag_carried | No retired sector name is served; renamed units carry the flag with the previous name and date |
| test_break_detector_synthetic | A synthetic 30% step is found within 4 days of its date; a large but gradual trend is not |
| test_gb_nursing_fixed | GB Nursing: level withheld, series restarted on 2025-04-14, change since restart reported, break flag shown |
| test_extremes_check_written | The ten most extreme readings were each checked and given a finding |

### No leaks (`test_no_leaks4`)

| Test | Checks |
|---|---|
| test_no_internal_names_paths_or_emails | No string in any output (batch, examples, market summary) contains a source-file name, a local path or an email address |
| test_engine_strings_clean | The same for a fresh answer |
| test_write_guard | The engine refuses to write outside its own folder or into any exam folder |
