# Weather App

A simple desktop weather app built with PyQt5. Enter a city name and
get the current temperature, a weather emoji, and a short description,
powered by the [OpenWeatherMap API](https://openweathermap.org/api).

## Features

- Search current weather by city name
- Temperature shown in °C
- Emoji representation of current conditions (☀️ 🌧️ ⛈️ ❄️ etc.)
- Friendly, specific error messages (invalid city, bad API key, no
  internet connection, server errors, etc.)

## Screenshot

*(Add a screenshot here once you have one, e.g. `docs/screenshot.png`)*

## Requirements

- Python 3.9+
- A free API key from [OpenWeatherMap](https://openweathermap.org/api)

## Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your-username>/weather-app.git
   cd weather-app
   ```

2. **Create a virtual environment (recommended)**

   ```bash
   python3 -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Add your API key**

   Copy `.env.example` to `.env` and paste in your own key:

   ```bash
   cp .env.example .env
   ```

   ```
   OPENWEATHER_API_KEY=your_actual_key_here
   ```

   The app reads this key from the environment at runtime, so your
   real key is never hardcoded in the source or committed to git.

## Running the app

```bash
python3 weather_app.py
```

Type a city name and click **Get weather**.

## Project Structure

```
weather-app/
│
├── weather_app.py     # Main application
├── requirements.txt    # Python dependencies
├── .env.example        # Template for your API key (safe to commit)
├── .gitignore
└── README.md
```

## Security note

⚠️ Never commit your real `.env` file or hardcode an API key directly
in `weather_app.py`. This repo's `.gitignore` already excludes `.env`
for you — just make sure you don't add it manually with `git add -f`.

If you ever accidentally commit a real key, treat it as compromised:
regenerate a new key from your OpenWeatherMap account and revoke the
old one.

## Possible improvements

- Show a 5-day forecast
- Support Fahrenheit/Celsius toggle
- Remember last-searched city
- Package as a standalone executable (PyInstaller)
