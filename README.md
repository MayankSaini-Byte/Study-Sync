# Antigravity

Antigravity is a modern, lightweight, mobile-first productivity and analytics platform built specifically for IITM BS students.

## Project Structure

```
antigravity/
├── frontend/
│   ├── index.html         # Login Screen
│   ├── dashboard.html     # Dashboard
│   ├── assignments.html   # Assignments Tracker
│   ├── profile.html       # Analytics & Profile
│   ├── settings.html      # App Settings
│   ├── css/
│   │   └── style.css      # Shared CSS UI Toolkit
│   ├── js/
│   │   └── app.js         # Shared Logic & PWA routing
│   ├── icons/             # App Icons
│   ├── manifest.json      # PWA Web Manifest
│   └── sw.js              # Service Worker
│
├── backend/
│   ├── main.py            # FastAPI Entry Point
│   ├── requirements.txt   # Python Dependencies
│   └── routes/            # API Route Modules
│
├── assets/                # Global assets
└── docs/                  # Documentation
```

## Running the Frontend
The frontend consists of static HTML, CSS, and JS files. You can run it using any simple local server. For example:
```bash
cd frontend
python -m http.server 8000
```
Then open `http://localhost:8000/` in your browser.

## Running the Backend
1. Ensure Python 3.9+ is installed.
2. Navigate to the `backend` folder.
3. Copy `.env.example` to `.env` and set `SUPABASE_URL` and `SUPABASE_KEY`.
4. Install requirements: `pip install -r requirements.txt`
5. Apply `database/schema.sql` in your Supabase SQL editor (tables + RLS policies).
6. Run: `uvicorn main:app --reload --port 8080`
7. API docs: `http://localhost:8080/docs`

### API overview
| Area | Endpoints |
|------|-----------|
| Auth | `GET /api/auth/me`, `POST /api/auth/sync` |
| Assignments | `GET/POST /api/assignments`, `PUT/DELETE /api/assignments/{id}`, `PATCH .../complete` |
| Analytics | `GET /api/analytics` |
| Calendar | `POST /api/calendar/sync` |
| Reminders | `GET /api/reminders`, `GET /api/reminders/due` |

Auth requires `Authorization: Bearer <supabase_jwt>`. Calendar routes also need `X-Google-Token` from the Google OAuth session.
"# Study-Sync" 
