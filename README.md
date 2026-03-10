# Retro Pound

Retro Pound is a small Vue 3 app that shows GBP to EUR exchange rates using the Frankfurter API.

It provides:
- A live GBP to EUR rate (updated every 60 seconds)
- Historical GBP to EUR rates (from 2000-01-01 to today)
- A slider to browse dates
- A GBP amount input to calculate converted EUR for the selected date

## Tech Stack

- Vue 3
- Vite
- JavaScript (ES modules)

## How It Works

- On load, the app fetches the latest rate from:
	- `https://api.frankfurter.app/latest?from=GBP&to=EUR`
- It also fetches historical rates from:
	- `https://api.frankfurter.app/2000-01-01..{today}?from=GBP&to=EUR`
- Historical data is transformed into a date/rate list.
- A range slider selects which historical date to display.
- Entering a GBP amount updates the EUR conversion for the selected date.

## Getting Started

### Prerequisites

- Node.js 18+ (recommended)
- Yarn or npm

### Install

```bash
yarn install
```

If you prefer npm:

```bash
npm install
```

### Run Development Server

```bash
yarn dev
```

Open the local URL printed in the terminal (usually `http://localhost:5173`).

### Build for Production

```bash
yarn build
```

### Preview Production Build

```bash
yarn preview
```

## Available Scripts

- `dev`: starts Vite dev server
- `build`: creates production build
- `preview`: serves the production build locally

## Project Structure

```text
retro_pound/
|- index.html
|- package.json
|- vite.config.js
|- src/
|  |- main.js
|  |- App.vue
|  |- style.css
|- public/
```

## Notes

- The app depends on the Frankfurter public API being available.
- No backend is required for this project.
