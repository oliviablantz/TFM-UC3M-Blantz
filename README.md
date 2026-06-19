# TFM Code: Commercial Diversity and Urban Privilege in Madrid

This holds the code for my replication and extension of Gómez-Varo et al. (2024),
applied to Madrid, as my Master's Thesis in Computational Social Science at UC3M.

## Repository structure

```
thesis-project/
├── thesis-project.Rproj        
├── README.md
├── SESSIONINFO.txt              # exact R + package versions used
├── TFM_PIPELINE_BLANTZ.qmd      # 1. builds the dataset
├── TFM_MODELING_BLANTZ.qmd      # 2. models & clusters
├── TFM_APPENDIX_BLANTZ.qmd      # 3. tables & figures
├── outputs/
│   ├── parks_osm.rds            # cached OSM query (see note 3)
│   └── streets_osm.rds          # cached OSM query (see note 3)
└── DATA/                        # must be downloaded from Zenodo (see below)
```

## 1. Get the data

The `DATA/` folder is archived separately on Zenodo due to its size.

1. Download `DATA.zip` from Zenodo: **https://doi.org/10.5281/zenodo.20752073**
2. Unzip it into the **project root** so that the folder `./DATA/` sits next to the
   `.qmd` files and the `.Rproj`. 

## 2. Set up the R environment

Requires **R ≥ 4.2** and the system libraries **GDAL, GEOS, and PROJ** (needed by
`sf`, `spdep`, `spatialreg`, `GWmodel`). 

The exact package versions used to produce the thesis results are recorded in
`SESSIONINFO.txt`.

## 3. Run the scripts in order


1. `TFM_PIPELINE_BLANTZ.qmd`
2. `TFM_MODELING_BLANTZ.qmd` 
3. `TFM_APPENDIX_BLANTZ.qmd`

## Notes

1. **Catastro parsing.** The pipeline reads the gzipped Catastro file
   (`DATA/catastro/28_U_23012026_CAT/28900U_23012026.CAT.gz`) directly and streams
   it in chunks, so no manual unzip is needed.

2. **`outputs/` is created automatically** 

3. **OpenStreetMap.** Parks and streets were queried live from the Overpass API and
   saved to `outputs/parks_osm.rds` and `outputs/streets_osm.rds`. They are uploaded here for to make results replicable. 
