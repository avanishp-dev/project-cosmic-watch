# 🌌 project-Cosmic Watch

<p align="center">
  <strong>Role-ready Django platform for tracking near-Earth asteroids with NASA NeoWs data, mission-style analytics, and personal monitoring workflows.</strong>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-Backend-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Django" src="https://img.shields.io/badge/Django-6.0-0C4B33?style=for-the-badge&logo=django&logoColor=white">
  <img alt="NASA NeoWs" src="https://img.shields.io/badge/NASA-NeoWs-0B3D91?style=for-the-badge&logo=nasa&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-Dev%20DB-003B57?style=for-the-badge&logo=sqlite&logoColor=white">
  <img alt="MIT License" src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge">
  <img alt="Status" src="https://img.shields.io/badge/Status-Prototype-orange?style=for-the-badge">
</p>

<p align="center">
  <img src="pic/home.png" alt="Cosmic Watch landing preview" width="88%">
</p>

## 🚀 Overview

Cosmic Watch is a Django-powered near-Earth object monitoring platform designed to make NASA NeoWs data easier to explore, understand, and act on. It combines a cinematic space-themed UI with authentication, live asteroid telemetry, browser-based watchlist tracking, and simple risk classification so users can move from discovery to monitoring in a single workflow.

The current codebase already delivers a strong portfolio-ready product foundation. It includes working user authentication, a NASA-fed dashboard, alert and analytics panels, watchlist management, and profile models that can grow into a more complete researcher, admin, and community collaboration system.

## ✨ Highlights

- 🛰️ Live asteroid feed rendered from NASA NeoWs data on the dashboard.
- 🚨 Dedicated alert center for higher-risk near-Earth objects.
- 📊 Risk analytics panel powered by hazard, speed, and miss-distance scoring.
- ⭐ Personal watchlist with client-side persistence using `localStorage`.
- 🔐 Django authentication flow with signup, login, logout, and profile creation.
- 🧱 Foundation for role-aware extension using `Customer` and `AdminUser` models.
- 🎨 Branded space interface with landing, auth, dashboard, and watchlist screens.

## 🧩 Core Modules

| Module | What it does | Current implementation |
| --- | --- | --- |
| Landing Page | Introduces the platform and drives users into the app | Static Django template with space-themed branding |
| Authentication | Handles account registration and login | Django auth plus `Customer` profile auto-creation |
| Dashboard | Central mission interface for asteroid monitoring | Template-driven page fed by JavaScript |
| Live Data Feed | Displays current near-Earth objects | NASA NeoWs feed fetched in `static/js/script.js` |
| Risk Analytics | Surfaces high-priority objects | Client-side scoring logic with severity labels |
| Alert Center | Highlights urgent asteroid events | Dynamic alert panel for `HIGH` and `CRITICAL` risks |
| Watchlist | Tracks selected asteroids for later review | Saved in browser `localStorage` and sorted by risk |
| Admin Foundation | Supports future role expansion | `AdminUser` and `Customer` models registered in admin |

## 🧠 How Risk Scoring Works

The current dashboard uses a lightweight scoring model to classify asteroid risk in the browser.

| Signal | Rule | Score Impact |
| --- | --- | --- |
| Potential Hazard | `is_potentially_hazardous_asteroid == true` | `+50` |
| Miss Distance | Less than `1,000,000 km` | `+30` |
| Relative Velocity | Greater than `30,000 km/h` | `+20` |

### Severity Mapping

| Total Score | Label |
| --- | --- |
| `70+` | `CRITICAL` |
| `40-69` | `HIGH` |
| `20-39` | `MEDIUM` |
| `0-19` | `LOW` |

This logic is intentionally simple and readable, which makes the project easy to extend with richer research rules or server-side analytics later.

## 📸 Screenshots

<p align="center">
  <img src="pic/login.png" alt="Cosmic Watch login page" width="48%">
  <img src="pic/dashboard.png" alt="Cosmic Watch dashboard feed" width="48%">
</p>

<p align="center">
  <img src="pic/analytic.png" alt="Cosmic Watch risk analytics panel" width="48%">
  <img src="pic/alert.png" alt="Cosmic Watch alert center" width="48%">
</p>

<p align="center">
  <img src="pic/watchlist.png" alt="Cosmic Watch asteroid watchlist" width="48%">
  <img src="pic/home.png" alt="Cosmic Watch landing page" width="48%">
</p>

## 🛠️ Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | Python, Django 6 |
| Database | SQLite |
| Frontend | HTML, CSS, vanilla JavaScript |
| Data Source | NASA NeoWs API |
| Authentication | Django built-in auth system |
| State Persistence | Browser `localStorage` for watchlist data |

## 🔭 Current Feature Set

### User access and profiles

- Uses Django's built-in `User` model for account registration and authentication.
- Creates a linked `Customer` profile automatically at signup.
- Keeps an `AdminUser` model available for future admin or researcher workflows.
- Registers profile models in Django admin for manual management.

### Asteroid dashboard workflow

- Requests NASA NeoWs feed data directly in the dashboard frontend.
- Flattens daily API groups into a single display list for easier rendering.
- Shows asteroid cards with object name, velocity, miss distance, countdown, and risk level.
- Lets users add interesting objects to a personal watchlist with one click.

### Watchlist experience

- Stores selected objects in browser storage so users can revisit them later.
- Normalizes older entries for backward compatibility with legacy watchlist data.
- Sorts tracked asteroids by severity so the most important objects appear first.
- Supports removal with a toast-style confirmation message.

## 🏗️ Architecture Notes

- The active application is primarily template-driven and centered around the root `templates/` directory.
- Shared styles and interaction logic live in `static/css/style.css`, `static/js/script.js`, and `static/js/watchlist.js`.
- The most dynamic parts of the product are handled client-side, especially NASA data fetching, card rendering, alert generation, and watchlist interactions.
- Authentication and profile creation are handled server-side in the `accounts` app.
- SQLite is used as the current development database.

## 🌐 Main Routes

| Route | Purpose |
| --- | --- |
| `/` | Public landing page |
| `/login/` | User sign-in |
| `/signup/` | User registration |
| `/dashboard/` | Mission Control dashboard |
| `/watchlist/` | Personal asteroid watchlist |
| `/admin/` | Django admin panel |

## 📁 Project Structure

```text
cosmic-watch/
|-- accounts/               # Auth views, profile models, admin registration, migrations
|-- cosmicwatch/            # Settings, root URLs, ASGI/WSGI entry points
|-- static/
|   |-- css/style.css       # Shared styling and dashboard visuals
|   `-- js/
|       |-- script.js       # NASA feed integration, alerts, risk engine
|       `-- watchlist.js    # Watchlist rendering, sorting, removal
|-- templates/              # Landing, login, signup, dashboard, watchlist templates
|-- pic/                    # README screenshots and UI previews
|-- db.sqlite3              # Local development database
|-- LICENSE                 # MIT license
`-- manage.py               # Django management entry point
```

## ⚙️ Getting Started

### Prerequisites

- Python version compatible with Django 6
- `pip`
- Internet access for NASA NeoWs dashboard data

### 1. Create a virtual environment

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS/Linux:

```bash
source .venv/bin/activate
```

If `python` is not available on your Windows PATH, use `py -3` for the commands below.

### 2. Install dependencies

```bash
pip install "Django>=6.0,<6.1"
```

### 3. Apply migrations

```bash
python manage.py migrate
```

### 4. Create an admin user (optional)

```bash
python manage.py createsuperuser
```

### 5. Run the development server

```bash
python manage.py runserver
```

Then open `http://127.0.0.1:8000/`.

## 🔎 Current Scope and Limitations

- The project is role-ready, but the active signup and login flow does not yet enforce separate researcher or admin experiences in the frontend.
- Dashboard and watchlist pages are routed directly through templates and are not currently protected with explicit login guards.
- The watchlist is stored client-side in the browser and is not persisted in the Django database yet.
- The NASA API key is currently embedded in frontend JavaScript, which is acceptable for a prototype but should be moved server-side for production.
- Automated tests are still minimal and the existing `accounts/tests.py` file is a scaffold.

## 🗺️ Roadmap

- Add true role-based access control for researchers, admins, and community users.
- Persist watchlists, analyst comments, and alert acknowledgements in the database.
- Move NASA data access behind Django views or services for stronger control and caching.
- Introduce researcher collaboration features such as notes, tags, and shared tracking lists.
- Add route protection, form validation hardening, and automated test coverage.

## 📄 License

This project is licensed under the MIT License. See `LICENSE` for full details.

## ✅ Verification

The project passes Django's built-in configuration check with:

```bash
py -3 manage.py check
```
## Author

Avanish Padhy
LinkedIn: https://www.linkedin.com/in/avanishpadhy-dev
