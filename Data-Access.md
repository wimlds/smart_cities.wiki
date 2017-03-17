We have stored all the data on Google Cloud and will be using google's BigQuery platform to access and download the data to our local machines using [SQL](https://www.w3schools.com/sql/) commands. The data is stored as tables in one of two databases:
* smart_cities_data, or
* bigquery-public-data.new_york

Check out [here](https://github.com/WiMLDS/smart_cities/wiki/Data-Sources) or the documentation pages of each data source for the exact table name. 

## Python
To access the data though Python, you will first need to:
* Install the [Google API Client](https://developers.google.com/api-client-library/python/start/installation)
* Update Pandas to Version 19.0 or higher

You can then download the data to your local machine by running the code:
```python
from pandas.io.gbq import read_gbq
project = 'spheric-crow-161317'
sample_query = 'select * from `smart_cities_data.mit_streetscore` limit 10'
df = read_gbq(query=sample_query, project_id=project, dialect='standard')
```
