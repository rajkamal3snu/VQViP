# VQViP v1.0

### Scientific Visualization and Electronic Structure Plotting for VASP and Quantum ESPRESSO

VQViP is an independent scientific visualization and analysis platform developed for atomic-scale materials modeling, electronic structure analysis, and publication-quality scientific plotting. It provides an integrated graphical environment for visualizing and manipulating atomic structures, analyzing electronic structure properties, editing scientific plots, and generating publication-quality figures from VASP and Quantum ESPRESSO simulation data.

VQViP is available for both Windows and Linux, including compatible high-performance computing (HPC) environments.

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

VQViP installation packages are distributed through the official website and GitHub Releases page.

| Platform | Distribution | Download Size | Status |
|---|---|---|---|
| Windows x64 | Portable ZIP | 119 MB | Available |
| Linux x86_64 / HPC | Portable TAR.GZ | 145 MB | Available |
| macOS | Standalone application | — | Under development |

- [Official VQViP Website](https://www.vqvip.org/)
- [Download VQViP](https://github.com/rajkamal3snu/VQViP/releases)

## Installation

### Windows x64

**Installation package:**

`VQViP-1.0-Windows-x64.zip`

1. Download the Windows ZIP package from the GitHub Releases page.
2. Extract the entire ZIP archive.
3. Open the extracted VQViP folder.
4. Double-click `VQViP.exe` to launch the application.

The portable distribution is designed to operate without a separate Python, pip, or Conda installation.

### Linux x86_64 / HPC

**Installation package:**

`VQViP-1.0-Linux-x86_64.tar.gz`

Download the Linux distribution from the GitHub Releases page.

Extract the archive:

```bash
tar -xzf VQViP-1.0-Linux-x86_64.tar.gz
```

Enter the extracted application directory:

```bash
cd VQViP
```

Launch VQViP:

```bash
./vqvip
```

Check the application version:

```bash
./vqvip --version
```

Launch in safe mode:

```bash
./vqvip --safe-mode
```

The Linux distribution includes bundled application runtimes and scientific libraries.

VQViP has been successfully launched on a CentOS 7 x86_64 HPC system with glibc 2.17. Compatibility with additional Linux distributions is subject to further validation.

### HPC Graphical Environment

For remote HPC systems, a working graphical connection is required to launch the VQViP graphical interface.

Supported approaches include:

- SSH with X11 forwarding.
- Remote graphical desktop environments.
- Local graphical sessions on Linux workstations.

Windows users connecting to remote HPC systems require an appropriate X server for X11 graphical forwarding.

### Installation Requirements

Both portable distributions are designed for standalone operation on compatible operating systems.

- No separate Python installation.
- No pip or Conda installation.
- No manual compilation.
- No administrator or root privileges required.
- No separate VQkit installation required for standalone operation.
- No dedicated GPU required for native CPU rendering.

**Important:** Keep the `_internal` directory and accompanying application files together with the executable.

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

Required application libraries are bundled within the portable distributions.

Optional visualization and GPU acceleration libraries are not required for native CPU rendering.

Cython and C/C++ compilers are not required for normal installation or operation of the portable distributions.

## Command-Line Usage

### Windows

Launch the graphical application from PowerShell:

```powershell
.\VQViP.exe
```

Generate a structure image without launching the graphical interface:

```powershell
.\VQViP.exe render POSCAR --output structure.png
```

### Linux / HPC

Launch the graphical application:

```bash
./vqvip
```

Generate a structure image without launching the graphical interface:

```bash
./vqvip render POSCAR --output structure.png
```

## Integration with VQkit

VQViP v1.0 is compatible with VQkit v1.5 build 2, enabling an integrated workflow for simulation preparation, post-processing, visualization, and scientific analysis.

VQViP and VQkit remain independently installable applications. VQkit is not required for standalone VQViP operation.

## License

VQViP retains its existing MIT license. Third-party software licensing information is provided in `THIRD_PARTY_LICENSES.md`. Dependency-specific licensing terms also apply.

## Related Software and Documentation

- VQViP official website: https://www.vqvip.org/
- VQViP GitHub Releases: https://github.com/rajkamal3snu/VQViP/releases
- VQkit official website: https://www.vqkit.com/
- VQkit GitHub repository: https://github.com/rajkamal3snu/VQkit

---

VQViP — An integrated platform for atomic structure visualization, electronic structure plotting, and scientific data analysis.
