# Figure captions

## FigM1_Protein_CA_RMSD

Protein Cα RMSD across the 200-ns protein–ligand complex trajectories. The vertical dotted line marks 100 ns. LUT systems are drawn with solid lines and NAGP-labelled systems with dashed lines. These are complex-trajectory observables, not apo-protein simulations.

## FigM2_Ligand_Pose_RMSD

Ligand pose RMSD across 200 ns after least-squares fitting of each frame to the protein Backbone. This metric reports ligand displacement relative to the protein reference and supersedes the legacy self-fitted ligand RMSD for claims about pose retention.

## FigM3_Protein_RMSF

Per-residue protein RMSF for the six protein–ligand complex trajectories. The horizontal coordinate is retained exactly as stored in the XVG output.

## FigM4_Radius_of_Gyration

Protein radius of gyration across the 200-ns complex trajectories. The vertical dotted line marks 100 ns.

## FigM5_Ligand_Bound_Context_SASA

Ligand solvent-accessible surface area calculated as the ligand subset of the combined Protein+UNL molecular surface. This is a bound-context SASA and is not, by itself, a buried-surface-area calculation.

## FigM6_Protein_Ligand_HBonds

Protein–ligand hydrogen-bond counts across 200 ns. Hydrogen bonds were evaluated between Protein and UNL with a donor–acceptor cutoff of 0.35 nm and an H–D–A angular cutoff of 30° using GROMACS 2025.3 hbond-legacy.

## FigM7_MMGBSA_Endpoint

MM/GBSA TOTAL endpoint-energy estimates from 101 frames per system using igb=2 (OBC1). Error bars are frame-wise/intra-trajectory SD and do not represent uncertainty across independent replicate simulations. No entropy term is included.

## FigM8_MMPBSA_Endpoint

MM/PBSA TOTAL endpoint-energy estimates from 101 frames per system. Error bars are frame-wise/intra-trajectory SD and do not represent uncertainty across independent replicate simulations. No entropy term is included. PB results are interpreted separately from GB results.

## FigS1_Protein_Backbone_RMSD

Protein backbone RMSD across 200 ns for the six protein–ligand complex trajectories.

## FigS2_Protein_Bound_Context_SASA

Protein subset of the corrected combined Protein+UNL solvent-accessible surface across 200 ns. These values are derived from complex trajectories and must not be described as apo-protein SASA.

## FigS3_Ligand_Self_Fitted_Conformational_RMSD

Legacy ligand self-fitted RMSD retained only as a descriptor of ligand conformational/internal change. It must not be interpreted as ligand pose displacement relative to the protein.

## FigS4_Pose_vs_SelfFit_Last100ns

Descriptive comparison of mean ligand pose RMSD and mean ligand self-fitted conformational RMSD over 100–200 ns. No inferential statistical comparison is performed because each system is represented by a single production trajectory.
