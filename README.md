# alpha-pipeline

A personal research pipeline for sentiment-driven analysis of public discussion about US equities.

## Overview

This is a single-user, non-commercial research project that combines public social-media discussion, financial news, and SEC filings with market price data to study whether aggregate retail sentiment provides any statistically meaningful signal for short-horizon equity returns.

The work is exploratory and educational. It will run as a personal hourly batch process on a single machine, write all data to a local DuckDB database, and produce a personal Streamlit dashboard for inspection. Resulting strategies, if any, will be evaluated against an Alpaca paper trading account and benchmarked against SPY.

## What it does

- **Ingests public posts** from a small set of finance-related subreddits, the public StockTwits symbol streams, the NewsAPI and Alpha Vantage news endpoints, and SEC EDGAR filings for a curated universe of ~30 US tickers.
- **Resolves stock tickers** mentioned in unstructured text using a combination of cashtag regex, curated alias maps, and spaCy named-entity recognition, with a hand-tuned blocklist for ambiguous tickers (e.g. `A`, `ALL`, `IT`, `NOW`).
- **Scores sentiment** using pre-trained, off-the-shelf models — FinBERT (ProsusAI/finbert) for news, FinTwitBERT-sentiment (StephanAkkerman/FinTwitBERT-sentiment) for short-form social posts, and VADER as a baseline.
- **Aggregates features per ticker per hour** — net sentiment, mention volume, cross-source agreement, time-decayed scores, dispersion, z-scores against each ticker's own history.
- **Joins with hourly price/volume bars** from Alpaca's market data API.
- **Backtests strategies** using vectorbt with proper walk-forward validation, realistic transaction costs, and held-out test periods.
- **Paper trades** the best candidate strategies through Alpaca's paper-trading API for forward validation.

## What it does NOT do

- Post, comment, message, vote, or otherwise interact with Reddit or any other platform — every data source is consumed in strict read-only mode.
- Train, fine-tune, or otherwise use third-party content to develop machine learning models. All NLP models are pre-trained and used out-of-the-box.
- Redistribute, republish, resell, or share scraped content with any third party. All data lives in a local database on a single personal machine.
- Operate at scale. Estimated peak request volume is well under 100 OAuth requests per minute against any single API, with most polling done hourly.
- Have any commercial purpose, monetization model, or end-user product.

## Stack

- Python 3.11
- Reddit ingestion: PRAW
- StockTwits: public symbol stream endpoints
- News: NewsAPI, Alpha Vantage News & Sentiment
- Filings: SEC EDGAR
- Storage: DuckDB + Parquet
- NLP: HuggingFace `transformers`, spaCy, VADER
- Backtest: vectorbt
- Broker / market data: Alpaca (paper trading)
- Orchestration: Prefect
- Dashboard: Streamlit
- Experiment tracking: MLflow

## Status

Early development. Repository is being populated incrementally as each component is built and tested.

## License

Personal use only. Not licensed for redistribution.
