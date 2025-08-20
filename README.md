# Stock Market Trend Analysis using ARIMA

A Python-based stock market analysis tool that uses ARIMA (Autoregressive Integrated Moving Average) models to analyze stock price trends and make short-term forecasts.

## 📊 Features

- **Stock Data Retrieval**: Automatically downloads historical stock data using Yahoo Finance API
- **Trend Analysis**: Analyzes stock price movements and identifies patterns
- **Stationarity Testing**: Performs Augmented Dickey-Fuller tests to check data stationarity
- **ARIMA Modeling**: Implements ARIMA(5,1,2) model for time series forecasting
- **Visualization**: Generates comprehensive charts including:
  - Historical price trends
  - Autocorrelation and partial autocorrelation plots
  - Price forecasts with confidence intervals

## 🚀 Getting Started

### Prerequisites

- Python 3.7 or higher
- pip package manager

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/stock-market-trend-analysis.git
cd stock-market-trend-analysis
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

Or install packages individually:
```bash
pip install numpy pandas matplotlib seaborn statsmodels yfinance
```

## 📈 Usage

1. **Run the analysis**:
```bash
python stockmarkettrendanalysis.py
```

2. **Customize parameters** (optional):
   - Change the stock ticker symbol (default: AAPL)
   - Modify the date range for analysis
   - Adjust forecast period (default: 30 days)

## 🔧 Configuration

The script is currently configured to analyze **AAPL** stock from **2018-01-01** to **2023-12-31** with a **30-day forecast**. You can modify these parameters in the script:

```python
ticker = 'AAPL'                    # Stock symbol
start_date = '2018-01-01'         # Analysis start date
end_date = '2023-12-31'           # Analysis end date
forecast_steps = 30               # Number of days to forecast
```

## 📊 Output

The script generates several visualizations:

1. **Historical Price Chart**: Shows the stock's price movement over the specified period
2. **Stationarity Analysis**: Displays ADF test results for both original and differenced data
3. **ACF/PACF Plots**: Helps identify optimal ARIMA parameters
4. **Forecast Chart**: Projects future price movements with historical context

## 📚 Technical Details

- **ARIMA Model**: Uses ARIMA(5,1,2) configuration
- **Data Processing**: Handles missing values and converts to business day frequency
- **Stationarity**: Automatically tests and transforms non-stationary data
- **Forecasting**: Provides 30-day ahead predictions with confidence intervals

## 🛠️ Dependencies

- `numpy`: Numerical computing
- `pandas`: Data manipulation and analysis
- `matplotlib`: Plotting and visualization
- `seaborn`: Statistical data visualization
- `statsmodels`: Statistical models and tests
- `yfinance`: Yahoo Finance data downloader

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## ⚠️ Disclaimer

This tool is for educational and research purposes only. Stock market predictions are inherently uncertain and should not be used as the sole basis for investment decisions. Always consult with financial professionals before making investment choices.

## 📞 Support

If you encounter any issues or have questions, please open an issue on GitHub.

---

**Note**: This project was originally developed in Google Colab and has been converted to a standalone Python script for easier deployment and sharing.
