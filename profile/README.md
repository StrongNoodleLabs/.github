
# 🍜 Strong Noodle Labs

IN DEVELOPMENT : CHECK BACK SOON!

**High-Performance Time-Series Analytics & Machine Learning Microservices.**

We build sub-millisecond, compiled Rust APIs to replace slow, resource-heavy Python time-series stacks. Engineered with SIMD acceleration (`AVX2`/`FMA`), zero-allocation hot paths (`mimalloc`), and blocking-task thread isolation, our microservices deliver enterprise-grade performance at low hosting costs.

---

### ⚡ Active Products

#### 🔮 Fast Time-Series Forecasting & Analytics Engine
A high-throughput, multi-model time-series forecasting API designed for retail demand, safety-stock optimization, and financial telemetry.

- **Extreme Throughput:** Processed **130,490 series in 36.57 seconds** (*3,568+ forecasts/sec*).
- **15+ Algorithms Supported:** Full coverage across Statistical, Seasonal Decomposition, Intermittent Demand, and Machine Learning models:
  - *Statistical & Autoregressive:* ARIMA, ARIMAX (with exogenous variables), ETS, Linear Regression.
  - *Seasonal & Decomposition:* MSTL, SSA (SIMD Hankel matrices), TBATS, Theta, Random Forest.
  - *Intermittent Inventory & Demand:* Croston, TSB, SBA, ADIDA (integrated `justintime-engine`).
- **Smart ML Routing or Manual Control:** Embedded `SmartCore` Random Forest models analyze series features (STL, stationarity/ADF, spectral entropy, changepoints) to automatically pick the optimal algorithm—or accept explicit manual overrides (`"Linear"`, `"Arima"`, etc.).
- **Multi-Endpoint Capabilities:** Single forecasting (`/forecast`), Rayon-powered parallel batch forecasting (`/batch/forecast`), and deterministic series diagnostics (`/analysis`).

👉 [**Access API Gateway on RapidAPI**](https://rapidapi.com) | [**Get Started with Python SDK**](https://github.com/StrongNoodleLabs/fast-forecasting-python)

---

### 🛠 Tech Architecture
- **Engine Core:** Rust (`1.75+`), SIMD Vector Acceleration, `mimalloc`, Tokio Async + Rayon Thread Isolation
- **Web Layer:** Axum, OpenAPI/Utoipa, Prometheus Metrics
- **Infrastructure:** Fly.io Edge
- **Marketplace Gateway:** RapidAPI (Token-bucket rate limiting & proxy secret validation)

---
*For support or enterprise deployment inquiries, contact `strongnoodlebiz@gmail.com`.*
