
Below are questions that the organizers found interesting. Please use these samples as inspiration for the question(s) you want to explore! We've separated the questions by track, but don't let that cramp your creativity!

In parenthesis, we've provided a link to a suggested dataset that you can use to answer the question. You may also wish to consider other datasets for another perspective or complementary information.

# Describe the Dents

1. Visualize the trends of different subway card uses. For example, are there peak times for student card use? ([MTA Turnstiles](http://web.mta.info/developers/developer-data-terms.html#data))
2. Based on building permits and 311 calls, where might building construction be taking place that is not permitted or is out of scope of what has been permitted? ([311 Data](https://github.com/WiMLDS/smart_cities/wiki/Doc:-311-Complaints)) 
3. Deep dive into Uber and TLC data - Is Uber serving the outer boroughs more than Taxis? Are there differences in peak ride times? ([TLC data](https://github.com/WiMLDS/smart_cities/wiki/Doc:-TLC), [Uber](https://github.com/fivethirtyeight/uber-tlc-foil-response/tree/63bb878b76f47f69b4527d50af57aac26dead983))
4. What is the density of tobacco and liquor licenses near parks and schools? ([Tobacco and Liquor](https://github.com/WiMLDS/smart_cities/wiki/Doc:-Tobacco-&-Liquor), [Parks](https://github.com/WiMLDS/smart_cities/blob/master/NYC_shapefiles/Parks%20Properties.geojson)  and [Schools](https://github.com/WiMLDS/smart_cities/blob/master/NYC_shapefiles/Public_School_Locations.zip)))

# Model the Mayhem

1. Is there a correlation between rental prices and distance to parks or subway stations? Can this be modeled for various neighborhoods? ([Zillow rents](https://github.com/WiMLDS/smart_cities/wiki/Doc:-Zillow-Rents), [Distances](https://github.com/WiMLDS/smart_cities/blob/master/NYC_shapefiles))
2. Can you quantify how much money Uber is taking from the Taxi industry? ([TLC data](https://github.com/WiMLDS/smart_cities/wiki/Doc:-TLC), [Uber](https://github.com/fivethirtyeight/uber-tlc-foil-response/tree/63bb878b76f47f69b4527d50af57aac26dead983))
3. Is Uber making rush hour traffic worse? ([Uber](https://github.com/fivethirtyeight/uber-tlc-foil-response/tree/63bb878b76f47f69b4527d50af57aac26dead983), [Traffic data](https://github.com/WiMLDS/smart_cities/wiki/Doc:-Traffic-Data))
4. Measure asthma risk by number of asthma discharges in the SPARCS data and build a model based on park access, crime rate, highway length, 311 complaints, construction, tree type...([SPARCS](https://github.com/WiMLDS/smart_cities/wiki/Doc:-SPARCS), [Park Access](https://github.com/WiMLDS/smart_cities/blob/master/NYC_shapefiles/Parks%20Properties.geojson), 
[Crime Rate](https://github.com/WiMLDS/smart_cities/wiki/Doc:-NYPD-Crime-Stats), [Highway lengths](https://github.com/WiMLDS/smart_cities/wiki/Doc:-Highway-Lengths), [311 Complaints](https://github.com/WiMLDS/smart_cities/wiki/Doc:-311-Complaints), [Tree Data](https://github.com/WiMLDS/smart_cities/wiki/Doc:-Tree-Census))
5. Generate an interactive map of NYC (restricted area possibly, maybe a single subway line) that displays the safety of walking routes around a subway stop: Create an algorithm to calculate the safety score, find all possible routes from a point, map each route by its safety score. ([Crime Data](https://github.com/WiMLDS/smart_cities/wiki/Doc:-NYPD-Crime-Stats), [Subway Stations](https://github.com/WiMLDS/smart_cities/wiki/Doc:-MTA-stations))

# Clean the Chaos

1. Geocode crime data - can you find the overlap of zipcodes and precincts? ([Crime Data](https://github.com/WiMLDS/smart_cities/wiki/Doc:-NYPD-Crime-Stats), [Geospatial data](https://github.com/WiMLDS/smart_cities/blob/master/NYC_shapefiles))
2. Clean and find anomolies in the TLC data set. Are there: Unrealistic fares? Unrealistic travel speeds? Wrong GPS coordinates? Long distance rides to other major cities disguised as taxi rides? ([TLC data](https://github.com/WiMLDS/smart_cities/wiki/Doc:-TLC))
3. Clean and analyze turnstile data provided by the MTA. What is the popularity of stations by time of day? By time of year? Are there any interesting blips in the data? ([MTA](http://web.mta.info/developers/developer-data-terms.html#data))