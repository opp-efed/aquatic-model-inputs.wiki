# Preprocessing Workflow

## Overview

This workflow generates the input files required to run the SAM and PWC aquatic pesticide models.

The numbers at the start of each script name (e.g. **1**_process_ssurgo.py) indicate the order in which the scripts must be executed. Scripts beginning with a **1** depend on the outputs of those ending with a **0**, and so on.

## 0_generate_weather.py

### Description

Takes daily weather data at varying resolutions.  Interpolates coarser datasets to match higher resolution datasets, and writes to a 3-d memory-mapped array (a Weather Cube) with dimensions for site, date, and variable (eg precip, temp, wind).  Also creates a text file containing the grid_id and lat/long of all the sites.

### Inputs
* NetCDF weather files

### Outputs
* Memory-mapped Weather Cube
* .csv weather sites table

## 0_condense_tables.py

### Description

Extracts relevant data from SSURGO and NHD Plus and stores them in custom table formats for reading by downstream routines.

### Inputs
* Raw SSURGO dataset
* Raw NHD Plus dataset

### Outputs
* 2 .csv SSURGO files for each state: _horizon.csv and _params.csv
* .npz compressed NumPy table for each NHD region

### Notes
The NHD Plus output file is a table with headers that can be read directly into a Pandas dataframe with pd.DataFrame(**np.load(filename)).  The decision was made not to compress the SSURGO files because the SAM development team was examining them in Excel as part of the QA process.

## 1_generate_hydro_files.py

### Description

Processes NHD Plus data to generate 3 types of files: a **flow file**, which contains formatted daily flows from the EROM dataset indexed by Comid, a **lake file** which contains data on reservoir outlets and residence times, and a **Navigator** file, which is used to delineate drainage areas in the model.

### Inputs
* Custom NHD Plus dataset (from 0_condense_tables.py)
* Lake Morphometry tables (Hollister et al)

### Outputs
* Flow, Lake, and Navigator files for each NHD Plus region

## 1_prepare_spatial.py

### Description

Two primary functions:
1. Takes raw input rasters from input datasets, and projects and aligns them. This ensures a clean overlay for generating combinations.
2. Creates a zone raster for the weather grid and overlays the grid onto other vector datasets in order to create a geographical link between scenarios and certain variables (state/county, anetd, rainfall).

### Inputs
* CDL rasters
* NHD Plus rasters
* Weather grid table (.csv)
* SSURGO raster
* State/county shapefile
* Anetd shapefile
* Rainfall shapefile

### Outputs
* Projected CDL rasters
* Projected NHD Plus rasters
* Projected Weather grid raster
* Projected SSURGO raster
* Weather Grid Params table

### Notes
This is the only script in the stack to use the ArcPy module.  Future updates may convert this to GDAL/OGR 

## 1_process_ssurgo.py

### Description

Processes SSURGO soil data for use by selecting a component for each map unit, converting units, calculating USLE parameters, depth weighting, and assigning horizon data to map units.

### Inputs
* 2 .csv SSURGO files for each state: _horizon.csv and _params.csv

### Outputs
* .csv aggregated processed soil table for each NHD region
* .csv unaggregated processed soil table for each NHD region
* .csv aggregation key for each NHD region
* .csv qc file for each NHD region

### Notes

Runs one set of output with aggregation for SAM, and another set that is unaggregated for PWC

## 2_spatial_overlay.py

### Description

Performs a GIS overlay of the catchment, soil, land cover, and weather grid rasters, return a set of unique combinations and corresponding areas.

### Inputs
* Projected CDL rasters
* Projected NHD Plus rasters
* Projected Weather grid raster
* Projected SSURGO raster

### Outputs
* .npz compressed Combinations table

### Notes
Combinations table can be read directly into a Pandas dataframe with pd.DataFrame(**np.load(filename)).

This script uses some custom GIS functionality developed using GDAL/NumPy in order to increase processing times and alleviate the need to use a separate Python kernel.

## 3_scenarios_and_recipes.py

### Description

Creates Recipe and Scenario Tables from a Combinations table and other relational data tables.

### Inputs
* Combinations file
* Custom NHD file
* Custom SSURGO file
* Crop parameters table
* Curve number table
* Crop dates table
* Met station parameter table

### Outputs
* .csv scenario matrix for each region/year for SAM (aggregated soils)
* .csv scenario matrix for each region/year for PWC (unaggregated soils)
* .npz compressed recipe matrix for each region/year

### Notes

Recipe file contains a scenario id and corresponding area for all scenarios, as well as a map indicating which rows of the matrix correspond to which catchment.

## 4_select_pwc_inputs.py

### Description

Randomly selects rows from the Scenario Matrix stratified by gen class, then selects corresponding weather station files and extracts into tables.

### Inputs
* Scenario matrices
* Metfile array

### Outputs
* .csv scenario matrix for each region/year for PWC (unaggregated soils), confined to sample size
* .csv metfile for each weather grid included in the scenario selection