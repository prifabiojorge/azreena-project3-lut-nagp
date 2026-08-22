# Changelog

## v1.0.0 — 2026-08-22

First reader-facing publication-data release.

This release incorporates the corrected analysis used for manuscript preparation. The principal changes relative to the original development snapshot are:

- ligand pose RMSD is reported after protein-Backbone fitting;
- ligand self-fitted RMSD is explicitly described as a conformational/internal descriptor;
- solvent-accessible surface area is reported in the corrected Protein+UNL context;
- protein–ligand hydrogen-bond counting uses the corrected Protein-versus-UNL definition;
- `igb=2` is correctly identified as OBC1;
- MM/GBSA and MM/PBSA are interpreted separately rather than combined into a universal affinity ranking;
- the nonstandard legacy pseudo-SIE result is excluded;
- NAGP-labelled formula and molecular weight are corrected to C26H40O8 and 480.598 Da, while the system label is retained pending source-level chemical-name confirmation;
- tables, captions and documentation now state the descriptive statistical scope explicitly;
- repository organization and documentation were simplified for collaborators, reviewers and readers.

The production molecular-dynamics trajectories were not rerun as part of these analysis and documentation corrections.
