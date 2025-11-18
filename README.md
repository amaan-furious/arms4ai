# 🌐 Raster Tile Mosaicing --- Cloudless Mosaic

*A complete geospatial data processing pipeline for generating a
seamless cloudless mosaic*

------------------------------------------------------------------------

## 📌 Objective

To merge multiple georeferenced satellite raster tiles into a single
**seamless, cloudless, georeferenced mosaic**, created through
reprojection, resampling, cloud masking, and GDAL-based streaming
merging.

------------------------------------------------------------------------

## 📂 Project Workflow

### 1️⃣ Install Dependencies & Download Dataset

-   Install **GDAL**, raster libraries, Python dependencies\
-   Download 1.3 GB dataset\
-   Unzip into workspace

```{=html}
<!-- -->
```
    apt-get update && apt-get install gdal-bin libgdal-dev
    pip install rasterio rioxarray geopandas matplotlib pillow numpy rasterstats tqdm
    wget DATA_URL
    unzip data.zip

------------------------------------------------------------------------

### 2️⃣ List & Validate Input GeoTIFF Tiles

-   Collect all tiles\
-   Validate CRS, resolution, bounds, datatype\
-   Quick RGB preview of first tile

------------------------------------------------------------------------

### 3️⃣ Reproject & Resample Tiles (Standardization)

All tiles standardized to:

✔ **CRS:** EPSG:3857\
✔ **Resolution:** 1.21 m/pixel\
✔ **Datatype:** uint8

Ensures alignment before mosaicing.

------------------------------------------------------------------------

### 4️⃣ Cloud Masking (Improved Cloud Detection)

Pipeline:

-   Normalize RGB\
-   Compute brightness & saturation\
-   Threshold + morphological cleaning\
-   Set cloud pixels as nodata\
-   Save compressed cloud-masked tiles

------------------------------------------------------------------------

### 5️⃣ Create Seamless Mosaic (GDAL VRT + Translate)

Steps:

    gdalbuildvrt cloudless_mosaic.vrt -input_file_list tiles_list.txt
    gdal_translate -co COMPRESS=LZW -co TILED=YES -co BIGTIFF=IF_SAFER cloudless_mosaic.vrt cloudless_mosaic.tif

✔ Handles large datasets\
✔ Smart overlap blending\
✔ Efficient streaming

------------------------------------------------------------------------

### 6️⃣ Generate Preview Outputs

-   `cloudless_mosaic_preview.png`\
-   `cloudless_mosaic_8bit.tif`

------------------------------------------------------------------------

### 7️⃣ Save Metadata & Final Report

**tiles_metadata.csv**\
Contains: - Name\
- CRS\
- Resolution\
- Bounds\
- Bands\
- Datatype

**mosaic_report.txt**\
Includes:

    CRS: EPSG:3857
    Width x Height: 22492 x 21499
    Pixel Size: (1.21, 1.21)
    NoData pixels: 245,481,466

------------------------------------------------------------------------

## 📦 Final Output Files

✔ cloudless_mosaic.tif\
✔ cloudless_mosaic.vrt\
✔ cloudless_mosaic_preview.png\
✔ cloudless_mosaic_8bit.tif\
✔ tiles_metadata.csv\
✔ mosaic_report.txt

------------------------------------------------------------------------

## 🧰 Technologies & Libraries Used

-   GDAL\
-   Rasterio\
-   NumPy\
-   SciPy\
-   Matplotlib\
-   Pillow\
-   TQDM\
-   Geopandas (optional)

------------------------------------------------------------------------

## 📌 Key Features of This Pipeline

-   Automated geospatial mosaic pipeline\
-   Cloud removal via brightness--saturation mask\
-   CRS & resolution standardization\
-   Memory-safe GDAL merge\
-   Fully reproducible output logs\
-   Industry-ready pipeline

------------------------------------------------------------------------

