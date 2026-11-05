# 5. Preparation for optimization

Preoptimer can also be used as a preparation step before the actual optimization. It substantially reduces the potential energy of the system and on average also speeds up the optimization itself. Another possible use is an approach analogous to a QM/MM calculation: the fast preoptimer is applied to the whole structure, and only the studied part of the protein (e.g. the active site) is optimized by a force field.

## Reduction of potential energy

For each structure, the GFN-FF energies of the original structure (E<sub>ORIG</sub>), the preoptimized structure (E<sub>PRE</sub>) and the structure reached by optimization of the preoptimized structure (E<sub>PRE+OPT</sub>) were compared. The share of the total energy decrease obtained already by the preoptimization was calculated as

**captured energy = (E<sub>ORIG</sub> − E<sub>PRE</sub>) / (E<sub>ORIG</sub> − E<sub>PRE+OPT</sub>) × 100 %**

Preoptimization alone achieves more than 90 % of the energy decrease of a full GFN-FF optimization – for every tested structure at least 86 %.

| Compared data sets | Mean | Median | Min | Max |
|---|---:|---:|---:|---:|
| SET<sub>PRE</sub> vs SET<sub>PRE+OPT;Cα</sub> | 93.2 % | 93.2 % | 89.3 % | 96.3 % |
| SET<sub>PRE</sub> vs SET<sub>PRE+OPT</sub> | 90.9 % | 91.0 % | 86.1 % | 95.4 % |

For the structures optimized with constrained alpha carbons (SET<sub>PRE+OPT;Cα</sub>), the restraining energy of the Cα constraints (the `add. restraining` term in the xtb output) was subtracted from their energies, so that only the GFN-FF energies of the structures are compared.

## Reduction of overall optimization time

Since the preoptimized structure is already close to the minimum, its subsequent optimization needs fewer optimization cycles. We compared the time of the GFN-FF optimization of the original structure (t<sub>OPT</sub>) with the total time of the preoptimization and the subsequent GFN-FF optimization of the preoptimized structure (t<sub>PRE</sub> + t<sub>PRE+OPT</sub>). All calculations were run on a single CPU core. The speed-up was calculated as

**speed-up = (t<sub>OPT</sub> − (t<sub>PRE</sub> + t<sub>PRE+OPT</sub>)) / t<sub>OPT</sub> × 100 %**

| Compared data sets | Mean speed-up | Median speed-up | Min | Max |
|---|---:|---:|---:|---:|
| SET<sub>OPT;Cα</sub> vs SET<sub>PRE</sub> + SET<sub>PRE+OPT;Cα</sub> | 13.9 % | 17.0 % | −29.3 % | 38.6 % |
| SET<sub>OPT</sub> vs SET<sub>PRE</sub> + SET<sub>PRE+OPT</sub> | 6.5 % | 8.2 % | −72.2 % | 44.9 % |

Total times summed over all compared structures:

| Compared data sets | t<sub>OPT</sub> [s] | t<sub>PRE</sub> [s] | t<sub>PRE+OPT</sub> [s] | t<sub>PRE</sub> + t<sub>PRE+OPT</sub> [s] | Total speed-up |
|---|---:|---:|---:|---:|---:|
| with constrained Cα | 69,710 | 416 | 58,408 | 58,825 | 15.6 % |
| without constraints | 105,277 | 416 | 95,441 | 95,857 | 8.9 % |

The preoptimization itself takes less than 1 % of the optimization time, and the overall optimization with preoptimization is on average faster than the optimization of the original structure. The speed-up is most pronounced for the optimization with constrained alpha carbons.

![Optimization time vs. structure size, with constrained alpha carbons](images/3_1.png)

*Optimization time vs. structure size for SET<sub>OPT;Cα</sub> (red) and SET<sub>PRE</sub> + SET<sub>PRE+OPT;Cα</sub> (blue), with quadratic trend lines.*

![Optimization time vs. structure size, without constraints](images/3_2.png)

*Optimization time vs. structure size for SET<sub>OPT</sub> (red) and SET<sub>PRE</sub> + SET<sub>PRE+OPT</sub> (blue), with quadratic trend lines.*
