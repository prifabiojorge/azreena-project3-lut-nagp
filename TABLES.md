# Table index

The `tables/` directory contains the numerical tables used to summarize the simulations.

- `Table1_last100ns_dynamics.csv` / `.md` — protein and ligand dynamical descriptors for 100–200 ns.
- `Table2_endpoint_GB_PB.csv` / `.md` — MM/GBSA and MM/PBSA endpoint-energy estimates, reported separately.
- `Table3_top5_residue_decomposition.csv` — five most stabilizing protein residues from the parsed endpoint-energy decomposition for each system and implicit-solvent model.
- `all_descriptive_statistics.csv` — descriptive statistics for the complete and final-100-ns analysis windows.

The standard deviations in these tables describe variation within a trajectory or across endpoint-analysis frames. They are not uncertainty estimates across independent replicate simulations.
