# Agmarknet Crawler
From [agmarknet](https://www.agmarknet.gov.in/), this module is used to crawl price and arrival data for major mandis.

# PATH
`code/crawler/agmarknet_crawler/wholesale_crawler.py`

# API

## crawl_agmarknet_date_range
This function is used to crawl and process price and arrival data for a specific commodity. Data is crawled for all mandis within major producing states.

- Input parameters
  - **commodity: str** - Name of a commodity. Eg - 'soyabean'
  - **state: str** - Name of state. Eg - 'Rajasthan'
  - **date_range: List[str]** - List of dates for which data will be crawled in the format of `%Y-%m-%d`. Eg - ['2006-01-01']

- Output file path
  - **Raw data:** Eg - For **soyabean** commodity crawled data for a given state and for all months present in supplied dates are stored in `data/crawler_data/raw/soyabean` directory
  - **Raw processed data:** Since data is crawled per month and state containing price and arrivals information for all mandis within a state. This raw data is segregated to build price and arrival file for each mandi present within each state.
Eg - For **soyabean** commodity prices are stored for each mandi in the directory `data/crawler_data/raw_processed/soyabean/prices` whereas arrivals are stored for each mandi in the directory `data/crawler_data/raw_processed/soyabean/arrivals`.

