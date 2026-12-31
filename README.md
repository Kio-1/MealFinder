# MealFinder (V3.0)

MealFinder is a decoupled, full-stack meal planning and macro tracking web application. Originally built with vanilla HTML/CSS/JS, V3.0 migrates the client to a responsive **React (Vite) + Tailwind CSS + Framer Motion** single-page application connected to a **Flask + Supabase (PostgreSQL)** REST API.

**Live Demo:** https://meal-finder-one-xi.vercel.app/ \  
**Repository:** https://github.com/Kio-1/MealFinder

---

## Features

- **Macro Calculator & Daily Tracker:** Calculates daily calorie and protein targets using the Mifflin-St Jeor BMR formula, activity multipliers, and weight goals (±500 kcal for cut/bulk, 2g protein/kg). Log manual entries, individual recipes, or full generated meal combos with live progress bars.
- **Full-Text Recipe Search (195,000+ Recipes):** Search recipes using PostgreSQL full-text search (`search_vector`) paired with dietary and ingredient tag filters (`high-protein`, `low-carb`, `vegetarian`, `vegan`, `chicken`, `beef`, `pork`, `dessert`), expandable cooking instructions, and paginated results (20 per page).
- **Automated Meal Planner:** Randomly samples 1,500 candidate recipes and evaluates 2,500 meal combinations to return up to 5 options matching target calories (±150 kcal) and protein (±15g), ranked by weighted macro error.
- **Grocery List Aggregator & Cost Estimator:** Saves individual recipes or entire meal combos, merges ingredients into a unified master list mapped back to each dish, and estimates grocery costs across 4 regions (India `₹`, USA `$`, UK `£`, Europe `€`).
- **Profile, BMI & Weight Tracking:** Updates body stats and goals, recalculates macros on save, computes BMI, and plots historical weight entries using Chart.js.
- **Responsive UI & Theming:** Supports light/dark mode, Framer Motion tab and card transitions, and an adaptive layout (desktop sidebar / mobile bottom navigation).

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, Vite, Tailwind CSS (v3), Framer Motion, Lucide React, Chart.js (`react-chartjs-2`) |
| **Backend** | Python, Flask, Flask-CORS, Gunicorn, Requests |
| **Database** | Supabase (PostgreSQL + PostgREST REST API) |
| **Deployment** | Vercel (Frontend), Render (Backend) |

---

## Architecture & Key Engineering Fixes

- **Decoupled SPA + API Architecture:** `frontend/` is built and deployed independently on Vercel (Vite), while `backend/` serves REST endpoints on Render (Gunicorn).
- **Direct PostgREST Search Bypass:** Bypassed breaking attribute changes in the Python Supabase/PostgREST client (`limit`, `contains`, `range`, `filter`) on Render by issuing parameterized HTTP requests directly to Supabase's `/rest/v1/recipes` endpoint via `requests`.
- **Client-Side Timezone Synchronization:** Resolved a midnight date mismatch between Render (UTC) and client browsers (e.g., IST) by passing explicit local `YYYY-MM-DD` date strings in tracker API payloads.
- **Defensive Parsing & Profile Repair:** Added safe integer/array parsing (`ast.literal_eval` fallbacks) and automatic missing-key initialization (`history`, `wishlist`, `weight_history`) to prevent crashes on legacy profile records.

---

## Project Structure

```text
MealFinder/
├── backend/
│   ├── app.py              # Flask REST API, search, planner & macro logic
│   └── requirements.txt    # Python dependencies (Flask, Gunicorn, Supabase, requests)
└── frontend/
    ├── index.html          # SPA entry shell
    ├── package.json        # Node dependencies & Vite scripts
    ├── tailwind.config.js  # Theme & brand color configuration
    ├── vite.config.js      # Vite build settings
    └── src/
        ├── main.jsx        # React root mount
        ├── App.jsx         # Views, state management & API integration
        └── index.css       # Tailwind directives
```

---

## Local Setup

### 1. Backend
```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```
Set your environment variables (`SUPABASE_URL` and `SUPABASE_KEY` — or load them via a local `.env` file using `python-dotenv`), then start the server:
```bash
python app.py
```

### 2. Frontend
```bash
cd frontend
npm install
npm run dev
```
