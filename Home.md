# CryptoTracker App Wiki
This web application provides an overview of the most popular cryptocurrencies, displaying their prices, market capitalization, and daily trading volume. Users can sign in using Firebase Authentication to track price dynamics through interactive charts powered by Chart.js and create their own portfolio. Global state management is handled using Pinia, while data is fetched from an external API via a dedicated service layer.

# Project Overview
The Crypto Dashboard App is a dynamic web application that allows users to:

* Explore real-time data on the most popular cryptocurrencies, including current price, market cap, and daily volume.

* Visualize market trends through interactive charts powered by Chart.js, enabling users to monitor price movements over time.

* Create and manage a personal crypto portfolio, with user authentication handled via Firebase.

The application is built using Vue.js 3 and integrates state management with Pinia. Cryptocurrency data is fetched from the CoinGecko API through a dedicated service layer, and Vue3-carousel is used to highlight trending coins. Navigation between views is handled with Vue Router, providing a smooth and intuitive user experience.

# Project File Structure
The CryptoTracker project follows a modular and scalable folder structure, ensuring maintainability and clarity across all layers of the application. Below is a breakdown of the key directories and their responsibilities:

```plaintext
.
├── public/
│   └── static/                     # Contains static assets like cryptocurrency icons
│       └── [coin-logos].png        # Example: bitcoin.png, ethereum.png
│
├── src/                            # Source files for the application
│   ├── assets/                     # Global assets such as images or styling
│
│   ├── components/                 # Reusable Vue components for the UI
│   │   ├── CoinCardsComponent.vue      # Displays coin information in card format
│   │   ├── HomepageComponent.vue       # Main landing page
│   │   ├── InvestInCoinsComponent.vue  # Modal to simulate coin investment
│   │   ├── LiveMarketComponent.vue     # Shows real-time market updates
│   │   ├── LoginComponent.vue          # Login interface
│   │   ├── MyPortfolio.vue             # Displays logged-in user's portfolio
│   │   ├── NavbarComponent.vue         # Top navigation bar
│   │   ├── PopularCoinsComponent.vue   # Highlights trending cryptocurrencies
│   │   ├── PortfolioComponent.vue      # Overview of selected coins
│   │   ├── RegisterComponent.vue       # User registration form
│   │   └── WalletComponent.vue         # Shows user's wallet value in USD
│
│   ├── firebase/                   # Firebase configuration and initialization
│   │   └── firebase.js             # Firebase setup (Auth + Firestore)
│
│   ├── router/                     # Application routing
│   │   └── index.js                # Defines routes and navigation guards
│
│   ├── services/                   # API communication and business logic
│   │   ├── authService.js          # Authentication logic (login, register, logout)
│   │   ├── ChartService.js         # Fetches historical pricing data for charts
│   │   └── CoinService.js          # Retrieves market data and coin info from CoinGecko
│
│   ├── store/                      # Global state management using Pinia
│   │   └── coinStore.js            # Stores and manages selected coins and portfolio data
│
│   ├── App.vue                     # Root component; renders the router view
│   └── main.js                     # Application entry point; initializes Vue, Router, and Pinia
│
├── index.html                      # HTML entry point with the main app mount target
├── package.json                    # Project metadata and dependency declarations
├── postcss.config.js               # PostCSS setup for Tailwind CSS
├── tailwind.config.js              # Tailwind configuration file
└── vite.config.js                  # Vite configuration for bundling and optimization