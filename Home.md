# PROPTIMUS PREOPTIMER

PROPTIMUS PREOPTIMER is a parameterizable tool for setting bond lengths and bond angles in protein structures. It performs a short minimization in OpenMM with a modified AMBER force field, in which the equilibrium bond lengths and angles are replaced by values derived for a chosen level of theory (currently [GFN-FF](https://onlinelibrary.wiley.com/doi/10.1002/anie.202004239)).

This wiki describes the main use cases of Preoptimer and the results of its testing.

## Contents

1. [Datasets](Datasets) – the structures used for testing and the data sets derived from them.
2. [Preoptimization time](Preoptimization-time) – total time of the preoptimization.
3. [Resolution of steric clashes and repair of deformed amino acids](Resolution-of-steric-clashes-and-repair-of-deformed-amino-acids) – fixing structural errors prior to optimization.
4. [Adjustment of bond lengths and angles](Adjustment-of-bond-lengths-and-angles) – effect on partial atomic charges.
5. [Preparation for optimization](Preparation-for-optimization) – reduction of potential energy and speed-up of a full GFN-FF optimization.
