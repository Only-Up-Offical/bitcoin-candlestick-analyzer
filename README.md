# Bitcoin Candlestick Chart Analyzer 📊

A Python script that fetches Bitcoin price data and visualizes it as an interactive candlestick chart.

## Features
- Fetches 365 (as default but can be changed) days of Bitcoin price data from CoinGecko API
- Generates OHLC (Open, High, Low, Close) candlestick data
- Creates interactive Plotly candlestick chart
- Hover to see exact prices, zoom, and pan

## Installation
```bash
pip install -r requirements.txt
```

## Usage
```bash
python main.py
```

## Technologies Used
- Python 3
- Pandas (data manipulation)
- CoinGecko API (free cryptocurrency data)
- Plotly (interactive visualization)

## How It Works
1. Fetches 365 days (can be changed) of Bitcoin price history via CoinGecko API
2. Groups data by date and calculates OHLC values
3. Creates interactive candlestick chart
4. Displays chart in browser

## Author
Only Up
