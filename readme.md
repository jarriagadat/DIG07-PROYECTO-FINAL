# Between the Tracks and the Tide

Code, data and reproducibility package for the paper

> Jara, F., Arriagada, J., & Schulze, E. (2026). *Between the Tracks and the Tide: Multimodal Tsunami Evacuation in Rail-Constrained Coastal Corridors, with a Case Study in Central Chile.* Manuscript, DIG07 Investigación de Operaciones, Doctorado en Ingeniería UV–UTA.

The paper formulates pedestrian tsunami evacuation in a coastal corridor where a shore-parallel railway separates the waterfront from high ground. It is a two-stage stochastic mixed-integer program on a time-expanded network. Cars, buses and trains stopped by the earthquake are *seeds* of pedestrian demand, and a train stopped on a level crossing blocks it. First-stage binaries choose vertical accesses, street improvements and a train-operating policy. An ε-constraint on cost gives the Pareto set of plans, and linear-programming duals price each bottleneck.

The case study is the 2.8 km corridor between Estación Portales (Valparaíso) and Caleta Abarca (Viña del Mar), Chile.

**All case-study results are illustrative.** Crossings and stairways come from unverified OpenStreetMap data, and several parameters are trial values (see the assumption register).

---

## Repository structure

<!-- EDIT: replace this tree with the real one (e.g. `tree -L 2`). Only 07_Reproducibilidad/ is named in the paper. -->

```
.
├── README.md
├── 07_Reproducibilidad/      # reproducibility package: one environment file, runs on any computer
├── ...                       # network construction, model, experiments, simulation adapter, MCDM
└── ...                       # assumption register, development log, data, results
```

## Requirements

- Python 3.14
- Pyomo 6.10 and HiGHS 1.15 (`highspy`) for optimization
- GeoPandas 1.2, Shapely 2.2 and NetworkX 3.6 for the network
- SimPy for the discrete-event simulation

Every dependency is pinned in the environment file of `07_Reproducibilidad/`.

## Reproducing the results

<!-- EDIT: put the exact commands here. -->

1. Create the environment from the environment file in `07_Reproducibilidad/`.
2. Run the test suite (136 automated tests). It covers network construction, the model, the experiments, the simulation adapter, the multicriteria methods and the synthetic input data.
3. Run the verification instance (Section 4.1 of the paper). The model must reproduce Table 2, which was computed by hand.
4. Run the final instance (version **p7**) in its four time bands: weekday peak, weekday off-peak, evening (21–23 h) and summer weekend.
5. Regenerate the tables and figures of the paper.

Every MILP has a 300 s time limit and every LP a 120 s limit. All solves in the paper reached optimality.

All random streams come from master seed **42** through `numpy.random.SeedSequence`.

## Verifying the instances

Instances **p6b** and **p7** are identified by SHA-256 fingerprints of every code, configuration and output file. To check that a run matches the paper, recompute the fingerprints and compare them with the ones stored in the package.

## Versions of the model

The stylized instance was built in versions (v0, p1–p6, p6b, p7a, p7). Each version introduces one group of changes and is compared with the previous one on the same plans. Appendix A of the paper and the development log describe each change and its effect.

## Data sources

| Input | Source | Status |
|---|---|---|
| Tsunami inundation | CITSU chart, SHOA (2012), 2nd ed., via geoportal.cl | Real; informative only |
| Safe ground (30 m line), official routes | SENAPRED (2025), *Amenaza Tsunami* geodatabase | Real |
| Residents | INE, Census 2024, block level | Real (night-time census) |
| Street network | Regional urban road layer + OpenStreetMap footways | Real; widths missing |
| Railway, crossings, stairs | OpenStreetMap contributors, Overpass API, 9 Dec 2026 (ODbL) | Unverified |
| Elevation | ALOS PALSAR RTC DEM 12.5 m, ASF DAAC (© JAXA/METI 2007) | Real; surface model |
| Vehicle flows and speeds | SECTRA, classified counts on Av. España, 2014 | Flows measured; occupancies trial |
| Train | Capacity 376 per two-car unit (Alstom); peak headway 6 min | Load and off-peak headway trial |
| Beach users, floating population, costs | — | Trial values with ranges |

The **assumption register** lists every trial value one by one, with its range and the missing-data item that would replace it.

Third-party data keep their own licences. OpenStreetMap data are © OpenStreetMap contributors under the ODbL.

## Related work by the authors

The discrete-event model used for the consistency check is described in:
Jara, F. A. (2026). *Simulación de evacuación peatonal ante tsunami. Caso de estudio: Sector Almendral, Valparaíso (avance preliminar).* Course report, Simulación Computacional, Doctorado en Ingeniería UV–UTA.

## Authors and contributions (CRediT)

- **Felipe Jara**: Methodology, Software (evacuation model and discrete-event simulation), Writing – original draft.
- **Jorge Arriagada**: Methodology, Software (simulation), Visualization, Writing – original draft.
- **Erik Schulze**: Supervision, Writing – review & editing.

## Use of generative AI

The authors used Claude (Anthropic) to assist with language editing and writing style. The authors reviewed all content and take full responsibility for it.

## Licence

Not yet defined.

## Citation

Not yet defined.
