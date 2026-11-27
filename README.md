VQViP v1.0
Scientific visualization and analysis platform for VASP and Quantum ESPRESSO
VQViP is an independent desktop application for visualizing atomic structures, analyzing electronic and volumetric simulation data, editing scientific plots, and preparing publication-quality graphics. It can be used independently or launched from VQkit v1.5.
Features
Crystal and molecular structure visualization, atom editing, lattice and bonding controls, and coordination polyhedra.
DOS, PDOS, and band-structure plotting, with Fermi-level alignment and manual axis ranges, labels, legends, curves, ticks, and borders.
Charge density, charge-density difference (CDD), electron localization function (ELF), and imported real-space electronic fields.
Bond-aligned analytical orbital representations and orbital-population analysis, including sigma/pi symmetry grouping from appropriate complete occupation matrices.
AIMD trajectory, NEB, phonon and mechanical-property analysis; editable scientific plots and figure composition.
Native scientific rendering using Kathir, with high-resolution PNG/TIFF image export.
Kathir rendering engine
Kathir (கதிர், formerly VQRender) is the official name of VQViP's integrated scientific rendering engine. The current engine is version 0.5.0. It combines analytic ray–primitive intersection for atomic spheres and bonds with triangle rasterization for meshes, including volumetric isosurfaces and coordination hulls. Orthographic and perspective views, depth-aware compositing, signed field isosurfaces, clipping, supersampling and tiled image export are supported. Optional ModernGL export is experimental; the native CPU renderer does not require a GPU.
The renderer is available in the main structure viewer, volumetric workspace, publication rendering window and Figure Composer. Analytical orbital glyphs are schematic unless based on imported calculated fields; their phases and shapes alone do not establish bond strength or charge transfer. Original numerical data are retained during display processing.
Downloads
Download the compiled wheel from this repository's Releases page after v1.0 is published. The Python distribution name remains `vqvisual`, and the desktop application name is VQViP.
The first Kathir-branded wheel is `vqvisual-1.0-2-cp313-cp313-linux_x86_64.whl` (version 1.0, build 2).
Installation requirements
Linux x86_64, compatible with the binary's runtime libraries (not an audited manylinux wheel).
CPython 3.13 and pip.
A graphical desktop environment and compatible Qt runtime for interactive operation.
Dependencies are declared in the wheel: NumPy, SciPy, Matplotlib, PySide6, scikit-image, Pillow, PyYAML and openpyxl. Optional VTK and GPU export dependencies are not necessary for native CPU rendering.
Cython and a C/C++ compiler are not required for normal installation. Windows, macOS and other Python-version builds are not included in this release.
```bash
python -m pip install ./vqvisual-1.0-2-cp313-cp313-linux_x86_64.whl
python -m vqvisual --version
```
If an earlier VQViP 1.0 wheel is already installed, update it with:
```bash
python -m pip install --force-reinstall --no-deps ./vqvisual-1.0-2-cp313-cp313-linux_x86_64.whl
```
Use `--no-deps` only when the existing installation's dependencies are already satisfied.
Usage
Launch the desktop application:
```bash
vqvip
```
Open a structure with the Kathir renderer:
```bash
vqvip --renderer kathir open POSCAR
```
Render an image without launching the desktop GUI:
```bash
vqvip render POSCAR --output structure.png
```
The historical `--renderer vqrender` argument remains accepted for compatibility. Internal backend identifiers and module names are retained so existing integrations and project files do not need to change.
VQkit integration
VQViP v1.0 is compatible with the VQkit v1.5 build 2 integration. Install both wheels in the same Python environment, then run:
```bash
python -m vqkit check-vqvip
```
VQkit and VQViP remain separately installable applications.
Validation and limitations
The Kathir-branded build passed a focused Linux CPython 3.13 regression suite (255 passed, 4 skipped). An identical SiO4 demonstration scene rendered before and after renaming produced identical pixel arrays. The VQkit protocol-1 integration check succeeded. Native desktop mouse interaction, Windows operation, optional GPU export and other untested workflows still require target-platform validation.
The release contains 79 compiled native modules and two minimal Python launch/import stubs, rather than ordinary readable implementation files. This is not encryption and does not prevent reverse engineering.
License and documentation
VQViP retains its existing MIT license. Third-party licensing information is included in THIRD_PARTY_LICENSES.md; dependency-specific terms also apply. The binary release does not alter the rights granted by the MIT license.
Official VQkit website and documentation: https://www.vqkit.com
Related software: https://github.com/rajkamal3snu/VQkit
