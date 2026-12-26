# Departure-Time Assistant

A mobile and web app that answers one question: **when should I leave?**

It predicts how long a trip will take in the next few hours, shows how sure it is, and suggests the best time to go. It covers two cities, İskenderun and Istanbul.

Graduation project, Computer Engineering, İskenderun Technical University (2026–2027).

> This page is an overview. The source code is in a private repository. If you would like to see it, message me on [LinkedIn](https://www.linkedin.com/in/o%C4%9Fuzhan-i%C5%9F%C4%B1k-4253513b1/).

## The app

| City view | Trip view | Map view |
| --- | --- | --- |
| ![City view with a map of Istanbul](screenshots/city.png) | ![Trip view showing arrival time](screenshots/trip.png) | ![Map view with predicted speed](screenshots/map.png) |

The interface is in Turkish. These screens use Istanbul open data from November 2024. In the trip view, leaving at 17:30 means arriving at 17:42, and waiting until 20:00 makes the trip 3.5 minutes shorter.

You can use it in two ways:

- **"If I leave now"**: shows the arrival time and whether waiting would help.
- **"I need to be there at..."**: gives the latest safe time to leave.

On İskenderun routes, a "why?" screen also explains what affects the prediction.

## How it works

```mermaid
flowchart LR
    A["Traffic and weather data"] --> B["Collector<br/>Spring Boot + PostgreSQL"]
    B --> C["Models<br/>CatBoost, XGBoost, EBM"]
    D["Istanbul open data<br/>1 year"] --> C
    C --> E["Prediction API<br/>FastAPI"]
    E --> F["Mobile and web app<br/>Expo / React Native"]
```

1. **Collector:** reads traffic and weather for 11 road points in İskenderun every 10 minutes, 24/7.
2. **Models:** predict traffic speed for the next hours. I compared CatBoost, XGBoost, Explainable Boosting Machines and ensembles.
3. **Prediction range:** conformal prediction turns a single number into a range, so the app can say, for example, "10 to 14 minutes" instead of just "12".
4. **API and app:** a FastAPI service returns the prediction and the advice. One Expo codebase covers iOS, Android and the web.

## Results

| What I measured | Result | Where |
| --- | --- | --- |
| CatBoost error compared to the best simple average | **31% lower** | Istanbul, 9 months of training data |
| Late arrivals when following the advice | **17% → 3%** | İskenderun, 165 back-tested trips |
| How often the real time falls in the 80% range | **74% → 80%** | İskenderun, after conformal prediction |
| Successful measurements by the collector | **97.7%** | İskenderun, first 3 weeks |

The lower late rate has a cost: people arrive 1.6 minutes early on average.

**The model only paid off with more data.** On Istanbul data, the gain over a simple average was 5% with one month of training data, 22% with three months and 31% with nine. In İskenderun I had only one month for training, and the gain was about 3%, which is not statistically significant. With that little data, a simple hourly average works just as well.

## Built with

Python, CatBoost, XGBoost, InterpretML, FastAPI, Java, Spring Boot, PostgreSQL, TypeScript, React Native (Expo), Docker

## Data

- Traffic, İskenderun: TomTom. Only summary results are shared here, no traffic data.
- Traffic, Istanbul: Istanbul Metropolitan Municipality Open Data Portal, hourly traffic density, 2024.
- Weather: Open-Meteo.
- Maps: © OpenStreetMap contributors.

This is a non-commercial student project.
