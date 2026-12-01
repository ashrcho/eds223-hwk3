# EDS 223 - Assignment 3 - Prioritizing potential marine aquaculture on the US West Coast
![Oysters from Cancale, France](https://commons.wikimedia.org/wiki/Special:FilePath/Huitres_Cancale.jpg)

*Photo: Myrabella / Wikimedia Commons, CC BY-SA 3.0*

This repository contains a spatial analysis project that determines which Exclusive Economic Zones (EEZs) on the West Coast of the United States are best suited for marine aquaculture of oysters and the Japanese carpet shell (*Ruditapes philippinarum*), based on each species' suitable range of sea surface temperature and depth.

The analysis averages sea surface temperature from 2008 to 2012, resamples bathymetry data to match it, identifies grid cells that satisfy both conditions and totals the suitable area within each EEZ. The workflow is generalized into a function that takes a species' temperature range, depth range and name, then returns a map of suitable area by EEZ.

## Repository Structure
```
west-coast-aquaculture-suitability/
├── README.md
├── aquaculture_analysis.qmd
├── .gitignore
└── data/
    ├── average_annual_sst_2008.tif
    ├── average_annual_sst_2009.tif
    ├── average_annual_sst_2010.tif
    ├── average_annual_sst_2011.tif
    ├── average_annual_sst_2012.tif
    ├── depth.tif
    ├── wc_regions_clean.dbf
    ├── wc_regions_clean.prj
    ├── wc_regions_clean.shp
    └── wc_regions_clean.shx
```
Note: the data folder was not included in this repository due to its size.

## Data Access

1. **Sea surface temperature:** Average annual sea surface temperature rasters for 2008 to 2012 (`average_annual_sst_*.tif`), originally generated from NOAA's 5km Daily Global Satellite Sea Surface Temperature Anomaly v3.1. Used to find areas within each species' temperature range.

2. **Bathymetry:** Ocean depth raster from the General Bathymetric Chart of the Oceans (GEBCO) (`depth.tif`). Used to find areas within each species' depth range.

3. **Exclusive Economic Zones:** Maritime boundaries off the US West Coast from Marineregions.org (`wc_regions_clean.shp` and its supporting files). Used to total and compare suitable area by region.

The data was provided by the EDS 223 teaching team. To reproduce the analysis, download it, unzip it and place the files in a `data` folder at the top level of the repository.

## Authors and Contributors
- [Ashwin Chockkalingam](https://github.com/ashrcho)

## References/Acknowledgements
- **Sea surface temperature:** NOAA Coral Reef Watch. *Daily Global 5km Satellite Sea Surface Temperature Anomaly, Version 3.1*. https://coralreefwatch.noaa.gov/product/5km/

- **Bathymetry:** GEBCO Compilation Group (2022). *GEBCO_2022 Grid*. https://doi.org/10.5285/e0f0bb80-ab44-2739-e053-6c86abc0289c

- **Exclusive Economic Zones:** Flanders Marine Institute. *Marine Regions*. https://www.marineregions.org/

- **Species information:** FAO (2009). *Ruditapes philippinarum*. In Cultured Aquatic Species Fact Sheets. Text by Goulletquer, P. https://www.fao.org/fishery/docs/CDrom/aquaculture/I1129m/file/en/en_japanesecarpetshell.htm

- **Species information:** SeaLifeBase. *Ruditapes philippinarum* species summary. https://www.sealifebase.ca/summary/Ruditapes-philippinarum.html

- **Background:** Gentry, R. R., Froehlich, H. E., Grimm, D., Kareiva, P., Parke, M., Rust, M., Gaines, S. D., & Halpern, B. S. (2017). Mapping the global potential for marine aquaculture. *Nature Ecology & Evolution*, 1, 1317-1324.

- **Assignment:** Developed for EDS 223 (Geospatial Analysis and Remote Sensing) by Ruth Oliver, UC Santa Barbara.
