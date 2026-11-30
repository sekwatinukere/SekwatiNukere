# 👋 Hi, I'm Sekwati

### Data Science Student | Aspiring Data Scientist & Quantitative Analyst | South Africa 🇿🇦

**BSc Data Science** student at **Eduvos** who enjoys the place where **statistics, programming and decision-making meet**. I'm looking for **internships, graduate programmes and junior roles in data science, machine learning, quantitative analysis and credit risk**.

I build projects to learn how to take a messy dataset, ask a sharp question, model it properly, and explain the result honestly, including its limits.

---

## 🎯 What I'm Looking For

- 💼 Data Science / Data Analyst / ML internships and graduate roles
- 📈 Quant research, quant analyst and quant developer internships or junior roles
- 🏦 Credit risk and quantitative risk analyst internships or junior roles
- 🤝 Mentorship, study groups and collaboration on data or finance projects

**Open to:** internships · graduate programmes · junior roles · remote or South Africa-based opportunities

---

## 🧠 About Me

I like problems where numbers have to be trusted: forecasting, risk, uncertainty, and finding signal in noise. My degree gives me a maths and statistics base, and I use GitHub to turn that theory into working code.

**Currently strengthening:**

- Probability and statistical inference
- Linear algebra and calculus for modelling
- Time series analysis and forecasting
- Monte Carlo simulation
- Credit risk modelling and model validation
- Clean, reproducible Python

---

## 🛠️ Technical Skills

| Area | Tools & Concepts |
|---|---|
| **Languages** | Python, SQL |
| **Data & Numerics** | Pandas, NumPy, SciPy |
| **Statistics** | Hypothesis testing, regression, distributions, confidence intervals, EDA |
| **Machine Learning** | Scikit-learn: regression, classification, clustering, model evaluation, feature engineering |
| **Credit Risk** | PD modelling, scorecard development (WoE / IV, logistic regression), model validation (Gini, ROC-AUC, KS, PSI), IFRS 9 staging basics |
| **Quant Foundations** | Probability, time series, Monte Carlo simulation, risk metrics (volatility, VaR), backtesting basics |
| **Visualisation** | Matplotlib, Seaborn, Excel |
| **Geospatial** | GIS, geospatial analysis and mapping |
| **Tools** | Git & GitHub, Jupyter, VS Code, AWS (learning) |

> 🔍 Skills above reflect what I'm actively using and practising. Each is linked to project work below as it's completed.

---

## 🚀 Projects

### 📈 Quant & Finance Projects

### 1. Retail Credit Scoring & Default Prediction

Building a retail probability-of-default (PD) model the way a bank scorecard team would: Weight-of-Evidence (WoE) binning with a points-scaled logistic-regression scorecard (600 points at 50:1 odds, 20 points to double the odds), benchmarked against raw logistic regression and gradient boosting. Evaluated on a held-out test set with Gini, ROC-AUC, KS, PSI and bootstrap confidence intervals, using train-only preprocessing to avoid leakage, plus an illustrative IFRS 9 staging and ECL layer. Currently run on synthetic data that mirrors the Give Me Some Credit schema; the real-data run is next.

* **Performance:** Scorecard achieved **0.51 Gini**, **0.39 KS** and 0.76 ROC-AUC on held-out synthetic data, statistically indistinguishable from gradient boosting (bootstrap CIs overlap).
* **Stack:** Python · Pandas · NumPy · Scikit-learn · Matplotlib
* **Repo:**

#### 2. Stock Return Analysis & Risk Metrics *(in progress)*
Analysing historical share returns (e.g. JSE or US equities) to understand distributions, volatility and drawdowns.
- Daily/log returns, rolling volatility, correlation matrices
- Value at Risk (historical and parametric)
- Testing whether returns are really normally distributed

**Stack:** Python · Pandas · NumPy · SciPy · Matplotlib
**Repo:** · **Key finding:**

#### 3. Monte Carlo Simulation for Price Paths & Option Pricing 
Simulating asset price paths with geometric Brownian motion and pricing a European option, then comparing against Black-Scholes.
- Convergence as the number of simulations grows
- Sensitivity to volatility and time to expiry

**Stack:** Python · NumPy · Matplotlib
**Repo:** 

#### 4. Volatility Arbitrage: Harvesting the Variance Risk Premium

Backtesting a delta-hedged ATM straddle strategy that harvests the Variance Risk Premium (VRP) using an EWMA realized-volatility forecast. Evaluated across 200 simulated Heston stochastic-volatility paths with daily delta-hedging, bid-ask spreads, and rebalancing costs to eliminate look-ahead bias.

* **Performance:** Short-filtered strategy achieved a **1.48 Mean Sharpe** and **-4.0% Max DD** (vs. 0.19 Sharpe for two-sided trading).
* **Stack:** Python · NumPy · SciPy · Pandas · Matplotlib
* **Repo:** 

#### 5. Time Series Forecasting
Comparing baseline, ARIMA and ML-based forecasts on a financial or economic series using proper walk-forward validation.

**Stack:** Python · statsmodels · Scikit-learn
**Repo:**

---

### 📊 Data Science Projects

#### 🌍 Global Geospatial Data Analysis
Exploring world datasets with Python and GIS to find geographic patterns and present them through maps and heat maps.
**Stack:** Python · Pandas · NumPy · Matplotlib · GIS · Jupyter

#### 🎵 Music Streaming Analytics
Turning streaming data into insight: listening trends, artist and track performance, genre analysis and user behaviour.
**Stack:** Python · Pandas · SQL · Data Visualisation

#### 🤖 Machine Learning Workflow Projects
Small end-to-end projects covering data preparation, EDA, feature engineering, model training, comparison and evaluation.
**Stack:** Python · Pandas · NumPy · Scikit-learn · Matplotlib

#### 🎓 AI in Education & Responsible AI
Exploring AI-powered student support and the ethics around it: bias, fairness, explainability and data privacy.

---

## 🔬 How I Approach a Problem

1. **Define the question** and what a good answer looks like
2. **Collect and clean** the data, and document every assumption
3. **Explore** distributions, outliers and relationships
4. **Model** starting with a simple baseline
5. **Validate properly** with out-of-sample or walk-forward testing
6. **Communicate** results, uncertainty and limitations clearly

---

## 🎓 Education

**BSc in Data Science**·

Relevant coursework: Statistics · Linear Algebra · Calculus · Programming · Databases · Machine Learning · Artificial Intelligence · Data Analysis & Visualisation · Cloud Computing

---

## 📚 Currently Learning

- [ ] Probability theory and stochastic processes
- [ ] Time series (ARIMA, GARCH basics)
- [ ] Advanced SQL (window functions, joins on large tables)
- [ ] Statistical inference and regression diagnostics
- [ ] Algorithm and data structure fundamentals (useful for quant interviews)
- [ ] Cloud and AWS basics

---

## 🗺️ Goals

**Next 1–2 years:** finish my degree, land an internship, build a strong portfolio of well-documented projects, and get comfortable with SQL, statistics and time series.

**3–5 years:** work as a data scientist or quantitative analyst on real, large-scale problems, with strong software engineering habits and production-quality code.

---

## 🤝 Let's Connect

- 💼 LinkedIn: www.linkedin.com/in/sekwati-nukere
- 📧 Email: epraimnukere12@gmail.com

If you're hiring, mentoring, or just want to talk data, finance or ML, I'd love to hear from you.

---

*"The goal isn't just to collect data. It's to understand it, learn from it, and use it to create something meaningful."*

🎓 BSc Data Science · 🌍 South Africa · 🐍 Python · 🗄️ SQL · 📈 Quant & Data Science · 🔎 Open to internships
