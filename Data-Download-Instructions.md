# Overview
## US vs International Data
Many data sources listed below are available only for US States. As more international data sources are created/discovered, sections with download instructions for those should be added below. 

While Census data exists for Puerto Rico, it does not appear to be available for the other US territories.

## Uploading Data
To upload data to Earth Engine, follow the instructions here.

# Known Data Sources
## SNAP Data (CSV)
### Overview
SNAP eligibility data is currently how GiveDirectly determines socioeconomic status of neighborhoods. To be eligible for aid, a recipient must have a SNAP card. This data currently comes in .csv format from the US Census.
### Download Instructions
* Go to https://factfinder.census.gov/faces/nav/jsf/pages/download_center.xhtml
* Make sure all your previous filters have been cleared if you’ve been previously active AND that that you see the page below (not Guided Search)
* Click “I know the dataset or tables” 
* Select “American Community Survey” from programs
* Select the 2017 “ACS 5-year estimates” and click “add to your selections” (or 2016 if 2017 is not available)
&ensp; * Click “Next”
* Under “Select a geographic type:” select “Block Group” under Census Tract 
* Under “Select a state:” select state of interest
* Select a county OR select “All block groups within <State>” and click “Add to your selections”
&ensp; * Click ‘Next”
* Search for “SNAP” in the search bar
* Check the box next to “RECEIPT OF FOOD STAMPS/SNAP IN THE PAST 12 MONTHS BY DISABILITY STATUS FOR HOUSEHOLDS”. 
* This name might change, but we need it to have these 7 columns: geoid, geoid2, geo display label, total, total MOE, total snap, total snap MOE
* Do not download any file that is restricted by population, e.g “receipt of food stamps FOR 18 and under”. These will not contain data on the full population.
* Download
* Unzip file
* Save csv that ends “_with_ann” somewhere you can find later (and/or rename it to something more descriptive if useful)
* Make sure there aren’t spaces in the name
* Note: if you open a csv with Excel, it may automatically convert the GeoIds to scientific notation. If possible, avoid opening and saving the .csv
* If you do accidentally open and save it, you can select the column and remove the scientific formatting applied to it. 

## Block Group/Tract Shapefiles (TIGER)
### Overview
Tiger Shapefiles are used solely to provide geographic boundaries for data pulled from other sources. For instance, SNAP data provides SNAP enrollment rates, but doesn’t provide geographic boundaries associated with those rates. To get that information, SNAP data must be joined to Tiger files on the GEOID property. If all your data has geographies already associated with it (usually meaning it’s a .geojson, .shp or .kml file, you may not need the Tiger geographic data. Tiger data is available through the US Census for all US States and Territories. 
### Download Instructions
* Go to https://www.census.gov/cgi-bin/geo/shapefiles/index.php
* Select the year corresponding to your SNAP data
* Under “Select a layer type” select “Block Group”
* Select a state
* Download 
* Don’t unzip 

## Buildings
### Overview
Microsoft provides building footprints for every state in the United States via the link below. We use this data to get a denominator for damage percentage. In future, if CrowdAI or another partner provide their own undamaged building count, building data may not be necessary. Data not available for US territories.
### Download Instructions
* Go to https://www.census.gov/cgi-bin/geo/shapefiles/index.php
* Select the year corresponding to your SNAP data
* Under “Select a layer type” select “Block Group”
* Select a state
* Download 
* Don’t unzip 

## Path of Storm
### Overview
Path of the storm data is available through NOAA in kml/kmz format. KML files are XML files that have geographical data attached to allow it to display on a map. Data is available for oceans surrounding the United States. 
### Download Instructions
* Go to https://www.nhc.noaa.gov/gis/
* If looking for an active storm, check under the Region the storm is in (Atlantic, Eastern Pacific, Central Pacific)
* If looking for a past storm, select the year of the storm under ‘Archive’ on the far right in the table, otherwise it should appear in the table under the Region
* If you want the track/cone, select it under ‘Advisory Forecast Track, Cone of Uncertainty, and Watches/Warnings’
* Either:
* Scroll down to the .kmz files, below the .zip files
* Note: .kmz is just a zipped .kml (you don’t need to unzip it, just copy the link)
* Right click on the .kmz link, click ‘Copy Link Address’
* Historically, we’ve been using Cone of Uncertainty and Preliminary best track, but you can download anything of interest
* <add instructions about the numbers and what they mean
* Get the url for every kml of interest
* You can add as many kmz links as you like per kml file upload
* OR (bad option)
* Download the relevant .kmz or .kml file
* Go to https://mygeodata.cloud/converter/kmz-to-shp or any other online converter
* Drop the file in and convert to .shp file
* NOAA publishes an ‘Active Storm’ kml. If you wish to use it, just use the ‘https://www.nhc.noaa.gov/gis/kml/nhc_active.kml’ link when adding a kml
* Note: This link is not guaranteed to stay active, so it may not be useful
## NOAA Aerial Imagery Map Tiles 
### Overview
NOAA provides imagery post natural disaster that can be used to visually confirm damage in an area. This imagery can be accessed in two ways: via map tiles or via image collections (see below). Map tiles are preferred, as they are much easier to add to the map and require no storage or EarthEngine upload.
### Download Instructions
* Go to storms.ngs.noaa.gov and select the disaster
OR 
* Google "noaa <disaster name> map" and go to the first result
* Should be in the format https://storms.ngs.noaa.gov/storms/<disaster name>/index.html
* Inspect the page, go to Sources in the developer console, click on the ‘js’ folder, open app.js
* Look for .json files with dates
* Url should look something like: https://storms.ngs.noaa.gov/storms/tilesd/services/tileserver.php?/<date>-rgb.json
* Copy all the .json OR tile url file path names 
* If it’s in json format, it will end in .json
* If it’s in map tile format, it will end in {z}/{x}/{y}.png or jpeg

* Possible other place to get layer names: https://storms.ngs.noaa.gov/storms/tilesd/services/tileserver.php
## SVI
### Overview
While GiveDirectly calculates blocks and tracts to visit based on SNAP, SVI is an important measure to consider alongside SNAP, as it accounts for other factors that make communities vulnerable. In the wake of a disaster, socially vulnerable communities are more likely to be hit harder and recover more slowly. Therefore, GD may want to prioritize a community with equivalent SNAP but higher SVI over another community. SVI is available for US only.
### Download Instructions
* Go to https://svi.cdc.gov/data-and-tools-download.html
* Select:
Download Type: Data
Year: <Most current year available>
Geography: <State of interest>
Geography Type: Census Tracts
File Type: Shapefile
* Go
* Don’t unzip me
## Median Income
### Overview
Median income is also used as a supplementary data source for socioeconomic status and is not required. Income is available through the US census for US States only.
### Download Instructions
* Go to https://factfinder.census.gov/faces/nav/jsf/pages/download_center.xhtml
* Make sure all your previous filters have been cleared if you’ve been previously active AND that that you see the page below (not Guided Search)
* Click “I know the dataset or tables” 
* Select “American Community Survey” from programs
* Select the 2017 “ACS 5-year estimates” and click “add to your selections” (or 2016 if 2017 is not available)
* Click “Next”
* Under “Select a geographic type:” select “Block Group” under Census Tract 
* Under “Select a state:” select state of interest
* Select a county OR select “All block groups within <State>” and click “Add to your selections”
* Click ‘Next”
* Search for “Median Income” in the search bar
* Check the box next to “MEDIAN HOUSEHOLD INCOME IN THE PAST 12 MONTHS (IN 2017 INFLATION-ADJUSTED DOLLARS)”. 
* Download
* Unzip file
* Save csv that ends “_with_ann” somewhere you can find later (and/or rename it to something more descriptive if useful)
* Make sure there aren’t spaces in the name
* Note: if you open a csv with Excel, it may automatically convert the GeoIds to scientific notation. If possible, avoid opening and saving the .csv
* If you do accidentally open and save it, you can select the column and remove the scientific formatting applied to it.
# Backup Data Sources
## NOAA Imagery <Shouldn’t have to use, prefer map tiles instead>
### ## Download Instructions
* Go to https://storms.ngs.noaa.gov/
* Select the Emergency you want imagery for
* Go to Download in the top left corner
* Download all relevant imagery as TIF files
* If you want to filter out some imagery, click on the filter icon on the top right and uncheck images to see which dates correspond to what imagery
* <Note -- digital globe and planet and the script to upload image collections>
* https://www.digitalglobe.com/ecosystem/open-data/
* https://www.planet.com/explorer/ (May need an account, looks like you need to apply with each disaster)

##  FEMA Damage Assessment (Backup for CrowdAI)

