# 🏛️ Nepal Rastra Bank Financial Intelligence Dashboard

A high-performance, interactive financial intelligence platform built with **Streamlit**, **DuckDB**, and **Plotly**. This dashboard provides a deep-dive analysis of the Nepal Rastra Bank (NRB) Statement of Financial Position, comparing current provisional data (29 Magh 2082) against audited year-end figures (32 Ashadh 2082).

## 🚀 Live Demo
[Deploy to Streamlit Cloud](https://streamlit.io/cloud)

## ✨ Key Features

- **Executive Summary**: Real-time tracking of Total Balance Sheet, Foreign Reserves, Net Foreign Assets, and Reserve Cover Ratio.
- **🤖 AI-Powered Insights**: Automated analysis of strategic reserve reallocation, liquidity absorption intensity, and fiscal-monetary dynamics.
- **💱 Foreign Currency Analysis**: Advanced visualization of reserve composition using Sunburst charts and quality metrics gauges.
- **🇳🇵 Local Currency Deep Dive**: Treemap-based monetary base hierarchy and policy stance indicators.
- **⚖️ Structural Balance Sheet**: Waterfall charts for equity attribution and asset-liability mismatch matrices.
- **📈 Trend Intelligence**: 6-month forward-looking projection scenarios and financial health indicator trajectory.
- **🔍 Risk Assessment**: Comprehensive risk heatmap, detailed risk register, and adverse scenario stress testing.
- **📥 Data Export**: Instantly download the entire dataset as CSV or a formatted text-based analysis report.

## 🛠️ Technology Stack

- **Frontend**: [Streamlit](https://streamlit.io/)
- **Database Engine**: [DuckDB](https://duckdb.org/) (In-memory analytical processing)
- **Data Visualization**: [Plotly](https://plotly.com/)
- **Data Manipulation**: [Pandas](https://pandas.pydata.org/), [NumPy](https://numpy.org/)

## 📦 Installation & Local Setup

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd nrb-balancesheet
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**:
   ```bash
   streamlit run app.py
   ```

## 🌐 Deployment to Streamlit Cloud

1. Push your code to a public GitHub repository.
2. Sign in to [Streamlit Cloud](https://share.streamlit.io/).
3. Click "New app" and select your repository, branch, and `app.py` as the main file.
4. Deployment will automatically handle dependencies from `requirements.txt` or `pyproject.toml`.

## 📜 Data Sources
- Official Nepal Rastra Bank Monthly Statements.
- Reference Dates: 29 Magh 2082 (Provisional) & 32 Ashadh 2082 (Audited).

---
*Built for financial intelligence and macro-prudential analysis.*
