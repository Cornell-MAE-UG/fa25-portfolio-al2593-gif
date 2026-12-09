---
layout: project
title: "Pickin' Up Grand Vibrations"
excerpt: "MAE 3260 System Dynamics Final Project — Modeling the vibrational response of a grand piano."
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

![Normal Stress]({{ site.baseurl }}/assets/baseline_normal_stress.jpg)

The maximum absolute longitudinal normal stress was 86,983 psi, occurring near the square drive.

#### Total Deformation

![Total Deformation]({{ site.baseurl }}/assets/baseline_deformation.jpg)

The displacement increased along the length of the handle, reaching its maximum near the free end.

#### Load Point Deflection

![Load Point Deflection]({{ site.baseurl }}/assets/baseline_probe.jpg)

The displacement measured at the probed node near the loaded end was 0.46709 inches.

#### Equivalent Stress Distribution

![Equivalent Stress]({{ site.baseurl }}/assets/baseline_equivalent_stress.jpg)

#### Finite Element Mesh

![Mesh]({{ site.baseurl }}/assets/baseline_mesh.jpg)
