
# 🍜 Strong Noodle Labs

IN DEVELOPMENT : CHECK BACK SOON!

**High-Performance Time-Series Analytics & Machine Learning Microservices.**

We build sub-millisecond, compiled Rust APIs to replace slow, resource-heavy Python time-series stacks. Engineered with SIMD acceleration (`AVX2`/`FMA`), zero-allocation hot paths (`mimalloc`), and blocking-task thread isolation, our microservices deliver enterprise-grade performance at minimal hosting costs.

---

### ⚡ Active Products

#### 🔮 Fast Time-Series Forecasting & Analytics Engine
A high-throughput, multi-model time-series forecasting API designed for retail demand, safety-stock optimization, and financial telemetry.

#### 🏷️ Licensing & Performance Tiers
- **Free Console App:** Offers full features and capabilities out of the box, throttled to **500 forecasts/sec**. Ideal for development, testing, and small-to-medium batch processing.
- **Enterprise License:** Unshackles the engine to achieve **tens of thousands of forecasts/sec**, scaling directly with your hardware. Contact us for custom enterprise licensing and high-throughput deployments.

#### 💻 System Requirements
- **CPU:** Microarchitecture with **x86-64-v3** support (AVX, AVX2, FMA3, BMI1, BMI2) is **required** to run the engine binaries.

---

### ✨ Features & Capabilities

- **15+ Algorithms Supported:** Full coverage across Statistical, Seasonal Decomposition, Intermittent Demand, and Machine Learning models:
  - *Statistical & Autoregressive:* ARIMA, ARIMAX (with exogenous variables), ETS, Linear Regression.
  - *Seasonal & Decomposition:* MSTL, SSA (SIMD Hankel matrices), TBATS, Theta, Random Forest.
  - *Intermittent Inventory & Demand:* Croston, TSB, SBA, ADIDA (integrated `justintime-engine`).
- **Smart ML Routing or Manual Control:** Embedded `SmartCore` Random Forest models analyze series features (STL, stationarity/ADF, spectral entropy, changepoints) to automatically select the optimal algorithm—or accept explicit manual overrides (`"Linear"`, `"Arima"`, etc.).
- **Multi-Endpoint Capabilities:** Single forecasting (`/forecast`), Rayon-powered parallel batch forecasting (`/batch/forecast`), and deterministic series diagnostics (`/analysis`).

---

### 🛠 Tech Architecture
- **Engine Core:** Rust (`1.75+`), SIMD Vector Acceleration (`AVX2`/`FMA`), `mimalloc`, Tokio Async + Rayon Thread Isolation
- **Hardware Target:** x86-64-v3 target architecture (`x86_64_v3`)

---
*For support or enterprise deployment inquiries, contact `strongnoodlebiz@gmail.com`.*
