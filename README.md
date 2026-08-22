# Molecular dynamics and endpoint binding-energy data for LUT and NAGP-labelled protein–ligand systems

This repository accompanies a computational study of six protein–ligand complexes labelled **LUT1–LUT3** and **NAGP1–NAGP3**. Each system was simulated for **200 ns**, and the repository provides the derived molecular-dynamics observables, endpoint-energy results, structures, tables, figure source data and publication-ready figures used for interpretation.

The files have been checked for internal consistency, and the public repository reflects the corrected analysis used for manuscript preparation. The production molecular-dynamics trajectories themselves were not rerun during this revision.

## Study overview

The repository contains results for:

- three LUT-labelled systems, corresponding to three starting poses of the same simulated LUT molecular graph;
- three NAGP-labelled systems, corresponding to three starting poses of the same simulated NAGP-labelled molecular graph;
- protein structural dynamics;
- ligand displacement and conformational behavior;
- solvent-accessible surface area;
- protein–ligand hydrogen bonds;
- MM/GBSA and MM/PBSA endpoint-energy estimates;
- per-residue endpoint-energy decomposition.

## How to read the ligand RMSD data

Two ligand RMSD quantities are provided because they answer different questions.

**Ligand pose RMSD** is calculated after least-squares fitting of the protein Backbone. It therefore reflects ligand displacement relative to the protein and is the appropriate series when discussing pose stability.

**Ligand self-fitted conformational RMSD** is calculated after fitting the ligand to itself. It reflects internal/conformational change and must not be interpreted as evidence that the ligand remained in its original protein-relative pose.

## Other important interpretation notes

- **Bound-context SASA:** the corrected surface calculation uses the combined Protein+UNL surface and reports protein and ligand contributions. Ligand SASA in this context is not automatically equivalent to buried surface area.
- **Hydrogen bonds:** Protein–UNL hydrogen bonds use a donor–acceptor cutoff of 0.35 nm and an H–D–A angular cutoff of 30°.
- **Endpoint energies:** MM/GBSA and MM/PBSA are reported as separate implicit-solvent models. The GB calculation uses `igb=2`, corresponding to **OBC1**. No entropy term is included.
- **Model dependence:** GB and PB results differ substantially for some systems. They should not be collapsed into a single universal affinity ranking.
- **Per-residue decomposition:** these values are endpoint-energy contributions and should not be described as experimental residue affinities.
- **Statistics:** each system is represented by one 200-ns production trajectory. Means and standard deviations describe within-trajectory variation; trajectory frames are not independent simulation replicates.
- **NAGP identity:** NAGP1–NAGP3 are retained as system labels. The simulated labelled structure has formula **C26H40O8** and molecular weight **480.598 Da**. A definitive chemical name is not assigned here without source-level confirmation.
- **Protein-only data:** protein-only observables were extracted from the protein coordinates of the complex trajectories. They are not independent apo-protein simulations.
- A nonstandard legacy pseudo-SIE calculation is **not included** in the current results.

## Repository contents

```text
data/
  protein-only/       Protein RMSD, RMSF, radius of gyration and SASA
  interactions/       Ligand pose RMSD, conformational RMSD, bound-context SASA and H-bonds
  endpoint-energies/  MM/GBSA/MM/PBSA aggregate, per-frame and decomposition outputs
  summaries/          Compact descriptive summaries

structures/           Initial, prepared and final coordinate files
tables/               Publication tables and descriptive statistics
figure-data/          CSV source data for the figures
figures/              Figures in PDF, SVG and 600-dpi TIFF
docs/                 Results summary, captions, statistical notes and reviewer guide
provenance/           Software versions, trajectory inventory and input documentation
```

For a fast orientation, see **[Guide for collaborators and reviewers](docs/REVIEWER_GUIDE.md)**.  
The complete figure list is in **[FIGURES.md](FIGURES.md)** and the table list in **[TABLES.md](TABLES.md)**.

## Figures

Twelve figure sets are provided. Each is available in vector PDF, editable SVG and 600-dpi TIFF, with the corresponding CSV source data in `figure-data/`.

## Full trajectories

Full trajectory binaries are intentionally not stored in Git because of their size. The repository contains the compact derived data required to inspect the reported results, and `provenance/trajectory_inventory.tsv` records the trajectory-file inventory.

## Reproducibility and provenance

See `docs/PROVENANCE.md` and `docs/DATA_DICTIONARY.md` for file-level interpretation and provenance information. `provenance/equilibration_input_provenance.tsv` documents the retained evidence for equilibration inputs.

Checksums for the larger local reproducibility and results packages used to assemble this repository are listed in `provenance/SOURCE_CHECKSUMS.txt`.

## Citation

Citation metadata is provided in `CITATION.cff`. A DOI has **not** yet been assigned to this repository dataset; when an archival data record becomes available, the citation metadata can be updated accordingly.

## License

The existing MIT `LICENSE` applies to code. The status of scientific data and figure licensing is described in `DATA_AND_FIGURE_LICENSE.md`; no additional data/figure license is assigned here before the archival deposit is defined.

## Maintainer

**Fábio Jorge de Nazaré Ferreira**  
Universidade Federal do Amazonas (UFAM), Brazil

## Acknowledgment

Computational resources were provided by the COARACI HPC cluster, Institute of Physics “Gleb Wataghin” (IFGW), Universidade Estadual de Campinas (UNICAMP), Brazil.
