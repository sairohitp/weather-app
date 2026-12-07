## Weather App

Search any city for current temperature, humidity and conditions using the OpenWeatherMap API.

- Live app: https://sairohitp.github.io/weather-app/
- Project page: https://sairohitp.github.io/weather-app/project/
- All projects: https://sairohitp.github.io/portfolio/

### Features

- Search weather by city name
- Temperature, humidity and wind speed
- Weather condition icon

### Tech stack

HTML, CSS and vanilla JavaScript, with data from the OpenWeatherMap API.

### About this project

A simple weather app built using HTML, CSS, and JavaScript that utilizes the OpenWeatherMap API to retrieve accurate weather information.

#### Table of Contents

- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [API Key](#api-key)

#### Features

- Display current weather conditions based on user's location.
- Allow users to search for weather information in different locations.
- Show temperature, humidity, wind speed, and weather description.
- Responsive design for both desktop and mobile devices.

#### Installation

1. Clone the repository:

   ```git clone https://github.com/yourusername/weather-app.git```
## Navigate to the project directory:

cd weather-app
Open index.html in your web browser to use the app.
## Usage

Upon opening the app, it will attempt to retrieve weather information based on your device's geolocation.

To search for weather information in a specific location, enter the location name or ZIP code in the search bar and click the "Search" button.

The app will display the current weather conditions for the specified location, including temperature, humidity, wind speed, and a brief weather description.

## API Key

This app uses the OpenWeatherMap API to fetch weather data. 
You'll need to sign up for a free API key from OpenWeatherMap.

### Run locally

| Task | Command |
|---|---|
| Open the app | `python3 -m http.server 8000`, then visit http://localhost:8000 |
| Build the project page | `make site` |
| Preview the project page | `make serve`, then visit http://localhost:8000 |
| Run the tests | `make test` |
| Run in Docker | `make docker`, then visit http://localhost:8080 |

### Project structure

| Path | Contents |
|---|---|
| `COC.md` | Code of conduct |
| `Contributing.md` | Contribution guide |
| `LICENSE.md` | License |
| `README.md` | This file |
| `assets` | Folder |
| `index.css` | File |
| `index.html` | App entry page |
| `index.js` | File |

### Notes

The app calls OpenWeatherMap with an API key in `index.js`. If requests fail, create a free key at openweathermap.org and replace it.

### License

See [LICENSE.md](LICENSE.md).
