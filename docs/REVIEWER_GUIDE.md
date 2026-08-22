# Guide for collaborators and reviewers

This repository is organized so that the main scientific results can be inspected without knowing the internal development workflow.

## Start here

- `README.md` — study overview and interpretation notes.
- `tables/` — publication tables and descriptive statistics.
- `figures/` — publication figures in PDF, SVG and 600-dpi TIFF.
- `figure-data/` — CSV source data used to generate each figure.
- `docs/publication-results/RESULTS_SUMMARY.md` — concise numerical results.
- `docs/publication-results/FIGURE_CAPTIONS.md` — figure captions.
- `docs/publication-results/STATISTICAL_NOTES.md` — statistical scope.
- `docs/publication-results/INTERPRETATION_NOTES.md` — limitations and points that should not be overinterpreted.

## Key interpretation points

1. **Ligand pose RMSD** is measured after fitting the protein Backbone and is the appropriate series for ligand displacement relative to the protein.
2. **Ligand self-fitted RMSD** describes internal/conformational change and should not be used as evidence that a ligand remained in its original protein-relative pose.
3. **Bound-context SASA** is calculated using the combined Protein+UNL surface. Ligand SASA in this context is not automatically equivalent to buried surface area.
4. **Protein–ligand hydrogen bonds** use a donor–acceptor cutoff of 0.35 nm and an H–D–A angular cutoff of 30°.
5. **MM/GBSA and MM/PBSA are reported separately.** The GB calculation uses `igb=2` (OBC1). No entropy contribution is included.
6. Endpoint-energy values and per-residue decomposition should not be presented as experimental affinities.
7. Each system has one 200-ns production trajectory. Reported means and standard deviations describe within-trajectory variation; the frames are not independent simulation replicates.
8. NAGP1–NAGP3 are retained as system labels. The simulated labelled structure has formula C26H40O8 and molecular weight 480.598 Da; a definitive chemical name is not assigned here without source-level confirmation.
9. Protein-only observables were extracted from the protein coordinates of the complex trajectories; they are not independent apo-protein simulations.

## Reproducibility

The compact source data required to inspect the reported plots and tables are stored in this repository. Larger trajectory files are intentionally excluded from Git and are listed in `provenance/trajectory_inventory.tsv`.
