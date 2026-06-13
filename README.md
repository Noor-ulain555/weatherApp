# WeatherApp

A native Android weather application that provides real-time weather data and 24-hour forecasts using GPS-based location detection and a live weather API.

---

## Screenshots

| Home (Day) | Home (Night) | City Search |
|---|--|---|
| ![Day view](screenshots/home.jpeg) |  

---


## Features

- **Live weather data** — current temperature, condition, and icon pulled from WeatherAPI.com
- **GPS auto-detection** — detects the user's location on launch and fetches local weather automatically
- **City search** — manually search any city worldwide
- **24-hour forecast** — horizontal scrolling RecyclerView showing time, temperature, condition icon, and wind speed for each hour
- **Dynamic background** — background image switches between day and night based on live API data

---

## Tech Stack

| Category | Technology |
|---|---|
| Language | Java |
| UI | XML Layouts, Material Design 3 |
| Networking | Volley |
| Image Loading | Picasso |
| Location | Google Play Services (FusedLocationProvider), Geocoder |
| Weather API | [WeatherAPI.com](https://www.weatherapi.com) — forecast endpoint |
| Min SDK | API 24 (Android 7.0 Nougat) |
| Target SDK | API 34 (Android 14) |

---

## Architecture

Single-activity architecture with a clean separation between the data model, adapter, and UI layer:

```
com.noorulaain.weatherapp/
├── MainActivity.java       # UI, location handling, API requests
├── WeatherAdapter.java      # RecyclerView adapter for hourly forecast
└── WeatherRVModel.java      # Data model for forecast items
```

---

## Getting Started

### Prerequisites

- Android Studio Hedgehog or later
- A free API key from [weatherapi.com](https://www.weatherapi.com/signup.aspx)

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Noor-ulain555/WeatherApp.git
   ```

2. Open the project in Android Studio.

3. Add your WeatherAPI key in `MainActivity.java`:
   ```java
   String apiKey = "YOUR_API_KEY_HERE";
   ```

4. Run on an emulator or physical device (API 24+).

---

## Permissions

The app requests the following permissions at runtime:

- `ACCESS_FINE_LOCATION` — precise GPS coordinates for weather lookup
- `ACCESS_COARSE_LOCATION` — fallback network-based location
- `INTERNET` — fetching weather data from the API

---

## API Reference

Weather data is sourced from the **WeatherAPI.com** forecast endpoint:

```
GET https://api.weatherapi.com/v1/forecast.json
  ?key={API_KEY}
  &q={city or lat,lon}
  &days=1
  &aqi=yes
```

Fields used: `current.temp_c`, `current.is_day`, `current.condition`, `forecast.forecastday[0].hour[]`

---

## License

