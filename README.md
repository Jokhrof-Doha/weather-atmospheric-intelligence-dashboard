# Weather and atmospheric dashboard

An R Shiny dashboard that shows current conditions, forecasts and air quality for any city in the world.

**[Open the live dashboard](https://jokhrof-042.shinyapps.io/weather_dashboard/)**

[![Dashboard showing live conditions for Dhaka, Bangladesh](docs/dashboard.jpg)](https://jokhrof-042.shinyapps.io/weather_dashboard/)

## What you can explore

| Tab | Contents |
| :-- | :-- |
| Overview | Summary of current conditions, with a plain-language interpretation |
| Meteorology | Temperature, humidity, pressure, wind, UV index and a 7-day outlook |
| Air quality | European AQI, PM2.5, PM10, CO, NO₂, SO₂, ozone and dust |
| Solar and soil | Solar radiation, wind gusts and soil temperature |
| Comfort and risk | Comfort score, heat stress, visibility and storm risk |
| Forecast lab | Hour-by-hour explorer with CSV download |

## Built with

R, Shiny, bslib, plotly, dplyr, tidyr and lubridate. Weather and air quality data come from the [Open-Meteo API](https://open-meteo.com/).

## License

[MIT](LICENSE)
