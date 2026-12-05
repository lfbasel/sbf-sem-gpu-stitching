# SBF-SEM GPU tile stitching

A GPU-accelerated tile-stitching and alignment pipeline for **Serial Block-Face
Scanning Electron Microscopy (SBF-SEM)** volumes. It assembles each imaging plane
from its overlapping tiles, aligns the planes in Z, and writes a Z-coherent image
stack per cluster — entirely on the GPU, in a single pass.

![Alignment pipeline](docs/fig_pipeline_alignment.png)

## What it does

The pipeline runs six stages, each profiled:

1. **Load & select** — read the tiles (named `..._t####_s#####.ome.tif`, where `t`
   is the grid position and `s` the Z plane) and select the planes to process.
2. **Cluster detection** — group tiles that are connected in 3D into separate
   clusters; each cluster is stitched on its own minimal canvas (bounding box +
   padding) and exported to its own sub-folder.
3. **XY placement (SIFT + MST)** — SIFT feature matching (Kornia, on GPU) on the
   tile overlap bands gives a shift per seam; a minimum spanning tree propagates
   the most reliable shifts to place every tile.
4. **Block-jump correction** — after placing each plane it is compared to the
   previous plane's corrected placement. A tile or block whose plane-to-plane
   motion departs from the global Z drift by more than a threshold is re-anchored
   on its last good position carried by that drift, so a feature-poor overlap band
   can no longer snap a block to a wrong spot for a single plane. The global drift
   is estimated from a strict core of stable tiles, so a jump cannot bias it.
5. **Global Z alignment** — SIFT between whole stitched planes gives a sub-pixel
   cumulative drift (least-squares fit, equivalent to Fiji's `TranslationModel2D`).
6. **Export** — each cluster is written as a Z-coherent TIFF stack
   (`cluster_XX_s#####.tif`).

## Requirements

- An NVIDIA GPU with CUDA (developed on RTX 4500 Ada, 24 GB, CUDA 12.4).
- Python 3.10+ with the packages in [`requirements.txt`](requirements.txt).

The notebook stops early with a clear message if CUDA is not available.

```bash
pip install -r requirements.txt
```

`torch` / `kornia` should be installed to match your CUDA toolkit; see the
[PyTorch install guide](https://pytorch.org/get-started/locally/) if the pinned
build does not match your system.

## Usage

Open [`stitching_GPU_v12.ipynb`](stitching_GPU_v12.ipynb) in Jupyter and set the
parameters in the **Parameters** cell:

- `tiles_path`, `outdir`, `logdir` — input tiles, output folder, shift log.
- `grid`, `grid_shape` — the list of tile indices and the `(rows, cols)` layout.
- `z_slices`, `z_mode` — which planes to process.
- `img_h`, `img_w`, `overlap_v`, `overlap_h`, `padding` — tile geometry.
- `jump_thresh_px` — a tile whose plane-to-plane motion deviates from the global
  drift by more than this (px) is treated as a snapped block and re-anchored.
  Chosen so that genuine jumps (tens to hundreds of px) are caught while ordinary
  SIFT noise on a healthy seam (~2–4 px) is left alone.
- `drift_core_px` — the global drift is estimated only from tiles within this
  distance of consensus, so a large jump cannot bias the estimate.
- Z-alignment knobs: `z_align`, `z_sift_maxsize`, `z_num_features`, `z_ratio`.

Run the cells top to bottom. A per-plane shift log is written to `logdir`, and the
last two cells provide a seam-level diagnostic to locate any residual discontinuity.

## Output

- `outdir/cluster_XX/cluster_XX_s#####.tif` — the Z-aligned stack for each cluster.
- `logdir` (`zalign_shifts.txt`) — per-plane Z shifts, number of reliable XY seams,
  and any re-anchored tiles.

## License

MIT — see [LICENSE](LICENSE).
