#### PATH 
`ai-based-market-intelligence-system/analysis.py`

## Step 1: Select commodity and filter markets from a set of states
- Select a commodity
- Identify states which are major producers of the selected commodity
- Filter markets which have at least 50% of available data and not have more than 60 continuous missing days

#### API
`filter_markets(states: List[str], commodity: str, date_from: str, date_to: str, percent_data: int, continuous_missing: int) -> List[Tuple[str, str]]`

INPUT
- `states` is the list of selected states
- `commodity` is the selected commodity
- `date_from` is the start date from which analysis is to be performed
- `date_to` is the end date till which analysis is to be performed
- `percent_data` is set to 50% which denotes that only those markets are filtered which having more than 50% of available data
- `continuous_missing` is set to 60 which denotes that only those markets filtered which have not more than 60 continuous missing days

> **NOTE** \
> Call to this API would take some time, as prices data for all the selected `states` will be crawled in the date range of [`date_from`, `date_to`] \
> Crawled prices data for all markets within selected states would be stored in `ai-based-market-intelligence-system/data/crawler_data/raw_processed`

OUTPUT
- returns a list of tuples where each tuple consists of a state name along with the market name

## Step 2: Impute the missing data for the filtered markets
[ARIMA Imputation](./ARIMA-Imputation) is used to impute missing prices in the crawled prices data for the filtered markets

> **NOTE** \
> Imputation will be time consuming for a large date range with large amount of missing values

## Step 3: Find the surrogate markets pairs corresponding to each markets for the selected commodity

#### API

`get_surrogate_mandis(mandis_list: list, commodity: str)`
  
   INPUT 
   - `mandi_list` is the format of [(state_name, mandi_name), ... ], a list of tuples
   - `commodity` refers to the commodity type e.g soyabean, cotton etc

   OUTPUT
   - output file path: `ai-based-market-intelligence-system/data/analysis_data/commodity.csv`

   - Note that commodity is the variable in the above output file path

   - The output csv is contains columns `Target mandi`, `Surrogate mandi`, `Lag days`, `Correlation`

        - `Target mandi` : Mandi for which you want to find surrogate mandi
        - `Surrogate mandi`: Surroagate mandi corresponding to the target mandi
        - Note that if `Surrogate mandi` value is set to `no-surrogate-mandi-found`, then that means there is no surrogate mandi for this target mandi and thus simply ignore the value of `Lag days` and `correlation`
        - If value of `Surrogate mandi` is anything different from above point, then you have found a surrogate mandi and `Lag days` refers the number of days why which `target mandi` lags `surrogate mandi`
        - `Correlation value` refer to the mathematical quantity which tell how much two timeseries are correlated (nearer to 1 means highly correlated and nearer to -1 means non-correlated 
   
![A sample table fields](https://pasteboard.co/7pKvdMS1cLRJ.png)

