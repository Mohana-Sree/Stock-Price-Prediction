# Financial Document Analysis & Stock Prediction

A machine learning project that analyzes financial news sentiment to predict stock price movements. This project combines financial document analysis with stock market prediction using sentiment analysis and technical indicators.

## Project Overview

This project explores whether financial news sentiment can predict stock price movements by:
- Analyzing financial news sentiment (positive, neutral, negative)
- Collecting stock price data for major companies (AAPL, MSFT, GOOG, AMZN)
- Combining sentiment analysis with technical indicators
- Building machine learning models for stock direction prediction

## Project Structure

```
├── notebooks/
│   ├── 01_data-collection.ipynb              # Data collection (news + stocks)
│   ├── 01-data-collection-NS-huggingface.ipynb # Alternative data collection
│   ├── 02-data-exploration-news_sentiment.ipynb # News sentiment analysis
│   ├── 02-data-exploration-stocks.ipynb      # Stock data exploration
│   ├── 02-stocks-forecasting.ipynb           # Technical analysis forecasting
│   ├── 02-stocks-forecasting-combined.ipynb  # Combined forecasting approach
│   ├── 03-preprocessing.ipynb                # Data preprocessing & merging
│   ├── 04-transformer-sentiment.ipynb        # Advanced sentiment analysis
│   ├── 05-ml-prediction.ipynb                # Machine learning prediction
│   └── scratch-02_data-exploration_NS.ipynb  # Exploratory analysis
├── requirements.txt                           # Production dependencies
├── dev-requirements.txt                       # Development dependencies
└── README.md                                 # This file
```

## Workflow

### 1. Data Collection
- Financial news data with sentiment labels
- Stock price data via Yahoo Finance API (`yfinance`)
- Major tech stocks: Apple, Microsoft, Google, Amazon

### 2. Data Exploration
- **Stock Analysis**: Price trends, daily returns, volatility patterns
- **Sentiment Analysis**: Distribution analysis, TF-IDF keyword extraction
- Visualization of correlations between sentiment and stock movements

### 3. Data Preprocessing
- Merge stock prices with news sentiment data
- Handle date alignment and missing data
- Encode sentiment labels numerically
- Create lagged features to avoid look-ahead bias

### 4. Feature Engineering
- Technical indicators: SMA, EMA, RSI, MACD, Volatility, Momentum
- Sentiment scores aggregated by date and ticker
- Target variable: Stock direction (Up/Down) based on daily returns

### 5. Machine Learning
- **Models**: Logistic Regression, Random Forest Classifier
- **Features**: Lagged sentiment scores, technical indicators
- **Target**: Binary classification (price up/down)
- **Evaluation**: Accuracy, precision, recall, F1-score

## Technologies Used

- **Data Collection**: `yfinance`, `pandas`
- **Analysis**: `numpy`, `matplotlib`, `seaborn`
- **Machine Learning**: `scikit-learn`
- **NLP**: TF-IDF vectorization, sentiment analysis
- **Environment**: Jupyter notebooks, Python virtual environment

## Installation & Setup

1. Clone the repository:
```bash
git clone https://github.com/yourusername/Financial-Document-Analysis-Stock-Prediction.git
cd Financial-Document-Analysis-Stock-Prediction
```

2. Create and activate virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
pip install -r dev-requirements.txt
```

4. Launch Jupyter:
```bash
jupyter notebook
```

## Usage

Run the notebooks in order:
1. Start with `01_data-collection.ipynb` to gather data
2. Explore data with `02-data-exploration-*.ipynb` notebooks
3. Preprocess data using `03-preprocessing.ipynb`
4. Build and evaluate models with `05-ml-prediction.ipynb`

## Key Findings

- Sentiment analysis reveals patterns in financial news
- Technical indicators provide additional predictive power
- Combined sentiment + technical analysis improves prediction accuracy
- Model performance varies by stock and market conditions

## Future Improvements

- Incorporate more advanced NLP models (BERT, FinBERT)
- Add more technical indicators and market features
- Implement time series models (LSTM, GRU)
- Expand to more stocks and longer time periods
- Real-time prediction pipeline

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Disclaimer

This project is for educational and research purposes only. It should not be used for actual trading decisions. Stock market prediction is inherently risky and past performance does not guarantee future results.