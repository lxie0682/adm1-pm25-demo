# From gridded PM2.5 to regional exposure

## SQL practise (ongoing)
[SQL analysis](sql/sql_analysis.ipynb)

## Sample Map
[![Global seasonal PM2.5](figures/seasonal_pm25_2015_2024.png)](figures/seasonal_pm25_2015_2024.png)

**Global seasonal variation in fine-particle pollution.** 
Global seasonal variation in fine-particle pollution. A QGIS map of population-weighted PM2.5 across 3,662 first-level administrative regions. Each panel averages one calendar month (January, April, July, October) over 2015–2024, which shows how exposure shifts with the seasons. It uses an Equal Earth projection so regions keep their true relative size, and fixed color classes anchored to the WHO guideline (5 µg/m³) and interim targets. A callout follows Abuja, Nigeria, where January exposure is about 3.5 times July's during the dry, dusty Harmattan season.

*Data: V6.GL.03 PM2.5, World Global 2015-2030 R2025A Population, GADM 4.1 boundaries. 
Map: Lu Xie.*

> This map was produced with the full research pipeline at MIT CS3
> (population-weighted, 3,662 regions). The raw global data aren't
> included here; the demo below walks through the same method on one region.

## Demo: California 2024 (area-weighted)
### From a PM2.5 grid to a California state average

California’s **2024 area-weighted mean PM2.5 concentration was 6.1139 µg/m³**. This notebook shows how I calculated that value from a grid of annual fine particulate matter concentrations. It uses California as one example of a first-level administrative region (ADM1).

[Open the California notebook and see the map](demo/california_pm25_2024.ipynb)

### How the average works

A grid cell on the state border may lie partly outside California. I clip each cell to the state boundary and measure the area of the piece inside the state. That area is the cell’s weight.

I multiply each valid concentration by its overlap area, add those products, and divide by the total valid overlap area. Cells with missing concentrations contribute to neither sum. In the 2024 calculation, **409,583.9 km²** contributed to the mean. The result describes concentrations across California’s area. Estimating average exposure per resident requires population weights.

### Run the California example

You’ll need two local inputs:

- The **2024 global annual PM2.5 NetCDF** from the CNN V6.GL.03 product on its 0.1° grid. The notebook reads the `PM25` variable.
- A **GADM 4.1 ADM1 GeoPackage** with the California boundary. The example selects California using `VARNAME_1 = CA|Calif.`. If your GeoPackage has multiple layers, set `boundary_layer` in the notebook’s CONFIG cell.

From the repository folder, run these commands if you need a new Conda environment:

```bash
conda create -n adm1-demo -c conda-forge python=3.11 jupyterlab xarray netcdf4 geopandas pyogrio shapely pyproj numpy matplotlib
conda activate adm1-demo
jupyter lab demo/california_pm25_2024.ipynb
```

Run the cells from top to bottom. Enter the two file paths when prompted. The notebook builds the overlap weights, checks the result against the California benchmark, and draws the map. The calculation functions are in [aggregation.py](demo/aggregation.py).

