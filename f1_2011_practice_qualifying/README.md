# f1_2011_practice_qualifying

Full per-lap numeric tables for 2011 Formula 1 practice and qualifying,
curated for research and teaching demos of practice→qualifying prediction.

## Contents

Per grand prix directory (UTF-8 CSV):

- `FP1_laps.csv`, `FP2_laps.csv`, `FP3_laps.csv`, `Q_laps.csv` — **every**
  recorded lap for every driver in that session (including pit laps and
  incomplete times).

Columns include driver identity, team, lap index, `lap_time_s`, sector times,
sector speeds, time-of-day, and `pit_stop`. Qualifying rows also carry
`q_segment` (`Q1`/`Q2`/`Q3` when windows are known) and `q_window_source`.

Empty `lap_time_s` means no flying-lap time was recorded for that row (common
for the first out-lap marker). Downstream loaders can filter with
`pit_stop == 0` and a finite `lap_time_s` to recover fastest-lap summaries.

## Provenance

- Derived from 2011 Formula 1 weekend timing used in University of Sheffield
  research on qualifying cut-off prediction.
- This pack redistributes curated numeric summaries for research and teaching.
- Not an official FIA or Formula 1 product.

## Qualifying windows

Where historical session clocks are known for a race,
`q_window_source=sessionTimes.m`. For later 2011 rounds without those clocks,
windows are inferred from multi-minute gaps in flying-lap timestamps
(`inferred_gaps`). See `manifest.json`.

## Generation

Offline curation script (not shipped in pods):
`notebook/scripts/curate_f1_2011_practice_qualifying.py`.
