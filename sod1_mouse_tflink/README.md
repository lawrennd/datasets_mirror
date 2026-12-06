# sod1_mouse_tflink

Binary TF→gene connectivity for Affymetrix Mouse430_2 probes in `sod1_mouse`,
built from [TFLink](https://tflink.net/) *Mus musculus* interactions
(`Small-scale.evidence == Yes`), mapped via GEO GPL1261 gene symbols.

- `sod1_tflink_connectivity.csv.gz` — full probe × TF (0/1), index = Affy probe IDs
- `sod1_tflink_connectivity_nonzero.csv.gz` — rows with ≥1 binding only
- `tf_panel.csv` — TF columns and target counts
- `gpl1261_probe_symbol.csv` — probe → gene symbol used for mapping

Not the unpublished Sura connectivity matrix; a public prior for the dual-coregion TFA notebook.
