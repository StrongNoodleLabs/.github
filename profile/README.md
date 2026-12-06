# 🍜 Strong Noodle Labs

**High-Performance Time-Series Forecasting & Just-in-Time Optimization in Rust**[cite: 1]

Fast, compiled Rust engines built to replace slow Python forecasting stacks[cite: 1]. Designed for minimal overhead, high throughput, and local or self-hosted execution using SIMD acceleration (`AVX2`/`FMA`), `mimalloc`, and isolated worker threads[cite: 1].

---

### ⚡ Core Capabilities

* **Input Formats:** JSON, NDJSON, and Parquet
* **Execution Modes:** Individual, streaming, and parallel batch forecasts
* **Just-in-Time (JIT) Optimization:** Connects demand forecasts directly to just-in-time replenishment and operational decisioning
* **15+ Forecasting Models:**
  * *Statistical & Autoregressive:* ARIMA, ARIMAX (with exogenous variables), ETS, Linear Regression[cite: 1]
  * *Seasonal & Decomposition:* MSTL, SSA (SIMD Hankel matrices), TBATS, Theta, Random Forest[cite: 1]
  * *Intermittent Demand & Inventory:* Croston, TSB, SBA, ADIDA (`justintime-engine`)[cite: 1]
* **Automatic or Manual Model Selection:** `SmartCore` Random Forest routing evaluates series traits (STL, stationarity/ADF, spectral entropy, changepoints) or accepts explicit model overrides (`"Linear"`, `"Arima"`, etc.)[cite: 1]

---

### 🏷️ Licensing & Throughput

* **Free Tier (No License Required):** Full core functionality out of the box, capped at **500 forecasts/sec**—built for evaluation, local testing, and smaller workloads.
* **Licensed Tier (Time-Bounded / Term Keys):** Removes the throughput cap so performance scales with your hardware, and unlocks full just-in-time optimization workflows. Keys carry embedded expiration dates for straightforward, self-serve licensing.

---

### 💻 System Requirements

* **CPU:** 64-bit x86 processor with **x86-64-v3** instruction support (`AVX`, `AVX2`, `FMA3`, `BMI1`, `BMI2`)[cite: 1]
* **Runtime Stack:** Rust, SIMD vector routines, `mimalloc`, and async/parallel execution (`Tokio` + `Rayon`)[cite: 1]

---

### 📬 Contact

For licensing questions, deployment notes, or support: `strongnoodlebiz@gmail.com`[cite: 1]