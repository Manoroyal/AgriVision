# AgriVision

Smart crop recommendation and market price prediction using IoT and machine learning.

AgriVision reads live soil data from an ESP32 with a 7-in-1 soil sensor, recommends suitable crops with a Random Forest model, and predicts market prices with an XGBoost model using live mandi data from data.gov.in. Everything is shown on a web dashboard.

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [System Architecture](#system-architecture)
4. [Tech Stack](#tech-stack)
5. [Machine Learning Models](#machine-learning-models)
6. [Hardware](#hardware)
7. [Project Structure](#project-structure)
8. [Installation](#installation)
9. [Usage](#usage)
10. [API Reference](#api-reference)
11. [Limitations](#limitations)
12. [Future Work](#future-work)
13. [Author](#author)
14. [License](#license)

## Overview

Most crop recommendation tools depend on manually entered values or generic regional advice. AgriVision measures the soil directly and combines that with market data, so the recommendation reflects both what the soil suits and what the crop is likely to sell for.

The system does four things:

1. Measures soil N, P, K, pH, moisture and temperature using an ESP32 and a 7-in-1 soil sensor.
2. Recommends crops using a Random Forest classifier.
3. Predicts the modal market price of a commodity using an XGBoost model and live prices from data.gov.in.
4. Displays readings, recommendations, graphs, alerts and history on a web dashboard.

The backend uses Python's built-in HTTP server, so no web framework is required.

## Features

- Live soil monitoring from the ESP32 over Wi-Fi
- Crop recommendation with a confidence score across 22 crops
- Market price prediction by state, district and commodity
- Current mandi prices from the data.gov.in API
- Dashboard with live values, graphs, soil health summary, alerts and history

## System Architecture

```mermaid
flowchart LR
    A[7-in-1 Soil Sensor] -->|RS485| B[ESP32]
    B -->|HTTP POST /update| C[Python Server]
    D[data.gov.in API] -->|Mandi prices| C
    C --> E[Random Forest: crop recommendation]
    C --> F[XGBoost: price prediction]
    C -->|JSON| G[Web Dashboard]
```

## Tech Stack

| Layer | Technology |
|---|---|
| Hardware | ESP32, 7-in-1 soil sensor (RS485) |
| Backend | Python 3, `http.server` |
| Machine learning | scikit-learn, XGBoost, pandas, joblib |
| Frontend | HTML, CSS, JavaScript |
| External data | data.gov.in Open Government Data API |

## Machine Learning Models

### Crop recommendation (Random Forest)

| Item | Detail |
|---|---|
| Algorithm | `RandomForestClassifier` (scikit-learn) |
| Dataset | `Crop.csv`, 2,200 samples, 22 crop classes |
| Input features | N, P, K, temperature, humidity, pH, rainfall |
| Output | Ranked crops with confidence |

Supported crops: rice, maize, chickpea, kidney beans, pigeon peas, moth beans, mung bean, black gram, lentil, pomegranate, banana, mango, grapes, watermelon, muskmelon, apple, orange, papaya, coconut, cotton, jute, coffee.

The sensor does not measure rainfall or air humidity. The server uses the soil moisture reading as the `humidity` input.

### Market price prediction (XGBoost)

| Item | Detail |
|---|---|
| Algorithm | XGBoost regressor |
| Input features | Min price, max price, year, month, day, day of week, commodity (one-hot) |
| Output | Predicted modal price |
| Live data | Min, max and modal prices fetched from data.gov.in by state, district and commodity |

### Model files

| File | Purpose |
|---|---|
| `crop_model.pkl` | Trained Random Forest model |
| `market_price_model.pkl` | Trained XGBoost model |
| `market_price_features.pkl` | Feature column order used during training |

## Hardware

| Component | Role |
|---|---|
| ESP32 | Reads the sensor and sends readings to the server |
| 7-in-1 soil sensor (RS485) | Measures N, P, K, pH, moisture and temperature |
| RS485 to TTL module | Connects the sensor to the ESP32 UART |
| Power supply | As required by the sensor (see its datasheet) |

The ESP32 and the server must be on the same network.

## Project Structure

```
crop project1/
├── server.py                   # HTTP server, model inference, market API client
├── index.html                  # Dashboard page and client-side logic
├── style.css                   # Dashboard styles
├── Crop.csv                    # Crop training dataset
├── crop_model.pkl              # Random Forest model
├── market_price_model.pkl      # XGBoost model
├── market_price_features.pkl   # XGBoost feature columns
└── images/                     # Dashboard background images
```

## Installation

### Requirements

- Python 3.10 or later
- A data.gov.in API key (free, from https://data.gov.in)
- Optional: ESP32 with a 7-in-1 soil sensor

### Steps

1. Clone the repository.

   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd "<your-repo>/crop project1"
   ```

2. Install dependencies. The models were saved with scikit-learn 1.6.1, so use that version.

   ```bash
   pip install scikit-learn==1.6.1 xgboost pandas joblib
   ```

3. Set your API key in `server.py`.

   ```python
   API_KEY = "YOUR_DATA_GOV_IN_API_KEY"
   ```

## Usage

1. Start the server.

   ```bash
   python server.py
   ```

2. Open http://localhost:8000 in a browser.

3. Send sensor data. With hardware, configure the ESP32 to post to `http://<server-ip>:8000/update`. Without hardware, simulate a reading:

   ```bash
   curl -X POST http://localhost:8000/update \
     -H "Content-Type: application/json" \
     -d '{"moisture": 62, "temperature": 26.4, "ph": 6.7, "n": 90, "p": 42, "k": 43}'
   ```

4. Use the Market section of the dashboard to select a state, district and commodity.

## API Reference

Base URL: `http://localhost:8000`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Dashboard |
| GET | `/data` | Latest sensor values and crop recommendations |
| GET | `/market-predict?state=&district=&commodity=` | Live prices and predicted modal price |
| POST | `/update` | Receives sensor readings from the ESP32 |

### POST /update

Request body:

```json
{
  "moisture": 62,
  "temperature": 26.4,
  "ph": 6.7,
  "n": 90,
  "p": 42,
  "k": 43
}
```

| Field | Description |
|---|---|
| `moisture` | Soil moisture (%) |
| `temperature` | Soil temperature (°C) |
| `ph` | Soil pH |
| `n`, `p`, `k` | Nitrogen, phosphorus, potassium (mg/kg) |

### GET /market-predict

Example:

```
/market-predict?state=Karnataka&district=Bangalore&commodity=Tomato
```

## Limitations

- The crop model is trained on a public benchmark dataset, so accuracy on real fields depends on sensor calibration and local conditions.
- Soil moisture is used in place of humidity, and rainfall is not measured.
- Price predictions depend on data.gov.in having recent records for the chosen market.
- The built-in HTTP server is intended for local and demo use, not production.

## Future Work

- Fertiliser recommendations based on nutrient gaps
- Weather API integration for rainfall and humidity
- Persistent storage for long-term sensor history
- Multi-field and multi-sensor support
- Mobile app and SMS alerts
- Deployment with HTTPS and authentication

## Author

Manohar Prasad K S
B.E. Computer Science Engineering, MVJ College of Engineering, Bengaluru

GitHub: https://github.com/<Manoroyal>

