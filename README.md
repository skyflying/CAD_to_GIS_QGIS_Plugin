# CAD to GIS Converter (QGIS Plugin)

**Convert DXF/DWG to GIS layers — fast, reliable, and Processing-free.**  
This plugin adds a menu entry in QGIS that opens a clean dialog for CAD→GIS conversion with a live **Layer Preview**. It supports per-instance block-preserving merge, reprojection, and export to GPKG or Shapefile.

> **QGIS:** 3.22+ (tested on 3.28 LTR)  
> **Python:** 3.9+ (uses QGIS-bundled Python on Windows)

---

## ✨ Features

- **DXF & DWG support**
  - DWG is auto-converted to a temporary DXF (via your local ODA/LibreDWG tools) before parsing.
- **Layer Preview**
  - Scan CAD layers before running; multi-select or check and one-click copy to the CSV field.
- **Block handling (per-instance)**
  - `keep-merge` (preserve blocks, merge lines, polygons, points) or `explode`.
- **Automatic XY(Z) fields**
  - If OGR exposes block transform attributes on points, these are also copied (`Angle`, `Rotation`, `ScaleX`, `ScaleY`, `ScaleZ`).
- **Reprojection and PRJ writing**
  - Target EPSG (optional) triggers reprojection.
- **Flexible outputs**
  - Write to **GeoPackage (GPKG)** or **ESRI Shapefile**; optionally auto-load into the project.

---

## 🚀 Quick Start

1. **Plugins → CAD to GIS Converter**.
2. **Input CAD**: choose a `.dxf` or `.dwg`.
3. Click **Scan Layers** to populate the **Layer Preview** list.  
   Select or check layers → **Copy selected from preview** (leave empty to include all).
4. Set **Source EPSG** and optional **Target EPSG**.
5. Choose **Block handling** (`keep-merge` / `explode`) and **Line-merge tolerance** (default `0.0`).
6. Choose **Output driver** (GPKG/SHP) and an **Output path**.
7. (Optional) **Overwrite existing** / **Load outputs into project**.
8. Click **Run**. Progress and a clickable summary appear in the log pane.  
   Look for `_BLK_PT`, `_BLK_LN`, `_BLK_PY` outputs if blocks are present.

---

## 🧰 Parameters

| Option | Description |
|---|---|
| **Input CAD (DXF/DWG)** | Source CAD file. DWG is auto-converted to a temporary DXF. |
| **Layer names (CSV)** | Filter by layer names (comma-separated). Leave empty for all. |
| **Source EPSG** | EPSG code of the input CAD CRS (e.g., `3826`). |
| **Target EPSG (optional)** | Reproject outputs; leave blank to keep source CRS. |
| **Block handling** | `keep-merge` (per-instance preserve + merge) or `explode`. |
| **Line-merge tolerance** | Merge tolerance in layer units. **Default: `0.0`**. |
| **Output driver** | `GPKG` or `ESRI Shapefile`. |
| **Output path** | GPKG: a `.gpkg` file; SHP: a folder to contain `.shp` layers. |
| **DWG converter preference** | Hint for DWG→DXF backend: `auto` / `oda` / `libredwg`. |
| **DXF version for DWG conversion** | e.g., `ACAD2013` (default). |
| **Overwrite existing** | Replace existing outputs. |
| **Load outputs into project** | Add results to the current QGIS project. |

---

## 🗂 Loading results

With *Load outputs into project* on, the converted layers are added to **one layer group** (named after the CAD file, or a name you enter) at the top of the Layers panel — points above lines above polygons — so they don't mix with your existing layers. Untick *Add loaded layers to a group* for the old behaviour. The Processing algorithm has the same options (`USE_GROUP`, `GROUP_NAME`).

## 🧩 Single layer per geometry type

Tick *Single layer per geometry type* (Processing: `SINGLE_PER_GEOM`, batch tool: `--single-layer`) to get just three layers — `points`, `lines`, `polygons` — instead of one layer per CAD layer. The CAD layer is kept in the `cad_layer` field, and `feat_kind` tells normal geometry (`GEOMETRY`) apart from TEXT/MTEXT annotation points (`TEXT`) and block-attribute points (`BLOCK`). Thanks to @Oisin-JK (PR #6).

## 📦 Requirements & compatibility

- **QGIS 3.22 – 4.x** (Qt5 and Qt6).
- Python packages inside QGIS's Python: **geopandas, pandas, shapely, pyproj, pyogrio (or fiona)**; **ezdxf** recommended (without it the GDAL/OGR pipeline is used).
  QGIS does not ship geopandas. The plugin still loads, shows *Python: ✖ Missing …* and offers **Install Python packages…** (pip `--user`, Windows/macOS, after confirmation).
  Manual install: *OSGeo4W Shell* → `python -m pip install geopandas ezdxf`, then restart QGIS. Linux: `sudo apt install python3-geopandas python3-ezdxf`.

## 🚀 Release

`python tools/make_release_zip.py` → `dist/cad_to_gis_convert-<version>.zip` (single top folder `cad_to_gis_convert`, the plugin id on plugins.qgis.org). Bump `version` in `metadata.txt` first — every upload needs a new version.

## 📐 DWG support (no ODA required)

DWG files are opened through an automatic fallback chain:

| Order | Reader | Install | Notes |
|---|---|---|---|
| 1 | **ODA File Converter** | user installs it ([download](https://www.opendesign.com/guestfiles/oda_file_converter)) | Best quality. ODA states non-members may use it for **non-commercial purposes only** — check the licence for company use. |
| 2 | **LibreDWG** (`dwg2dxf`) | one-click **Download LibreDWG** (Windows, ~12 MB, GPL-3.0) or your package manager | Stored in `%APPDATA%\CAD_to_GIS\libredwg`. Newer entity types may be less complete than ODA. |
| 3 | **GDAL CAD driver** | built into GDAL/QGIS | **DWG R2000 (AC1015) only**; blocks are not merged, hatches/splines may be missing. |
| — | none | — | A dialog explains the options (download LibreDWG / set ODA path / save as DXF). |

The UI shows which reader is active (**DWG reader** status) and offers *Set ODA path…*, *Download LibreDWG*, *ODA download page* and *Re-detect*.
Tool paths are remembered in `dwg_tools.json` in the first writable settings folder: Windows `%APPDATA%\CAD_to_GIS`, macOS `~/Library/Application Support/CAD_to_GIS`, Linux `~/.config/CAD_to_GIS` (fallbacks: `~/.cad_to_gis`, then a temp folder). Shared by the standalone app and the QGIS plugin.
Behind a proxy/firewall, download `libredwg-<ver>-win64.zip` manually from <https://github.com/LibreDWG/libredwg/releases>, unzip it into `%APPDATA%\CAD_to_GIS\libredwg\` and press *Re-detect*.

## 🔍 How It Works

- **DXF** is read directly with `ezdxf` (if available).
- **DWG** is converted to a temporary DXF via `dwg_support.py` (ODA or LibreDWG) and processed as DXF; without either, DWG R2000 is read directly with GDAL's CAD driver.
- `conversion_service.py` handles parsing, per-instance block handling, optional merging, reprojection, attribute enrichment, and writing outputs.
- The plugin **does not** use QGIS Processing; it calls your services directly to avoid `createInstance()` issues.

---

## 🤝 Contributing

Issues and PRs are welcome.  
Made by **Mingyi Hsu**

---

## 🙌 Acknowledgements

- [`ezdxf`](https://github.com/mozman/ezdxf)
- ODA / LibreDWG tools
- QGIS community
