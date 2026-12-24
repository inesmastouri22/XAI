# Can we trust the explanation? XAI on energy time series

A small explainable AI project on a public benchmark. A model separates winter and summer days in Italy using only the hourly electricity demand. SHAP explains the model, and a simple test checks if the explanation can be trusted.

## Result
![Trust test](figures/trust_test.png)

Hiding the 3 hours that SHAP calls most important drops the accuracy from **96.8% to 79.1%**. Hiding 3 random hours keeps it at **96.6%** (mean of 50 repeats). So the explanation points to hours that the model really uses.

| | Test accuracy |
|---|---|
| Random forest | 96.8% |
| Always guessing the most common class | 50.1% |

## Which hours matter?
![SHAP by hour](figures/shap_by_hour.png)

The model mainly uses the evening (hours 19 and 20), when winter days have a clear demand peak.

## Data
[ItalyPowerDemand](https://www.timeseriesclassification.com/description.php?Dataset=ItalyPowerDemand) from the UCR Time Series Archive: 67 training days and 1029 test days, 24 hourly values each. The official split is used. The notebook downloads the data by itself.

## Run it
With Python:
```bash
pip install -r requirements.txt
jupyter lab italy_power_xai.ipynb
```

With Docker (runs the whole notebook and prints the results):
```bash
docker build -t italy-power-xai .
docker run --rm italy-power-xai
```

## Limits
- Only 67 training days, from one country.
- Hiding hours can create days that look unrealistic.
- SHAP explains what the model uses, not what causes the demand.
