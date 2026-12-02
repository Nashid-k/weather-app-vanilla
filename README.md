# Weather App

A small responsive weather lookup page built with HTML, CSS, and vanilla JavaScript. It requests current weather from OpenWeather and shows temperature, conditions, humidity, and wind speed for a searched city.

## Run locally

1. Copy `config.example.js` to `config.js`.
2. Add your OpenWeather API key to `config.js`.
3. Open `index.html` directly or serve the folder with a static server.

`config.js` is ignored by Git to avoid committing a key. A browser-based app cannot keep an API key secret from its visitors; use a restricted key and a server-side proxy for a production deployment. Rotate any key previously committed to this repository.
