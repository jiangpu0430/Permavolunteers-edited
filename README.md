# Volunteer Impact Platform

A full-stack MVP scaffold for a platform that turns organisational volunteering into measurable, competitive activity.

## Features
- Organisation registration and public profiles
- Local opportunity discovery and search
- Curated activity catalogue for quick logging
- Points, category leaderboards, and real-time ranking
- Activity logging with basic verification metadata
- Organisation impact dashboard with hours, points, and breakdowns

## Run locally
1. Install dependencies:
   ```powershell
   cd C:\Users\alvar\volunteer-impact-platform
   npm install
   ```
   If PowerShell blocks script execution, use:
   ```powershell
   & 'C:\Program Files\nodejs\npm.cmd' install
   ```
2. Start development servers:
   ```powershell
   npm run dev
   ```
   If that fails, start backend and frontend separately:
   ```powershell
   & 'C:\Program Files\nodejs\node.exe' 'C:\Users\alvar\volunteer-impact-platform\node_modules\tsx\dist\cli.mjs' watch backend\src\index.ts
   & 'C:\Program Files\nodejs\node.exe' 'C:\Users\alvar\volunteer-impact-platform\node_modules\vite\bin\vite.js'
   ```
   Backend: `http://localhost:4000`
   Frontend: `http://localhost:5173`

## Structure
- `backend/` — Express API, in-memory sample data, leaderboard logic
- `frontend/` — React + Vite app with registration, discovery, logging, and dashboard screens
