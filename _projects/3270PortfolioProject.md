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

### CAD Model and Dimensions

The optimized wrench design was modeled using Autodesk Fusion. The geometry incorporates an elongated rectangular handle and a reinforced head surrounding the square drive to reduce localized stress concentrations.

#### Effective Handle Length

<img src="{{ '/assets/images/final_length.jpg' | relative_url }}" width="650">

#### Handle Width

<img src="{{ '/assets/images/final_width.jpg' | relative_url }}" width="650">

#### Handle Thickness

<img src="{{ '/assets/images/final_thickness.jpg' | relative_url }}" width="650">

| Design Dimension | Metric | Imperial |
|---|---:|---:|
| Approximate Effective Length | 604.971 mm | 23.818 in |
| Handle Width | 20.32 mm | 0.800 in |
| Handle Thickness | 7.62 mm | 0.300 in |
| Square Drive Width | 9.525 mm | 0.375 in |

### 5.2.1 Finite Element Analysis Results

The redesigned wrench was imported into ANSYS Discovery and assigned the material Low Alloy Steel, AISI 4340, hardened and tempered at 205°C.

#### Assigned Material Properties

<img src="{{ '/assets/images/final_material.jpg' | relative_url }}" width="650">

| Material Property | ANSYS Value |
|---|---:|
| Density | 7,850 kg/m³ |
| Young's Modulus at Room Temperature | Approximately 212 GPa |
| Poisson's Ratio | 0.29 |
| Shear Modulus | 82.3 GPa |
| Bulk Modulus | 169 GPa |
| Tensile Yield Strength | 1,670 MPa |
| Ultimate Tensile Strength | 1,810 MPa |

The material properties assigned in ANSYS differ slightly from the general material property ranges obtained from Granta EduPack because the ANSYS material corresponds to a specific heat treatment.

#### Loads and Boundary Conditions

<img src="{{ '/assets/images/final_boundary_conditions.jpg' | relative_url }}" width="650">

A fixed support was applied to the square drive, and a distributed transverse force was applied to the wrench handle in the positive Y direction.

The rated torque was converted into SI units:

$$
T = 600 \text{ in-lbf} = 67.79 \text{ N·m}
$$

The applied force was calculated using the approximate effective lever arm:

$$
F = \frac{T}{L}
$$

$$
F = \frac{67.79}{0.604971}
$$

$$
F \approx 112 \text{ N}
$$

#### Maximum Tensile Principal Stress

<img src="{{ '/assets/images/final_first_principal.jpg' | relative_url }}" width="650">

The maximum first principal stress obtained from the FEM analysis was:

$$
\sigma_1 = 359 \text{ MPa}
$$

$$
\sigma_1 = 52,069 \text{ psi}
$$

#### Maximum Compressive Principal Stress

<img src="{{ '/assets/images/final_third_principal.jpg' | relative_url }}" width="650">

The minimum third principal stress obtained from the FEM analysis was:

$$
\sigma_3 = -354 \text{ MPa}
$$

$$
\sigma_3 = -51,343 \text{ psi}
$$

The maximum absolute principal stress was therefore approximately 52,069 psi.

#### Equivalent (von Mises) Stress

<img src="{{ '/assets/images/final_von_mises.jpg' | relative_url }}" width="650">

The maximum equivalent stress was approximately 543 MPa. The highest stresses were concentrated near the square drive and the reinforced head of the wrench.

#### FEM Results Summary

| Parameter | FEM Result |
|---|---:|
| Applied Force | 112 N |
| Maximum Tensile Principal Stress | 52,069 psi |
| Maximum Compressive Principal Stress | -51,343 psi |
| Maximum Absolute Principal Stress | 52,069 psi |
| Maximum Equivalent Stress | 78,755 psi |
| Maximum Displacement | 7.79 mm |
| Maximum Displacement | 0.3067 in |
| Static Yield Safety Factor | 3.07 |

The maximum displacement was used as an approximation of the load point deflection.

#### Static Yield Safety Factor

Because AISI 4340 steel is a ductile material, the von Mises yield criterion was used to evaluate static failure.

$$
X_o = \frac{S_y}{\sigma_{VM}}
$$

$$
X_o = \frac{1670}{543}
$$

$$
\boxed{X_o = 3.08}
$$

This result agrees closely with the ANSYS-reported safety factor of 3.07 and exceeds the required minimum safety factor of 2.

#### Fracture Safety Factor

Using the lower-bound fracture toughness obtained from Granta EduPack and an assumed surface crack depth of 0.04 inches:

$$
K_{IC} = 71.9 \text{ ksi}\sqrt{\text{in}}
$$

$$
a = 0.04 \text{ in}
$$

Assuming a crack geometry correction factor of 1.12:

$$
K_I = Y\sigma\sqrt{\pi a}
$$

$$
K_I = 1.12(52.069)\sqrt{\pi(0.04)}
$$

$$
K_I = 20.67 \text{ ksi}\sqrt{\text{in}}
$$

The estimated fracture safety factor is:

$$
X_K = \frac{K_{IC}}{K_I}
$$

$$
X_K = \frac{71.9}{20.67}
$$

$$
\boxed{X_K = 3.48}
$$

This preliminary calculation exceeds the required fracture safety factor of 2. The fracture toughness must be confirmed for the specific heat treatment used in ANSYS.

#### Fatigue Safety Factor

The lower-bound fatigue strength obtained from Granta EduPack was 75.3 ksi at 10 million cycles.

Using the maximum tensile principal stress as a preliminary estimate of the alternating stress:

$$
X_S = \frac{S_f}{\sigma_a}
$$

$$
X_S = \frac{75.3}{52.069}
$$

$$
\boxed{X_S = 1.45}
$$

This preliminary estimate is slightly below the required fatigue safety factor of 1.5. Further fatigue analysis using the material's S-N curve and an appropriate multiaxial fatigue criterion would be necessary to determine the safety factor at the specified design life of 100,000 cycles.

#### Analytical Model Verification

For horizontal bending of the rectangular handle, the area moment of inertia is:

$$
I = \frac{bh^3}{12}
$$

Using the selected nominal handle dimensions:

$$
I = \frac{0.300(0.800)^3}{12}
$$

$$
I = 0.0128 \text{ in}^4
$$

The nominal bending stress is:

$$
\sigma = \frac{600(0.400)}{0.0128}
$$

$$
\sigma = 18,750 \text{ psi}
$$

Using a Young's modulus of 29 Mpsi and a nominal length of 24 inches:

$$
\delta = \frac{FL^3}{3EI}
$$

$$
\delta = \frac{25(24)^3}{3(29,000,000)(0.0128)}
$$

$$
\delta = 0.3103 \text{ in}
$$

The independently calculated displacement is consistent with the FEM maximum displacement of 0.3067 inches. However, these analytical results differ from the original optimization outputs, indicating that the original optimization calculation requires revision.

#### Torque Wrench Sensitivity

Assuming approximately linear elastic behavior, the sensitivity of the wrench can be estimated by dividing the displacement by the applied torque.

$$
S = \frac{\delta}{T}
$$

$$
S \approx \frac{0.3067}{600}
$$

$$
S \approx 0.000511 \frac{\text{in}}{\text{in-lbf}}
$$

#### Design Requirements Summary

| Design Requirement | Required Value | Calculated Value | Status |
|---|---:|---:|---|
| Rated Torque | 600 in-lbf | Approximately 600 in-lbf | Met |
| Load Point Deflection | ≥ 1.00 in | ≤ 0.3067 in | Not Met |
| Static Yield Safety Factor | ≥ 2.00 | 3.07 | Met |
| Fracture Safety Factor | ≥ 2.00 | 3.48 | Provisionally Met |
| Fatigue Safety Factor | ≥ 1.50 | 1.45 | Further Verification Required |

The redesigned wrench exhibits improved resistance to static failure but does not achieve the required deflection. Further optimization of the handle geometry would be necessary to increase sensitivity while maintaining adequate safety factors.

### Weight and Material Cost

The mass properties of the redesigned wrench were obtained using ANSYS Discovery.

<img src="{{ '/assets/images/final_mass.jpg' | relative_url }}" width="650">

| Parameter | Value |
|---|---:|
| Mass | 830.2095 g |
| Weight | 1.8303 lb |
| Volume | 105,759.1741 mm³ |
| Surface Area | 37,905.4825 mm² |
| Material Price | $0.630–$0.889/lb |
| Estimated Material Cost | $1.15–$1.63 |

Using the upper-bound material price obtained from Granta EduPack:

$$
C = 1.8303(0.889)
$$

$$
\boxed{C = \$1.63}
$$

This estimate represents the raw material cost of the finished geometry and does not include machining, material waste, heat treatment, labor, or surface finishing.

AISI 4340 steel is recyclable and functionally recyclable. Machining before final heat treatment may improve manufacturing efficiency. A protective coating is recommended because the material exhibits limited corrosion resistance in certain environments.

## 5.2.2 Reflection

### 1. Additional Environmental, Economic, Safety, and Aesthetic Considerations

For commercial production, we must consider manufacturing costs, material waste and safety, ergonomics (which is how comfortable it is to use), product appearance for marketing, and other factors as well. Safety considerations include resistance to unexpected overloads, durability under repeated usage, and the accuracy of the torque. Physical testing would obviously be necessary to ensure that the wrench performs reliably under real-world operating conditions.

### 2. Additional Information, Knowledge, and Skills

I would need more knowledge of machining processes, heat treatment, manufacturing tolerances, finishing, and calibration. I would also need to understand industry standards depending on the country and experimental procedures. A further detailed cost analysis would be required to determine whether the design could be manufactured and mass-produced comfortably.

### 3. Acquiring Additional Knowledge and Skills

Beyond internet searches, I would consult experienced engineers, machinists, material suppliers, manufacturing specialists, and any relevant authorities. Engineering handbooks, industry standards of the country, supplier documentation, and experimental testing would provide more information. Working directly with manufacturing personnel would also help identify limitations that appear in practice that may not appear in theory. 

### 4. Lifelong Learning

Lifelong learning is essential because engineering tools, manufacturing technologies, materials, and industry standards continue to evolve. This is especially true in certain fields such as electrical engineering, although it is true for mechanical engineering as well. Engineers must be capable of acquiring new knowledge when confronted with unfamiliar problems, as the point of engineering school is to teach you how to learn, not necessarily how to solve specific problems. Throughout my career, I expect to develop more skills through practical experience, collaboration, training, certifications, and more independent study.


