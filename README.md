# React Weather App

A responsive weather dashboard built with React and Vite. Search for a city, view its current conditions, browse a 24-hour forecast, and check a six-day outlook powered by Open-Meteo.

**Live Demo:** [View Live App](https://react-project-weather-app-livid.vercel.app/)

## Features

- City autocomplete with up to five suggestions
- Current temperature and "feels like" temperature
- Today's minimum and maximum temperatures
- Current humidity and wind speed
- Horizontal 24-hour forecast
- Six-day forecast excluding the current day
- Weather condition icons and labels for WMO weather codes
- Responsive glass-style interface built with Tailwind CSS
- Automatic timezone handling through the Open-Meteo API

## Technology Stack

- React 19
- Vite 8
- Tailwind CSS 4
- Open-Meteo Geocoding API
- Open-Meteo Forecast API
- ESLint

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Tharmeem1999/React_Project-Weather_App.git
   cd React_Project-Weather_App
   ```

2. Install the dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open the local URL printed by Vite in your browser.

No API key or environment variable is required. Both Open-Meteo endpoints are public and are called directly from the browser.

## Usage

1. Enter at least three characters in the city search field.
2. Select a city and country from the suggestions.
3. Review the current weather in the summary card.
4. Scroll horizontally through the hourly forecast.
5. Review the six-day outlook below the hourly section.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create an optimized production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the project |

## Project Structure

```text
React_Project-Weather_App/
├── public/
├── src/
│   ├── components/
│   │   ├── CurrentWeather.jsx
│   │   ├── Forecast.jsx
│   │   ├── ForecastCard.jsx
│   │   ├── Header.jsx
│   │   ├── HourlyForecast.jsx
│   │   ├── HourlyForecastCard.jsx
│   │   ├── HumidityCard.jsx
│   │   ├── SearchBar.jsx
│   │   ├── WindSpeedCard.jsx
│   │   └── weatherDataDocs.js
│   ├── utils/
│   │   └── weather.js
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

## How It Works

1. `SearchBar` sends city names to the Open-Meteo Geocoding API after the query reaches three characters.
2. Selecting a suggestion passes the city's latitude, longitude, name, and country to `App`.
3. `App` requests current, daily, and hourly weather data for that location.
4. The raw API response is transformed into reusable current, hourly, and forecast data.
5. React components render the transformed data with Tailwind CSS styles and WMO weather-code icons.

## Screenshots

<img width="1125" height="837" alt="img1" src="https://github.com/user-attachments/assets/7ffc5d92-1418-4762-977a-f0c01e1a56d8" />
<img width="1123" height="721" alt="img2" src="https://github.com/user-attachments/assets/4d488318-35b3-4e30-92fc-9dd71270989e" />
<img width="1111" height="962" alt="img3" src="https://github.com/user-attachments/assets/e3a5b8eb-1038-4e60-97b2-6738bd62e821" />
<img width="1112" height="1012" alt="img4" src="https://github.com/user-attachments/assets/5dc17648-b3c0-4978-ab9d-44c93fb45138" />

## Data Source

Weather and location data are provided by [Open-Meteo](https://open-meteo.com/).

- [Geocoding API](https://open-meteo.com/en/docs/geocoding-api)
- [Weather Forecast API](https://open-meteo.com/en/docs)

## Production Build

```bash
npm run build
npm run preview
```

The production output is generated in the `dist/` directory and can be deployed to any static hosting provider.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## Author

Created as a Professional React Project for practice, experimentation, and portfolio-style showcasing.
