# Point-Cloud Collimation — Profiling and Analysis (HPC Lab)

Analysis and profiling of a C++ program that aligns two 2D point clouds (an H-shaped rail profile and a rotated, deformed and noisy copy) by estimating the rigid transform between them.

**What the program does:** PCA-based initialization, grid-based nearest-neighbor matching and iterative closest point (**ICP**) with a convergence test on symmetric profile distance and transform step.

**What we did:** studied the alignment metrics across iterations (centroid distance, match RMSE, symmetric Chamfer RMSE, coverage), profiled the hot spots with **perf** and **callgrind** and inspected the generated assembly to explain where time goes. Answers are in [resp_A_B.md](resp_A_B.md); code and build instructions in [point-cloud-collimation/](point-cloud-collimation/).

**Tech:** C++ · perf · Valgrind/callgrind · objdump · Python · Make

*Lab — Heterogeneous Computing (EL5859), Instituto Tecnológico de Costa Rica, 2026. Group of 4 (team lead).*

---

## Documentación original (español)

### Computación Heterogénea 2026 — Grupo 1

## Profesor

| Rol | Nombre |
|---|---|
| Profesor | Luis Gerardo León Vega |

## Integrantes

| Nombre | Rol |
|---|---|
| Ronald Duarte Barrantes | Líder de equipo |
| Khaterine Salazar Martinez | Desarrollador |
| Fabian Chacon Solano | Desarrollador |
| Keylor Muñoz Soto. | Revisor |

---
