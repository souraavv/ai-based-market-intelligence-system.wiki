# ODK forms data crawler
Used to crawl price data from the forms submitted on ODK. This data can be used as a substitute for the days for which price information is not reported on agmarknet for a specific commodity and a specific mandi.

# PATH
`code/crawler/odk_crawler/odk_form_data_crawler.py`


# API

## crawl_odk_date_range
This function is used to crawl prices which are reported for a specific mandi and a specific commodity via ODK forms API. Crawled data is stored locally in a mongo db collection in JSON format and on disk mean of all the prices reported on a specific date are stored in CSV format.  

- Input parameters
  - **commodity: str** - Name of a commodity. Eg - 'soyabean'
  - **state: str** - Name of state. Eg - 'Rajasthan'
  - **mandi: str** - Name of mandi. Eg - 'kota'
  - **start_date: str** - Start date from which odk form data needs to be crawled in the format of `%Y-%m-%d`. Eg - '2023-01-01'
  - **end_date: str** - End date from which odk form data needs to be crawled in the format of `%Y-%m-%d`. Eg - '2023-01-10'
  - **collection_name: str** - Mongodb collection in which crawled data is stored. Eg - 'adilabad'
  - **form_id: str** - Unique form id for which odk data is crawled. Eg - 'Price_Surveillance_Form_Adilabad_Multi_Crop_V1.0'
  - **project_id: str** - Unique id of project for which odk data is crawled. Eg - '5'

- Output file path
  - **ODK form prices:** Eg - For `soyabean` commodity average of all reported prices for a single day are stored in `data/crawler_data/odk/soyabean` directory. 