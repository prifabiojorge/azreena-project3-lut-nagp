# Provenance and reproducibility notes

The repository represents six 200-ns protein–ligand complex simulations: LUT1–LUT3 and NAGP1–NAGP3.

Before this public release, the production outputs and the analysis workflow were checked for consistency. The production trajectories did not require rerunning. The analysis review identified and corrected issues that affected scientific interpretation, including ligand pose RMSD, bound-context SASA, protein–ligand hydrogen bonds, endpoint-energy interpretation, per-residue decomposition parsing and molecular-identity metadata. A nonstandard legacy pseudo-SIE calculation was excluded.

The repository contains compact derived time series, endpoint-energy outputs, structures, tables, source data for figures and publication-ready figures. Full production trajectories are intentionally not stored in Git because of their size.

For some systems, the original equilibration MDP source files were not retained. In those cases, the corresponding compiled TPR, execution log and submission/generator script provide evidence of the effective run input and execution history. No reconstructed MDP is represented as an original file.

The `provenance/` directory contains software-version information, trajectory inventory, equilibration-input documentation and checksums for the larger local packages from which this repository was assembled.
