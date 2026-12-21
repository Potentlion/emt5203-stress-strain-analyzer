# EMT 5203 — 2D Stress & Strain Rosette Analyzer

An interactive web application developed for **EMT 5203: Experimental Stress Analysis** (BSc Mechatronic Engineering, Dedan Kimathi University of Technology) to perform 2D stress transformations, Mohr's circle visualization, and strain rosette analysis under plane stress.

## Features
- **2D Stress Analysis:** Computes average normal stress ($C$), maximum in-plane shear stress ($R$), principal stresses ($\sigma_1, \sigma_2$), both principal directions ($\theta_{p1}, \theta_{p2}$), both maximum shear directions ($\theta_{s1}, \theta_{s2}$), and transformed stresses ($\sigma_{x'}, \sigma_{y'}, \tau_{x'y'}$).
- **Interactive Graphics:**
  - **Mohr's Circle** plotted with its true centre $C$ and radius $R$, showing $\sigma_1$, $\sigma_2$, original stress state $A$, transformed state $A'$, and angle $2\theta$.
  - **Rotated Stress Element** with dynamically labelled normal and shear arrows.
- **Strain Rosette Analysis:** Supports both **Rectangular ($0^\circ, 45^\circ, 90^\circ$)** and **Delta ($0^\circ, 60^\circ, 120^\circ$)** rosettes, computing strain components, principal strains/directions, plane-stress components, and **principal stresses ($\sigma_1, \sigma_2$)**.
- **Built-in Validation:** Compares live computed results against independent hand calculations for two 2D stress cases and both rosette types.

## Sign Conventions & Assumptions
- Normal stress ($\sigma$) and normal strain ($\varepsilon$) are positive in tension.
- Shear stress ($\tau_{xy}$) is positive upward on the $+x$ face.
- Counterclockwise (CCW) rotation ($\theta$) of the element corresponds to CCW rotation ($2\theta$) on Mohr's circle by plotting $(\sigma, -\tau)$.
- Assumes a homogeneous, **isotropic, linear-elastic** material under **plane stress** ($\sigma_z = \tau_{xz} = \tau_{yz} = 0$).

## Governing Equations

### 1. 2D Stress Transformation
$$C = \sigma_{\text{avg}} = \frac{\sigma_x + \sigma_y}{2}, \quad R = \tau_{\max} = \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}$$
$$\sigma_{1,2} = C \pm R, \quad \theta_{p1} = \frac{1}{2}\operatorname{atan2}(2\tau_{xy}, \sigma_x - \sigma_y), \quad \theta_{p2} = \theta_{p1} + 90^\circ$$
$$\theta_{s1,s2} = \theta_{p1} \pm 45^\circ$$

### 2. Strain Rosette Equations
- **Rectangular ($0^\circ, 45^\circ, 90^\circ$):** $\varepsilon_x = \varepsilon_a$, $\varepsilon_y = \varepsilon_c$, $\gamma_{xy} = 2\varepsilon_b - \varepsilon_a - \varepsilon_c$
- **Delta ($0^\circ, 60^\circ, 120^\circ$):** $\varepsilon_x = \varepsilon_a$, $\varepsilon_y = \frac{2(\varepsilon_b + \varepsilon_c) - \varepsilon_a}{3}$, $\gamma_{xy} = \frac{2}{\sqrt{3}}(\varepsilon_b - \varepsilon_c)$

### 3. Plane-Stress Constitutive Relations
$$\sigma_x = \frac{E}{1-\nu^2}(\varepsilon_x + \nu\varepsilon_y), \quad \sigma_y = \frac{E}{1-\nu^2}(\varepsilon_y + \nu\varepsilon_x), \quad \tau_{xy} = \frac{E}{2(1+\nu)}\gamma_{xy}$$
$$\sigma_{1,2} = \frac{\sigma_x + \sigma_y}{2} \pm \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}$$

## Validation Summary

| Test | Inputs | Expected (Hand Calc) | Computed (App) | Status |
| :--- | :--- | :--- | :--- | :---: |
| **Stress Case A** | $\sigma_x=80, \sigma_y=-40, \tau_{xy}=25$ MPa, $\theta=30^\circ$ | $\sigma_1=85.00, \sigma_2=-45.00, \tau_{\max}=65.00$ MPa | Matches | **PASS** |
| **Stress Case B** | $\sigma_x=100, \sigma_y=20, \tau_{xy}=-30$ MPa, $\theta=45^\circ$ | $\sigma_1=110.00, \sigma_2=10.00, \sigma_{x'}=30.00$ MPa | Matches | **PASS** |
| **Rectangular Rosette** | $\varepsilon=(400,200,-100)\,\mu\varepsilon, E=200$ GPa, $\nu=0.3$ | $\gamma_{xy}=100.0\,\mu\varepsilon, \sigma_1=81.69, \sigma_2=-2.57$ MPa | Matches | **PASS** |
| **Delta Rosette** | $\varepsilon=(300,-100,200)\,\mu\varepsilon, E=70$ GPa, $\nu=0.33$ | $\varepsilon_x=300, \varepsilon_y=-33.3, \gamma_{xy}=-346.4\,\mu\varepsilon$ | Matches | **PASS** |
