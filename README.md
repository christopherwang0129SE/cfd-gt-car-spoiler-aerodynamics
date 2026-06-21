# Computational Air Mechanics — Airflow Around a GT Car Spoiler

A computational fluid dynamics (CFD) case study simulating the airflow over the rear
wing/spoiler of a GT race car, completed as part of a **Coursera CFD course**. The goal was
to visualize how air moves over the spoiler and understand the flow behavior that drives
downforce on a high-performance car.

> 🔗 **Live, interactive simulation on SimScale:**
> [View the model in the SimScale workbench](https://www.simscale.com/workbench/?pid=1372093669226770934)
> *(SimScale opens the interactive 3D results — rotate, slice, and inspect the flow yourself.)*

---

## Results

### Annotated case — flow + simulation setup
![Annotated CFD streamlines over the GT car spoiler](images/cfd-spoiler-annotated.png)

### Streamlines over the wing
![CFD streamlines wrapping over and separating off the spoiler](images/cfd-spoiler-streamlines.png)

The streamlines (colored by velocity) show air accelerating over the upper surface of the
wing and the flow turning and separating off the trailing edge — the pressure difference
between the upper and lower surfaces is what generates aerodynamic **downforce**.

## Simulation setup

**Type:** Incompressible external aerodynamics (RANS). The turbulence quantities below
(turbulent kinetic energy *k* and specific dissipation rate *ω*) indicate a **k–ω SST**
turbulence model.

**Initial conditions**

| Quantity | Value |
| --- | --- |
| Gauge pressure (p) | 0 Pa |
| Velocity (U) | 0 m/s |
| Turbulent kinetic energy (k) | 3.75 × 10⁻³ m²/s² |
| Specific dissipation rate (ω) | 3.375 1/s |

**Boundary conditions**

| Boundary | Type |
| --- | --- |
| Spoiler | Ext. walls (no-slip) |
| Inlet | Velocity inlet |
| Outlet | Pressure outlet |
| Ground | Moving wall |

**Solve time:** ~51 minutes.

## Tools

- **SimScale** — cloud-based CFD (meshing, solver, post-processing).
- Course: **Computational Fluid Mechanics: Airflow around a GT Spoiler (Coursera)**.

## Notes

This is a learning/portfolio project from a CFD course. The repository collects the result
visualizations and the case definition; the **interactive model lives on SimScale** (linked
above), which is the best way to explore the full results.

---

*CFD course project • by [christopherwang0129SE](https://github.com/christopherwang0129SE)*
