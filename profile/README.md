# 🍜 Strong Noodle Labs

**Drop-in Rust forecasting and just-in-time inventory engines—built to replace slow Python batch pipelines.**

Run local, self-hosted, or air-gapped time-series forecasting with zero external licensing calls. Start free with no key required, then upgrade with a signed, time-bounded license when you need uncapped throughput, multi-node deployments, or direct engineering support.

---

### Why Teams Switch

* **Cut batch windows from hours to seconds:** Native Rust execution with `x86-64-v3` (`AVX2`/`FMA`) SIMD, `mimalloc`, Tokio, and Rayon—benchmarked on M4 Daily (`n = 1,000`, 14-step horizon) at up to **1,937 series/sec** in auto-select mode (and **2,932 series/sec** with `AutoEts`) while matching or beating `statsforecast` and `MLForecast` accuracy.
* **Keep proprietary demand data in-house:** Self-hosted CLI, Parquet/NDJSON streaming, and HTTP microservices with offline Ed25519 license verification—no telemetry or phone-home checks.
* **Connect forecasts to replenishment:** Pair demand models with `justintime-engine` and `justintime-api` for reorder quantities, safety stock, stockout dates, and profit-curve analysis.

---

### Core Capabilities

* **Formats & Transports:** JSON, NDJSON, Apache Parquet, CLI subcommands, and Axum REST/OpenAPI services.
* **Execution Modes:** Single forecasts, parallel batch runs, continuous NDJSON/Parquet streams, and diagnostic analysis (`/analysis`).
* **15+ Models:**
  * *Statistical & Autoregressive:* ARIMA, ARIMAX (exogenous regressors), ETS, Linear Regression.
  * *Seasonal & Decomposition:* MSTL, SSA (SIMD Hankel matrices), TBATS, Theta, Random Forest.
  * *Intermittent & Inventory:* Croston, TSB, SBA, ADIDA, plus JIT replenishment logic.
* **Automatic or Explicit Routing:** Embedded `SmartCore` Random Forest selectors route series by diagnostics (STL, stationarity, spectral features, changepoints) or accept explicit model overrides (`"Linear"`, `"Arima"`, `"AutoEts"`, etc.).

---

### Editions & Licensing

| Tier | Best For | Throughput & Capabilities | Licensing |
| :--- | :--- | :--- | :--- |
| **Community (Free)** | Evaluation, local dev, smaller jobs | Full core engine & batch workflows, capped at **500 calls/sec** | No license key required |
| **Enterprise (Term License)** | Production pipelines, VPC/air-gapped clusters, SLAs | Removes the throughput cap (or sets a custom override), offline Ed25519 verification, priority support | Signed, expiration-dated key (`FORECAST_LICENSE` / `ENTERPRISE_LICENSE_PATH`) |

Need custom selector retraining on your historical data (`selector-learner`), ERP/JIT integration, or multi-site terms? Email **`strongnoodlebiz@gmail.com`** with your approximate series volume, target hardware, and deployment model (VPC, on-prem, or air-gapped).

---

### System Requirements

* **CPU:** 64-bit x86 with `x86-64-v3` support (`AVX`, `AVX2`, `FMA3`, `BMI1`, `BMI2`).
* **Runtime:** Rust `1.85+` (workspace 2024 edition), `mimalloc`, Tokio, Rayon.
