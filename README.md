# SIGNAL — Atmospheric Readout

A single-file, dark-mode weather dashboard that combines live OpenWeatherMap
data with 10 years of real historical Indian climate data to make smarter,
more honest predictions.

Open `weather-signal.html` in any browser. No install, no build step, no
server — everything (including ~360KB of embedded historical climate data)
lives inside that one HTML file.

---

## Quick start

1. Get a free API key at [openweathermap.org/api](https://openweathermap.org/api)
   (new keys can take up to a couple of hours to activate).
2. Open `weather-signal.html`.
3. Either:
   - Paste your key into the **API Key** field and search a city, or
   - Open the file in a text editor, find `const API_KEY = ''` near the top
     of the `<script>` tag, paste your key between the quotes, and save.
     The field will auto-hide and the page opens ready to go.
4. Click **📍 Sync** to use your browser's current location instead of
   typing a city.

Your API key is only ever sent to OpenWeatherMap. If typed into the field
(rather than baked into the file), it's never saved anywhere and disappears
when you close the tab.

---

## Features

### Live weather (needs an API key)
- Current conditions: temperature, feels-like, humidity, wind, pressure
- **Weather by time of day** — hourly (3-hour resolution) breakdown for
  today and the next several days, with day tabs to flip between them
- 5-day observed forecast, plus a **next-day prediction**
- **📍 Sync** button — uses your browser's geolocation to fetch weather for
  exactly where you are, and lines up "today/tomorrow" labels with your
  device's current date

### Historical Explorer (no API key needed — works offline)
- Look up the **10-year historical normal** (2016–2025 average, min, max)
  for any date, for any of the 31 loaded Indian cities
- **Long-range projection** — pick a future year (e.g. 2035, 2050) and get
  an estimate that combines the seasonal historical normal with that city's
  observed long-term warming/cooling trend
- A "sync to today" link resets the date field to your device's current date

### Design
- Dark mode by default, with a light-mode toggle
- Built around IMD's actual grid data — no filler, no placeholder numbers

---

## How the predictions work (and their limits)

**Next-day estimate (live search):**
Blends two signals — a least-squares trend line fitted across the last few
days of OpenWeatherMap's forecast (captures "what's happening this week"),
and, for the 31 cities with historical data loaded, the 10-year normal for
tomorrow's calendar date (captures "what's typical for this time of year").
Weighted 60% trend / 40% historical normal. The method note under the
forecast shows the exact numbers each time.

**Long-range projection (Historical Explorer):**
Takes a city's historical normal for the chosen calendar date and shifts it
by that city's long-term trend — fitted from 1951 vs. the 2016–2025 average.
This is a **simple linear extrapolation of one grid cell's own past data**,
not a climate model. Real long-range forecasting accounts for emissions
scenarios, ocean–atmosphere circulation, and regional feedbacks that a
straight line can't capture. Treat every projection as "if the recent trend
continues," with uncertainty growing the further out you project — the page
says this explicitly in every projection result.

**Neither tool is an official forecast.** For anything safety-critical, use
a licensed meteorological service.

---

## Data sources

| Source | Used for | Notes |
|---|---|---|
| [OpenWeatherMap API](https://openweathermap.org/api) | Live current conditions, hourly & 5-day forecast | Free tier: 3-hour resolution, ~5 days out |
| IMD gridded daily max-temperature data | Historical normals, long-range trend | 1°×1° grid over India, years 1951 + 2016–2025, embedded directly in the HTML file |

### Cities with historical data loaded
Ahmedabad, Agartala, Aizawl, Amaravati, Bengaluru, Bhopal, Bhubaneswar,
Chandigarh, Chennai, Dehradun, Gandhinagar, Gangtok, Guwahati, Hyderabad,
Imphal, Itanagar, Jaipur, Kohima, Kolkata, Lucknow, Mumbai, New Delhi,
Panaji, Patna, Pune, Raipur, Ranchi, Shillong, Shimla, Srinagar,
Thiruvananthapuram.

Each city is mapped to the nearest IMD grid cell with valid (non-missing)
data — typically within 0.1°–0.7° of the actual city center. Searching any
other city still works for live weather, just without the historical blend.

### Adding more cities
The historical dataset is built from raw `.GRD` binary files (31×31 grid,
little-endian float32, one value per day, `99.9` = missing). To add a city:
look up its lat/lon, find the nearest grid index
(`round(lat - 7.5)`, `round(lon - 67.5)`), and re-run the same extraction
against the source `.GRD` files to produce the `[mean, std, min, max, n]`
array per calendar date.

---

## Privacy

- **API key**: only sent to `api.openweathermap.org`. Typed keys live only
  in browser memory for the session; baked-in keys are visible in the page
  source (fine for personal/local use, not for public sharing).
- **Geolocation**: only requested when you click **Sync**, and only used to
  build the OpenWeatherMap request — never stored or sent anywhere else.
- **Historical data**: fully embedded, no network request required to use
  the Historical Explorer.

---

## Known limitations

- Free-tier OpenWeatherMap forecast only reaches ~5 days out and 3-hour
  resolution — the "hourly" timeline can't get finer than that.
- The long-term trend is based on just two clusters of years (1951, and
  2016–2025) — more scattered historical years would make the trend
  meaningfully more reliable.
- Historical data is **daily max-temperature only** — no humidity, rainfall,
  wind, or time-of-day granularity in the historical record.
- Coastal/mountainous cities are snapped to the nearest valid land grid
  cell, which can be up to ~0.7° (~75km) away from the exact city center.
