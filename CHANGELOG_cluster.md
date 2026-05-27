# Changelog

## [1.0.0] — 2026-05-27

### Initial release
- Step 1: Small blob removal using connected component labeling (8-connectivity)
- Step 2: Thin line / connecting pixel removal via elongation + fill ratio rules
- Step 3: Edge-only pixel removal via binary erosion/dilation interior test
- Tile + halo strategy for large raster processing (default 4096 px tile, 32 px halo)
- LZW-compressed, tiled GeoTIFF output with BIGTIFF support
- Configurable target classes, thresholds, and tile size
