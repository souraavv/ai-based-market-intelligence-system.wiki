# Global trading prices crawler
This module crawls global trading prices of specific commodities from [tradingeconomics](https://tradingeconomics.com/commodities) website.

# PATH
`code/crawler/trading_prices_crawler/crawl_trading_prices.py`

# API

## crawl_trading_prices
This function is used to crawl global trading prices of soyabean and cotton for the current day from the [tradingeconomics](https://tradingeconomics.com/commodities) website. Crawled prices are in USD, then converted to INR using [exchangeratesapi](http://api.exchangeratesapi.io/v1/latest).

- Output file path
  - **Global trading prices data:** Global trading prices of soyabean and cotton commodities are stored on local disk in 
`data/crawler_data/trading` directory.
