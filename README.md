# EMT 5203 Stress & Strain Rosette Analyzer

A browser-based tool for 2D plane-stress transformation, Mohr's circle, rectangular strain rosettes, and delta strain rosettes.

## Use

Open `index.html` in a browser or serve the repository with GitHub Pages.

## Conventions

- Tensile normal stress is positive.
- Positive `τxy` acts in +y on the +x face.
- Plane-normal angles are measured counter-clockwise from +x.
- Engineering shear is `γxy = 2εxy`.
- The rosette analysis assumes isotropic, homogeneous, linear-elastic plane stress.

## Verified cases

- Stress: `σx=80 MPa`, `σy=20 MPa`, `τxy=30 MPa`, `θ=30°`
- Rectangular rosette: `ε0=500`, `ε45=300`, `ε90=-100 µε`, `E=200 GPa`, `ν=0.3`
- Delta rosette: `ε0=400`, `ε60=250`, `ε120=100 µε`, `E=200 GPa`, `ν=0.3`
