# 🌍 AtmosView — Weather & Air Quality App

Real-time weather and air quality data for any city in the world.  
Built with the **OpenWeatherMap API** (free tier).

---

## 📦 Project Structure

```
atmosview/
├── cli/                    ← Python command-line app
│   ├── weather_aqi.py      ← Main CLI entry point
│   ├── api.py              ← API request functions
│   ├── utils.py            ← Calculations & formatting helpers
│   ├── config.py           ← Settings and constants
│   └── requirements.txt    ← Python dependencies
│
├── web/                    ← Browser-based web app
│   ├── index.html          ← App shell
│   ├── style.css           ← Dark atmospheric UI styles
│   └── app.js              ← All front-end logic (vanilla JS)
│
└── README.md
```

---

## 🔑 Getting an API Key

1. Sign up free at [openweathermap.org](https://openweathermap.org/api)
2. Go to **My API Keys** in your account dashboard
3. Copy your key — the **free plan** includes both the Weather and Air Pollution endpoints

---

## 🖥 CLI App (Python)

### Installation

```bash
cd cli
pip install -r requirements.txt
```

### Set your API key (recommended)

```bash
# macOS / Linux
export OWM_API_KEY=your_api_key_here

# Windows CMD
set OWM_API_KEY=your_api_key_here

# Windows PowerShell
$env:OWM_API_KEY="your_api_key_here"
```

If not set, the app will prompt you to enter it at runtime.

### Usage

```bash
# Interactive mode (prompts for city)
python weather_aqi.py

# Pass city directly
python weather_aqi.py --city "London"

# With country code (avoids ambiguity)
python weather_aqi.py --city "Springfield,US"

# Imperial units (°F, mph)
python weather_aqi.py --city "New York" --units imperial

# Save output as JSON
python weather_aqi.py --city "Tokyo" --save

# Disable color output (for piping or logging)
python weather_aqi.py --city "Mumbai" --no-color

# Show all options
python weather_aqi.py --help
```

### Sample Output

```
  ╔══════════════════════════════════════════╗
  ║   AtmosView — Weather & Air Quality CLI  ║
  ╚══════════════════════════════════════════╝

  📍 London, England  [GB]
  Coordinates: 51.5074°N  -0.1278°E
  Local Time:  14:32  Thu 14 Mar 2024

  ───────────────────────────────────────────────────────
  CURRENT WEATHER
  ───────────────────────────────────────────────────────

  ⛅  11°C   Partly cloudy
  Feels like 9°C  ·  Min 8°C  ·  Max 13°C

  💧 Humidity          68%        ████████░░░░░░░
  🌬  Wind              4.1 m/s W  ██░░░░░░░░░░░░░
  👁  Visibility        10.0 km    ████████████████░░░░
  🔵 Pressure          1015 hPa
  🌅 Sunrise           07:15  Thu 14 Mar 2024
  🌇 Sunset            18:52  Thu 14 Mar 2024

  ───────────────────────────────────────────────────────
  AIR QUALITY INDEX (US Standard)
  ───────────────────────────────────────────────────────

  AQI: 42   ▶  Good
  ████████░░░░░░░░░░░░░░░░░░░░░░
  Good          Moderate      Unhealthy     Hazardous

  Pollutant Breakdown:
  PM2.5       8.30 μg/m³  ▪▪
  PM10       14.20 μg/m³  ▪▪▪
  NO₂        18.50 μg/m³  ▪▪▪▪
  O₃         45.00 μg/m³  ▪▪▪▪▪▪▪▪▪
  SO₂         2.10 μg/m³  ▪
  CO        230.40 μg/m³  ▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪▪
  NH₃         1.20 μg/m³  ▪

  ───────────────────────────────────────────────────────
  Data: OpenWeatherMap API  ·  2024-03-14 14:32
```

---

## 🌐 Web App

### Run locally

Simply open `web/index.html` in any modern browser — no server or build step needed.

```bash
# macOS
open web/index.html

# Linux
xdg-open web/index.html

# Or drag the file into your browser
```

### Features

- Search any city worldwide
- Quick-select chips for popular cities
- Live temperature, weather description, feels-like
- Humidity, wind, visibility, pressure, sunrise/sunset
- AQI calculated from PM2.5 (US EPA standard)
- Color-coded AQI bar and badge (Good → Hazardous)
- Full pollutant breakdown: PM2.5, PM10, NO₂, O₃, SO₂, CO, NH₃
- Download all data as a JSON snapshot

---

## 📡 APIs Used

| API | Endpoint | Purpose |
|-----|----------|---------|
| Geocoding | `/geo/1.0/direct` | Convert city name → lat/lon |
| Current Weather | `/data/2.5/weather` | Temperature, wind, humidity, etc. |
| Air Pollution | `/data/2.5/air_pollution` | PM2.5, PM10, NO₂, O₃, SO₂, CO, NH₃ |

All three are included in the **free tier** of OpenWeatherMap.

---

## 🧮 AQI Calculation

The US AQI is calculated from **PM2.5** concentration using the EPA linear interpolation formula:

```
AQI = ((I_hi - I_lo) / (C_hi - C_lo)) × (C_pm25 - C_lo) + I_lo
```

Where `C_lo/C_hi` are the PM2.5 concentration breakpoints and `I_lo/I_hi` are the corresponding AQI index breakpoints.

| AQI Range | Category |
|-----------|----------|
| 0–50 | Good 🟢 |
| 51–100 | Moderate 🟡 |
| 101–150 | Unhealthy for Sensitive Groups 🟠 |
| 151–200 | Unhealthy 🔴 |
| 201–300 | Very Unhealthy 🟣 |
| 301–500 | Hazardous ⚫ |

---

## 🛠 Tech Stack

**CLI:**  Python · Requests · JSON · OS · argparse · datetime

**Web:**  HTML5 · CSS3 · Vanilla JavaScript · OpenWeatherMap REST API · Fetch API

---

## 🤝 Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m 'Add forecast feature'`
4. Push and open a PR

---

## 📄 License

MIT License — free to use and modify.
