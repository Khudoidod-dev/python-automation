# Web Scraper & Data Exporter

A professional Python web scraping tool with built-in rate limiting, retry logic, and multiple export formats.

## Features

- **Rate Limiting** — Configurable request throttling to respect target servers
- **Retry Logic** — Exponential backoff for handling transient failures
- **Data Validation** — Automatic cleaning and validation of scraped data
- **Multiple Formats** — Export to CSV or JSON
- **Structured Logging** — Clear, timestamped log output
- **Type Safety** — Full type hints with dataclasses

## Usage

```bash
# Basic usage - scrape and export to CSV
python web_scraper.py --url "https://example.com/products" --format csv --output results.csv

# Export to JSON with custom rate limit
python web_scraper.py --url "https://example.com" --format json --output data.json --rate-limit 1.5

# Scrape multiple pages
python web_scraper.py --url "https://example.com" --max-pages 20
```

## Architecture

```
WebScraper
├── RateLimiter      — Token bucket rate limiting
├── RetryHandler     — Exponential backoff retry logic
├── DataExporter     — CSV/JSON export with validation
└── Product          — Dataclass with auto-cleaning
```

## Requirements

- Python 3.10+
- No external dependencies for core functionality
- Optional: `requests`, `beautifulsoup4` for real scraping

## License

MIT