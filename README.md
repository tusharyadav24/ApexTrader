`# ApexTrader 📈

[![MERN Stack](https://img.shields.io/badge/Stack-MERN-blue?style=for-the-badge&logo=react)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-v22+-green?style=for-the-badge&logo=node.js)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-5.x-lightgrey?style=for-the-badge&logo=express)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas%20%7C%207.x-darkgreen?style=for-the-badge&logo=mongodb)](https://www.mongodb.com/)
[![React](https://img.shields.io/badge/React-19.x-61DAFB?style=for-the-badge&logo=react)](https://react.dev/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Nginx](https://img.shields.io/badge/Nginx-1.27--Alpine-009639?style=for-the-badge&logo=nginx)](https://nginx.org/)
[![License](https://img.shields.io/badge/License-ISC-yellow?style=for-the-badge)](LICENSE)

**ApexTrader** is a modern, full-stack MERN (MongoDB, Express, React, Node.js) trading and investment platform inspired by industry-leading broker architectures such as **Zerodha (Kite & Console)**.

It delivers an end-to-end investment ecosystem featuring an animated corporate landing and onboarding portal, an interactive real-time simulated trading terminal, live Chart.js and SVG sparkline analytics, paper trading order execution, margin management, persistent MongoDB session authentication, and full **Docker & Docker Compose** containerization.

---

## 🌐 Live Deployments

| Component | Platform | Live URL |
| :--- | :--- | :--- |
| **Corporate / Landing Website** | Render | [https://apextrader-frontend-1.onrender.com](https://apextrader-frontend-1.onrender.com) |
| **Trading Dashboard** | Render | [https://apextrader-dashboard-1.onrender.com](https://apextrader-dashboard-1.onrender.com) |
| **Backend REST API** | Render | [https://apextrader-backend.onrender.com](https://apextrader-backend.onrender.com) |

---

## 📑 Table of Contents

- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Project Directory Structure](#-project-directory-structure)
- [Technology Stack](#-technology-stack)
- [Docker Setup](#-docker-setup)
  - [1. Full Stack with Docker Compose](#1-full-stack-with-docker-compose)
  - [2. Build & Run Services Individually](#2-build--run-services-individually)
  - [3. `.dockerignore` Configuration](#3-dockerignore-configuration)
- [Getting Started & Local Setup (Without Docker)](#-getting-started--local-setup-without-docker)
- [Environment Variables](#-environment-variables)
- [API Reference](#-api-reference)
- [Dashboard Modules Deep Dive](#-dashboard-modules-deep-dive)
- [Security Best Practices Implemented](#-security-best-practices-implemented)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🚀 Key Features

### 🏢 1. Marketing & Onboarding Portal (`frontend/`)
- **Brand Story & Ecosystem**: Interactive sections covering ApexTrader's products (Kite, Console, Coin, Kite Connect API, Varsity), pricing structure, team & about page, and support portal.
- **Scroll-Reveal & UI Animations**: Powered by `IntersectionObserver` + `MutationObserver` (`.scroll-reveal` / `.revealed` with staggered delays), sticky navbar scroll shadow (`.navbar.scrolled`), glassmorphism cards, and hero scroll indicators.
- **User Onboarding & Dashboard Redirect**: Account registration (`POST /register`) with validation, password strength checks, and automatic post-signup redirect to the trading dashboard (`REACT_APP_DASHBOARD_URL` or `http://localhost:3001` locally).
- **Render Keep-Alive**: Background health ping every 10 minutes (`GET /health`) to prevent cold sleeps on free-tier hosting.

### 📊 2. Real-Time Trading Console (`dashboard/`)
- **Live Market Engine (`LiveMarketContext` & `/live`)**: Client-side simulated NSE market feed updating 15+ stocks and 4 benchmark indices (**NIFTY 50**, **SENSEX**, **BANK NIFTY**, **INDIA VIX**) every `1.8s` (toggleable to `0.75s` Fast mode) with Pause/Resume controls, green/red tick flash indicators (`.tick-flash-up` / `.tick-flash-down`), SVG `MiniSparkline` graphs, Chart.js live price charts, Top Gainers/Losers & sector filters, and intraday Low–High range bars.
- **Synced Live Watchlist**: Real-time ticker watchlist synced with `LiveMarketContext`, live status indicator dot, percentage changes, search filter, Chart.js Doughnut distribution, and one-click Buy/Sell actions pre-filled with the live LTP.
- **Live Indices Top Bar**: Continuous benchmark updates for **NIFTY 50** and **SENSEX** with tick-direction flash feedback.
- **Order Placement Engine (`BuyActionWindow`)**: Responsive, draggable Buy/Sell modal pre-populated with symbol, trade mode (`BUY`/`SELL`), and live market price.
- **Holdings & Portfolio Analytics**: Portfolio ledger detailing Instrument, Qty, Avg. Cost, LTP, Current Value, P&L, Net/Day change, and a Chart.js Vertical Bar Chart (`VerticalGraph`).
- **Open Positions Tracking**: Intraday and CNC position tracker calculating P&L metrics.
- **Orders Book**: Executed order log with BUY/SELL badges and instant order cancellation.
- **Funds & Margin Simulator**: Equity balance breakdown (Available Margin, Used Margin, Available Cash, Collateral, Payin, SPAN, Exposure) with simulated UPI Add Funds / Withdraw actions.

### 🔐 3. Backend & Security Architecture (`backend/`)
- **Passport.js Session Authentication**: Cookie-based authentication with `passport-local` and `passport-local-mongoose`.
- **Persistent Mongo Session Store**: Uses `connect-mongo` to persist sessions across restarts.
- **Auto-Seeding Database**: Automatically seeds initial holdings and positions on first database connection if collections are empty.
- **Healthcheck & Route Aliases**: Exposes `GET /health` for container healthchecks/keep-alive alongside clean REST endpoints and case-insensitive aliases.
- **Dynamic CORS Integration**: Automatically permits local development origins (`localhost` / `127.0.0.1`) and deployed Render origins with `credentials: true`.

---

## 🏗 System Architecture

```mermaid
flowchart TD
    subgraph Clients["Frontend Clients (Nginx / React)"]
        Landing["Marketing Portal\nPort: 3000\n/signup, /about, /pricing, /products, /support"]
        Dashboard["Trading Dashboard\nPort: 3001\n/, /live, /orders, /holdings, /positions, /funds"]
    end

    subgraph Server["Backend API Gateway (Node.js / Express)"]
        Express["Express.js Server\nPort: 3002\n(Passport Session Auth, CORS & /health)"]
        AuthModule["Passport.js Local Strategy"]
        SeedEngine["Initial Data Seeder"]
    end

    subgraph Database["MongoDB (Docker mongo:7 or Atlas)"]
        UsersCol[("Users Collection")]
        SessionsCol[("Sessions Store (connect-mongo)")]
        HoldingsCol[("Holdings Collection")]
        PositionsCol[("Positions Collection")]
        OrdersCol[("Orders Collection")]
    end

    Landing -->|"Registration (POST /register) & Keep-Alive (GET /health)"| Express
    Dashboard -->|"Auth & Session (POST /login, GET /me)"| Express
    Dashboard -->|"Portfolio, Orders & Funds (CRUD)"| Express
    Express --> AuthModule
    Express --> SeedEngine
    AuthModule --> UsersCol
    Express --> SessionsCol
    Express --> HoldingsCol
    Express --> PositionsCol
    Express --> OrdersCol
```

---

## 📂 Project Directory Structure

```text
ApexTrader/
├── backend/                         # Express.js REST API Server (Port 3002)
│   ├── models/                      # Mongoose data models
│   │   ├── HoldingsModel.js
│   │   ├── OrdersModel.js
│   │   ├── PositionsModel.js
│   │   └── UserModel.js             # passport-local-mongoose auth model
│   ├── schemas/                     # Mongoose schemas
│   │   ├── HoldingSchema.js
│   │   ├── OrdersSchema.js
│   │   ├── PositionsSchema.js
│   │   └── UserSchema.js
│   ├── .dockerignore                # Excludes node_modules, .env, .git, logs
│   ├── .env.example                 # Backend environment variable template
│   ├── Dockerfile                   # Node 22 Alpine production image
│   ├── index.js                     # Express app, auth, routes, seeding
│   └── package.json
│
├── dashboard/                       # React Trading Terminal (Port 3001)
│   ├── public/                      # Static HTML & manifest
│   ├── src/
│   │   ├── components/
│   │   │   ├── BuyActionWindow.js   # Draggable Buy/Sell modal
│   │   │   ├── BuyActionWindow.css
│   │   │   ├── Dashboard.js         # Layout & routes (/, /live, /orders, etc.)
│   │   │   ├── DoughnoutChart.js    # Watchlist price Doughnut chart
│   │   │   ├── Funds.js             # Margin & simulated UPI transfer console
│   │   │   ├── GeneralContext.js    # Buy/Sell modal state context
│   │   │   ├── Holdings.js          # Portfolio holdings table & bar chart
│   │   │   ├── Home.js              # Auth gate + LiveMarketProvider shell
│   │   │   ├── LiveMarketContext.js # Simulated real-time stock & index ticks
│   │   │   ├── LiveStocks.js        # /live terminal with Chart.js & sparklines
│   │   │   ├── Login.js             # Dashboard sign-in form
│   │   │   ├── Menu.js              # Navigation bar & profile dropdown
│   │   │   ├── Orders.js            # Executed orders book & cancellation
│   │   │   ├── Positions.js         # Open positions ledger
│   │   │   ├── Summary.js           # Account summary & Live Market Movers
│   │   │   ├── TopBar.js            # Live NIFTY 50 & SENSEX ticker bar
│   │   │   ├── VerticalGraph.js     # Holdings Bar chart
│   │   │   └── WatchList.js         # Live watchlist sidebar
│   │   ├── data/
│   │   │   └── data.js              # Seed watchlist, holdings & positions data
│   │   ├── api.js                   # Axios client (withCredentials: true)
│   │   ├── index.css                # Glassmorphism, animations & tick flashes
│   │   └── index.js                 # React mount + IntersectionObserver reveal
│   ├── .dockerignore                # Excludes node_modules, build, .env, logs
│   ├── .env.example                 # Dashboard env template
│   ├── Dockerfile                   # Multi-stage Node 22 build -> Nginx Alpine
│   ├── nginx.conf                   # SPA routing fallback & static asset caching
│   └── package.json
│
├── frontend/                        # React Marketing & Signup Portal (Port 3000)
│   ├── public/
│   │   └── assets/                  # Logos, illustrations & team images
│   ├── src/
│   │   ├── landing_page/
│   │   │   ├── about/               # About & Team pages
│   │   │   ├── home/                # Hero, Awards, Stats, Pricing, Education
│   │   │   ├── pricing/             # Brokerage & fee breakdown
│   │   │   ├── products/            # Product showcase & ApexTrader Universe
│   │   │   ├── signup/              # Account registration & redirect flow
│   │   │   ├── support/             # Helpdesk & ticket categories
│   │   │   ├── Footer.js
│   │   │   ├── Navbar.js
│   │   │   ├── Notfound.js
│   │   │   └── OpenAccount.js
│   │   ├── index.css                # Scroll-reveal, navbar scroll & theme CSS
│   │   └── index.js                 # Router, scroll-reveal & /health keep-alive
│   ├── .dockerignore                # Excludes node_modules, build, .env, logs
│   ├── .env.example                 # Frontend env template
│   ├── Dockerfile                   # Multi-stage Node 22 build -> Nginx Alpine
│   ├── nginx.conf                   # SPA routing fallback & static asset caching
│   └── package.json
│
├── .dockerignore                    # Root Docker ignore rules
├── .gitignore                       # Git ignore rules
├── docker-compose.yml               # Multi-container orchestration (mongo, backend, dashboard, frontend)
└── README.md                        # Project documentation
```

---

## 🛠 Technology Stack

### Frontend & Dashboard
- **React.js (v19)**: Component-driven UI architecture.
- **React Router DOM (v7 / v8)**: Client-side SPA routing.
- **Axios**: HTTP client configured with `withCredentials: true`.
- **Material-UI (MUI & MUI Icons)**: Icons and animated tooltips.
- **Chart.js & react-chartjs-2**: Live line charts, doughnut charts, and vertical bar charts.
- **Bootstrap 5 & Custom CSS**: Responsive layouts, glassmorphism cards, scroll-reveal transitions, and live tick flash animations.

### Backend & Database
- **Node.js (v22+) & Express.js (v5)**: RESTful API server.
- **MongoDB & Mongoose (v9)**: Document database and ODM.
- **Passport.js & passport-local-mongoose**: Local authentication and salted password hashing.
- **connect-mongo & express-session**: Persistent MongoDB session store.

### DevOps & Containerization
- **Docker & Docker Compose**: Multi-container orchestration for MongoDB, Backend, Dashboard, and Frontend.
- **Nginx (1.27 Alpine)**: Lightweight production static server with SPA `try_files` fallback for `frontend` and `dashboard`.

---

## 🐳 Docker Setup

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (with Docker Compose v2+)

### 1. Full Stack with Docker Compose

Run the entire ApexTrader stack (**MongoDB + Backend + Dashboard + Frontend**) with one command from the project root:

```bash
docker compose up -d --build
```

Once healthy, access the services at:
- **Marketing Portal (`frontend`)**: [http://localhost:3000](http://localhost:3000)
- **Trading Dashboard (`dashboard`)**: [http://localhost:3001](http://localhost:3001)
- **Backend API (`backend`)**: [http://localhost:3002/health](http://localhost:3002/health)
- **MongoDB (`mongo`)**: `mongodb://localhost:27017/apextrader`

> **Note:** By default, `docker-compose.yml` connects `backend` to the containerized `mongo` service (`mongodb://mongo:27017/apextrader`) with persistent volume `mongo_data`. To connect Compose to MongoDB Atlas instead, export `MONGO_URL` (or place it in a root `.env` file) before running `docker compose up -d --build`.

Useful Compose commands:
```bash
# View container status
docker compose ps

# Tail logs for all services (or a single service)
docker compose logs -f
docker compose logs -f backend

# Stop containers (preserve MongoDB volume)
docker compose down

# Stop containers and remove MongoDB data volume
docker compose down -v
```

### 2. Build & Run Services Individually

You can also build and run any service standalone (for example, running the backend against MongoDB Atlas using `backend/.env`):

```bash
# Backend (port 3002)
docker build -t apextrader-backend ./backend
docker run -d --name apextrader-api -p 3002:3002 --env-file ./backend/.env apextrader-backend

# Dashboard (port 3001 -> Nginx port 80)
docker build -t apextrader-dashboard ./dashboard
docker run -d --name apextrader-dashboard -p 3001:80 apextrader-dashboard

# Frontend (port 3000 -> Nginx port 80)
docker build -t apextrader-frontend ./frontend
docker run -d --name apextrader-frontend -p 3000:80 apextrader-frontend
```

To bake custom API/Dashboard URLs into the React builds at image build time:
```bash
docker build --build-arg REACT_APP_API_URL=https://your-api.example.com -t apextrader-dashboard ./dashboard
docker build \
  --build-arg REACT_APP_API_URL=https://your-api.example.com \
  --build-arg REACT_APP_DASHBOARD_URL=https://your-dashboard.example.com \
  -t apextrader-frontend ./frontend
```

### 3. `.dockerignore` Configuration

Both the root `.dockerignore` and service-level `.dockerignore` files (`backend/.dockerignore`, `dashboard/.dockerignore`, `frontend/.dockerignore`) exclude:
- `node_modules/`, `build/`, `dist/`, and `coverage/` (prevents huge build contexts and stale local builds)
- `.env` and `.env.*` (prevents baking secrets into images, while allowing `.env.example`)
- `.git/`, `.gitignore`, IDE/OS metadata (`.DS_Store`, `.vscode`, `.idea`), and debug logs

---

## ⚙️ Getting Started & Local Setup (Without Docker)

### Prerequisites
- [Node.js](https://nodejs.org/) (v22.22+ recommended)
- [npm](https://www.npmjs.com/)
- [MongoDB](https://www.mongodb.com/) (Local instance or MongoDB Atlas connection string)

### 1. Backend Setup
```bash
cd backend
npm install
cp .env.example .env   # Update MONGO_URL and SESSION_SECRET
npm start              # Runs on http://localhost:3002
```

### 2. Trading Dashboard Setup
```bash
cd dashboard
npm install
cp .env.example .env   # Sets PORT=3001 and REACT_APP_API_URL=http://localhost:3002
npm start              # Runs on http://localhost:3001
```

### 3. Frontend Landing Page Setup
```bash
cd frontend
npm install
cp .env.example .env   # Optional: PORT=3000, REACT_APP_API_URL, REACT_APP_DASHBOARD_URL
npm start              # Runs on http://localhost:3000
```

---

## 🔑 Environment Variables

### Backend (`backend/.env` — see `backend/.env.example`)
| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `PORT` | Port for the Express backend server | `3002` |
| `MONGO_URL` | MongoDB connection URI (Atlas or local) | `mongodb://localhost:27017/apextrader` |
| `SESSION_SECRET` | Secret key used to sign session cookies | `apextrader_secret_key_2024` |
| `NODE_ENV` | Environment mode (`development` or `production`) | `development` |
| `BYPASS_AUTH` | Set to `false` in `production` to enforce strict session auth | `true` (bypassed unless `NODE_ENV=production` and `BYPASS_AUTH=false`) |

### Dashboard (`dashboard/.env` — see `dashboard/.env.example`)
| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `PORT` | Local port for React dev server | `3001` |
| `REACT_APP_API_URL` | Base URL of the backend API | `http://localhost:3002` (auto-detected on localhost) |

### Frontend (`frontend/.env` — see `frontend/.env.example`)
| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `PORT` | Local port for React dev server | `3000` |
| `REACT_APP_API_URL` | Base URL of the backend API | `http://localhost:3002` (auto-detected on localhost) |
| `REACT_APP_DASHBOARD_URL` | Dashboard redirect URL after signup | `http://localhost:3001` (auto-detected on localhost) |

---

## 📡 API Reference

### Health & Authentication
| Method | Endpoint | Description | Payload Example |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Server health & uptime check | None |
| `POST` | `/register` | Create a new user account | `{"username": "trader1", "email": "trader@example.com", "password": "password123"}` |
| `POST` | `/login` | Authenticate and initiate session | `{"username": "trader1", "password": "password123"}` |
| `GET` / `POST` | `/logout` | Terminate session and destroy cookie | None |
| `GET` | `/me` | Retrieve authenticated user profile | None |

### Holdings
| Method | Endpoint | Description | Payload Example |
| :--- | :--- | :--- | :--- |
| `GET` | `/allHoldings` (or `/holdings`) | Fetch all portfolio holdings | None |
| `POST` | `/addHolding` (or `/holdings`) | Add a new stock holding | `{"name": "TCS", "qty": 5, "avg": 3200, "price": 3250}` |
| `DELETE` | `/deleteHolding/:id` (or `/holdings/:id`) | Remove a holding by ID | None |

### Positions
| Method | Endpoint | Description | Payload Example |
| :--- | :--- | :--- | :--- |
| `GET` | `/allPositions` (or `/positions`) | Fetch all open positions | None |
| `POST` | `/addPosition` (or `/positions`) | Create a new position | `{"product": "CNC", "name": "INFY", "qty": 2, "avg": 1400, "price": 1420}` |
| `DELETE` | `/deletePosition/:id` (or `/positions/:id`) | Close / delete position by ID | None |

### Orders
| Method | Endpoint | Description | Payload Example |
| :--- | :--- | :--- | :--- |
| `GET` | `/allOrders` (or `/orders`) | Retrieve historical order logs | None |
| `POST` | `/newOrder` (or `/orders`) | Place a new Buy or Sell order | `{"name": "RELIANCE", "qty": 10, "price": 2450.50, "mode": "BUY"}` |
| `DELETE` | `/deleteOrder/:id` (or `/orders/:id`) | Cancel an order by ID | None |

### Funds & Margin
| Method | Endpoint | Description | Payload Example |
| :--- | :--- | :--- | :--- |
| `GET` | `/funds` (or `/allFunds`) | Fetch margin balances and equity limits | None |
| `POST` | `/funds` | Deposit or withdraw funds | `{"amount": 1000, "action": "add"}` / `{"amount": 500, "action": "withdraw"}` |

---

## 📈 Dashboard Modules Deep Dive

| Module | Route | Functionality |
| :--- | :--- | :--- |
| **Summary** | `/` | Aggregates overall equity margin, total investment cost, current market value, portfolio P&L percentage, and **Live Market Movers**. |
| **Live Market** | `/live` | Real-time simulated NSE feed with **NIFTY 50 / SENSEX / BANK NIFTY / INDIA VIX** cards, Pause/Resume & tick speed toggle (`1.8s` / `0.75s`), search, Gainers/Losers & sector filters, SVG sparklines, and interactive Chart.js Line chart. |
| **Orders** | `/orders` | Displays executed orders with color-coded badges (`BUY` in blue, `SELL` in orange) and an instant cancel button. |
| **Holdings** | `/holdings` | Tabular analysis of stock quantities, average purchase prices, LTP, current valuations, P&L, and Chart.js Bar chart (`VerticalGraph`). |
| **Positions** | `/positions` | Intraday and delivery positions tracking with product types (`CNC`, `MIS`). |
| **Funds** | `/funds` | Granular breakdown of equity margin (Available Margin, Used Margin, Available Cash, Payin, SPAN, Collateral) with simulated UPI deposit/withdraw actions. |
| **Watchlist** | *Sidebar* | Live-updating watchlist with search bar, up/down momentum arrows, quick Buy/Sell modal triggers, and Doughnut chart distribution. |

---

## 🔒 Security Best Practices Implemented
- **Hashed Passwords**: Password hashing and salting managed via `passport-local-mongoose`.
- **HTTP-Only Cookies**: Session cookies marked `httpOnly: true` with dynamic `sameSite` and `secure` configuration for local HTTP and production HTTPS.
- **CORS Protection**: Dynamic origin validation supporting multi-port local development and production hosts with `credentials: true`.
- **Secret Isolation**: `.gitignore` and `.dockerignore` prevent `.env` secrets from leaking into version control or Docker image layers.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!
1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📄 License

Distributed under the **ISC License**. See `LICENSE` for more information.

---

<p align="center">
  Built with ❤️ for traders and developers. Inspired by Zerodha.
</p>
