# Google Earth Engine: Crop Vegetation Indices for Bangladesh

Jupyter notebooks that use [Google Earth Engine](https://earthengine.google.com/) (via the
[`geemap`](https://geemap.org/) Python package) to map farm locations in Bangladesh and extract
vegetation-index time series (**NDVI** and **EVI**) for them from Landsat 8, MODIS and Sentinel-2
imagery.

The work covers two crops:

- **Tobacco**: farmer locations from a GeoJSON export of farmer records.
- **Jute**: a list of 493 jute land coordinates, for which a 2013 to 2021 NDVI/EVI dataset was built.

All maps are centred on Bangladesh (`[23.834063, 89.398476]`, zoom 7).

## Repository structure

```
.
├── data/
│   ├── raw/
│   │   ├── farmers_dropna_longlat.geojson   # Tobacco farmer records as GeoJSON points (686 features)
│   │   └── Jute_longlat.json                # 493 jute land coordinates as [longitude, latitude]
│   └── extracted/                           # NDVI/EVI time series for the jute coordinates
│       ├── Landsat_ndvi_mean_2013-21.csv
│       ├── Landsat_evi_mean_2014-21.csv
│       ├── Modis_ndvi_mean_2013-21.csv
│       ├── Modis_evi_mean_2013-21.csv
│       ├── Modis_ndvi_mean_2013-21 (Scaled).csv
│       └── Modis_evi_mean_2013-21 (Scaled).csv
├── notebooks/
│   ├── sentinel2_ndvi_drawn_feature.ipynb
│   ├── sentinel2_ndvi_export_geotiff.ipynb
│   ├── farmer_points_clustering.ipynb
│   ├── ndvi_evi_farmer_points.ipynb
│   ├── ndvi_evi_jute_coordinates.ipynb
│   └── land_clusters_2km.ipynb
├── requirements.txt
└── README.md
```

## Notebooks

| Notebook | What it does |
| --- | --- |
| `sentinel2_ndvi_drawn_feature.ipynb` | Opens an interactive map with a satellite basemap. You draw a polygon on the map, and the notebook computes NDVI (`B8`, `B4`) from Sentinel-2 surface reflectance (`COPERNICUS/S2_SR`, 2019) for that area and shows the most recent image. |
| `sentinel2_ndvi_export_geotiff.ipynb` | Same Sentinel-2 NDVI computation for a fixed small polygon, then exports the most recent NDVI image to Google Drive as a GeoTIFF (5 m scale, EPSG:4326) and polls the export task until it finishes. |
| `farmer_points_clustering.ipynb` | Loads the tobacco farmer GeoJSON, strips the record properties, and plots the farmer locations on the map both as an Earth Engine layer and as an `ipyleaflet` `MarkerCluster`. |
| `ndvi_evi_farmer_points.ipynb` | Adds Landsat 8 8-day NDVI/EVI and MODIS NDVI layers for 2017, takes the first 95 farmer points and computes per-point mean NDVI (30 m) and EVI with `geemap.zonal_statistics`. Results are written to `~/Downloads`. |
| `ndvi_evi_jute_coordinates.ipynb` | Builds the jute dataset in `data/extracted/`. Loads the jute coordinates, checks they fall inside Bangladesh's bounding box, then computes per-point mean time series for Landsat 8 NDVI (2013 to 2021) and EVI (2014 to 2021) at 30 m, and MODIS MOD13Q1 NDVI and EVI (2013 to 2021) at 250 m. The MODIS values are also divided by 8000 and saved as the "(Scaled)" CSVs. |
| `land_clusters_2km.ipynb` | Work in progress: loads the jute coordinates and plots them as points, as a starting point for grouping the land into 2 km clusters. |

## Data

### Inputs (`data/raw/`)

- **`farmers_dropna_longlat.geojson`**: a `FeatureCollection` of 686 point features, one per tobacco
  farmer, with the farmer record stored in each feature's `properties`. The notebooks only use the
  point geometry and clear the properties before sending the features to Earth Engine.
- **`Jute_longlat.json`**: a JSON array of 493 `[longitude, latitude]` pairs for jute land.

### Extracted dataset (`data/extracted/`)

Each CSV has one row per jute coordinate (493 rows, in the same order as `Jute_longlat.json`) and
one column per image date, plus a final `system:index` column holding the point's index (0 to 492).
The cell value is the mean index value at that point.

| File | Source collection | Period | Scale | Column format |
| --- | --- | --- | --- | --- |
| `Landsat_ndvi_mean_2013-21.csv` | `LANDSAT/LC08/C01/T1_8DAY_NDVI` | 2013 to 2021, 8-day | 30 m | `YYYYMMDD_NDVI` |
| `Landsat_evi_mean_2014-21.csv` | `LANDSAT/LC08/C01/T1_8DAY_EVI` | 2014 to 2021, 8-day | 30 m | `YYYYMMDD_EVI` |
| `Modis_ndvi_mean_2013-21.csv` | `MODIS/006/MOD13Q1` (NDVI band) | 2013 to 2021, 16-day | 250 m | `YYYY_MM_DD_NDVI` |
| `Modis_evi_mean_2013-21.csv` | `MODIS/006/MOD13Q1` (EVI band) | 2013 to 2021, 16-day | 250 m | `YYYY_MM_DD_EVI` |
| `Modis_*_mean_2013-21 (Scaled).csv` | Same as above, divided by 8000 | | | Same, plus a leading index column |

Landsat values are already on the usual -1 to 1 index scale. The raw MODIS values are stored as
integers, so the "(Scaled)" files divide them by 8000 to bring them roughly onto a 0 to 1 range,
as in the notebook. (MODIS's official scale factor for MOD13Q1 is 0.0001.)

## Setup

1. **Get Earth Engine access.** You need a Google account registered for Earth Engine and a Google
   Cloud project with the Earth Engine API enabled. See the
   [Earth Engine access guide](https://developers.google.com/earth-engine/guides/access).
2. **Create an environment and install the dependencies.** The notebooks were written with Python 3.8.

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. **Authenticate once:**

   ```bash
   earthengine authenticate
   ```

   Newer versions of `earthengine-api` and `geemap` may also need a project id, for example by
   running `ee.Initialize(project="your-project-id")` before creating the map.

## Usage

Start Jupyter from the `notebooks/` folder, because the notebooks read and write data with paths
relative to it (`../data/raw/` and `../data/extracted/`):

```bash
cd notebooks
jupyter notebook
```

Then open a notebook and run the cells in order. The map widget (`geemap.Map`) needs a Jupyter
front end that supports `ipywidgets`.

Notes:

- `sentinel2_ndvi_drawn_feature.ipynb` needs you to draw a shape on the map before running the cell
  that reads `Map.draw_last_feature`.
- `sentinel2_ndvi_export_geotiff.ipynb` writes its GeoTIFF to the root of your Google Drive under
  the task name `test_export`.
- Running `ndvi_evi_jute_coordinates.ipynb` overwrites the CSVs in `data/extracted/`.

## Known limitations

- Some Earth Engine collections used here have since been deprecated, notably the Landsat
  Collection 1 composites (`LANDSAT/LC08/C01/...`) and MODIS collection 6 (`MODIS/006/...`). They
  may no longer load. Their replacements are the Collection 2 Landsat products and `MODIS/061/MOD13Q1`.
- `COPERNICUS/S2_SR` has been superseded by `COPERNICUS/S2_SR_HARMONIZED`.
- `land_clusters_2km.ipynb` stops after plotting the points; the clustering step is not written yet.
