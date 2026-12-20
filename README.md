# MeshPulse

[![PyPI](https://img.shields.io/badge/PyPI-coming%20soon-lightgrey.svg)](https://pypi.org/project/meshpulse/)
[![License: MIT](https://img.shields.io/badge/License-MIT-teal.svg)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)](https://www.python.org/downloads/)

**A fast, lightweight Python CLI & library to parse, validate and optimize 3D mesh files and CAD exports.**

MeshPulse takes the messy meshes that come out of CAD tools and scanners and turns them into clean, watertight, compact files — ready for 3D printing, rendering, simulation or the web.

🌐 Website: https://helori29830-maker.github.io/meshpulse/

---

## Features

- **Automated geometry cleanup** — merge duplicate vertices, fix non-manifold edges, fill holes, remove degenerate faces, re-orient normals.
- **Lossless & decimated optimization** — binary encoding and vertex welding, or decimation to a target ratio with a bounded maximum deviation.
- **CAD-to-mesh validation** — watertightness, volume, bounding box and wall-thickness checks, with JSON reports for CI.
- **Blender & FreeCAD integration** — run the same pipeline from Blender's Python console or a FreeCAD macro.
- **Formats** — STL (ASCII/binary), OBJ, PLY, glTF/GLB, 3MF.

## Installation

Requires Python 3.9 or newer.

```bash
pip install meshpulse
```

> MeshPulse is in early development (v0.1 alpha) and is not yet published on PyPI. Until then, install from source:

```bash
git clone https://github.com/helori29830-maker/meshpulse.git
cd meshpulse
pip install -e .
```

## Usage

### CLI

```bash
# Inspect a mesh and list issues
meshpulse check bracket.stl

# Repair and decimate to 25% of the original triangle count
meshpulse optimize bracket.stl --repair --target 0.25 -o bracket.opt.stl

# Validate and write a JSON report (non-zero exit code on failure)
meshpulse validate part.obj --report report.json

# Convert between formats
meshpulse convert model.ply model.glb
```

### Python

```python
import meshpulse as mp

mesh = mp.load("bracket.stl")

report = mp.validate(mesh)
print(report.summary())

if not report.is_watertight:
    mesh = mp.repair(mesh, fill_holes=True)

mesh = mp.optimize(mesh, target=0.25, max_deviation=0.05)
mp.save(mesh, "bracket.opt.stl", binary=True)
```

## Roadmap to v2.0

- [ ] Native STEP / IGES import with configurable chord tolerance
- [ ] Parallel batch processing of whole folders
- [ ] Rust core for hot paths and a WASM-based browser viewer

## Contributing

Contributions are welcome — bug reports, feature ideas, docs and code.

1. Fork the repository and create a branch: `git checkout -b feature/my-change`
2. Install dev dependencies: `pip install -e ".[dev]"`
3. Run the tests and linters: `pytest` and `ruff check .`
4. Commit with a clear message and open a pull request describing the change.

Please open an issue first for larger changes so we can discuss the approach. Be kind and constructive in all discussions.

## License

MeshPulse is released under the [MIT License](LICENSE).

Maintained by 2 volunteer developers.
