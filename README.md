# rekit
# ReKit
https://rekit-eco.vercel.app/

AI-powered circular resource recovery platform. ReKit helps people **Reuse, Repair, Recycle and Identify** e-waste and components, and rewards verified actions with credits (the *Circular Impact Loop*).

## Features
- **Reuse:** marketplace for components and kits
- **Repair:** repair documentation and guides
- **Recycle:** collection points for responsible disposal
- **Identify:** AI waste scanner
- **Credits:** earn and redeem verified credits at checkout
- **Accounts:** signup with a 6-digit code (demo mode) and 50 starting credits

## Tech Stack
- Frontend: HTML, CSS, JavaScript
- Backend: Node.js (`server.js`)
- Database: Supabase (PostgreSQL)
- Hosting: Render

## Project Structure
```
rekit/
├── server.js        # Node API and static file server
├── package.json     # Node project config
├── index.html       # Frontend
├── supabase.sql     # Database tables (run once in Supabase)
└── README.md
```

## Run Locally
```bash
git clone https://github.com/YOUR-USERNAME/rekit.git
cd rekit
node server.js
```
Open http://localhost:3000

## Environment Variables
| Key | Description |
|---|---|
| `SUPABASE_URL` | Supabase Project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service_role key (keep secret) |
| `APP_SECRET` | Long random string (30+ characters) |
| `NODE_ENV` | `production` |
| `TRUST_PROXY` | `true` |
| `DEMO_OTP` | `true` shows the signup code on screen |

Never commit these values to GitHub. Set them in Render under **Environment**.

## Deploy on Render
1. New + → Web Service → connect this repo
2. Runtime: Node, Branch: main
3. Build Command: `echo ok`
4. Start Command: `node server.js`
5. Health Check Path: `/api/health`
6. Add the environment variables above, then deploy

## Health Check
`GET /api/health` returns `{"ok":true, "database":"supabase", ...}` when everything is connected.

## Team
Built by Deekshith S and C Darshan for a sustainability hackathon.

## License
MIT
