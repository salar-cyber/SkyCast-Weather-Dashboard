# SkyCast — Weather Dashboard
Task 4: Asynchronous JavaScript & RESTful APIs

Run with VS Code Live Server or `python -m http.server 8000` and open http://localhost:8000. Internet access is required. No API key for educational/non-commercial usage.

Search a city, select the correct match if ambiguous, and refresh for new current conditions. The dashboard uses Open-Meteo geocoding and forecast endpoints, async/await, Fetch, URLSearchParams, nested JSON, dynamic DOM elements, timeout/abort handling and responsive CSS Grid. Current conditions are model-based; the app refreshes on demand, not continuously.

## Tests to perform
- Search Chennai, London, Tokyo; choose alternate city matches.
- Search a nonexistent city; verify error message.
- Disable network and search; verify error and retry after reconnecting.
- Search two cities quickly; confirm only the latest request appears.
- Test mobile layout and keyboard navigation.

Data source: https://open-meteo.com/en/docs and https://open-meteo.com/en/docs/geocoding-api
