# UAV Tools engine catalog

[Desktop releases](https://github.com/muq9738/uav-tools-releases/releases/latest) · [Engine downloads](https://github.com/muq9738/uav-tools-engines/releases) · [Machine-readable index](catalog.json)

Use the component tag and platform below. Each mirrored release includes the upstream license and SHA256SUMS. A GitHub “Latest” badge applies to one component only. Upstream links point to the original distributor.

| Category | Component | Distribution and compatibility |
| --- | --- | --- |
| Python setup | [uv 0.13.15](https://github.com/muq9738/uav-tools-engines/releases/tag/uv-0.13.15) | Mirror · Windows x64 and Apple Silicon · MIT |
| Photo processing | [Python](https://www.python.org/), [pycolmap](https://pypi.org/project/pycolmap/), [OpenCV](https://pypi.org/project/opencv-python-headless/), NumPy, Pillow, SciPy, pyproj, plyfile | Python packages · see [base requirements](requirements.txt) |
| Camera alignment and depth | [COLMAP 4.2.1](https://github.com/colmap/colmap/releases/tag/4.2.1) | Upstream · Windows x64 CUDA archive · verify against catalog.json |
| Dense reconstruction and texturing | [OpenMVS](https://github.com/cdcseacave/openMVS), [texrecon](https://github.com/nmoehrle/mvs-texturing) | Optional upstream tools · review their respective licenses |
| Portable Gaussian training | [Brush CLI](https://github.com/ArthurBrussee/brush) | Bundled in supported desktop builds or imported locally · CLI 1.x |
| NVIDIA training | [gsplat 1.5.3](https://github.com/muq9738/uav-tools-engines/releases/tag/gsplat-1.5.3-pt24cu124) | Mirror · Windows x64 CPython 3.10 wheel · Apache-2.0 |
| GPU runtime | [PyTorch 2.4.1+cu124](https://download.pytorch.org/whl/cu124/torch/), [NVIDIA drivers](https://www.nvidia.com/Download/index.aspx) | Upstream · required for the mirrored gsplat build · [CUDA requirements](requirements-cuda.txt) |
| Semantic segmentation | [ONNX Runtime](https://onnxruntime.ai/), [Transformers](https://github.com/huggingface/transformers) | Optional upstream runtimes · obtain model weights separately |
| Geospatial data and media | [GDAL](https://gdal.org/), [PROJ](https://proj.org/), [OpenSceneGraph](https://github.com/openscenegraph/OpenSceneGraph), [FFmpeg](https://ffmpeg.org/) | Desktop runtime components vary by platform and build |
| Interactive preview | [Three.js](https://threejs.org/), [Spark](https://sparkjs.dev/), [CesiumJS](https://cesium.com/platform/cesiumjs/) | Web viewer dependencies |
| Quality evaluation | [Node.js](https://nodejs.org/), [Chrome](https://www.google.com/chrome/), [scikit-image](https://scikit-image.org/) | Development tools for rendering and image comparisons |

## Verification

Compare the downloaded file with `sha256` in the index using `Get-FileHash -Algorithm SHA256` on Windows or `shasum -a 256` on macOS. Keep the COLMAP archive directory structure intact. The gsplat wheel is specific to the Python and PyTorch versions listed above. Requirements files describe dependencies and do not contain the wheels or GPU drivers.
