# 4. Adjustment of bond lengths and angles for a chosen level of theory

Bond lengths and angles directly influence the values of 3D descriptors. However, structural optimization can be orders of magnitude more computationally demanding than the descriptor calculation itself. Therefore, Preoptimer can serve as a rapid alternative to full structure optimization: it sets the bond lengths and angles to the equilibrium values of the chosen level of theory (here GFN-FF) without the cost of a full optimization.

## Effect on partial atomic charges

To confirm that the preoptimized structures are close to the optimized ones in terms of the derived properties, we applied them to the calculation of partial atomic charges. CM5 charges were calculated by the GFN1-xTB method (single-point calculation, ALPB implicit water) for the 50 smallest structures from SET<sub>ORIG</sub>, SET<sub>PRE</sub> and SET<sub>PRE+OPT;Cα</sub>. Only 50 of the 150 structures were used because of the high computational and memory demands of the GFN1-xTB calculation. The charges of the original and of the preoptimized structures were compared with the charges of the optimized structures.

![CM5 charges calculated by GFN1-xTB for SET_PRE+OPT;Cα compared with the equivalent charges of the structures from SET_ORIG and SET_PRE](images/2_1.png)

*CM5 charges calculated by the GFN1-xTB method for SET<sub>PRE+OPT;Cα</sub>, compared with the equivalent charges of the structures from SET<sub>ORIG</sub> and SET<sub>PRE</sub>.*

| Compared with SET<sub>PRE+OPT;Cα</sub> | MAE [e] | RMSD [e] | Median \|diff\| [e] | Max \|diff\| [e] | Pearson r | R² |
|---|---:|---:|---:|---:|---:|---:|
| SET<sub>ORIG</sub> | 0.0234 | 0.0290 | 0.0216 | 0.2213 | 0.99741 | 0.99483 |
| SET<sub>PRE</sub> | **0.0037** | **0.0057** | **0.0024** | **0.0844** | **0.99990** | **0.99979** |

The statistics were calculated over all 49,507 atoms of the 50 smallest structures.

Preoptimization reduces the RMSD of the charges from the charges of the optimized structures **five times** (from 0.029 e to 0.006 e) and the mean absolute error more than six times. Charges calculated for the preoptimized structures are therefore a good approximation of the charges of the optimized structures, at a fraction of the computational cost.
