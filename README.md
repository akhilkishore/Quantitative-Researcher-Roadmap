# Quantitative-Researcher-Roadmap

## core topics:
- ### Market Microstructure Analysis
  - Order types (limit, market, stop, IOC, FOK)
  - Bid-ask spread, depth, and slippage
  - Market makers vs takers
  - Latency arbitrage and HFT dynamics
  - Exchange matching engine logic
  - Trade execution algorithms (VWAP, TWAP, POV, Iceberg)
  - Practical Learning:
    - Visualize an order book in Python using live data from Binance/CCXT
    - Simulate order flow and price impact
    - Implement a mock “matching engine” in Python to see how orders interact
  - References:
    - Market Microstructure Theory — Maureen O’Hara
    - Algorithmic and High-Frequency Trading — Álvaro Cartea et al.
    - YouTube: “Market Microstructure Explained – Quantitative Finance Lectures”
    
- ### Quantitative Research Design
  - Data cleaning, normalization, feature engineering
  - Statistical testing (ADF test, correlation, cointegration)
  - Stationarity & time series modeling (ARIMA, GARCH)
  - Backtesting principles (lookahead bias, survivorship bias)
  - Cross-validation in time series (rolling windows)
  - Practical Learning:
    - Implement a rolling window Sharpe ratio calculator
    - Simulate backtests using libraries like backtesting.py or vectorbt
  - References:
    - Advances in Financial Machine Learning — Marcos López de Prado
    - Python for Finance — Yves Hilpisch
    - QuantStart.com tutorials

- ### Alpha Signal Development
  - Mean reversion & momentum strategies
  - Factor models (size, value, volatility)
  - Machine learning for alpha (XGBoost, LSTM, CNN for time series)
  - Feature selection and regularization
  - Risk-adjusted return metrics (Sharpe, Sortino, Information ratio)
  - Practical Learning:
    - Build an alpha factor library from raw OHLCV data
    - Use ML models to predict short-term returns or direction
    - Evaluate using a proper backtesting framework
  - References:
    - Quantitative Trading — Ernest Chan
    - Machine Learning for Asset Managers — Marcos López de Prado
    - Quantopian Lecture Series (archived, available online)
       
- ### Low-Latency Execution Systems
  - Market data feeds (WebSocket, FIX, proprietary APIs)
  - Asynchronous programming (asyncio, aiohttp, websockets)
  - Order throttling, queueing, and risk checks
  - Latency optimization (serialization, network, concurrency)
  - co-location and exchange gateways
  - Build a real-time trading bot using asyncio and CCXT.
  - Practical Learning:
    - Build a real-time trading bot using asyncio and CCXT
    - Measure latency of market data feed vs order response
    - Study open-source frameworks like Hummingbot or Lean (QuantConnect)
  - References:
    - Designing Stock Market Trading Systems — Bruce Vanstone
    - Designing Data-Intensive Applications — Martin Kleppmann (for architecture)
    - Hummingbot and Lean (QuantConnect) source code


<br>


 
