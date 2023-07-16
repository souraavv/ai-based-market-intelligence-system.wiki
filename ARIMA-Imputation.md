# ARIMA Imputation
This module uses ARIMA imputation to fill in missing NAN values from prices or arrivals data. ARIMA imputation is used since it does not consider future values for imputing intermediate missing values.

# PATH
`code/research_and_analysis/imputation/arima_imputation.py`

# API

## arima_imputation
Used to impute missing values in arrival quantities or commodity prices using **ARIMA**. It merges prices/arrivals crawled from Agmarknet and ODK by taking their average (if both are present). Some rows containing `NAN` values are imputed even after merging using **ARIMA**. An additional column named `IMPUTED` is computed to denote imputed rows.

- Input parameters
  - **commodity: str** - Name of a commodity. Eg - 'soyabean'
  - **state: str** - Name of state. Eg - 'Rajasthan'
  - **mandi: str** - Name of mandi. Eg - 'kota'
  - **end_date: str** - Date until data needs to be imputed. The required format is `%Y-%m-%d`.
  - **info_type: commodity_info_type** - Python enumeration to denote prices or arrivals.
  - **start_date: str** - Start date from which imputed data is required. The required format is `%Y-%m-%d`.

- Output file path
  - **imputed data:** Eg - Imputed arrival or price data is stored in `data/imputed_data/soyabean/arrivals` and `data/imputed_data/soyabean/prices` directories for soyabean commodity.