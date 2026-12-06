# Flight Delay Dashboard

<p align="center">
  <img src="docs/img/cover.jpg" alt="Flight Delay Dashboard cover" width="560">
</p>

An interactive dashboard of 2015 US flight delays. Pick a date range and an airport (or an airline) and linked charts break down the delay: a stacked bar per day, a pie by delay stage and a pie by cause. The airline page also ranks the top 10 carriers.

- `client/`: React, Vite and Plotly front end.
- `server/`: FastAPI back end that loads `flights.csv`, `airports.csv` and `airlines.csv` from `server/data/` (the CSVs are not committed).

## Run

```
cd server && uvicorn main:app --reload
cd client && npm install && npm run dev
```
