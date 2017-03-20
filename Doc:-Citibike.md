Work in progress

CitiBike provides trip (locations, times) and user (sex, age) information. You can read about their methodology [[here](https://www.citibikenyc.com/system-data)]. Trips less than 60 seconds and staff testing trips are already removed by CitiBike. The original [[source](https://s3.amazonaws.com/tripdata/index.html)] provides a host of tables. We have aggregated the data


Table Paths:
* ``` `bigquery-public-data.new_york.citibike_stations` ```
   * Shape of table with any anomalies
* ``` `bigquery-public-data.new_york.citibike_trips` ```
   * Shape of table with any anomalies

