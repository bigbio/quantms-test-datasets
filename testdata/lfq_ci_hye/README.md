# Label-free HYE CI slices (quantms `test_lfq`)

Six mzML slices from the ProteoBench Module 2 runs (Q Exactive HF-X, DDA, HCD) of PRIDE PXD028735 (Van Puyvelde et al., Sci Data 2022, doi:10.1038/s41597-022-01216-6), plus the ProteoBench human/yeast/E. coli FASTA (`ProteoBenchFASTA_MixedSpecies_HYE.fasta`, targets only).

| Condition | Human | Yeast | E. coli |
|---|---|---|---|
| A (`Condition_A_Sample_Alpha_01..03`) | 65% | 30% | 5% |
| B (`Condition_B_Sample_Alpha_01..03`) | 65% | 15% | 20% |

Expected log2 A/B: human 0, yeast +1, E. coli -2.

Each slice is the same 2-minute window (4000-4120 s, mid-gradient) of one run, about 230 MS1 and 2300 MS2 spectra, cut with OpenMS from `ghcr.io/bigbio/openms-tools-thirdparty:2026.12.03` (develop nightly of 2026-12-03):

```
FileFilter -in <run>.mzML -out <run>_rt4000-4120s.mzML -rt 4000:4120 \
    -rt_block_mode extend_to_preserve_full_cycle -peak_options:remove_chromatograms
```

Source mzML and FASTA: https://archive.openms.de/openms/benchmarks/pride-benchmarks/lfq/QExactiveHF/ProteoBench_Module_2/

The quantms sample sheet is `tests/fixtures/sdrf/PXD028735_HYE_rt4000-4120s.sdrf.tsv` in bigbio/quantms.
