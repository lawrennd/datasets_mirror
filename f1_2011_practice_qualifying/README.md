# f1_2011_practice_qualifying

Full per-lap numeric tables for 2011 Formula 1 practice and qualifying,
derived from weekend Sector Analysis timing used in the University of
Sheffield / Ferrari research collaboration on qualifying cut-off prediction.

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

- Source: 2011 Sector Analysis `.mat` tables (same family of files loaded by
  `getSectorAnalysis` in the historical MATLAB demos).
- Sheffield–Ferrari confidentiality agreement (July 2011): confidentiality
  obligations limited to five years from receipt of Information.
- Original timing sheets carried Formula One World Championship Ltd copyright
  notices; this pack redistributes curated numeric summaries for research and
  teaching.
- No Ferrari trademarks or branded PDFs/images are included.
- Not an official FIA or Formula 1 product.

## Qualifying windows

Where `darwinMatlab/sessionTimes.m` defines Q1/Q2/Q3 clocks for a race,
`q_window_source=sessionTimes.m`. For later 2011 rounds without those clocks,
windows are inferred from multi-minute gaps in flying-lap timestamps
(`inferred_gaps`). See `manifest.json`.

## Generation

Offline script (not shipped in pods):
`notebook/scripts/curate_f1_2011_practice_qualifying.py`.
