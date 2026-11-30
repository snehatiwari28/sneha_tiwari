# Ridgeline Checker Automated Validation Report

> Generated dynamically from live `unittest` execution results.

## 1. Execution Summary

| Metric | Value |
|---|---|
| Overall Status | **PASS** |
| Total Tests Run | 28 |
| Passed | 28 |
| Failed | 0 |
| Errors | 0 |
| Skipped | 0 |
| Total Duration | 19.348 s |

## 2. Per-Phase Test Outcomes

| Suite Class | Test Name | Status | Duration (s) |
|---|---|---|---:|
| `TestPhase31Ingestion` | `test_load_all_eight_workspace_stations_and_row_counts` | **PASS** | 1.084 |
| `TestPhase31Ingestion` | `test_malformed_timestamps_and_types_not_discarded` | **PASS** | 0.026 |
| `TestPhase31Ingestion` | `test_missing_and_unexpected_columns` | **PASS** | 0.006 |
| `TestPhase31Ingestion` | `test_missing_input_file_handling` | **PASS** | 0.007 |
| `TestPhase31Ingestion` | `test_missing_values_are_reported_and_preserved` | **PASS** | 0.007 |
| `TestPhase31Ingestion` | `test_workspace_source_files_unchanged_and_cli_runs_cleanly` | **PASS** | 2.911 |
| `TestPhase32GpsAndTimestamps` | `test_clock_shift_rejected_without_corroborating_evidence` | **PASS** | 0.033 |
| `TestPhase32GpsAndTimestamps` | `test_nmea_malformed_sentences_and_independent_rmc_gga` | **PASS** | 0.006 |
| `TestPhase32GpsAndTimestamps` | `test_nmea_valid_and_invalid_checksums` | **PASS** | 0.000 |
| `TestPhase32GpsAndTimestamps` | `test_s06_raw_vs_aligned_missing_grid_and_overlap_retention` | **PASS** | 1.040 |
| `TestPhase32GpsAndTimestamps` | `test_synthetic_missing_duplicates_backward_jumps_and_large_gaps` | **PASS** | 0.008 |
| `TestPhase32GpsAndTimestamps` | `test_workspace_phase1_gps_and_timestamp_verification` | **PASS** | 1.128 |
| `TestPhase33Sensors` | `test_flatline_exact_threshold_boundaries` | **PASS** | 0.001 |
| `TestPhase33Sensors` | `test_jumps_endpoint_attribution_and_no_wind_jump_flags` | **PASS** | 0.000 |
| `TestPhase33Sensors` | `test_overlapping_flags_deduplicated_without_double_counting` | **PASS** | 0.000 |
| `TestPhase33Sensors` | `test_physical_bounds_all_channels_and_rain_candidate` | **PASS** | 0.000 |
| `TestPhase33Sensors` | `test_solar_missing_location_vs_nighttime_ghi_and_missing_values` | **PASS** | 0.000 |
| `TestPhase33Sensors` | `test_workspace_known_anomalies_and_false_positive_protection` | **PASS** | 1.858 |
| `TestPhase34SpatialAndMaintenance` | `test_low_elevation_pressure_offsets_and_s01_hypsometric_protection` | **PASS** | 0.165 |
| `TestPhase34SpatialAndMaintenance` | `test_maintenance_correlation_unmatched_and_deduplication` | **PASS** | 0.001 |
| `TestPhase34SpatialAndMaintenance` | `test_rain_clog_flush_separation_and_uncorroborated_protection` | **PASS** | 0.087 |
| `TestPhase34SpatialAndMaintenance` | `test_s04_heating_bias_thresholds_and_night_low_sun_preservation` | **PASS** | 0.248 |
| `TestPhase34SpatialAndMaintenance` | `test_wind_ratio_shifts_insufficient_peers_and_storm_protection` | **PASS** | 0.041 |
| `TestPhase34SpatialAndMaintenance` | `test_workspace_phase34_spatial_and_maintenance_verification` | **PASS** | 2.475 |
| `TestPhase35Outputs` | `test_full_phase35_pipeline_outputs_tc01_through_tc22_and_determinism` | **PASS** | 7.363 |
| `TestPhase35Outputs` | `test_live_validation_report_reflects_real_failures_and_passes` | **PASS** | 0.031 |
| `TestPhase35Outputs` | `test_tc18_to_tc21_synthetic_edge_cases_and_summary_preservation` | **PASS** | 0.012 |
| `TestPhase35Outputs` | `test_unseen_dataset_dynamic_stations_dates_and_cli_e2e` | **PASS** | 0.805 |
