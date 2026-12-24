# Bike Share Toronto: Hourly Demand Forecasting

Predicting how many Bike Share Toronto trips start each hour, and using the trip data to find which stations run empty or fill up during the morning rush.

**Tools:** Python, pandas, scikit-learn, matplotlib, Google Colab
**Data:** 1,192,062 trips from July 2025 ([City of Toronto Open Data](https://open.toronto.ca/dataset/bike-share-toronto-ridership-data/)), plus hourly weather from [Open-Meteo](https://open-meteo.com/)

[Open the notebook](bikeshare_demand.ipynb)

## Why this matters

Bike share stations often get unbalanced. In the morning people ride from residential areas into downtown, so neighbourhood stations empty out and downtown stations fill up. The operator has to move bikes around by truck ("rebalancing"). Knowing how much demand to expect each hour, and which stations gain or lose bikes, is the input you need to plan that.

## What I found

### 1. Weekdays are commuting, weekends are leisure

![Average trips per hour](hourly_pattern.png)

- Weekdays have two peaks: about 2,800 trips at 8am and about 4,500 at 5pm.
- Weekends are one smooth curve peaking around 4pm.
- Members create the commuting peaks. Casual riders mostly ride in the afternoon and evening.
- The busiest stations in July were the Toronto Island ferry docks and the waterfront (summer leisure).

### 2. A random forest predicts hourly demand 29% better than the baseline

I trained on July 1–24 and tested on the last week of July (July 25–31). I used a time-based split instead of a random one because in real life you predict the future from the past.

Features: hour, day of week, weekend flag, holiday flag (Canada Day).

| Model | MAE (trips per hour) |
|---|---|
| **Random forest** | **125** |
| Decision tree | 144 |
| Baseline: same hour last week | 176 |
| Linear regression | 687 |

MAE (mean absolute error) is how far off the predictions are on average. A typical hour has around 1,600 trips, so 125 is roughly an 8% error.

Linear regression did the worst because it treats hour as a straight line, so it can't model the two daily peaks. Tree-based models can.

![Actual vs predicted](predictions.png)

### 3. Rain matters, but one month isn't enough data to model it

The biggest miss was Saturday July 26 around 6pm, when trips suddenly dropped. Weather data showed rain starting at 5pm. Trips fell from 3,207 to 761 (-76%) in two hours, even though it was light rain (under 1 mm/hour).

Adding temperature and rain as features made the model slightly worse (MAE 125 -> 140). July had very few rainy hours, so the model didn't have enough examples to learn from and overfit instead. I kept the model without weather as the final result. A full year of data should fix this.

### 4. Morning rush: bikes pile up downtown, neighbourhoods run empty

![Station imbalance](station_imbalance.png)

Net bikes gained per weekday morning (7–10am, excluding Canada Day):

- **Filling up (risk of no empty docks):** the Financial District along Bay St (King/Bay, Adelaide/Bay, Front/Bay, Wellington/Bay) and Hospital Row (University/Gerrard, Elizabeth/Elm).
- **Emptying (risk of no bikes):** residential areas around downtown, such as Liberty Village, Fort York, CityPlace, St. Lawrence and Queen West.
- Losses are spread across many stations (about 20–30 bikes each), while gains are concentrated in a few downtown stations. So morning rebalancing means moving bikes out of the Bay St corridor and back to the residential edges.
- King St W / Bay St gains about 285 bikes per morning, more than a normal station can hold. It's likely a staffed valet station, but I haven't confirmed that.

## Data quality issue I found

My first station analysis showed every station with exactly the same number of trips starting and ending, which is impossible. After checking, the `End_Station_Name` column in this file is a copy of `Start_Station_Name`. For trips where the start and end station IDs are different, the names still match 100% of the time. The `End_Station_Id` column is correct, so I used station IDs and looked up the names from the start columns.

## Limitations

- Only one month of data (July 2025), so no seasonal patterns.
- Only one week of test data.
- The model predicts total demand across the whole system, not per station.
  - For example, it predicts how many trips there will be at Friday 5pm in Toronto instead of at a specific station.
- Weather values are modelled estimates for downtown Toronto, not weather station readings.

## Next steps

- Train on the full year of 2025 to capture seasons and give the model enough rainy hours to learn from.
- Predict demand per station instead of system-wide.
- Feed station-level forecasts into a linear program that decides how many bikes to move between stations while minimizing truck distance.

## How to run

1. Download the 2025 ridership zip from the [Open Data portal](https://open.toronto.ca/dataset/bike-share-toronto-ridership-data/) and take the July CSV (it's too big to store on GitHub).
2. Upload it to Google Drive and open `bikeshare_demand.ipynb` in Google Colab.
3. Change the file path in the loading cell to your copy of the CSV and run the cells in order.
