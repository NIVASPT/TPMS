# TaskFlow

A Trello/Jira-style task and project management application.

## Stack

- React + Vite
- FastAPI
- MongoDB
- JWT authentication

## Run locally

1. Start MongoDB:

   ```powershell
   docker compose up -d mongodb
   ```

2. Install and start the API:

   ```powershell
   cd server
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   copy .env.example .env
   uvicorn app.main:app --reload --port 8000
   ```

   To use MongoDB Atlas, set `MONGODB_URI` in `server/.env`.
   Atlas also requires the current network/IP address to be allowed in
   Network Access and a database user with the required permissions.

3. Install and start the React application:

   ```powershell
   cd client
   npm install
   npm run dev
   ```

Open `http://localhost:5173`.

The login screen includes an **Explore with demo workspace** option. If MongoDB is not running, the API explicitly falls back to an in-memory store for local development.

Demo credentials: `lead@taskflow.com` / `demo123`

## Vercel deployment

- Frontend: https://tpms-eight.vercel.app/
- Backend API: https://tpms-pm9m.vercel.app/
- Set the client `VITE_API_URL` environment variable to `https://tpms-pm9m.vercel.app/api`.
- Set the server `CORS_ORIGINS` environment variable to include `https://tpms-eight.vercel.app`.
- Set `MONGODB_URI` to the Atlas connection URI and URL-encode reserved characters in the password, for example `@` as `%40`.
