# 3. Resolution of steric clashes and repair of deformed amino acids prior to optimization

Protein structures, both experimental and predicted, can contain local structural errors. Protonation tools can place hydrogen atoms in unrealistic positions, side chains in predicted models can be deformed, and atoms of neighboring residues can overlap. These errors have to be removed before the structure is used in further calculations.

If these errors are not corrected, computational methods that do not use templates but instead derive the molecular topology directly from the structure (e.g., GFN-FF) may converge to a non-physical minimum. For example, a misplaced hydrogen atom may be recognized as bonded to a different heavy atom. The subsequent optimization then keeps the error instead of repairing it.

Preoptimer sets the bond lengths and angles of each residue according to its template, which resolves these errors before the template-free optimization starts. Typical examples are shown below. In all figures, the original structure is overlaid with its preoptimized version: carbon atoms of the original structure are shown in dark green, carbon atoms of the preoptimized structure in orange.

All example structures and their preoptimized versions are available in the [examples](https://github.com/dargen3/proptimus_preoptimer/tree/main/examples) directory of the GitHub repository.

## Hydrogen atom placed on the bond between two other atoms

The pdb2pqr tool can place a hydrogen atom on the line connecting two heavy atoms. This problem is reported as an unresolved [pdb2pqr issue](https://github.com/Electrostatics/pdb2pqr/issues/304). The figure shows the affected hydrogen atom of CYS2 and its corrected position after preoptimization, both highlighted in light green. UniProt ID of the structure: P56641.

![Hydrogen atom placed by pdb2pqr on the line connecting two heavy atoms](images/1_1.png)

## Eclipsed –NH<sub>3</sub><sup>+</sup> group

Hydrogen atoms added by the pdb2pqr tool are often placed in the eclipsed, energetically unfavorable conformation. The figure shows the resolved positions of the hydrogen atoms of the N-terminal –NH<sub>3</sub><sup>+</sup> group of GLY1. UniProt ID of the structure: P56641.

![Hydrogen atoms of an –NH3+ group in the eclipsed conformation](images/1_2.png)

## Deformed amino acid

Amino acids can be deformed in various ways, especially in AI-predicted structures. The figure shows the resolved deformation of ARG22 from the structure with UniProt ID: A4QJE9.

![Deformed arginine](images/1_3.png)

## Steric clash

Steric clashes between atoms of neighboring residues occur in both AI-predicted and experimentally determined structures. The figure shows a resolved clash between ASN27 and TRP111, with the clashing hydrogen atoms highlighted in light green. UniProt ID of the structure: P24533.

![Steric clash between ASN27 and TRP111](images/1_4.png)
