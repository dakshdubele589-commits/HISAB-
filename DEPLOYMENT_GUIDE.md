# HISAAB+ Deployment Guide (Netlify + Full-Stack Node)

## Architecture Overview
HISAAB+ consists of two parts:
1. **Frontend (Vite + React + Tailwind):** Built into `dist/` via `npm run build`.
2. **Backend (Express + SQLite + Server-Side Gemini AI):** Runs via `server.ts` (`npm start`) and uses `data/hisaab.db` plus `GEMINI_API_KEY`.

Because Netlify is a static/serverless CDN host (it does not maintain a persistent SQLite filesystem), choose one of the two deployment options below:

---

## Option A: Netlify Frontend + Node Backend (Render / Railway / Cloud Run)
1. **Deploy the Backend (`server.ts`):**
   - Push this project to GitHub (or upload the extracted folder) and deploy to **Render**, **Railway**, or **Google Cloud Run**.
   - Build command: `npm install && npm run build`
   - Start command: `NODE_ENV=production npm start`
   - Environment variables:
     - `GEMINI_API_KEY`: Your Google Gemini API key
     - `SESSION_SECRET`: Any random 32+ character string
2. **Connect Netlify to the Backend:**
   - Open `netlify.toml`, uncomment the `/api/*` `[[redirects]]` block, and replace `YOUR_BACKEND_URL` with your live backend URL.
3. **Deploy on Netlify:**
   - Visit `https://app.netlify.com/start` (or `https://app.netlify.com/drop`).
   - Build command: `npm run build`
   - Publish directory: `dist`

---

## Option B: Single-Server Full-Stack Deploy (Recommended)
Deploy the entire project directly on a Node-capable platform (**Google Cloud Run**, **Railway**, or **Render** Web Service):
1. Run `npm install`
2. Run `npm run build`
3. Set `NODE_ENV=production` and `GEMINI_API_KEY`
4. Start with `npm start` (serves both `/api/*` and the compiled `dist/` frontend on port `3000` / `$PORT`).
