# 1. Datasets

All tests were performed on the **150 smallest structures** (475–3,470 atoms, median 1,991 atoms) of the data set SET<sub>ORIG</sub>, which is publicly available at [Onedata](https://onedata.e-infra.cz/ozw/onezone/i#/public/shares/baa17140ec395e18bd97e089d1c7b683ch7f7a?options=tabId.description). The structures are protonated AlphaFold DB models. SET<sub>ORIG</sub> is described in detail in the publication [Per-residue optimisation of protein structures: rapid alternative to local optimisation with constrained alpha carbons](https://link.springer.com/article/10.1186/s13321-026-01303-5).

During testing, five additional data sets were created from SET<sub>ORIG</sub>:

| Data set | Description |
|---|---|
| SET<sub>ORIG</sub> | 150 smallest structures of the published data set. |
| SET<sub>PRE</sub> | SET<sub>ORIG</sub> preoptimized by Preoptimer. |
| SET<sub>OPT</sub> | SET<sub>ORIG</sub> optimized at the GFN-FF level. |
| SET<sub>OPT;Cα</sub> | SET<sub>ORIG</sub> optimized at the GFN-FF level with constrained alpha carbons. |
| SET<sub>PRE+OPT</sub> | Structures from SET<sub>PRE</sub> subsequently optimized at the GFN-FF level. |
| SET<sub>PRE+OPT;Cα</sub> | Structures from SET<sub>PRE</sub> subsequently optimized at the GFN-FF level with constrained alpha carbons. |

All calculations were performed on a single core of an AMD Ryzen 7 PRO 8840U CPU with the clock speed limited to 2.5 GHz. For GFN-FF calculations were used [xtb 6.7.1](https://xtb-docs.readthedocs.io/en/latest/index.html).

```mermaid
flowchart LR
    ORIG["SET<sub>ORIG</sub>"] -->|Preoptimer| PRE["SET<sub>PRE</sub>"]
    ORIG -->|GFN-FF| OPT["SET<sub>OPT</sub>"]
    ORIG -->|GFN-FF, constrained Cα| OPTCA["SET<sub>OPT;Cα</sub>"]
    PRE -->|GFN-FF| PREOPT["SET<sub>PRE+OPT</sub>"]
    PRE -->|GFN-FF, constrained Cα| PREOPTCA["SET<sub>PRE+OPT;Cα</sub>"]
```
