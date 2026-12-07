# TrueTrip

Flight discovery that ranks destinations by the **true total cost of the trip**, not the ticket price.

TrueTrip adds up the flight, baggage fees, ground transfers, airport-to-city transit, accommodation, food and local transport, and entry costs into one sortable number, then shows safety, visa and practical information for each destination.

> **Status: working preview with sample data.** Fares, hotel prices, safety scores, visa codes, taxi numbers and the airline shown per route are illustrative seed values. They are not live deals. See [Connecting live data](#connecting-live-data).

## Features

- **Flexible search:** one origin airport plus an optional radius for nearby airports, a specific destination or "Explore everywhere".
- **Baggage adjuster:** personal item, carry-on or checked bag. All prices recalculate instantly in the browser.
- **Self-transfer and cross-airport logic:** routes on separate tickets or into a different airport are only offered when the layover covers the required buffer. Each comes with separate-ticket, baggage re-check and transfer warnings, and a risk cost for a missed connection.
- **True Total Trip Cost:** flight + bags + origin ground + airport transfer + airport-to-city transit + stay + food and transit + visa and tourist taxes + risk.
- **Sorting:** by true total, flight score, flight price, flight time, safety or solo female safety.
- **Date heatmap:** day-by-day calendar and a 12-month low-fare strip.
- **Destination intelligence:** overall and solo female safety, areas to stay in and avoid at night, passport-based visa rules, tourist taxes, scams, tipping, tap water, eSIM cost, plug type, emergency and taxi numbers, weather by month.
- **Stay, food and cars:** price bands, daily food budgets, rental price, fuel, tolls, IDP and deposit notes. Search links for Booking.com, Trivago, Expedia, Hotels.com, Agoda, Hostelworld, Airbnb, Vrbo and Google Hotels.
- **Tickets:** typical airlines per route with links, plus Google Flights, Skyscanner and Kayak searches for your dates (one per leg for self-transfers).
- **Compare and boards:** compare up to three destinations, save a board, share it by link, copy an offline cheat sheet.

## Run it

No build step and no dependencies. Node 18 or newer is only needed for the helper scripts.

```bash
npm start          # serves http://localhost:8080
npm test           # engine tests (node:test, no packages)
npm run build      # bundles one self-contained file at dist/truetrip.html
```

You can also open `index.html` directly in a browser.

## Project layout

```
index.html               page markup (hero, search card, results, destination sheet mount)
css/styles.css           design tokens (light and dark) and all styles
js/data.js               sample destinations, airlines, taxis, intelligence text, self-transfer options
js/engine.js             state, cost engine, ranking, visa lookup, deep links, ticket links
js/app.js                rendering, events, destination sheet, trip boards
assets/                  logo and favicon
tests/engine.test.js     tests for the cost engine and data completeness
scripts/                 static server and single-file build
docs/ARCHITECTURE.md     how the engine works and how to connect live APIs
.github/workflows/       CI and GitHub Pages deployment
```

## How the cost engine works

The engine lives in `js/engine.js`. For each destination it builds candidate routes from every airport in your radius, in two kinds:

- **Protected ticket:** a single booking. Cross-airport costs are zero because the airline handles it.
- **Self-transfer:** two separate tickets through a hub. Rejected if the layover is shorter than the required buffer:

  `required = (60 + 90 + bag recheck 45 + cross-airport minutes) × 1.25` (or `× 1.5` with cautious buffers)

Routes are ranked by a **flight score** (fare + bags + ground + transfers + time value + expected cost of a missed connection). The best route then feeds the **True Total**.

More detail and the schema for a real backend are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Connecting live data

The page is static, and `evaluate()` reads from the sample tables in `js/data.js`. To go live, replace those reads with calls to a small backend, because API keys must not ship in a public page.

| Need | Option (checked December 2026) |
| --- | --- |
| Cached fares, calendar, explore | Travelpayouts / Aviasales Data API (free affiliate token) |
| Verified live price and booking | Duffel (self-serve, per-order fees) |
| City costs | Numbeo Data API (paid) |
| Visa rules | Travel Buddy API (free tier) |
| Hotel rates | Booking.com Demand API or Expedia Rapid (partner approval needed) |
| Transit times | Google Routes API or OpenTripPlanner |

Amadeus Self-Service shut down in July 2026, Kiwi Tequila is invite-only and Skyscanner is partner-gated, so none of them is a day-one option. Check each provider's current terms before building.

## Data caveats

- Safety scores are illustrative estimates, not official ratings. Always check your government's travel advisory.
- Visa codes marked "Verify rules" are uncertain on purpose. Confirm entry rules with the destination's official source.
- Taxi numbers were written from memory and may be out of date.
- Accommodation and flight links open each site's own search. Add affiliate IDs in `hotelLinks()` and `flightSearch()` only after joining the programs, and keep the on-page sponsored-link note.

## Deploy

Pushing to `main` runs the tests and publishes `index.html`, `css/`, `js/` and `assets/` to GitHub Pages. In the repository settings, set **Pages → Source** to **GitHub Actions**.

## License

[MIT](LICENSE). The logo in `assets/logo.png` is the project's brand mark; replace it if you fork this under a different name.
