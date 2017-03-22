Here is a list of the data sets we'll be using for the hack day. In the bullet points below each source of data you can find the associated SQL table names you can use for querying:

+ SPARCS 2013 and 2014 [[Source](https://health.data.ny.gov/en/browse?q=SPARCS), [Documentation](https://github.com/WiMLDS/smart_cities/wiki/Doc:-SPARCS)]
   * ``` `smart_cities_data.sparcs_2013` ```
   * ``` `smart_cities_data.sparcs_2014` ```

+ Zillow median rent reports by neighborhood and zip code [[Source](https://www.zillow.com/research/data/#rental-data), [Documentation](https://github.com/WiMLDS/smart_cities/wiki/Doc:-Zillow-Rents)]
   * ``` `smart_cities_data.median_rents_neighborhood_1br` ```
   * ``` `smart_cities_data.median_rents_neighborhood_2br` ```
   * ``` `smart_cities_data.median_rents_neighborhood_studio` ```
   * ``` `smart_cities_data.median_rents_zipcode_1br` ```
   * ``` `smart_cities_data.median_rents_zipcode_2br` ```
   * ``` `smart_cities_data.median_rents_zipcode_studio` ```

+ MIT street safety scode data [[Source](http://streetscore.media.mit.edu/data.html), [Documentation](https://github.com/WiMLDS/smart_cities/wiki/Doc:-MIT-StreetScore)]
   * ``` `smart_cities_data.mit_streetscore` ```

+ Active Liquor and Tobacco license data [Sources: [Liquor](https://data.ny.gov/Economic-Development/Liquor-Authority-Quarterly-List-of-Active-Licenses/hrvs-fxs2/data), [Tobacco](https://health.data.ny.gov/Health/Active-Retail-Tobacco-Vendors/9ma3-vsuk), [Documentation](https://github.com/WiMLDS/smart_cities/wiki/Doc:-Tobacco-&-Liquor)]
   * ``` `smart_cities_data.liquor_licenses` ```
   * ``` `smart_cities_data.tobacco_vendors` ```

+ 311 Complaint Data [[Source](https://nycopendata.socrata.com/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9), [Documentation](https://github.com/WiMLDS/smart_cities/wiki/Doc:-311-Complaints)]
   * ``` `bigquery-public-data.new_york.311_service_requests` ```

+ Citibike Data [[Source](https://www.citibikenyc.com/system-data), [Documentation](https://github.com/WiMLDS/smart_cities/wiki/Doc:-Citibike)]
   * ``` `bigquery-public-data.new_york.citibike_stations` ```
   * ``` `bigquery-public-data.new_york.citibike_trips` ```

+ TLC Trip Data [[Source](http://www.nyc.gov/html/tlc/html/about/trip_record_data.shtml), [Documentation](https://github.com/WiMLDS/smart_cities/wiki/Doc:-TLC)]
   * ``` `bigquery-public-data.new_york.tlc_fhv_trips_2015` ```
   * ``` `bigquery-public-data.new_york.tlc_fhv_trips_2016` ```
   * ``` `bigquery-public-data.new_york.tlc_green_trips_2013` ```
   * ``` `bigquery-public-data.new_york.tlc_green_trips_2014` ```
   * ``` `bigquery-public-data.new_york.tlc_green_trips_2015` ```
   * ``` `bigquery-public-data.new_york.tlc_green_trips_2016` ```
   * ``` `bigquery-public-data.new_york.tlc_yellow_trips_2009` ```
   * ``` `bigquery-public-data.new_york.tlc_yellow_trips_2010` ```
   * ``` `bigquery-public-data.new_york.tlc_yellow_trips_2011` ```
   * ``` `bigquery-public-data.new_york.tlc_yellow_trips_2012` ```
   * ``` `bigquery-public-data.new_york.tlc_yellow_trips_2013` ```
   * ``` `bigquery-public-data.new_york.tlc_yellow_trips_2014` ```
   * ``` `bigquery-public-data.new_york.tlc_yellow_trips_2015` ```
   * ``` `bigquery-public-data.new_york.tlc_yellow_trips_2016` ```

+ Tree Census [Sources: [1995](https://data.cityofnewyork.us/Environment/1995-Street-Tree-Census/kyad-zm4j), [2005](https://data.cityofnewyork.us/Environment/2005-Street-Tree-Census/29bw-z7pj), [2015](https://data.cityofnewyork.us/Environment/2015-Street-Tree-Census-Tree-Data/uvpi-gqnh) and [Tree Species](https://www.nycgovparks.org/trees/street-tree-planting/species-list), [Documentation](https://github.com/WiMLDS/smart_cities/wiki/Doc:-Tree-Census)]
   * ``` `bigquery-public-data.new_york.tree_census_1995` ```
   * ``` `bigquery-public-data.new_york.tree_census_2005` ```
   * ``` `bigquery-public-data.new_york.tree_census_2015` ```
   * ``` `bigquery-public-data.new_york.tree_species` ```

+ Highway length by zip code [[Source](https://www.openstreetmap.us/), [Documentation](https://github.com/WiMLDS/smart_cities/wiki/Doc:-Highway-Lengths)]
    * ``` `smart_cities_data.RoadLenghtByZIP` ```

+ Census data (2000 and 2010) [[Source](https://factfinder.census.gov), [Documentation](https://github.com/WiMLDS/smart_cities/wiki/Doc:-USA-Census)]

    * ``` `smart_cities_data.census00NYC` ``` 
    * ``` `smart_cities_data.census10NYC` ``` 
    * ``` `smart_cities_data.IncomeCensus00NYC` ``` 
    * ``` `smart_cities_data.IncomeCensus10NYC` ``` 
    * ``` `smart_cities_data.census00NYC_metadata` ``` 
    * ``` `smart_cities_data.census10NYC_metadata` ``` 
    * ``` `smart_cities_data.IncomeCensus00NYC_metadata` ``` 
    * ``` `smart_cities_data.IncomeCensus10NYC_metadata` ``` 

+ NYPD Crime Statistics [[Source](http://www.nyc.gov/html/nypd/html/analysis_and_planning/historical_nyc_crime_data.shtml), 
[Documentation](https://github.com/WiMLDS/smart_cities/wiki/Doc:-NYPD-Crime-Stats.md)]
    * ``` `smart_cities_data.NYPC_crime_stats_2000_2015` ``` 

+ Park Inspections [[Source](https://data.cityofnewyork.us/Housing-Development/Parks-Inspections-data/t9jy-gfev), [Documentation](https://github.com/WiMLDS/smart_cities/wiki/Doc:-Park-Inspections.md)]
    * ``` `smart_cities_data.park_inspections` ```

+ MTA stations [[Source](https://data.ny.gov/Transportation/NYC-Transit-Subway-Entrance-And-Exit-Data/i9wp-a4ja/data), [Documentation](https://github.com/WiMLDS/smart_cities/wiki/Doc:-MTA-stations.md)]
    * ``` `smart_cities_data.smart_cities_data.NYC_MTA_stations` ```

+ [MTA Turnsiles](http://web.mta.info/developers/developer-data-terms.html#data) will be used for the cleaning track and is not available via SQL. It can be downloaded directly from the source. 

+ Uber data available through [this](https://github.com/fivethirtyeight/uber-tlc-foil-response/tree/63bb878b76f47f69b4527d50af57aac26dead983) fiveThirtyEight repo.

+ Shape files - some shapefiles and geojson files are collected in this repository. [Here](https://github.com/WiMLDS/smart_cities/blob/master/UsingShapeFiles.ipynb) is a quick tutorial on how to use them:
    * [NYC Park Properties](https://github.com/WiMLDS/smart_cities/blob/master/NYC_shapefiles/Parks%20Properties.geojson)
    * [NYC Police Precincts](https://github.com/WiMLDS/smart_cities/blob/master/NYC_shapefiles/Police%20Precincts.zip)
    * [NYC Boroughs](https://github.com/WiMLDS/smart_cities/blob/master/NYC_shapefiles/Borough%20Boundaries.geojson)
    * [NYC ZIPcodes](https://github.com/WiMLDS/smart_cities/blob/master/NYC_shapefiles/ZIP_CODE_040114.zip)
    * [NYC 2000 census tracts](https://github.com/WiMLDS/smart_cities/blob/master/NYC_shapefiles/nyct2000wi_17a.zip)
    * [NYC 2010 census tracts](https://github.com/WiMLDS/smart_cities/blob/master/NYC_shapefiles/nyct2010_17a.zip)
    * [NYC schools] (https://github.com/WiMLDS/smart_cities/blob/master/NYC_shapefiles/Public_School_Locations.zip)