# 🧹 Classified Raster Post-Processing — Cluster & Line Pixel Removal

**Author:** Imran Tarafdar | Remote Sensing Analyst  
**Contact:** tarafdarimranali@gmail.com | [LinkedIn](https://linkedin.com/in/imran-tarafdar) | [Portfolio](https://tarafdarimranali.github.io)

---

## Overview

A tile-based post-processing script that **cleans noise from classified rasters** by removing:

1. **Small isolated pixel clusters** — blobs smaller than `N×N` pixels (salt-and-pepper noise)
2. **Thin line / connecting pixels** — narrow elongated features (boundary artefacts, road-following misclassifications)
3. **Edge-only pixels** — pixels that survive erosion tests, indicating they are thin shells with no interior mass

Designed for large-area classified rasters (Chhattisgarh Rabi 2025–26 and similar) where raw RF or SVM outputs contain spurious single-pixel detections and thin line artefacts along field boundaries.

---

## How It Works

For each **target class**, three sequential cleaning steps are applied per tile:

```
Input Classified Raster
        │
        ▼
┌─────────────────────────────────────────────────┐
│  For each target class:                         │
│                                                 │
│  STEP 1 — Small blob removal                   │
│  • Label connected components (8-connectivity) │
│  • Remove blobs with area < min_pixels          │
│                                                 │
│  STEP 2 — Thin line removal                    │
│  • Re-label remaining components               │
│  • For each component compute:                 │
│      thickness  = min(height, width)           │
│      elongation = max(h,w) / thickness         │
│      fill_ratio = area / (h × w)               │
│  • Remove if: thickness ≤ 3 AND               │
│    (elongation ≥ 7 OR fill_ratio ≤ 0.25)       │
│                                                 │
│  STEP 3 — Interior test (erosion/dilation)     │
│  • Erode mask → dilate back 3× → reconstruct  │
│  • Remove pixels that disappear (edge-only)    │
└─────────────────────────────────────────────────┘
        │
        ▼
  Output Cleaned GeoTIFF (LZW, tiled, BIGTIFF)
```

### Tile + Halo Strategy

To avoid edge artefacts at tile boundaries, each tile is read with an
overlapping **halo** (default 32 px). Only the core tile is written to output —
the halo is used only for context during processing.

```
┌──────────────────────────────┐
│  halo (32px context border)  │
│  ┌────────────────────────┐  │
│  │   core tile (4096px)   │  │
│  │   ← written to output  │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
```

---

## Requirements

```bash
pip install -r requirements.txt
```

Or with conda:

```bash
conda env create -f environment.yml
conda activate rf_crop_class
```

---

## Configuration

Edit the **USER INPUTS** block at the top of the script:

```python
# ── Input / Output paths ────────────────────────────────────────
input_raster  = r"path/to/classified_input.img"
output_raster = r"path/to/cleaned_output.tif"

# ── Target classes to clean (pixel values in classified raster) ──
target_classes = [3, 41, 4, 16]   # Edit to match your class codes

# ── Small blob threshold ─────────────────────────────────────────
pixel_window = 4                   # Minimum blob = 4×4 = 16 pixels
min_pixels   = pixel_window * pixel_window

# ── Thin line detection rules ────────────────────────────────────
max_thickness_pixels = 3           # Max thickness to flag as line
min_elongation_ratio = 7           # Elongation ratio to flag as line
max_fill_ratio       = 0.25        # Fill ratio to flag as line

# ── Tile processing settings ─────────────────────────────────────
tile_size = 4096                   # Larger = fewer reads (use 2048 if RAM limited)
halo      = 32                     # Context border to avoid tile edge artefacts

# ── Background / NoData value ────────────────────────────────────
background_value = 0
```

---

## Usage

```bash
python clusters_of_pixel_neighbourhood_line_removal.py
```

No command-line arguments needed — all settings are in the USER INPUTS block.

---

## Outputs

| File | Description |
|------|-------------|
| `*_REMOVE_UNWANTED_AREA.tif` | Cleaned classified raster (same CRS, same pixel values) |

- Output is a **GeoTIFF** with LZW compression and tiled storage (QGIS/ArcGIS ready)
- `BIGTIFF=YES` enabled for rasters > 4 GB
- Same CRS, transform, and dtype as input

---

## Parameters Guide

| Parameter | Default | Effect |
|-----------|---------|--------|
| `pixel_window` | 4 | Blobs smaller than 4×4 px are removed |
| `max_thickness_pixels` | 3 | Features thinner than 3 px are candidates for removal |
| `min_elongation_ratio` | 7 | Features 7× longer than wide are flagged as lines |
| `max_fill_ratio` | 0.25 | Features filling < 25% of their bounding box are flagged |
| `tile_size` | 4096 | Tile width/height in pixels — reduce to 2048 if RAM is limited |
| `halo` | 32 | Context border in pixels — increase if artefacts appear at tile edges |

### Tuning tips
- **Too much removed?** → Increase `min_elongation_ratio` (e.g. 10) or `max_thickness_pixels` (e.g. 5)
- **Not enough removed?** → Decrease `min_elongation_ratio` (e.g. 5) or increase `max_fill_ratio` (e.g. 0.35)
- **RAM issues?** → Reduce `tile_size` to 2048 or 1024
- **Artefacts at tile edges?** → Increase `halo` to 64

---

## Applied To

This script was applied to Chhattisgarh Rabi 2025–26 classification outputs (Bastar district) to clean boundary artefacts introduced during RF classification of field-boundary priority pixels.

---

## Dependencies

```
numpy
rasterio
scipy
```

---

## Related Scripts

- [`Random_Forest_Advanced.py`](../rf-crop-classification) — upstream RF classification that produces the input raster for this script

---

## License

MIT License — free to use, modify, and distribute with attribution.
