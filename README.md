# testprixpetrol

A static HTML prototype experimenting with embedded TradingView financial-market widgets. Despite the repository name, the current homepage is not yet an oil-price dashboard: its main chart is configured for NASDAQ:AAPL, while the separate ticker page displays S&P 500, Nasdaq 100, EUR/USD, BTC/USD and ETH/USD symbols.

## Technology

- HTML5 and CSS
- Bootstrap 4.3.1
- TradingView JavaScript embed widgets
- Local CSS, JavaScript and image assets

## Run locally

Open `index.html` in a browser. TradingView widgets and external CDN assets require an internet connection.

## Current limitations

- No backend or market-data API is included.
- The current chart configuration is a sample AAPL chart, not Brent or WTI.
- No verified live petroleum-price feed is configured in the inspected pages.

This repository is best understood as a front-end experiment for market-data embeds. Oil benchmark support would require explicit symbol configuration and validation against an appropriate data provider.
