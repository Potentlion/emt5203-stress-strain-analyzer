
# EMT 5203 — 2D Stress and Strain Rosette Analyzer
DENNIS KIBET 
E022-01-1484/2021

1. Introduction

The 2D Stress and Strain Rosette Analyzer is an interactive web-based application developed for EMT 5203: Experimental Stress Analysis.

The application performs two-dimensional stress transformation, Mohr's circle visualization, rotated stress element analysis, and strain rosette reduction.

It supports rectangular and delta strain rosettes and calculates the corresponding stress components using isotropic linear-elastic plane-stress relationships.

 2. Main Features

  2.1 Two-Dimensional Stress Analysis

The application calculates:

- Average normal stress.
- Mohr's circle radius.
- Maximum in-plane shear stress.
- Major and minor principal stresses.
- Both principal directions.
- Both maximum shear directions.
- Transformed normal stresses.
- Transformed shear stress.

 2.2 Mohr's Circle

The application generates Mohr's circle using the calculated stress centre and radius.

The diagram displays:

- Centre C.
- Radius R.
- Principal stress points σ1 and σ2.
- Original stress state A.
- Transformed stress state A′.
- The relationship between physical rotation θ and circle rotation 2θ.

 2.3 Rotated Stress Element

The application illustrates the rotated stress element and displays the transformed normal and shear stress components.

The element uses the adopted sign convention for normal and shear stresses.

 2.4 Strain Rosette Analysis

Two strain rosette configurations are supported:

1. Rectangular rosette: 0°, 45°, 90°.
2. Delta rosette: 0°, 60°, 120°.

The application calculates:

- Normal strain components εx and εy.
- Engineering shear strain γxy.
- Principal strains ε1 and ε2.
- Principal strain direction.
- Normal stress components σx and σy.
- Shear stress τxy.
- Principal stresses σ1 and σ2.
- Principal stress direction.

 2.5 Numerical Validation

The application includes an automated validation suite with:

- Two independent 2D stress cases.
- One rectangular rosette case.
- One delta rosette case.

Calculated values are compared with reference values obtained from independent hand calculations.

 3. Governing Equations

### 3.1 Two-Dimensional Stress Transformation

Average normal stress:

C = (σx + σy) / 2

Half-difference of normal stresses:

A = (σx - σy) / 2

Mohr's circle radius:

R = √[A² + τxy²]

Principal stresses:

σ1 = C + R

σ2 = C - R

Principal direction:

θp1 = 0.5 atan2(2τxy, σx - σy)

Second principal direction:

θp2 = θp1 + 90°

Maximum in-plane shear stress:

τmax = R

Maximum shear directions:

θs1 = θp1 + 45°

θs2 = θp1 + 135°

  3.2 Stress Transformation Equations

For a plane rotated through angle θ:

σx′ = C + A cos(2θ) + τxy sin(2θ)

σy′ = C - A cos(2θ) - τxy sin(2θ)

τx′y′ = -A sin(2θ) + τxy cos(2θ)

 3.3 Rectangular Strain Rosette

For gauges at 0°, 45° and 90°:

εx = εa

εy = εc

γxy = 2εb - εa - εc

 3.4 Delta Strain Rosette

For gauges at 0°, 60° and 120°:

εx = εa

εy = [2(εb + εc) - εa] / 3

γxy = (2 / √3)(εb - εc)

3.5 Principal Strains

Average normal strain:

εavg = (εx + εy) / 2

Principal strains:

ε1,2 = εavg ± √[((εx - εy)/2)² + (γxy/2)²]

Principal strain direction:

θε = 0.5 atan2(γxy, εx - εy)

3.6 Plane-Stress Constitutive Relations

For a homogeneous, isotropic, linear-elastic material:

G = E / [2(1 + ν)]

Normal stress in the x-direction:

σx = E(εx + νεy) / (1 - ν²)

Normal stress in the y-direction:

σy = E(εy + νεx) / (1 - ν²)

Shear stress:

τxy = Gγxy

Principal stresses derived from the rosette stress components:

σ1,2 = (σx + σy)/2 ± √[((σx - σy)/2)² + τxy²]

4. Sign Conventions and Assumptions

The application adopts the following conventions:

- Tensile normal stress is positive.
- Compressive normal stress is negative.
- Tensile strain is positive.
- Positive τxy acts in the positive y-direction on the positive x-face.
- Angles are measured counter-clockwise from the positive x-axis.
- Engineering shear strain is γxy = 2εxy.
- Mohr's circle uses the (σ, -τ) plotting convention.
- The material is assumed to be homogeneous, isotropic and linearly elastic.
- Plane stress is assumed, such that σz = τxz = τyz = 0.

## Input Units

| Parameter | Unit |
|---|---|
| Normal stress | MPa |
| Shear stress | MPa |
| Strain gauge readings | µε |
| Young's modulus | GPa |
| Poisson's ratio | Dimensionless |

## Illustrations

The diagrams use the default example inputs shown in the analyzer. The rosette
sketches show gauge orientations; enter measured gauge strains in the calculator
to obtain results.

### Mohr's circle

The diagram follows this repository's `(σ, −τ)` plotting convention. With
`σx=80 MPa`, `σy=20 MPa`, `τxy=30 MPa`, the circle center is `σavg=50 MPa`
and its radius is `R=42.426 MPa`. Rotating the plane normal `30°`
counter-clockwise gives `σx′=90.981 MPa` and physical shear
`τx′y′=−10.981 MPa` (plotted coordinate `−τ=+10.981 MPa`).

![Mohr's circle for the default stress example](images/mohrs-circle.svg)

### Rotated stress element

The element shows the same `30°` plane orientation and transformed stresses.
Normal arrows point outward for tensile stress; the negative shear value
indicates its direction relative to the stated sign convention.

![Stress element rotated 30 degrees with transformed stresses](images/stress-element.svg)

### Strain rosette layouts

Rectangular gauges are oriented at `0°`, `45°`, and `90°`; delta gauges are
oriented at `0°`, `60°`, and `120°`.

![Rectangular and delta strain rosette gauge layouts](images/strain-rosettes.svg)

| Rotation angle | Degrees |

The application converts GPa to MPa and microstrain to dimensionless strain during calculations.

5. Validation Cases

The following cases are included in the automated validation suite.

5.1 Stress Case A

Inputs:

- σx = 80 MPa
- σy = 20 MPa
- τxy = 30 MPa
- θ = 30°

Expected results:

| Parameter | Expected value |
|---|---:|
| σ1 | 92.426 MPa |
| σ2 | 7.574 MPa |
| θp1 | 22.500° |
| τmax | 42.426 MPa |
| σx′ | 90.981 MPa |
| τx′y′ | -10.981 MPa |

5.2 Stress Case B

Inputs:

- σx = 60 MPa
- σy = -20 MPa
- τxy = 0 MPa
- θ = 30°

Expected results:

| Parameter | Expected value |
|---|---:|
| σ1 | 60.000 MPa |
| σ2 | -20.000 MPa |
| τmax | 40.000 MPa |
| σx′ | 40.000 MPa |
| τx′y′ | -34.641 MPa |

5.3 Rectangular Rosette

Inputs:

- εa = 500 µε
- εb = 300 µε
- εc = -100 µε
- E = 200 GPa
- ν = 0.3

Expected results:

| Parameter | Expected value |
|---|---:|
| εx | 500 µε |
| εy | -100 µε |
| γxy | 200 µε |
| ε1 | 516.228 µε |
| ε2 | -116.228 µε |
| σx | 103.297 MPa |
| σy | 10.989 MPa |
| τxy | 15.385 MPa |
| σ1 | 105.793 MPa |
| σ2 | 8.492 MPa |

5.4 Delta Rosette

Inputs:

- εa = 400 µε
- εb = 250 µε
- εc = 100 µε
- E = 200 GPa
- ν = 0.3

Expected results:

| Parameter | Expected value |
|---|---:|
| εx | 400 µε |
| εy | 100 µε |
| γxy | 173.205 µε |
| ε1 | 423.205 µε |
| ε2 | 76.795 µε |
| σx | 94.505 MPa |
| σy | 48.352 MPa |
| τxy | 13.323 MPa |
| σ1 | 98.076 MPa |
| σ2 | 44.782 MPa |

6. How to Run the Application

1. Download or clone the repository.
2. Open the repository folder.
3. Open `index.html` in a modern web browser.
4. Enter the required stress or strain readings.
5. Select the appropriate rosette configuration.
6. Click the calculation button to display results.
7. Open the validation section and run the numerical tests.

The application runs in a browser and does not require a backend server.
7. Limitations

- The rosette stress calculation assumes isotropic linear-elastic material behaviour.
- The rosette constitutive model assumes plane stress.
- The application does not calculate out-of-plane stress components.
- Principal directions are indeterminate when the corresponding Mohr-circle radius is zero.
- The numerical validation suite checks selected reference cases; it does not replace experimental verification.

8. Conclusion

The application provides an interactive method of analysing two-dimensional stress states and experimental strain rosette readings.

It combines mathematical stress transformation, Mohr's circle, rotated stress element visualization, and strain-to-stress conversion in one browser-based tool.

The built-in validation cases provide a means of checking the numerical implementation against independent reference calculations.
