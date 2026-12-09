---
layout: project
title: "MAE3270 Wrench Design"
excerpt: "Designing a wrench using ANSYS and CAD"
collection: projects
---

## 5.1 Baseline Design

### 5.1.1 Results

#### Finite Element Analysis (FEM)

A static structural analysis of the baseline wrench design was performed using ANSYS Mechanical. A fixed support was applied to the square drive, and a force was applied to the wrench handle. The mesh was progressively refined to a final element size of 0.05 inches.

| Parameter | FEM Result |
|---|---:|
| Maximum Tensile Normal Stress | 75,351 psi |
| Maximum Compressive Normal Stress | -86,983 psi |
| Maximum Absolute Normal Stress | 86,983 psi |
| Displacement at Probed Load Point | 0.46709 in |
| Maximum Total Deformation | 0.46721 in |
| Maximum Equivalent (von Mises) Stress | 185,540 psi |

#### Mesh Refinement

| Element Size | Maximum Deformation (in) | Maximum Equivalent Stress (psi) |
|---|---:|---:|
| 0.10 in | 0.46614 | 171,580 |
| 0.05 in | 0.46721 | 185,540 |

The maximum deformation changed by approximately 0.23% between the two mesh sizes, indicating that the displacement solution is approaching mesh convergence. The maximum equivalent stress remained sensitive to mesh refinement, potentially due to localized stress concentrations near the square drive.

#### Normal Stress Distribution

<img src="{{ '/assets/baseline_normal_stress.jpg' | relative_url }}" width="650">

The maximum absolute longitudinal normal stress was 86,983 psi, occurring near the square drive.

#### Total Deformation

<img src="{{ '/assets/baseline_deformation.jpg' | relative_url }}" width="650">

The displacement increased along the length of the handle, reaching its maximum near the free end.

#### Load Point Deflection

<img src="{{ '/assets/baseline_probe.jpg' | relative_url }}" width="650">

The displacement measured at the probed node near the loaded end was 0.46709 inches.

#### Equivalent Stress Distribution

<img src="{{ '/assets/baseline_equivalent_stress.jpg' | relative_url }}" width="650">

#### Finite Element Mesh

<img src="{{ '/assets/baseline_mesh.jpg' | relative_url }}" width="650">

### Hand Calculations

The baseline torque wrench was modeled as a rectangular cantilever beam subjected to a transverse force at the free end.

#### Given Parameters

| Parameter | Symbol | Value |
|---|---|---:|
| Material | — | M42 Steel |
| Young's Modulus | E | 32,000,000 psi |
| Applied Torque | T | 600 in-lbf |
| Effective Beam Length | L | 16 in |
| Cross-Sectional Width | b | 0.50 in |
| Cross-Sectional Height | h | 0.45 in |

#### Applied Force

$$
F = \frac{T}{L}
$$

$$
F = \frac{600}{16} = 37.5 \text{ lbf}
$$

#### Area Moment of Inertia

For a rectangular cross section:

$$
I = \frac{bh^3}{12}
$$

$$
I = \frac{0.50(0.45)^3}{12}
$$

$$
I = 0.003796875 \text{ in}^4
$$

#### Maximum Bending Moment

$$
M_{\max} = FL
$$

$$
M_{\max} = 37.5(16) = 600 \text{ in-lbf}
$$

#### Maximum Normal Stress

The maximum normal stress occurs at the outermost fiber of the beam near the fixed support.

$$
c = \frac{h}{2} = 0.225 \text{ in}
$$

Using the flexure formula:

$$
\sigma_{\max} = \frac{M_{\max}c}{I}
$$

$$
\sigma_{\max} = \frac{600(0.225)}{0.003796875}
$$

$$
\boxed{\sigma_{\max} = 35,556 \text{ psi}}
$$

#### Load Point Deflection

Using the cantilever beam deflection equation:

$$
\delta = \frac{FL^3}{3EI}
$$

$$
\delta = \frac{37.5(16)^3}{3(32,000,000)(0.003796875)}
$$

$$
\boxed{\delta = 0.4214 \text{ in}}
$$

#### Summary of Hand Calculation Results

| Parameter | Analytical Result |
|---|---:|
| Applied Force | 37.5 lbf |
| Area Moment of Inertia | 0.003796875 in⁴ |
| Maximum Bending Moment | 600 in-lbf |
| Maximum Normal Stress | 35,556 psi |
| Load Point Deflection | 0.4214 in |

The analytical model assumes linear elastic material behavior, a uniform rectangular cross section, a perfectly rigid support, and small deflections. Localized stress concentrations near the square drive are not considered in the hand calculations.

### Comparison of Hand Calculations and FEM Results

| Parameter | Hand Calculation | FEM | Percentage Difference |
|---|---:|---:|---:|
| Maximum Absolute Normal Stress | 35,556 psi | 86,983 psi | 144.6% |
| Load Point Deflection | 0.4214 in | 0.46709 in | 10.8% |

Percentage differences were calculated relative to the analytical results.

#### Normal Stress Comparison

The maximum absolute normal stress obtained from FEM was approximately 144.6% higher than the hand-calculated value. This significant difference is likely caused by localized stress concentrations near the square drive and the applied boundary conditions.

The hand calculation assumes a uniform rectangular cantilever beam and does not account for geometric discontinuities. The FEM model captures the three-dimensional geometry of the wrench and the resulting localized stress concentrations. However, the peak stress may also be sensitive to mesh refinement.

#### Displacement Comparison

The FEM displacement measured near the load point was approximately 10.8% greater than the hand-calculated displacement. This difference may be attributed to the simplified geometry and perfectly rigid support assumed in the analytical model.

The FEM model accounts for deformation throughout the three-dimensional wrench assembly. The relatively small difference indicates reasonable agreement between the analytical and numerical displacement results.

## 5.2 My Design

### Material Selection and Mechanical Properties

The selected material for the redesigned torque wrench is AISI 4340 quenched and tempered alloy steel. This material was selected for its combination of high yield strength, fatigue resistance, fracture toughness, and relatively low material cost.

| Material Property | Value |
|---|---:|
| Young's Modulus | 29–30.5 Mpsi |
| Yield Strength | 217–240 ksi |
| Ultimate Tensile Strength | 260–287 ksi |
| Density | 0.282–0.284 lb/in³ |
| Poisson's Ratio | 0.320–0.333 |
| Shear Modulus | 11–11.6 Mpsi |
| Fatigue Strength (10⁷ cycles) | 75.3–87 ksi |
| Fracture Toughness | 71.9–82.8 ksi√in |
| Material Price | $0.630–$0.889/lb |
| Elongation | 8–10% |

**Source:** Ansys Granta EduPack 2026 R1, Level 3, MaterialUniverse, AISI 4340 quenched and tempered steel.

#### Machinability, Recyclability, and Corrosion Resistance

**Machinability:** AISI 4340 quenched and tempered steel has a reported machining speed of 31 surface feet per minute (sfm). It exhibits excellent hot forming, cold forming, and press forming characteristics. Machining prior to final heat treatment may improve manufacturing efficiency.

**Recyclability:** AISI 4340 steel is both recyclable and functionally recyclable. According to Granta EduPack, approximately 40% of the current material supply consists of recycled material.

**Corrosion Resistance:** AISI 4340 steel exhibits acceptable resistance to freshwater but limited resistance to saltwater and weak acids. It is also susceptible to stress corrosion cracking. A protective surface coating or periodic lubrication is recommended to reduce corrosion during service.

**Source:** Ansys Granta EduPack 2026 R1, Level 3, MaterialUniverse, Low alloy steel, AISI 4340, quenched & tempered.

### Design Optimization

A Python-based parametric optimization was performed to evaluate combinations of material, handle length, width, and thickness. The designs were evaluated based on bending stress, load point deflection, strength, fracture resistance, fatigue resistance, weight, and material cost.

After updating the AISI 4340 steel properties using Granta EduPack, the optimization identified 991 feasible designs.

The highest-ranked design was selected for further finite element analysis.

| Design Parameter | Selected Value |
|---|---:|
| Material | AISI 4340 quenched and tempered steel |
| Handle Length | 24 in |
| Handle Thickness | 0.300 in |
| Handle Width | 0.800 in |
| Applied Force | 25 lbf |
| Predicted Normal Stress | 50,000 psi |
| Predicted Deflection | 2.2069 in |
| Strength Safety Factor | 4.3400 |
| Fracture Safety Factor | 3.6219 |
| Fatigue Safety Factor | 1.5060 |
| Estimated Weight | 1.6358 lb |
| Estimated Material Cost | $1.4543 |

These analytical predictions will be evaluated using finite element analysis.

