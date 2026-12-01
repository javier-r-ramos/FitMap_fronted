# FitMap · Frontend

Web app to discover and organize sports events on a map. Team project.

**[Live demo](https://fitma.netlify.app/)** · **[Backend repository](https://github.com/javier-r-ramos/FitMap_Backend)**

| Light theme | Dark theme |
|:--:|:--:|
| ![FitMap in light theme](./public/readme/light.png) | ![FitMap in dark theme](./public/readme/dark.png) |

## Features

- Sports events shown on an interactive map
- Create events, join them and cancel your registration
- Notifications about your events
- User verification requests (PDF upload), reviewed by an administrator
- Protected routes by user role
- Light and dark themes

## Stack

React · Vite · React Router · Leaflet with OpenStreetMap · Axios

## Run locally

Requires Node.js and the [backend](https://github.com/javier-r-ramos/FitMap_Backend) running.

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file with the backend address:

   ```bash
   VITE_API_URL=http://localhost:5111
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```
