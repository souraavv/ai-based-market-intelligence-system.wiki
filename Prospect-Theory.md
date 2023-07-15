# Prospect Theory 

Prospect theory is a behavioral economic theory developed by Daniel Kahneman and Amos Tversky in 1979. It describes how individuals make decisions under conditions of uncertainty and risk. The theory suggests that people's decision-making is influenced by their perception of 
potential gains and losses, rather than just the final outcome.


## Functions 

### Value function 
```python
def value_function( x) -> float:
    return (x ** α) if x >= 0.0 else -λ * ((-x) ** β)
```

### Weight function 
```python
def weight_function( p) -> float: 
    return (δ * (p ** γ)) / ( δ * (p ** γ) + (1 - p) ** γ)
```

### Value of constants

```python
α: float = 0.86
β: float = 1.06
λ: float = 2.61
δ: float = 0.98 
γ: float = 0.83
```

Value of these constant are decided based on an experiment, which is similar to ours. 

### Gain 
```python
def gain(range_of_prices: list, mean_price: float) -> float: 
    gain: float = 0
    gain_occurence: int = 0
    for price in range_of_prices:
        if price >= mean_price:
            gain = gain + price 
            gain_occurence = gain_occurence + 1 
    return 0 if gain_occurence == 0 else (gain / gain_occurence)

```


For a given day it takes range of forecasts and tell what is the expected gain

### Loss

```python
def loss(range_of_prices: list, mean_price: float) -> float:
    loss: float = 0
    loss_occurence: int = 0
    for price in range_of_prices:
        if price >= mean_price:
            loss = loss + price 
            loss_occurence = loss_occurence + 1
    return 0 if loss_occurence == 0 else (loss / loss_occurence)
```

For a given day it takes range of forecasts and tell what is the expected loss

### Confidence 
```python
def confidence(range_of_prices: list, mean_price: float) -> float:
    cnt_better_than_mean: int = 0
    for price in range_of_prices:
        if price >= mean_price:
            cnt_better_than_mean += 1
    return cnt_better_than_mean / len(range_of_prices)
```

- For a given day d, how much confidence we are in the expected gain. Simply count from the range of prices how many prices have greater value than the price on day 0 

## API

### Generate recommendations 


```python 
def generate_recommendations(merged_forecasts_ranges, recommendation_date) -> pd.DataFrame:
    prospect_dict: dict = {'GAIN': list(), 'LOSS': list(), 'CONFIDENCE': list(), 'MEAN_GAIN': list(), 
                            'MEAN_LOSS': list(), 'MEAN_PRICE': list()}
    today_mean_price: float = sum(merged_forecasts_ranges[0]) / len(merged_forecasts_ranges[0])
    for day in range(0, forecasts_length):
        day_mean_price: float = sum(merged_forecasts_ranges[day]) / len(merged_forecasts_ranges[day])
        prospect_dict['MEAN_PRICE'].append(day_mean_price)
        if day == 0:
            prospect_dict['GAIN'].append(0)
            prospect_dict['LOSS'].append(0)
        else:
            prospect_dict['GAIN'].append(gain(range_of_prices=merged_forecasts_ranges[day], mean_price=today_mean_price) - today_mean_price)
            prospect_dict['LOSS'].append(loss(range_of_prices=merged_forecasts_ranges[day], mean_price=today_mean_price) - today_mean_price)
        prospect_dict['CONFIDENCE'].append(confidence(range_of_prices=merged_forecasts_ranges[day], mean_price=today_mean_price))
        prospect_dict['MEAN_GAIN'].append(gain(range_of_prices=merged_forecasts_ranges[day], mean_price=today_mean_price))
        prospect_dict['MEAN_LOSS'].append(loss(range_of_prices=merged_forecasts_ranges[day], mean_price=today_mean_price))
   
```
### Steps
- First mean price of that is computed, this is also the same price which is reflected in the forecast price for that day
- For day 0 (today), the mean gain and mean loss are zero, because that is considered as the base day and farmer will compare the prices of that day with the our forecast prices
- For rest of days we used `gain` and `loss` to compute the expected gain and expected loss 
- Similarly we find the `confidence` 
- `MEAN_GAIN` and `MEAN_lOSS` represents the mean price that farmer will get if gain happen or loss happen

```python
 
    prospect_value = lambda row: value_function(x=row['GAIN']) * weight_function(p=row['CONFIDENCE']) + \
                                                        value_function(x=row['LOSS']) * weight_function(p=1 - row['CONFIDENCE'])
    
    prospect_df = pd.DataFrame(data=prospect_dict)
    prospect_df['DATE'] = pd.date_range(start=recommendation_date, periods=30)
    prospect_df['PREDICTED'] = prospect_df.apply(prospect_value, axis=1)
    return prospect_df

```

- Here we first find the prospect value and then push the same `prospect_df` to the firebase