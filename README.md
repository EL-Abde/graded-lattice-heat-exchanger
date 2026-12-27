# Graded lattice heat exchanger

A small end-to-end pipeline to find where a lattice heat exchanger should be thick and where it should be thin:

- **Lattice Boltzmann solver** written in C
- **CMA-ES** to optimise the local strut thickness of a 2D lattice
- **SHAP** to explain which struts actually pay for their pressure drop
- **OpenFOAM** on a 3× finer mesh to verify the result

**Result, verified in OpenFOAM:** +7% heat removed at the same pressure drop, or −27% pressure drop for the same heat, compared with uniform lattices.

Project page: https://el-abde.github.io/#graded-lattice

## Uniform and optimised lattice

![Temperature in the uniform lattice](figures/uniform.png)
![Temperature in the optimised lattice](figures/optimised.png)

Fluid temperature with streamlines, from the lattice Boltzmann solver. Flow goes from left to right, from the cold inlet (dark) to the hot outlet (orange). Top: uniform lattice. Bottom: optimised lattice.

## Check in OpenFOAM

![Heat removed against pressure drop](figures/openfoam_check.png)

| Design | Pressure drop Δp* | Heat removed Q* | Heat at equal pressure drop |
|---|---|---|---|
| Uniform lattice | 21.0 | 0.495 | reference |
| CMA-ES, design B | 21.3 | 0.530 | +6.9% |
| CMA-ES, design A | 24.1 | 0.543 | +6.9% |
| Guided by SHAP alone | 23.7 | 0.538 | +6.4% |

Δp* = Δp / ρU² and Q* is the flow-averaged outlet temperature (inlet 0, struts 1). Gains are read against the curve of four uniform lattices.

## The physics behind it

Thicken the core struts, which sit in fast, still-cold coolant. Thin the near-wall struts, which sit in slow, already-hot coolant. The optimiser and SHAP found this rule independently.

![Struts coloured by their value](figures/shap_map.png)

Red: worth thickening. Blue: better thinned.

## Set-up

- 2D channel of length 6H, with 34 staggered struts in 4 rows
- Laminar flow, Re = 100, Pr = 7
- 8 thickness zones for CMA-ES, one thickness per strut for SHAP
- OpenFOAM: `simpleFoam`, then `scalarTransportFoam` on the steady flow, 120 cells per channel height

## Limits

2D, laminar (Re = 100), isothermal struts, one operating point. The fast solver runs on a coarse grid and overestimates heat transfer, so it is used only to rank designs. The gains above come from OpenFOAM.

## Code

The source files will be added to this repository.

## Author

Abderrahmane El Hanafi, PhD in fluid mechanics, CFD and machine-learning engineer.
