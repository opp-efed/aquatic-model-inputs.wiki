# Preprocessing Workflow

## Overview

The first 8 scripts in the SAM workflow are referred to as the **Preprocessing** tasks, since they are run prior to use of the tool.  This page describes each of the 8 Preprocessing scripts.

The numbers at the start of each script name (e.g. **1**_process_ssurgo.py) indicate the order in which the scripts must be executed. Scripts beginning with a **1** depend on the outputs of those ending with a **0**, and so on.

In general, scripts on the 0 tier are used to cleanup and format input data, and those in the 1 tier are used to summarize and process data. Tiers 2, 3, and 4 contain the analytical and modeling functions.

## 0_align_rasters.py

### Description

Takes the raw input rasters from source, and projects and aligns them. This ensures a clean overlay for generating combinations.

### Inputs
* CDL rasters
* NHD Plus rasters
* Weather grid raster
* SSURGO raster

### Outputs
* Projected CDL rasters
* Projected NHD Plus rasters
* Projected Weather grid raster
* Projected SSURGO raster

### Notes
This is the only script in the stack to use the ArcPy module.

## 0_condense_metfiles.py

### Description

Extracts data from tabular weather files and loads into a NumPy memory map for fast indexed recall by the Scenario Processor

### Inputs
* .csv weather files

### Outputs
* .dat Memory mapped file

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

## 1_overlay_spatial.py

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

## 2_scenarios_and_recipes.py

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

## 3_scenario_processor.py

### Description

Processes Scenario Matrix and applies environmental modeling routines to generate time series data for rainfall, runoff, and other factors.

### Inputs
* .csv scenario matrix for each region/year
* Condensed weather files

### Outputs
* .dat memory mapped time series scenarios

### Notes

This script represents half of the overall modeling load for the SAM model, and the outputs are very large. This is likely to be run in the cloud instead of locally.