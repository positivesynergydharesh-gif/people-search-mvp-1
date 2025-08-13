# People Search MVP (React + Vite + Tailwind)

This is a functional prototype for a people-search MVP (client-only demo). It includes:
- Search, filters, profile details
- AI-style summary (placeholder)
- Editable outreach template
- Save list + CSV export
- Resume upload (client-side, stored in browser memory for the demo)

## Quick start (locally)
1. `npm install`
2. `npm run dev`
3. Open `http://localhost:5173`

## Deploy to Vercel
1. Push this repo to GitHub.
2. Go to https://vercel.com → New Project → Import GitHub repo.
3. Vercel will detect the project (Vite). Click Deploy.
4. When deployed, Vercel will provide a live URL.

Notes:
- Resume uploads are stored in browser memory (object URLs) for demo purposes only. For production, attach a proper backend or cloud storage (S3, GCS) and secure access.
