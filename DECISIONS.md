# Engineering Decisions — Ridgeline Schools Weather Network

**Author:** Sneha Tiwari · **Artifacts:** `submission/flags.csv`, `submission/quality_report.md`, `submission/climate_summary.csv`, `submission/network_health_report.html`

## 1. Technician Visit Priority

**Visit first: `S04` (Foothills Community Garden, 1,763 m).**

**What to inspect:**
1. **Rain gauge funnel & tipping mechanism:** Confirm no debris or sticking remains after the `2025-04-02` cleaning (`FLG-0237` `RAIN_CLOG_SUSPECTED`: `673` zero-rain rows `03-29..04-02 16:00 UTC` while peers logged `27.6–44.6 mm`; `FLG-0242` `RAIN_FLUSH_ARTIFACT`: `33.4 mm` in 30 min at `28–32%` RH), and verify calibration.
2. **Radiation shield & site surroundings:** After the `2025-03-15` white fence/post repainting, daytime `temp_c` bias under `GHI > 300 W/m²` escalated from warning (`FLG-0238`: `+1.51..+2.21 °C` Mar 31–Apr 6) to critical (`FLG-0243`: `+3.18..+4.62 °C` Apr 7–11, `280` daytime rows excluded). Inspect louvers for paint/obstruction and fence glare heating.

**Why over the runner-up (`S03` Valley Library, or `S02`/`S07`):** `S04` degrades **two primary channels** (`rain_mm` and `temp_c`) with an unsolved, worsening temperature bias through dataset end (`+4.62 °C`). `S03` (`temp_c` spikes and `6.5 °C` flatline `FLG-0161` that recovered by `03-21`) affects one channel (`6` others clean), while `S02` (`FLG-0119` `+6.15 hPa` board offset) and `S07` (`FLG-0462` `0.254×` anemometer scaling) are single-channel constant hardware mismatches with known `03-21`/`03-26` causes.

## 2. Least-Certain Flag

**Selected:** `S05` — **`FLG-0268`** (`temp_c`, `WARNING:INFORMATIONAL:TEMP_SOLAR_HEATING_BIAS`, `2025-03-07 00:00..2025-03-09 23:50 UTC`, `432` rows, `action=INCLUDED_WITH_WARNING`).

- **Why problematic:** `S05`'s 5-day excess daytime shift (`day - night` residual vs low-elevation peers) rose `+1.52..+2.10 °C` above its W1–W2 baseline (`-1.1309 °C`), exceeding the `+1.5 °C` warning threshold and overlapping `S05`'s `rh_pct` failure (`FLG-0271`) during sunny weather.
- **Why possibly genuine:** In clean W1–W2, `S05` (Eastside Rec Centre, GPS-verified `39.75395°N, -104.89569°W`) already sits warmer than peers (`day=+1.2191 °C`, `night=+2.3500 °C`, `excess=-1.1309 °C`), suggesting an urban/recreation-center microclimate whose sunny diurnal swing naturally fluctuates. Unlike `S04`'s climbing `CRITICAL` drift, `S05` cleared after March 9 without maintenance, so rows were retained (`INCLUDED_WITH_WARNING`).
- **To confirm:** Inspect surface cover/shading (pavement proximity, building reflection) and shield condition at corrected GPS coordinates, plus longer wind-stratified clear-sky baselines.

## 3. Where AI Was Wrong

- **Mistake:** An earlier AI summary of `S05`'s `2025-03-07 12:00..03-11 00:00` RH fault confused **`505` stuck readings** (`99%–105%`) with **`451` readings strictly `> 100%`**.
- **Detection:** Auditing raw `workspace/data/S05.csv` (indices `936..1440`) and `RH_OUT_OF_RANGE` flags proved the `505`-row stuck run comprises `451` values `> 100%`, `51` at `100.0%`, and `3` at `99.0%` during `20.7 °C` sunny afternoons (peers `~8%`). Excluding only `451` rows would leave `54` saturated invalid observations in summaries.
- **Correction:** `checker/sensor_checks.py` emits `RH_OUT_OF_RANGE` for the `451` values `> 100%` separately from `RH_SATURATED_STUCK` (`FLG-0271`, all `505` rows `[99%, 105%]`), and exclusion masks union-deduplicate them to exclude exact **`505`** unique timestamps (`rh_valid_n = 5,543`).

## 4. Scaling to 500 Stations Next Year

- **Scaling architecture:** Replace $O(N^2)$ peer loops with elevation-banded $k$-d tree nearest clean neighbors, parallelize per-station ingestion/GPS/sensor checks across workers, and write Parquet/DuckDB tables instead of monolithic CSV scans.
- **Automate / simplify:** Schema/null checks, NMEA checksum and GPS drift alerts, GPS+GHI corroborated clock-shift alignment, single-sensor bounds/spikes/flatlines, daily health digests, CI validation, and structured volunteer forms (`station_id`, `utc_time`, `component`, `calibrated_yn`).
- **Human verification required:** Permanent numeric recalibration/rescaling (`S02` pressure, `S07` wind), ambiguous `WARNING` thresholds (`S05` urban vs heating `FLG-0268`, storm rain candidates), permanent metadata coordinate updates (`S05` `FLG-0244`), and field dispatches.

## 5. Solar Noon at `S04` on 20 March 2025

From `workspace/stations.csv`, `S04` longitude is **`-105.146°`** (`105.146° W`).

1. **Longitude offset (`4 min/deg` West = later UTC):** $105.146 \times 4 = 420.58\text{ min} = 7\text{h } 00\text{m } 35\text{s}$ -> Mean solar noon $= \mathbf{19:00:35\text{ UTC}}$ (`1140.58 min`).
2. **Equation of Time (`2025-03-20`, non-leap Day $N = 31 + 28 + 20 = 79$):** With $B = \frac{360^\circ}{364}(79 - 81) = -1.978^\circ$:
   $$\text{EoT} = 9.87\sin(2B) - 7.53\cos(B) - 1.5\sin(B) \approx -0.68 - 7.53 + 0.05 = \mathbf{-8.15\text{ min}}$$
   *(NOAA harmonic formula agrees at `-8.16 min`.)*
3. **Apparent solar noon:** $\text{Solar Noon} = 1140.58 - (-8.15) = 1148.73\text{ min} = \mathbf{19:08.7\text{ UTC}}\ (\approx \mathbf{19:09\text{ UTC}}$, or `1:09 PM MDT`), falling between the `19:00` and `19:10 UTC` 10-minute records.
