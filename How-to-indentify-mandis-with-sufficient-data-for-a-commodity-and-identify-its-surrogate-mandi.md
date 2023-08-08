file path: 

## Step 1: Select commodity and filter market from a set of states


## Step 2: Impute the missing data for the filtered markets



## Step 3: Find the surrogate markets pairs corresponding to each markets for the selected commodity

#### PATH 
 `ai-based-market-intelligence-system/code/research_and_analysis/surrogate_analysis/surrogate_mandi_pair.py`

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
   
    - A sample
     ![A sample table](<a href="https://imgbb.com/"><img src="https://i.ibb.co/Vj5MMF5/image.png" alt="image" border="0"></a>)

