# 2. Preoptimization time

This section analyzes how long Preoptimer takes to preoptimize a structure and how the time depends on the size of the structure.

The measured time is the wall-clock time of the whole Preoptimer run for one structure of SET<sub>ORIG</sub> (creation of SET<sub>PRE</sub>). It includes loading the structure and parameters, the minimization itself, and writing the output. The overall speed, i.e. the total number of atoms of all 150 structures divided by the total time, is 718 atoms/s. The preoptimization time grows approximately linearly with the number of atoms, from about 1 s for the smallest structures (~500 atoms) to typically 4–5 s for the largest ones (~3,500 atoms), with a few outliers of up to ~7 s. This linear scaling is expected, because the minimization with the modified AMBER force field in OpenMM uses a cutoff of 1 nm (10 Å) for nonbonded interactions. Each atom therefore interacts only with atoms in its close neighborhood, and the number of evaluated interactions grows linearly with the size of the structure, not quadratically.

![Preoptimization time vs. structure size](images/time.png)
