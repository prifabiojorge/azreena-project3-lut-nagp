# Data dictionary

This page describes the principal file types in the repository.

| Item | Meaning | Unit / interpretation |
|---|---|---|
| `rmsd_ca_*.xvg` | Protein Cα RMSD from the protein–ligand complex trajectory | nm |
| `rmsd_bb_*.xvg` | Protein backbone RMSD from the complex trajectory | nm |
| `rmsf_residue_*.xvg` | Per-residue protein RMSF | nm |
| `rg_*.xvg` | Protein radius of gyration | nm |
| `sasa_protein_*.xvg` | Protein SASA evaluated on protein atoms | nm²; derived from the complex trajectory, not from an apo simulation |
| `protein_bound_context_sasa_*.csv` | Protein contribution to the combined Protein+UNL solvent-accessible surface | nm² |
| `ligand_pose_rmsd_*.xvg` | Ligand RMSD after least-squares fitting of the protein Backbone | nm; measures ligand displacement relative to the protein |
| `ligand_conformational_self_fitted_rmsd_*.xvg` | Ligand self-fitted conformational RMSD | nm; describes internal/conformational change, not pose displacement |
| `bound_sasa_*.xvg` | Total Protein+UNL SASA plus protein and ligand contributions | nm² |
| `protein_ligand_hbond_count_*.xvg` | Protein–ligand hydrogen-bond time series | H-bond criterion: donor–acceptor ≤0.35 nm and H–D–A angle ≤30° |
| `*_FINAL.dat` | Aggregate MM/GBSA and MM/PBSA endpoint-energy results | kcal mol⁻¹ where reported by gmx_MMPBSA |
| `*_FRAME.csv` | Per-frame endpoint-energy output | gmx_MMPBSA output |
| `*_DECOMP.dat` | Aggregate per-residue endpoint-energy decomposition | gmx_MMPBSA output |
| `protein_only_summary.csv` | Summary of protein time-series metrics | descriptive statistics for 0–200 ns and 100–200 ns |
| `protein_rmsf_summary.csv` | Summary of protein RMSF profiles | descriptive statistics |
| `all_metrics_descriptive_statistics.csv` | Descriptive statistics for corrected interaction metrics | 0–200 ns and 100–200 ns |
| `last_100ns_summary.tsv` | Compact summary for the final 100 ns | descriptive only |
| `equilibration_input_provenance.tsv` | Documentation of retained equilibration input evidence | distinguishes original MDP files from cases documented by the corresponding TPR, log and submission script |
