# Tianxiang Hang — Portfolio Website

A single-page personal portfolio I built with React, TypeScript, and Vite. I made it to develop my skills further and to help demonstrate them to potential employers :)
Check out the current deployment here: https://tianxiang-hang.web.app/

## Tech Stack

- React 19
- TypeScript
- Vite 8
- Oxlint
- Firebase Hosting

## Getting Started

### Prerequisites

- Node.js `^20.19.0` or `>=22.12.0`
- npm

### Install and run

npm install
npm run dev

Vite starts a local dev server at localhost:5173 (vite default)

Note: The weather widget requests location access from the browser. 


## How the Weather Widget Works

1. `weatherWidget.tsx` asks the browser for the visitor's coords via `navigator.geolocation`.
2. `useWeather.ts` requests current conditions from the openmeteo forecast API which doesn't need a key.
3. `useCityName.tsx` finds the users actual location with Nominatim to get a city and country name. Note: if the user isn't in a city/country it'll come up empty. This is a known limitation
4. `descriptions.json` Gives the icons for the weather.


## Deployment

The site is hosted on firebase. 

```
# One-time setup

npm install -g firebase-tools
firebase login

# Build and deploy

npm run build
firebase deploy --only hosting
```


## Data Sources and Credits

- Weather data: OpenMeteo
- Locations: Nominatim
- All personal photos belong to me(Tianxiang hang)! Project screenshots from the F1 project belong to the team I worked with as a whole.

## Contact

- GitHub: https://github.com/Look-Polite
- LinkedIn: https://www.linkedin.com/in/tianxiang-hang/
- Email: timothyhang@gmail.com

Feel free to copy, modify and use the code for anything you want :) There is no warranty or promises of any kind regarding its quality