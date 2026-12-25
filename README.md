# UAV Tools Engine Catalog

[Desktop releases](https://github.com/muq9738/uav-tools-releases/releases/latest) · [Engine downloads](https://github.com/muq9738/uav-tools-engines/releases) · [Machine-readable index](catalog.json)

Use the component tag and platform below. Each mirrored release includes upstream licenses and `SHA256SUMS`. A GitHub “Latest” badge applies to a single component tag only; pick components by tag.

## 1. Real-Scene Mesh & Hybrid Gaussian (`mesh-3dgs`)

Primary production pipeline: textured 3D mesh for planar walls, roofs and ground, combined with localized 3D Gaussians for trees, poles, wires and complex roof details.

| Role | Component | Distribution and compatibility |
| --- | --- | --- |
| Portable Python bootstrap | [uv 0.13.15](https://github.com/muq9738/uav-tools-engines/releases/tag/uv-0.13.15) | Mirror · Windows x64 & Apple Silicon · MIT |
| Photo & hybrid base packages | [Python 3.10](https://www.python.org/), [pycolmap](https://pypi.org/project/pycolmap/), [OpenCV](https://pypi.org/project/opencv-python-headless/), [ModernGL](https://pypi.org/project/moderngl/), NumPy, Pillow, SciPy, pyproj, plyfile | PyPI packages · see [base requirements](requirements.txt) |
| Camera alignment, stereo & Poisson meshing | [COLMAP 4.2.1](https://github.com/colmap/colmap/releases/tag/4.2.1) | Upstream · Windows x64 CUDA archive · BSD-3 / MIT · verify against `catalog.json` |
| Full-resolution multi-atlas texturing | [texrecon 2026.12](https://github.com/muq9738/uav-tools-engines/releases/tag/texrecon-win64-2026.12) | Mirror · Windows x64 portable bundle (BSD-3 + unseen-face fill patch) |
| Hybrid Gaussian CUDA acceleration | [gsplat 1.5.3](https://github.com/muq9738/uav-tools-engines/releases/tag/gsplat-1.5.3-pt24cu124) + [PyTorch 2.4.1+cu124](https://download.pytorch.org/whl/cu124/torch/) | Mirror wheel (Windows x64 CPython 3.10, Apache-2.0) + Upstream PyTorch · see [CUDA requirements](requirements-cuda.txt) |

## 2. Standalone Gaussian Splatting (`3DGS`)

| Role | Component | Distribution and compatibility |
| --- | --- | --- |
| Cross-platform 3DGS trainer | [Brush CLI 1.0+](https://github.com/ArthurBrussee/brush) | Bundled inside supported desktop installers (optional local import) · Apache-2.0 |
| NVIDIA CUDA 3DGS trainer | [COLMAP 4.2.1](https://github.com/colmap/colmap/releases/tag/4.2.1) + [gsplat 1.5.3](https://github.com/muq9738/uav-tools-engines/releases/tag/gsplat-1.5.3-pt24cu124) + [PyTorch 2.4.1+cu124](https://download.pytorch.org/whl/cu124/torch/) | Shared with the `mesh-3dgs` CUDA environment above |

## 3. Bundled Desktop Components & Optional Assets

These components ship directly inside the desktop installers from `muq9738/uav-tools-releases` and do not require separate downloads here:

- **Native photogrammetry & conversion**: `osgb-tiles`, `uav_mesh_polish`, `orbit_visibility`, GDAL, PROJ, OpenSceneGraph, FFmpeg.
- **Zero-Python 3D semantic engine**: `uav-semantic` (C++20 / ONNX Runtime / CoreML). Static aerial semantic model weights (`models_manifest.json`) are imported separately as an optional model pack.
- **Interactive viewers**: Three.js, `gaussian-splat-lite` (Streamed SOG), CesiumJS.

> **Retired**: OpenMVS (AGPL-3.0) has been removed from the pipeline and is no longer part of this catalog.

## Verification

Compare downloaded files with `sha256` in [catalog.json](catalog.json) using `Get-FileHash -Algorithm SHA256` on Windows or `shasum -a 256` on macOS. Keep the COLMAP and texrecon archive directory structures intact. The mirrored `gsplat` wheel targets Windows x64 CPython 3.10 with PyTorch `2.4.1+cu124`.
