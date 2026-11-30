# Ridgeline Weather Data Quality Report

## 1. Executive Summary

- **Stations Checked:** 8 (`S01`, `S02`, `S03`, `S04`, `S05`, `S06`, `S07`, `S08`)
- **Raw Observations Ingested:** 48,314 (`0` parse errors)
- **Total Consolidated Flags:** 522 (`CRITICAL`: 71, `WARNING`: 51, `INFO`: 400)
- **Impact Breakdown:** `CHANNEL_INVALID`: 47, `STRUCTURAL_CORRECTION`: 25, `METADATA_ONLY`: 1, `INFORMATIONAL`: 449
- **Conservative Policy:** Original input files remain untouched. Only verified structural/metadata fixes (corroborated UTC clock shifts, exact duplicate row removal, and GPS coordinate metadata updates) are normalized into `corrected_data/`. Uncertain sensor calibration drifts/offsets remain raw and unadjusted.

## 2. Per-Station Quality Scorecard

| Station | Raw Rows | Normalized Rows | Completeness | Temp Valid | RH Valid | Pressure Valid | Wind Valid | Rain Valid | GHI Valid | Crit (`CHANNEL_INVALID`) | Struct/Meta | Warnings |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `S01` | 6,048 | 6,048 | 100.00% | 6,048 | 6,048 | 6,048 | 6,048 | 6,048 | 6,048 | 0 | 0 | 7 |
| `S02` | 6,048 | 6,048 | 100.00% | 6,048 | 6,048 | 2,984 | 6,048 | 6,048 | 6,048 | 2 | 0 | 5 |
| `S03` | 6,048 | 6,048 | 100.00% | 5,563 | 6,048 | 6,048 | 6,048 | 6,048 | 6,048 | 10 | 0 | 7 |
| `S04` | 6,048 | 6,048 | 100.00% | 5,768 | 6,048 | 6,048 | 6,048 | 5,372 | 6,048 | 3 | 0 | 7 |
| `S05` | 6,048 | 6,048 | 100.00% | 6,048 | 5,543 | 6,048 | 6,048 | 6,048 | 6,048 | 31 | 1 | 4 |
| `S06` | 6,048 | 6,048 | 100.00% | 6,048 | 6,048 | 6,048 | 6,048 | 6,048 | 6,048 | 0 | 22 | 5 |
| `S07` | 6,048 | 6,048 | 100.00% | 6,048 | 6,048 | 6,048 | 3,711 | 6,048 | 6,048 | 1 | 0 | 9 |
| `S08` | 5,978 | 5,834 | 96.46% | 5,834 | 5,834 | 5,834 | 5,834 | 5,834 | 5,834 | 0 | 3 | 7 |

## 3. Flag Distribution by Code

| Flag Code | Count |
|---|---:|
| `CLOCK_OFFSET_CONFIRMED` | 1 |
| `CLOCK_SHIFT_RECOVERABLE` | 1 |
| `DUPLICATE_ROW_EXACT` | 1 |
| `DUPLICATE_TIMESTAMP_CONFLICT` | 1 |
| `GHI_NIGHTTIME_POSITIVE` | 19 |
| `GHI_TWILIGHT_POSITIVE` | 191 |
| `GPS_BAD_CHECKSUM` | 55 |
| `GPS_RMC_VOID_FIX` | 154 |
| `META_COORD_MISMATCH` | 1 |
| `MISSING_TIMESTAMP_GAP` | 1 |
| `PRESSURE_CALIBRATION_BIAS` | 1 |
| `PRESSURE_STEP_JUMP` | 1 |
| `RAIN_CLOG_SUSPECTED` | 1 |
| `RAIN_EXTREME_CANDIDATE` | 1 |
| `RAIN_FLUSH_ARTIFACT` | 1 |
| `RH_ABRUPT_JUMP` | 1 |
| `RH_OUT_OF_RANGE` | 29 |
| `RH_SATURATED_STUCK` | 1 |
| `SENSOR_FLATLINE` | 1 |
| `SENSOR_PLATEAU_SHORT` | 44 |
| `TEMP_OUT_OF_RANGE` | 4 |
| `TEMP_SOLAR_HEATING_BIAS` | 4 |
| `TEMP_SPIKE_JUMP` | 5 |
| `TIMESTAMP_BACKWARD_JUMP` | 1 |
| `WIND_SCALING_SHIFT` | 2 |

## 4. Maintenance Log Correlations (Supporting Context Only)

> Temporal correlation (`±24h` of anomaly start/end or active window) provides supporting context and never implies causation by itself. Unmatched anomalies remain valid flags.

| Station | Date | Correlated Anomaly Codes | Channels | Maintenance Note |
|---|---|---|---|---|
| `S03` | 2025-03-06 | `TEMP_OUT_OF_RANGE`, `TEMP_SPIKE_JUMP` | `temp_c` | Routine check. Nothing to report. Spider webs on the radiation shield, brushed off. |
| `S05` | 2025-03-10 | `RH_OUT_OF_RANGE`, `RH_SATURATED_STUCK`, `RH_ABRUPT_JUMP` | `rh_pct` | Kids asked why the humidity says 100 all week when it's sunny. Told them I'd ask someone. |
| `S08` | 2025-03-17 | `MISSING_TIMESTAMP_GAP` | `timestamp_utc` | Data stopped showing up on the website since yesterday morning. Topped up the SIM data plan, came back in the evening. |
| `S02` | 2025-03-21 | `PRESSURE_STEP_JUMP`, `PRESSURE_CALIBRATION_BIAS` | `pressure_hpa` | Pressure reading looked "a bit off" to the science teacher. Swapped the pressure board with the spare from the cupboard (around 11 am). Didnt calibrate, didnt have the kit. |
| `S06` | 2025-03-24 | `CLOCK_SHIFT_RECOVERABLE`, `DUPLICATE_TIMESTAMP_CONFLICT`, `GHI_NIGHTTIME_POSITIVE` | `timestamp_utc`, `ghi_wm2` | Battery was flat after the cloudy week. Swapped battery, logger rebooted and the clock showed the right time on the screen so I left it. |
| `S07` | 2025-03-26 | `WIND_SCALING_SHIFT` | `wind_kmh` | Old anemometer cups cracked. Fitted the new anemometer from the spares box (different brand, plugs into the same port). Spinning fine. |
| `S04` | 2025-04-02 | `RAIN_EXTREME_CANDIDATE`, `RAIN_FLUSH_ARTIFACT`, `RAIN_CLOG_SUSPECTED` | `rain_mm` | Rain gauge funnel was full of leaves and a bit of a bird nest. Cleaned it out around 10. |
| `S08` | 2025-04-05 | `TIMESTAMP_BACKWARD_JUMP`, `DUPLICATE_ROW_EXACT` | `timestamp_utc` | Website showed the same day twice? Ignored, probably the website. |
| `S03` | 2025-04-09 | `TEMP_OUT_OF_RANGE`, `TEMP_SPIKE_JUMP` | `temp_c` | Routine check. All good. |

### Benign / Unlinked Maintenance Notes

- **`S01` (2025-03-02):** Hiked up after the snow. Cleared snow off the solar panel, everything blinking normally.
- **`S04` (2025-03-15):** Garden committee repainted the fence and the post the shield is on. Looks great, nice and white.
- **`S01` (2025-03-31):** Snowed in, could not get up. Data still coming in.

### Unmatched Anomalies (`maintenance_ref == NONE`): 271 flags

- Unlogged anomalies preserved independently of maintenance logs: `S01` (SENSOR_PLATEAU_SHORT, GHI_TWILIGHT_POSITIVE); `S02` (SENSOR_PLATEAU_SHORT, GHI_TWILIGHT_POSITIVE); `S03` (TEMP_OUT_OF_RANGE, SENSOR_FLATLINE, SENSOR_PLATEAU_SHORT, TEMP_SPIKE_JUMP, GHI_TWILIGHT_POSITIVE); `S04` (SENSOR_PLATEAU_SHORT, GHI_TWILIGHT_POSITIVE, TEMP_SOLAR_HEATING_BIAS); `S05` (RH_OUT_OF_RANGE, SENSOR_PLATEAU_SHORT, GHI_TWILIGHT_POSITIVE, TEMP_SOLAR_HEATING_BIAS); `S06` (SENSOR_PLATEAU_SHORT, GHI_NIGHTTIME_POSITIVE, GHI_TWILIGHT_POSITIVE); `S07` (SENSOR_PLATEAU_SHORT, GHI_TWILIGHT_POSITIVE, WIND_SCALING_SHIFT, TEMP_SOLAR_HEATING_BIAS); `S08` (SENSOR_PLATEAU_SHORT, GHI_TWILIGHT_POSITIVE).

## 5. Conservative Corrections Applied vs. Unadjusted Biases

### Applied Normalizations (`corrected_data/`)
- **`S06` (`STRUCTURAL_CORRECTION`):** Shifted `2,639` post-reboot rows (`idx 3409..6047`) by `+6h` to true UTC (`6,048` unique chronological rows); `flags.csv` retains raw file row indices and raw timestamps as audit trail.
- **`S08` (`STRUCTURAL_CORRECTION`):** Removed `144` exact duplicate row(s), leaving `5,834` unique rows. Preserved `214` missing UTC interval(s) without interpolation.
- **`S05` (`METADATA_ONLY`):** Updated `stations_corrected.csv` coordinates from `39.57, -104.8957` to GPS-verified `39.75395, -104.89569` (`coord_status=GPS_CORRECTED`); retained `6,048` weather measurements.

### Deliberately Unadjusted Biases (Raw Values Preserved)
- **`S02` `pressure_hpa`:** Flagged via `PRESSURE_CALIBRATION_BIAS`, `PRESSURE_STEP_JUMP` (`CRITICAL`, `CHANNEL_INVALID`) and excluded from `climate_summary.csv`; `2,984` retained in `climate_summary.csv` without altering raw values in `corrected_data/S02.csv`.
- **`S03` `temp_c`:** Flagged via `TEMP_OUT_OF_RANGE`, `TEMP_SPIKE_JUMP`, `SENSOR_FLATLINE` (`CRITICAL`, `CHANNEL_INVALID`) and excluded from `climate_summary.csv`; `5,563` retained in `climate_summary.csv` without altering raw values in `corrected_data/S03.csv`.
- **`S04` `rain_mm`:** Flagged via `RAIN_CLOG_SUSPECTED`, `RAIN_FLUSH_ARTIFACT` (`CRITICAL`, `CHANNEL_INVALID`) and excluded from `climate_summary.csv`; `5,372` retained in `climate_summary.csv` without altering raw values in `corrected_data/S04.csv`.
- **`S04` `temp_c`:** Flagged via `TEMP_SOLAR_HEATING_BIAS` (`CRITICAL`, `CHANNEL_INVALID`) and excluded from `climate_summary.csv`; `5,768` retained in `climate_summary.csv` without altering raw values in `corrected_data/S04.csv`.
- **`S05` `rh_pct`:** Flagged via `RH_SATURATED_STUCK`, `RH_OUT_OF_RANGE`, `RH_ABRUPT_JUMP` (`CRITICAL`, `CHANNEL_INVALID`) and excluded from `climate_summary.csv`; `5,543` retained in `climate_summary.csv` without altering raw values in `corrected_data/S05.csv`.
- **`S07` `wind_kmh`:** Flagged via `WIND_SCALING_SHIFT` (`CRITICAL`, `CHANNEL_INVALID`) and excluded from `climate_summary.csv`; `3,711` retained in `climate_summary.csv` without altering raw values in `corrected_data/S07.csv`.
- **Civil Twilight GHI:** Normal dawn/dusk diffuse irradiance (`249` rows across `8` station(s)) flagged `INFO` (`GHI_TWILIGHT_POSITIVE`, `INCLUDED_IN_SUMMARY`) and retained in `climate_summary.csv`.
