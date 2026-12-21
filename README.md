# Prelaunch

A pre-launch waitlist app with email subscriber capture: visitors join the waitlist through the React front end and signups are stored by the Express API.

## Features

- Waitlist signup form with email validation
- Express API with a health check (`/api/health`) and a subscribe endpoint (`/api/subscribe`)
- CORS restricted to the configured frontend origin
- Subscriber storage backed by an Excel file (ExcelJS), with duplicate signups detected

## Tech stack

- **Frontend:** React 19, Vite, Tailwind CSS 4
- **Backend:** Node.js, Express 5, ExcelJS, dotenv, CORS

## How to run

1. Backend:
   ```bash
   cd backend
   npm install
   npm run dev
   ```
   The API runs on port 5001 by default (override with `PORT` in a `.env` file; set `FRONTEND_ORIGIN` if your frontend runs somewhere other than `http://localhost:5173`).
2. Frontend (in a second terminal):
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
   The Vite dev server proxies `/api` requests to the backend on `http://localhost:5001`.
