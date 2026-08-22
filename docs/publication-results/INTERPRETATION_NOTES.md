
# Interpretation notes and exclusions

- No molecular-dynamics production trajectory was rerun during the analysis revision.
- Protein-only observables are extracted from protein coordinates in protein–ligand complex trajectories. They are not independent apo simulations.
- Ligand pose RMSD is the corrected metric for pose displacement. The legacy ligand self-fit RMSD is retained only as a conformational/internal RMSD descriptor.
- Corrected bound-context SASA uses the combined Protein+UNL surface with protein and ligand subsets. Ligand bound-context SASA is not automatically equivalent to buried surface area.
- Protein–ligand H-bond counts use the Protein-versus-UNL GROMACS workflow with 0.35 nm/30° geometric criteria.
- MM/GBSA uses igb=2, corresponding to OBC1. MM/GBSA and MM/PBSA contain no entropy contribution and show strong model dependence; report the models separately.
- Per-residue decomposition is an endpoint-energy decomposition and is not experimental residue affinity.
- Legacy pseudo-SIE results remain excluded.
- NAGP1/NAGP2/NAGP3 remain system labels pending source-level chemical identity resolution; No unsupported chemical name is introduced.
