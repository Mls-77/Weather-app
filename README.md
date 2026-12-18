# Weather App

Weather forecast web app with API integration. Search a city and see the current weather, a 5-day forecast, advice on what to wear and whether to take an umbrella.

demo-https://mls-77.github.io/Weather-app/
presentetion-https://docs.google.com/presentation/d/1vhWfqSGbalBllPSVU6YiThBwdncnR2xO/edit?slide=id.p1#slide=id.p1
figma-https://www.figma.com/design/4wq1NefkhiuKilIqGEAvZ6/Untitled?t=5xaA0eK2jEHOvrYd-0

## Features
- City search with current temperature, feels like, humidity and wind
- 5-day forecast
- What to wear and umbrella advice
- My location button
- Search on the map (click any point)
- City photo
- Add to favorites (saved in the browser)
- Compare two cities
- Page color changes with the weather, dark mode support

## APIs (all free, no API key)
- [Open-Meteo Geocoding](https://open-meteo.com/en/docs/geocoding-api): city name to coordinates
- [Open-Meteo Forecast](https://open-meteo.com/en/docs): current weather and forecast
- [BigDataCloud](https://www.bigdatacloud.net): coordinates to city name
- [Wikipedia REST API](https://en.wikipedia.org/api/rest_v1/): city photo
- [Leaflet](https://leafletjs.com) and [OpenStreetMap](https://www.openstreetmap.org): map

## Technologies
HTML5, CSS3, JavaScript (fetch, async/await, DOM, localStorage)

## Project structure
- `index.html` page markup
- `style.css` styles
- `script.js` logic and API calls

## How to run
Open `index.html` in a browser. The "My location" button needs HTTPS or localhost, so use the deployed site for it.

## Deployment (GitHub Pages)
1. Create a GitHub repository and upload the three files.
2. Open Settings, then Pages.
3. Choose the main branch and the root folder, then save.
4. The site opens at `https://your-username.github.io/your-repository/`.

## Author
Melsbekov Umar 
