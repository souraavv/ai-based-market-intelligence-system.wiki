Welcome to the market-intelligence-tool wiki!

## Table of Contents

### How to's ?

- [How to handle if data is not crawled because of proxy expired](./How-to-handle-if-data-is-not-crawled-because-of-proxy-expired)
- [How to setup research proxy](./How-to-setup-proxy)
- [How to add new market in the crawling pipeline](./How-to-add-new-market-in-the-crawling-pipeline)
- [How to setup conda environment](./how-to-setup-conda-environment)
- [How to setup cronjob](./how-to-setup-cronjob)
- [How to add new crop in the crawling pipeline](./how-to-add-new-crop-in-the-crawling-pipeline)
- [How to modify/delete/add data to firebase](./how-to-add-data-to-firebase)
- [How to setup selenium](./how-to-setup-selenium)
- [How to add a new component to the existing pipeline](./how-to-add-a-new-component-to-the-existing-pipeline)


***
### Code Documentation


#### Forecast models

- [Temporal Convolution Networks](./Temporal-Convolution-Networks-Time-series-forecasting-models)

#### Recommendation models

- [Working of prospect theory](./Prospect-Theory)


***
### Dataset websites

1. [Agmarkent.gov.in](https://agmarknet.gov.in/) 

### File hierarchy

```
market_intelligence_system
├── code
│   ├── crawler
│   │   ├── agmarknet_crawler
│   │   │   └── wholesale_crawler.py
│   │   ├── news_corpus_crawler
│   │   ├── odk_crawler
│   │   │   ├── odk_form_data_crawler.py
│   │   │   └── pymongo_test.ipynb
│   │   └── trading_prices_crawler
│   │       └── crawl_trading_prices.py
│   ├── forecast_models
│   │   ├── longterm_forecasts
│   │   └── shortterm_forecasts
│   │       ├── arima
│   │       ├── lstm
│   │       │   ├── multivariate_model
│   │       │   └── univariate_model
│   │       │       ├── LSTM.ipynb
│   │       │       └── LSTM_univariate.ipynb
│   │       ├── sarima
│   │       └── tcn
│   │           ├── multivariate_model
│   │           │   ├── prospect_theory.py
│   │           │   ├── [tcn_multivariate.py](./Temporal-Convolution-Networks-Time-series-forecasting-models)
│   │           │   └── tcnMultivariateRangeBased.py
│   │           └── univariate_model
│   ├── recommendation_models
│   │   └── prospectTheory.py
│   ├── research_and_analysis
│   │   ├── arrival_analysis
│   │   ├── error_models_analysis
│   │   ├── imputation
│   │   │   ├── arima_imputation.py
│   │   │   └── fillMissingData.py
│   │   ├── neighbouring_mandi_analysis
│   │   └── vulnerability_analysis
│   │       ├── code
│   │       ├── data
│   │       ├── geoDataset
│   │       ├── models
│   │       ├── preprocessing
│   │       └── resources
│   └── utilities
│       ├── automate.bash
│       ├── chromedriver
│       ├── crawlDailyAgmarknet.py
│       ├── crawlDaily.py
│       ├── cronjob.bash
│       ├── key_firebase.json
│       ├── push_firebase.py
│       └── test.ipynb
├── data
│   ├── crawler_data
│   │   ├── odk
│   │   │   ├── cotton
│   │   │   └── soyabean
│   │   ├── raw
│   │   │   ├── cotton
│   │   │   └── soyabean
│   │   ├── raw_processed
│   │   │   ├── cotton
│   │   │   │   ├── arrivals
│   │   │   │   └── prices
│   │   │   └── soyabean
│   │   │       ├── arrivals
│   │   │       └── prices
│   │   └── trading
│   ├── forecasted_data
│   │   ├── longterm_forecasts
│   │   └── shortterm_forecasts
│   │       ├── lstm
│   │       └── tcn
│   │           └── rajasthan_kota_madhyapradesh_mahidpur
│   │               ├── archive
│   │               │   ├── model_0
│   │               │   ├── model_1
│   │               │   ├── model_2
│   │               │   ├── model_3
│   │               │   └── model_4
│   │               ├── processed
│   │               │   ├── model_0
│   │               │   ├── model_1
│   │               │   ├── model_2
│   │               │   ├── model_3
│   │               │   └── model_4
│   │               └── raw
│   │                   ├── model_0
│   │                   ├── model_1
│   │                   ├── model_2
│   │                   ├── model_3
│   │                   └── model_4
│   ├── imputed_data
│   │   └── soyabean
│   │       ├── arrivals
│   │       └── prices
│   ├── model_data
│   │   ├── longterm_models
│   │   └── shortterm_models
│   │       ├── lstm
│   │       └── tcn
│   │           └── rajasthan_kota_madhyapradesh_mahidpur
│   │               ├── persist_data
│   │               │   ├── data_0.dump
│   │               │   ├── data_1.dump
│   │               │   ├── data_2.dump
│   │               │   ├── data_3.dump
│   │               │   └── data_4.dump
│   │               ├── saved_model
│   │               │   ├── model_0
│   │               │   │   ├── assets
│   │               │   │   ├── saved_model.pb
│   │               │   │   └── variables
│   │               │   │       ├── variables.data-00000-of-00001
│   │               │   │       └── variables.index
│   │               │   ├── model_1
│   │               │   │   ├── assets
│   │               │   │   ├── saved_model.pb
│   │               │   │   └── variables
│   │               │   │       ├── variables.data-00000-of-00001
│   │               │   │       └── variables.index
│   │               │   ├── model_2
│   │               │   │   ├── assets
│   │               │   │   ├── saved_model.pb
│   │               │   │   └── variables
│   │               │   │       ├── variables.data-00000-of-00001
│   │               │   │       └── variables.index
│   │               │   ├── model_3
│   │               │   │   ├── assets
│   │               │   │   ├── saved_model.pb
│   │               │   │   └── variables
│   │               │   │       ├── variables.data-00000-of-00001
│   │               │   │       └── variables.index
│   │               │   └── model_4
│   │               │       ├── assets
│   │               │       ├── saved_model.pb
│   │               │       └── variables
│   │               │           ├── variables.data-00000-of-00001
│   │               │           └── variables.index
│   │               └── saved_scaler
│   │                   ├── model_0
│   │                   │   ├── x0Scaler_0.save
│   │                   │   ├── x1Scaler_0.save
│   │                   │   └── yScaler_0.save
│   │                   ├── model_1
│   │                   ├── model_2
│   │                   ├── model_3
│   │                   └── model_4
│   ├── odk_data
│   └── recommendation_data
│       └── shortterm_models
│           └── tcn
│               └── rajasthan_kota_madhya_pradesh_mahidpur
│                   ├── archive
│                   └── forecast_ranges
│                       └── recommendation_YYYY-mm-dd.pkl
├── environment.yml
├── logs
└── metrics
    ├── code
    ├── createdir.py
    ├── results
    ├── seasonalAnalysis.ipynb
    └── weeklySeasonalAnalysis.ipynb

```


