# 🏙️ UrbanMiner

> **The Dashboard for Circular Cities.**
> Mapping municipal material stocks, optimizing waste flows, and enabling urban mining at city scale.

[](https://www.google.com/search?q=https://github.com/novaeco-tech/product-urban-miner/actions)
[](https://opensource.org/licenses/MIT)
[](https://www.google.com/search?q=https://urban-miner.novaeco.tech)

**UrbanMiner** is a flagship product of the [NovaEco](https://novaeco.tech). It provides City Councils and Waste Management Operators with a "God Mode" view of their city's material flows. By aggregating data from buildings, bins, and logistics fleets, it transforms a city from a resource sink into a resource source.

-----

## 🎯 Value Proposition

Cities are "Mines above Ground." They contain massive stocks of steel, copper, glass, and plastic locked in buildings and waste streams. **UrbanMiner** helps cities:

1.  **Visualize Stocks:** See exactly where valuable materials are located (e.g., "50 tons of steel in the demolition site at District 9").
2.  **Optimize Recovery:** Direct logistics fleets to high-value recovery targets rather than generic landfill routes.
3.  **Quantify Impact:** Generate automated "Circular City" reports for EU compliance (e.g., recycling rate verification).

-----

## 🏗️ Architecture (System of Systems)

This product acts as a **Backend-for-Frontend (BFF)** orchestrator. It does not generate raw data; it consumes and visualizes data from the underlying Vertical Sectors.

```mermaid
graph TD
    User((City Planner)) -->|HTTPS| UI[UrbanMiner Dashboard]
    UI -->|REST| BFF[UrbanMiner API]
    
    subgraph "Vertical Sectors (Data Sources)"
        BFF -->|gRPC/REST| Recycle[NovaRecycle API]
        BFF -->|gRPC/REST| Build[NovaBuild API]
        BFF -->|gRPC/REST| Tronix[NovaTronix API]
    end
    
    subgraph "Horizontal Enablers (Utilities)"
        BFF -->|gRPC| Infra[NovaInfra]
        BFF -->|gRPC| Logistics[NovaLogistics]
        BFF -->|gRPC| Trade[NovaTrade]
    end

    Recycle -->|Bin Levels| BFF
    Build -->|Demolition Yields| BFF
    Tronix -->|E-Waste Value| BFF
    Infra -->|Sensor Data| BFF
    Logistics -->|Route Opt| BFF
    Trade -->|Market Prices| BFF
```

### Integrated Services

  * **[NovaRecycle](https://www.google.com/search?q=https://recycling.novaeco.tech):** Provides real-time fill levels of public recycling bins and waste processing center capacity.
  * **[NovaBuild](https://www.google.com/search?q=https://build.novaeco.tech):** Provides "Material Passports" for buildings scheduled for demolition, predicting concrete/steel yields.
  * **[NovaLogistics](https://www.google.com/search?q=https://logistics.novaeco.tech):** Optimizes collection routes based on material value and bin fullness.
  * **[NovaTrade](https://www.google.com/search?q=https://trade.novaeco.tech):** Provides real-time market pricing for recovered materials (e.g., "Price of scrap Copper").

-----

## ✨ Key Features

### 1\. The Material Heatmap

A GIS-based map overlay showing the density of recoverable materials in the city.

  * **Red Zones:** High volume of uncollected waste (Overflowing bins).
  * **Green Zones:** High volume of *recoverable* assets (e.g., a scheduled demolition site with high-quality steel).

### 2\. Demolition Forecasting

Integrates with city permitting data (via `NovaBuild`).

  * *Input:* "Building Permit \#5529 (Demolition scheduled Nov 15)."
  * *Output:* "Expected Yield: 500kg Copper, 10 tons Concrete."
  * *Action:* Pre-book a `NovaRecycle` sorting slot and a `NovaLogistics` heavy hauler.

### 3\. Smart Collection Routes

Instead of static trash pickup schedules (e.g., "Every Tuesday"), UrbanMiner generates dynamic routes via `NovaLogistics`.

  * "Skip District A (Bins 20% full)."
  * "Prioritize District B (Bins 90% full + high value Aluminum)."

### 4\. The "Circular City" Scorecard

Automated reporting for Mayors and Regulators.

  * Total Material Recovered (Tons).
  * CO₂ Avoided (via `NovaBalance`).
  * Economic Value of Recovered Waste (Euros).

-----

## 🚀 Getting Started

We use **DevContainers** to provide a consistent development environment.

### Prerequisites

  * Docker Desktop
  * VS Code (with Remote Containers extension)

### Installation

1.  **Clone the repo:**
    ```bash
    git clone https://github.com/novaeco-tech/product-urban-miner.git
    cd product-urban-miner
    ```
2.  **Open in VS Code:**
      * Run `code .`
      * Click **"Reopen in Container"** when prompted.
3.  **Start the Product:**
    The container automatically installs dependencies. To start the dev server:
    ```bash
    make dev
    ```
      * **Frontend:** http://localhost:3000
      * **BFF API:** http://localhost:8000/docs

### Configuration (`.env`)

Since this product relies on external APIs, you must configure endpoints. For local dev, these default to mocks.

```ini
# Core
ENV=development
API_PORT=8000

# Service Connections (Defaults for Local Docker Network)
NOVARECYCLE_URL=http://novarecycle-api:8000
NOVABUILD_URL=http://novabuild-api:8000
NOVALOGISTICS_URL=http://novalogistics-api:8000
NOVATRADE_URL=http://novatrade-api:8000
```

-----

## 📂 Repository Structure

This is a Monorepo containing the frontend and the BFF (Backend-for-Frontend).

```text
product-urban-miner/
├── .devcontainer/      # Docker definitions for local dev
├── api/                # Python/FastAPI Backend (The Orchestrator)
│   ├── src/
│   │   ├── routers/    # Endpoints (e.g., /heatmap, /routes)
│   │   ├── clients/    # gRPC/HTTP clients for NovaRecycle, NovaBuild
│   │   └── main.py
├── app/                # React/Next.js Frontend (The Dashboard)
│   ├── src/
│   │   ├── components/ # Map widgets, Charts
│   │   └── pages/
├── website/            # Product Documentation (Docusaurus)
└── tests/              # Integration tests (Inter-service)
```

-----

## 🧪 Testing

Since this product depends on other services, we use **Contract Testing** and **Mocking**.

  * **Unit Tests:** `make test-unit` (Tests internal logic with mocked external APIs).
  * **Integration Tests:** `make test-int` (Requires the full NovaEco docker composition running).

-----

## 🤝 Contributing

We welcome contributions from city planners, data scientists, and frontend engineers.
Please read [CONTRIBUTING.md](https://www.google.com/search?q=../.github/CONTRIBUTING.md) for details on our code of conduct and development process.

**Maintainers:** `@novaeco-tech/maintainers-product-urban-miner`