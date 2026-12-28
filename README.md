# Bike Share Toronto: Demand Forecasting and Rebalancing

Forecasting hourly Bike Share Toronto demand (system-wide and for the 50 busiest stations), then feeding the station forecasts into a linear program that plans how many bikes to move before the weekday morning rush.

**Tools:** Python, pandas, scikit-learn, PuLP (linear programming), matplotlib, Google Colab
**Data:** 7,812,520 trips from all of 2025 ([City of Toronto Open Data](https://open.toronto.ca/dataset/bike-share-toronto-ridership-data/)), hourly weather from [Open-Meteo](https://open-meteo.com/), station locations from Bike Share Toronto's live GBFS feed

Notebooks:
- [Full year analysis (main)](bikeshare_full_year.ipynb)
- [July 2025 analysis (first version)](bikeshare_demand.ipynb)

## Why this matters

Bike share stations often get unbalanced. In the morning people ride from residential areas into downtown, so neighbourhood stations empty out and downtown stations fill up. The operator has to move bikes around by truck ("rebalancing"). Knowing how much demand to expect at each station, and planning the moves ahead of time, means fewer empty and full stations.

## Results summary

| What | Result |
|---|---|
| System-wide hourly forecast (random forest + weather) | MAE 156 trips/hour, **31% better** than a same-hour-last-week baseline |
| Station-level forecasts (50 busiest stations) | **35–37% better** than each station's historical average |
| Rebalancing LP using the forecasts | **31% fewer** bikes out of place than no rebalancing, **6% fewer** than an LP using historical averages |

## 1. Seasonal and daily patterns

![Seasonal patterns](seasonal.png)

- July had about 10x more trips than February (about 1.19M vs 0.12M).
- Winter weekdays keep the same two commuter peaks (8am and 5pm), just about 5x smaller. Commuters keep riding in winter; leisure riding mostly disappears.

![Weekday vs weekend, July](hourly_pattern.png)

- Weekdays have commuting peaks at 8am and 5pm, weekends have one smooth afternoon curve.
- Members create the commuting peaks; casual riders mostly ride in the afternoon and evening.

## 2. System-wide hourly forecast

Features: hour, day of week, month, weekend flag, Ontario holidays, temperature, precipitation, snowfall.

Test set: the last 7 days of every month (so the test covers every season). Training: all other days.

| Model | MAE (trips per hour) |
|---|---|
| **Random forest + weather** | **156** |
| Random forest, no weather | 199 |
| Baseline: same hour last week | 227 |

- Weather cut the error by 22%. Temperature was almost as important as hour of day (feature importance 0.43 vs 0.46).
- Precipitation had low importance overall because rainy hours are rare, but rain has a big effect when it happens: on July 26, 2025, trips fell 76% within two hours of light rain starting.
- In my first July-only version, adding weather made the model worse (too few rainy hours in one month, so it overfit). A full year fixed that.

![Actual vs predicted, July version](predictions.png)

## 3. Station-level forecasts

For the 50 busiest stations, I predicted both departures and arrivals every hour (438,000 station-hours). The baseline is the station's average for that hour on weekdays or weekends, which is what an operator could use without a model.

| | Departures | Arrivals |
|---|---|---|
| Baseline (historical average) | 2.83 | 2.84 |
| **Random forest** | **1.85** | **1.80** |

MAE in bikes per station per hour (average is about 3.8).

## 4. Morning rush imbalance

![Station imbalance, July](station_imbalance.png)

- Downtown stations fill up in the morning, especially the Financial District along Bay St and Hospital Row.
- Residential areas around downtown (Liberty Village, Fort York, CityPlace, St. Lawrence, Queen West) lose bikes.
- Losses are spread across many stations, while gains are concentrated in a few downtown stations.

## 5. Rebalancing with linear programming

For each weekday morning (7–10am) in the test set, I formulated a transportation problem:

- **Supply:** stations forecast to gain bikes (take bikes away before the rush)
- **Demand:** stations forecast to lose bikes (bring bikes before the rush)
- **Decision variables:** bikes moved from station j to station i
- **Objective:** minimize total distance moved, plus a penalty for each bike of unmet shortage
- **Constraints:** can't remove more than a station's forecast surplus; each shortage is either covered or penalized

Then I checked each plan against what actually happened that morning.

![Rebalancing results](rebalancing.png)

| Plan (avg over 58 test weekdays, 45 mainland stations) | Bikes still out of place | Bike-km moved |
|---|---|---|
| No rebalancing | 647 | 0 |
| LP using historical averages | 478 | 223 |
| **LP using ML forecasts** | **449** | 241 |

- Planning at all gave the biggest gain (about 26–31%).
- Using the ML forecasts instead of averages gave an extra 6% improvement and beat the averages-based plan on 71% of days, at the cost of about 8% more bike-km.

## Data quality issue I found

In the July analysis, every station showed exactly the same number of trips starting and ending, which is impossible. In this dataset, `End_Station_Name` is a copy of `Start_Station_Name`: for trips where the start and end station IDs are different, the names still match 100% of the time. `End_Station_Id` is correct, so all station analysis uses IDs, with names looked up from the start columns.

## Limitations

- The station forecasts and LP only cover the 50 busiest stations (45 after removing Toronto Island stations, which trucks can't reach).
- Arrivals are counted by trip start hour, since trips are usually short.
- The LP uses straight-line distances and ignores truck capacity, routes and dock capacity. It's a planning model, not a full routing system.
- Station locations come from the current live feed, so a few 2025 stations may have moved.
- Weather values are modelled estimates for downtown Toronto, not weather station readings.

## Next steps

- Add truck capacity and routing (a vehicle routing problem) on top of the transportation LP.
- Use real station capacity and bike counts from the live feed as starting inventory.
- Extend to all stations and to the evening rush.

## How to run

1. Download the 2025 ridership zip from the [Open Data portal](https://open.toronto.ca/dataset/bike-share-toronto-ridership-data/) (too big to store on GitHub).
2. Upload the 12 monthly CSVs to Google Drive in a folder `bikeshare/2025`.
3. Open `bikeshare_full_year.ipynb` in Google Colab and run the cells in order. Weather and station locations are downloaded automatically.
