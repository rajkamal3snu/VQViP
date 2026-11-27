# VQViP v1.0

### Scientific Visualization and Electronic Structure Plotting for VASP and Quantum ESPRESSO

VQViP is an independent scientific visualization and analysis platform developed for atomic-scale materials modeling and electronic structure calculations. It provides an integrated graphical environment for visualizing and manipulating atomic structures, analyzing electronic structure properties, editing scientific plots, and generating publication-quality figures from VASP and Quantum ESPRESSO simulation data.

VQViP can be used as a standalone desktop application or in combination with VQkit, providing a unified workflow for computational materials science.

## Key Features

### 1. Atomic Structure Visualization

- Interactive three-dimensional visualization of crystalline and molecular structures.
- Atomic selection, deletion, replacement, and structural modification.
- Customizable atomic colors, radii, bonds, and lattice parameters.
- Unit-cell visualization and display controls.
- Coordination polyhedra and crystallographic visualization.
- Orthographic and perspective projections.
- Customizable materials, lighting, and rendering settings.

### 2. Electronic Structure Plotting

- Electronic band structure.
- Total density of states (DOS).
- Projected density of states (PDOS).
- Spin-resolved electronic structure visualization.
- Orbital-resolved electronic structure analysis.
- Fermi-level alignment and energy shifting.
- Interactive editing of axis ranges, labels, legends, curves, ticks, and borders.
- Customizable font styles, line widths, colors, and plot layouts.
- Support for processed numerical data and supported simulation output files.

### 3. Volumetric and Orbital Visualization

- Electron density and charge density.
- Charge-density difference (CDD).
- Electron localization function (ELF).
- Imported wavefunctions and real-space electronic fields.
- Signed isosurfaces and clipping controls.
- Atomic and bond-aligned analytical orbital representations.
- Orbital-population analysis.
- σ- and π-symmetry grouping using appropriate complete orbital occupation matrices.

Analytical orbital representations are schematic unless derived from calculated electronic fields. Orbital shapes and phases alone do not establish bond strength or charge transfer.

### 4. Scientific Data Analysis

- Ab initio molecular dynamics (AIMD) trajectory visualization and analysis.
- Nudged elastic band (NEB) energy profiles.
- Phonon analysis.
- Mechanical-property analysis.
- Scientific data processing and editable graphical representations.

### 5. Publication-Quality Graphics

- High-resolution atomic structure rendering.
- Customizable lighting and material properties.
- Supersampling and tiled image export.
- High-resolution PNG and TIFF export.
- Interactive scientific plot customization.
- Integrated Figure Composer for preparing multi-panel scientific figures.
- CPU-based rendering without a dedicated GPU requirement.

## Downloads

VQViP installation packages are distributed through the GitHub Releases page.

| Platform | Distribution | Status |
|---|---|---|
| Windows x64 | Standalone executable | Internal build generated; validation pending |
| Linux x86_64 | Compiled Python wheel | Available |
| macOS | Standalone application | Planned |

## Installation

### Windows

For the Windows portable distribution:

1. Download the Windows package from the Releases page when published.
2. Extract the ZIP archive.
3. Double-click `VQViP.exe` to launch the application.

Keep the accompanying application files and `_internal` directory together with the executable.

The standalone distribution is designed to operate without a separate Python, pip, or Conda installation.

### Linux

The current Linux distribution is available as a compiled Python wheel:

`vqvisual-1.0-2-cp313-cp313-linux_x86_64.whl`

System requirements:

- Linux x86_64 with compatible runtime libraries.
- CPython 3.13 and pip.
- A graphical desktop environment and compatible Qt runtime.

Install VQViP:

```bash
python -m pip install ./vqvisual-1.0-2-cp313-cp313-linux_x86_64.whl
```

Check the installed version:

```bash
python -m vqvisual --version
```

Launch VQViP:

```bash
vqvip
```

To upgrade an existing installation whose dependencies are already satisfied:

```bash
python -m pip install --force-reinstall --no-deps ./vqvisual-1.0-2-cp313-cp313-linux_x86_64.whl
```

## Software Dependencies

VQViP uses established scientific computing and graphical libraries, including:

- NumPy
- SciPy
- Matplotlib
- PySide6
- scikit-image
- Pillow
- PyYAML
- openpyxl

Optional visualization and GPU acceleration libraries are not required for native CPU rendering.

Cython and C/C++ compilers are not required for normal installation of the compiled Linux distribution.

## Command-Line Usage

Launch the graphical application:

```bash
vqvip
```

Generate a structure image without launching the graphical interface:

```bash
vqvip render POSCAR --output structure.png
```

## Integration with VQkit

VQViP v1.0 is compatible with VQkit v1.5 build 2, enabling an integrated workflow for simulation preparation, post-processing, visualization, and scientific analysis.

Install both Python distributions in the same environment to verify their integration:

```bash
python -m vqkit check-vqvip
```

VQViP and VQkit remain independently installable applications.

## Validation and Limitations

The compiled Linux release has undergone scientific regression and software integration testing.

- 255 regression tests passed.
- 4 tests skipped.
- VQkit integration successfully verified.
- Controlled scientific rendering consistency verified.

Native graphical interactions, Windows executable operation, optional GPU export, and additional platform-specific workflows require further validation.

The compiled Linux distribution contains native implementation modules rather than ordinary readable Python implementation files. Compilation does not prevent reverse engineering.

## License

VQViP retains its existing MIT license. Third-party software licensing information is provided in `THIRD_PARTY_LICENSES.md`. Dependency-specific licensing terms also apply.

## Related Software and Documentation

- VQkit official website: https://www.vqkit.com
- VQkit GitHub repository: https://github.com/rajkamal3snu/VQkit

---

VQViP — An integrated platform for atomic structure visualization, electronic structure plotting, and scientific data analysis.
