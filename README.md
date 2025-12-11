Fabric-Aura — Run Locally & Deploy on Render

Local Development
- Prerequisites: Node 18+ and npm
- Install: `npm install`
- Start dev: `npx tsx server/index.ts` (serves client via Vite on `http://localhost:5000`)

Production Build
- Build: `npm run build`
- Start: `npm start`
- Server serves static client from `dist/public` and APIs on the same origin.

Render Deployment
- Create a new Web Service on Render and connect your GitHub repo.
- Settings:
  - Install Command: `npm install`
  - Build Command: `npm run build`
  - Start Command: `npm start`
  - Environment: default (PORT is provided by Render; the app uses it automatically)
- After deploy, open the Render URL; the client and APIs are served together.

Entrypoints
- Server entry: `server/index.ts`
- Client entry: `client/index.html` loads `client/src/main.tsx`
