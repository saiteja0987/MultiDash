# MultiDash

## Overview
MultiDash is a modern, multi-page dashboard that combines real-time weather data, cryptocurrency market information, and live notifications via WebSockets. The application is built using Vite, React, TypeScript, Redux Toolkit, and Tailwind CSS, with APIs for weather, cryptocurrency, and news data.

## Features
- **Weather Dashboard**: Displays temperature, humidity, and conditions for predefined cities (New York, London, Tokyo).
- **Cryptocurrency Dashboard**: Provides live price, 24h change, and market cap for major cryptocurrencies (Bitcoin, Ethereum, and one more).
- **News Section**: Fetches the top five crypto-related headlines.
- **City Details Page**: Shows weather history, charts, and tabular data.
- **Crypto Details Page**: Displays historical pricing and extended metrics.
- **Real-Time Updates**:
  - Uses WebSocket (CoinCap) to receive live crypto price updates.
  - Simulated weather alerts.
- **Redux State Management**:
  - Stores user preferences (favorite cities/cryptos).
  - Manages API data globally with loading/error states.
- **Favorites Feature**:
  - Allows users to save favorite cities and cryptocurrencies.
- **Responsive UI**:
  - Adapts seamlessly from mobile to desktop screens using ShadCN UI components.
- **Deployment**:
  - Secure API keys using environment variables.
  - Hosted on Vercel/Netlify for public access.

## Tech Stack
- **Build Tool**: Vite
- **Framework**: React 18 with TypeScript
- **UI Library**: ShadCN UI (based on Radix UI primitives)
- **State Management**: Redux Toolkit
- **Styling**: Tailwind CSS
- **Data Fetching**:
  - OpenWeatherMap API for weather data
  - CoinGecko API for cryptocurrency data
  - NewsData.io for crypto-related news
  - CoinCap WebSocket for live price updates
- **Other**: React Query for caching, date-fns for date handling

## Installation & Setup
1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/Digital-Dashboard-App.git
   cd Digital-Dashboard-App
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables:**
   Create a `.env` file in the root directory and add your API keys:
   ```
   VITE_OPENWEATHER_API_KEY=your_openweather_api_key
   VITE_COINGECKO_API_KEY=your_coingecko_api_key
   VITE_NEWSDATA_API_KEY=your_newsdata_api_key
   VITE_COINCAP_API_KEY=your_coincap_api_key
   ```

4. **Run the development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:5173](http://localhost:5173) in your browser.

5. **Build for production:**
   ```bash
   npm run build
   npm run preview
   ```

## Challenges & Solutions
### API Limitations
- Some APIs have rate limits, so caching and error handling were implemented to prevent frequent failures.
- Alternative APIs were explored in case of unavailability.

### WebSocket Integration
- Implemented WebSocket listeners for real-time price updates.
- Used Redux to store and display live notifications.

### UI & Responsiveness
- Tailwind CSS and ShadCN UI were used to create a seamless UI across different screen sizes.

## Contributing
Feel free to submit issues and pull requests.

## License
This project is licensed under the MIT License.


