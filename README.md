##  Project Workflow

The project follows a data analysis workflow involving Google Colab, Snowflake and Python to study stock market performance, financial risk and volatility.

### 1. Initial Data Preparation – Google Colab
- Historical stock market data is initially prepared using Google Colab.
- Python is used to organise and process the stock market dataset.
- Daily return data is prepared for storage and further analysis.

### 2. Data Storage and SQL Analysis – Snowflake
- The prepared dataset is uploaded from Google Colab into Snowflake.
- Snowflake is used to store and manage the historical stock return data.
- SQL queries are executed to retrieve, organise and analyse the data.
- Data quality checks and financial calculations are performed.

### 3. Data Retrieval and Analysis – Google Colab
- The analysed data is retrieved from Snowflake and imported back into Google Colab.
- Python libraries such as Pandas and NumPy are used for financial data analysis.
- Daily returns, average returns, volatility and Sharpe ratios are calculated.
- Correlation and beta analysis are performed to understand asset relationships and market risk.

### 4. GARCH Volatility Modelling
- The GARCH(1,1) model is implemented using Python and the ARCH library.
- Conditional volatility is estimated for the selected assets.
- Average and maximum volatility are compared to understand changing market risk.

### 5. Results and Visualisation
- Financial performance and risk metrics are compared across the selected assets.
- Charts and visualisations are generated to present the analytical findings.
- The results help explain stock market behaviour and volatility patterns.

### Overall Workflow

**Google Colab (Initial Data Preparation) → Snowflake (Data Storage and SQL Analysis) → Google Colab (Python Analysis and GARCH Modelling) → Results and Visualisation**