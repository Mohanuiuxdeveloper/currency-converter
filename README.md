# RateLens — currency dashboard

An accessible, modern version of the original currency converter. Convert 12 common currencies, inspect rate dates, compare rates and export your local conversion history.

## Run
Open index.html or use `python -m http.server 8000` and visit http://localhost:8000. No dependency install is required.

## Features
- Currency swap, rate and amount validation, live API request with timeout.
- Provider rate date and explicit offline/cache status; no fabricated rates.
- Up to 30 recent conversions saved locally, CSV export and clear history.
- Comparison cards for other currencies and responsive forms.

## Data
Uses the project's original public ExchangeRate-API endpoint. Internet access and provider availability are required for fresh rates. Cached rates can be stale and are explicitly labeled. Indicative conversion only; bank fees and margins are not included.

## Test
Node 18+: `node --test currency.test.js`.

Portfolio project by Mohan Midathana. The original implementation is retained through Git history.
