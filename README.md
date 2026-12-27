# Where will you be born?

Press the button and the world draws you a country of birth. Every baby born this year is one ticket (about 132.5 million), so countries come up exactly as often as babies are born there. The drawn country turns red, the map zooms in, and a second draw picks a town or village inside it by population. You see the odds and why it came up.

Live: https://mobee19yt.github.io/where-will-you-be-born/

- Interactive 2D map: drag, zoom, click any country
- Odds for all 236 countries and territories, with search
- A second draw among about 184,000 towns and villages; people living outside the listed places are drawn as "a village near ..."
- Run 100 or 1,000 draws at once and compare them with the expected counts
- Pick a target country: the page draws for real until it comes up and tells you how many draws it took
- Quick birth setting (gear button) that skips the animations
- English and Czech

## Run it locally

The page loads `svet.json`, so it needs a small web server:

```
python -m http.server
```

Then open http://localhost:8000.

## Data

- Births, population, fertility, life expectancy and sex ratio: UN World Population Prospects 2024, medium-variant projection for 2026 (CC BY 3.0 IGO)
- Towns and villages: [GeoNames](https://www.geonames.org) (CC BY 4.0) via geonamescache, with city districts removed and a few populations corrected
- Borders: Natural Earth via [world-atlas](https://github.com/topojson/world-atlas), adjusted to the UN country list
- Country names: [world-countries](https://github.com/mledoze/countries) (ODbL)
- Map code: [D3](https://d3js.org)
