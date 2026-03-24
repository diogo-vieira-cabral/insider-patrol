# insider-patrol 

## Goal
Automated SEC Form 4 ingestion pipeline with insider performance 
analytics and outlier signal detection.

## Data source
EDGAR Form 4 search feed
Endpoint: https://efts.sec.gov/LATEST/search-index
Params: type=4, dateRange=custom, filtered to US equities
Rate limit: 10 req/sec, User-Agent header required
Latency: ~1hr from filing to availability
History: available from 1993, backfill target = 3 years

## Stack
- Python 3.12
- DuckDB (analytical queries, columnar, single file)
- yfinance (price enrichment, free, no key)
- APScheduler (ingest scheduling)
- Evidence.dev (dashboards, connects to DuckDB natively)

## Analytics layer
- noise filters
- signal elegibility
- signals logic
- insiders performance
- leaderboard
