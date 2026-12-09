# 1-on-1 Analyzer

## Team members
- Isaiah Manning
- Robert Van Valzah
- Jayden Hall

## Project overview
The 1-on-1 Analyzer is an interactive sports web application that compares athletes using career statistics and achievements. Our goal is to make sports debates more engaging and data-driven by allowing fans to see how comparisons are calculated.

## Features
- Head-to-head comparisons, team comparisons and tournament brackets
- Animated matchups, adjustable category weights, saved and shared matchups
- Nine sports: basketball, boxing, American football, soccer, golf, tennis, baseball, hockey and Formula 1
- Position-specific football statistics and built-in athlete data

## Tools and technologies
HTML, CSS, vanilla JavaScript, browser Web Storage and Canvas APIs, Wikipedia/MediaWiki API for athlete photos, Google Fonts, and AI-assisted development. No separate backend, database server or build step is required.

## How to run
1. Download this repository as a ZIP or clone it.
2. Extract the archive if downloaded.
3. Open `code/index.html` in Chrome, Edge, Firefox or another modern browser.
4. Select a sport and search for two athletes (or enter custom values).
5. Compare statistics, adjust category weights, or choose Team vs Team or Bracket.
6. To run through a local web server instead, from the repository root execute `python -m http.server 8000` and open `http://localhost:8000/code/`. Stop the server with Ctrl+C.

Internet access is needed for optional athlete photos and external fonts; comparisons use embedded data.

## Live demo
https://sports-analyzer-isaiah.dynamiccharm66.chatgpt.site

## Files
- `code/index.html`: final self-contained web app and embedded data
- `data/README.md`: dataset location and limitations
- `docs/Final-Presentation.pdf`: final 10-slide presentation, including QR code
- `docs/Technical-Report.pdf`: revised technical report
- `tests/check-code.cjs`: syntax check and isolated comparison, aggregation and bracket logic tests

## Testing
Run `node tests/check-code.cjs` using an installed Node.js runtime. Manual browser checks should cover all sports, player search, battle animations, saved matchups, sharing, team and bracket modes and mobile layouts.

## Limitations and future work
The player data is a snapshot and has not been independently verified. Missing statistics are excluded from scoring. Comparisons illustrate statistical differences rather than predicting real sporting outcomes. Future work includes verifying and updating data and expanding automated testing.
