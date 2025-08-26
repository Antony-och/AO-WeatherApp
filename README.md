# Weather App

A beautiful, feature-rich weather application built with React, TypeScript, and Tailwind CSS. Get current weather conditions, 5-day forecasts, and manage your favorite locations.

## Features

- **Current Location Weather**: Automatically detects your location and shows weather
- **City Search**: Search for cities worldwide with debounced suggestions
- **5-Day Forecast**: Detailed weather outlook with daily highs and lows
- **Hourly Chart**: Mini temperature chart showing next 12 hours
- **Favorites**: Star locations to save them for quick access
- **Unit Toggle**: Switch between Celsius and Fahrenheit
- **Recent Searches**: Quick access to recently searched cities
- **Responsive Design**: Works beautifully on desktop and mobile
- **Caching**: Smart caching to reduce API calls and improve performance

## Setup

### Prerequisites

- Node.js 16+ and npm
- OpenWeatherMap API key (free at [openweathermap.org](https://openweathermap.org/api))

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd weather-app
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.example .env
```

4. Add your OpenWeatherMap API key to `.env`:
```env
VITE_OPENWEATHER_KEY=your_api_key_here
```

### Development

Start the development server:
```bash
npm run dev
```

Open [http://localhost:8080](http://localhost:8080) to view the app.

### Build

Create a production build:
```bash
npm run build
```

## Usage

1. **Getting Started**: The app will request location permission and show weather for your current location
2. **Search Cities**: Use the search bar to find weather for any city
3. **Save Favorites**: Click the star icon on weather cards to save locations
4. **View Favorites**: Access your saved locations from the favorites page
5. **Toggle Units**: Switch between °C and °F using the toggle in the header

## API Integration

The app uses the OpenWeatherMap API for:
- Current weather conditions
- 5-day/3-hour forecasts
- City geocoding and search

Data is cached for 10 minutes to optimize performance and reduce API calls.

## Technologies

- **React 18** with TypeScript
- **Vite** for fast development and building
- **Tailwind CSS** for styling
- **Recharts** for temperature visualization
- **React Router** for navigation
- **Lucide React** for icons
- **Radix UI** components via shadcn/ui

## Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── SearchBar.tsx   # City search with suggestions
│   ├── WeatherCard.tsx # Main weather display card
│   ├── MiniTempChart.tsx # Hourly temperature chart
│   └── ...
├── hooks/              # Custom React hooks
│   ├── useGeolocation.ts
│   ├── useLocalStorage.ts
│   └── useDebounce.ts
├── lib/                # Utilities and API
│   ├── api.ts          # OpenWeatherMap API client
│   └── format.ts       # Data formatting utilities
├── pages/              # Page components
│   ├── Home.tsx        # Main weather dashboard
│   └── Favorites.tsx   # Saved locations
└── ...
```

## License

MIT License - feel free to use this project for learning or personal use.