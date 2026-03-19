# 📊 Ad Budget Allocation

A data-driven machine learning project that optimizes advertising spend across **Google**, **Microsoft**, and **Meta** ad platforms — maximizing conversions and ROI through advanced modeling techniques.

![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat-square&logo=jupyter)
![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat-square&logo=python)
![LightGBM](https://img.shields.io/badge/LightGBM-ML-green?style=flat-square)
![Optuna](https://img.shields.io/badge/Optuna-Hyperparameter%20Tuning-purple?style=flat-square)

---

## 🏆 Key Results

| Metric | Value |
|---|---|
| 💰 Total Budget Allocated | ₹2,00,000 |
| 📈 Projected Conversions | 4,379 |
| 🚀 Estimated ROI | **104.44%** |
| 🌐 Platforms Covered | Google, Microsoft, Meta |

---

## 📌 Overview

This project tackles a real-world marketing analytics challenge: given a fixed ad budget, how do you allocate spend across multiple platforms and campaigns to maximize conversions? The solution combines machine learning, simulation, and attribution modeling to move beyond rule-of-thumb budgeting and into data-driven optimization.

**Key techniques used:**
- Monte Carlo Simulation for scenario modeling under uncertainty
- LightGBM with Optuna hyperparameter tuning for predictive optimization
- A custom credit score attribution model for multi-touch customer journey analysis
- Autoencoders for dimensionality reduction and feature extraction

---

## ✨ Features

- **Multi-Platform Analysis** — Unified view of campaign performance across Google, Microsoft, and Meta ad data
- **Credit Score Attribution** — Decay-factor model that fairly distributes conversion credit across all touchpoints in the customer journey
- **Monte Carlo Simulation** — Models thousands of budget scenarios to account for uncertainty and improve decision robustness
- **Diminishing Returns Modeling** — LightGBM captures the non-linear relationship between spend and conversions
- **Dynamic Hyperparameter Tuning** — Optuna automatically finds optimal model parameters per run
- **Autoencoder Feature Engineering** — Reduces high-dimensional campaign data to the most predictive signals
- **Unified E-commerce Dataset** — All platform data merged for cross-channel comparison

---

## 📁 Project Structure

```
Ad-Budget-Allocation/
│
├── Ad Budget Allocation.ipynb              # Main analysis & optimization notebook
├── Credit_Score_landing_data.ipynb         # Credit score attribution notebook
│
├── googlead-performance.csv                # Google Ads campaign performance data
├── googlebudget_data.csv                   # Google Ads budget data
├── metaads-performance.csv                 # Meta Ads campaign performance data
├── microsoftads-performance.csv            # Microsoft Ads campaign performance data
├── microsoftbudget_data.csv                # Microsoft Ads budget data
├── campaign_credit_scores.csv              # Computed credit scores per campaign
├── campaign_performance_with_credit_scores.csv  # Merged performance + credit data
├── unified_ecommerce_data.csv              # Combined cross-platform dataset
│
└── README.md
```

---

## 🧠 Methodology

### 1. Data Collection & Preprocessing
Campaign performance data was collected from Google, Meta, and Microsoft Ads. Data was cleaned, standardized, and merged into a unified e-commerce dataset for cross-platform analysis.

### 2. Credit Score Attribution
A custom attribution model was built using a **decay factor** to assign conversion credit across multiple campaign touchpoints. This moves beyond last-click attribution to give a more accurate picture of each channel's contribution to a sale.

### 3. Feature Engineering & Dimensionality Reduction
An **Autoencoder** neural network was used to compress high-dimensional campaign features into a compact latent representation, retaining the most important signals while reducing noise.

### 4. Monte Carlo Simulation
Thousands of budget allocation scenarios were simulated to understand the range of possible outcomes. This probabilistic approach improves decision-making under real-world uncertainty (e.g., fluctuating CPCs, seasonality).

### 5. LightGBM with Optuna Tuning
A **LightGBM** gradient boosting model was trained to predict conversions given a budget allocation. **Optuna** dynamically tunes hyperparameters each run, and the model explicitly accounts for **diminishing returns** — recognizing that doubling spend does not double conversions.

### 6. Budget Optimization
The trained model was used to recommend the optimal split of ₹2,00,000 across platforms and campaigns to maximize projected conversions.

---

## 🛠️ Tech Stack

| Library / Tool | Purpose |
|---|---|
| **Python** | Core programming language |
| **Jupyter Notebook** | Interactive analysis environment |
| **Pandas / NumPy** | Data manipulation |
| **LightGBM** | Gradient boosting model for conversion prediction |
| **Optuna** | Automated hyperparameter optimization |
| **TensorFlow / Keras** | Autoencoder for feature engineering |
| **SciPy / NumPy** | Monte Carlo simulation |
| **Matplotlib / Seaborn** | Data visualization |

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy lightgbm optuna tensorflow scikit-learn matplotlib seaborn jupyter
```

### Run the Notebooks

1. Clone the repository:
   ```bash
   git clone https://github.com/HarshV202/Ad-Budget-Allocation.git
   cd Ad-Budget-Allocation
   ```

2. Launch Jupyter:
   ```bash
   jupyter notebook
   ```

3. Open and run the notebooks in this order:
   - `Credit_Score_landing_data.ipynb` — Attribution model & credit score computation
   - `Ad Budget Allocation.ipynb` — Main optimization pipeline

---

## 📊 Datasets

| File | Description |
|---|---|
| `googlead-performance.csv` | Impressions, clicks, conversions, cost per Google campaign |
| `metaads-performance.csv` | Facebook/Instagram campaign performance metrics |
| `microsoftads-performance.csv` | Bing Ads campaign performance metrics |
| `googlebudget_data.csv` | Historical budget data for Google |
| `microsoftbudget_data.csv` | Historical budget data for Microsoft |
| `campaign_credit_scores.csv` | Attribution credit scores per campaign touchpoint |
| `campaign_performance_with_credit_scores.csv` | Unified performance + attribution dataset |
| `unified_ecommerce_data.csv` | Final merged cross-platform dataset |

---

## 📌 Limitations & Future Work

- **Real-time data integration** — Connect live APIs from Google Ads, Meta, and Microsoft Ads for dynamic optimization
- **Adaptive reallocation** — Build a feedback loop that automatically reallocates budget mid-campaign based on live performance
- **Expanded attribution models** — Explore Shapley value-based attribution for more theoretically grounded credit assignment
- **Cross-channel interaction effects** — Model synergies between platforms (e.g., retargeting via Meta after a Google impression)
- **UI dashboard** — A Streamlit or Power BI interface for non-technical stakeholders

---

## 🤝 Contributing

Contributions are welcome! To get started:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push and open a Pull Request

---

*If you found this project useful, consider giving it a ⭐ on GitHub!*
