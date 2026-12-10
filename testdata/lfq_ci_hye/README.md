# Label-free HYE CI slices (quantms `test_lfq`)

Twelve mzML slices from the ProteoBench Module 2 runs (Q Exactive HF-X, DDA, HCD) of PRIDE PXD028735 (Van Puyvelde et al., Sci Data 2022, doi:10.1038/s41597-022-01216-6), plus the ProteoBench human/yeast/E. coli FASTA (`ProteoBenchFASTA_MixedSpecies_HYE.fasta`, targets only).

| Condition | Human | Yeast | E. coli |
|---|---|---|---|
| A (`Condition_A_Sample_Alpha_01..03`) | 65% | 30% | 5% |
| B (`Condition_B_Sample_Alpha_01..03`) | 65% | 15% | 20% |

Expected log2 A/B: human 0, yeast +1, E. coli -2.

## Pseudo-fractions

Each of the six runs gives two adjacent 2-minute windows from the middle of the gradient. quantms treats them as two fractions of one sample:

| Fraction | Requested window | File suffix |
|---|---|---|
| 1 | 4000-4120 s | `_rt4000-4120s.mzML` |
| 2 | 4120-4240 s | `_rt4120-4240s.mzML` |

Each slice has about 230 MS1 and 2300 MS2 spectra. They were cut with OpenMS from `ghcr.io/bigbio/openms-tools-thirdparty:2026.12.03` (develop nightly of 2026-12-03):

```
FileFilter -in <run>.mzML -out <run>_rt4000-4120s.mzML -rt 4000:4120 \
    -rt_block_mode extend_to_preserve_full_cycle -peak_options:remove_chromatograms
FileFilter -in <run>.mzML -out <run>_rt4120-4240s.mzML -rt 4120:4240 \
    -rt_block_mode extend_to_preserve_full_cycle -peak_options:remove_chromatograms
```

The windows are the requested ones, not exact bounds. `extend_to_preserve_full_cycle` keeps whole MS1/MS2 cycles, so a slice can start or end up to about 0.5 s outside its window (for example 3999.95-4120.41 s), and the scans at the boundary between the two windows can appear in both fractions of a run.

Source mzML and FASTA: https://archive.openms.de/openms/benchmarks/pride-benchmarks/lfq/QExactiveHF/ProteoBench_Module_2/

The quantms sample sheet is `tests/fixtures/sdrf/PXD028735_HYE_2fractions.sdrf.tsv` in bigbio/quantms.
