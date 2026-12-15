# Barenco et al. (2006) p53 targets — MAS5 five-gene extract

Source: ArrayExpress [E-MEXP-549](https://www.ebi.ac.uk/biostudies/arrayexpress/studies/E-MEXP-549)
processed matrix `E-MEXP-549-processed-data-1343524563.txt` (MAS5 CHPSignal).

| File | Content |
|------|---------|
| `barenco_p53_mas5.csv` | Long form: probe, gene, replicate, time, raw/scaled signal, scaled variance |
| `Y.csv` / `Yvar.csv` | 21×5 matrices (rep1×7, rep2×7, rep3×7); genes = DDB2, BIK, TNFRSF10b, p21, SESN1 |
| `Y_rep{1,2,3}.csv` | 7×5 per replicate |
| `genes.csv`, `times.csv`, `scale.csv` | Metadata; scale is per-gene `sqrt(var)` as in gpsim `gpsimLoadBarencoMASData` |

**Variance.** ArrayExpress CHP dump has no per-probe SE matching gpsim's `barencoMAS5.mat`. `signal_var_scaled` is the sample variance across the three replicates at the same time (broadcast), then divided by `scale^2`. Prefer gpsim PUMA variances if those tables are recovered later.

**Not included.** PUMA/mmgMOS `barencoPUMAData` (used by `demBarenco1`) — never committed to public gpsim.

Citation: Barenco et al., Genome Biology 7:R25 (2006), CC BY 2.0.
