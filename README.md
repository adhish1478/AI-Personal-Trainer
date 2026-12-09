# Evolve — AI Personal Trainer & Nutrition Coach

**Evolve** (`AI-Personal-Trainer`) is a full-stack AI-powered fitness and nutrition coaching platform. It combines automated BMR/TDEE and macronutrient calculation, manual and AI-generated meal tracking, JWT-authenticated real-time WebSocket coaching powered by **Google Gemini (`gemini-2.5-flash`)**, asynchronous background task processing with **Celery + Redis**, and a **React + Tailwind CSS** frontend deployed via **Docker Compose** and **Nginx**.

---

## Architecture Overview

```text
                       ┌──────────────────────────┐
                       │  React 19 + Vite + TWv4  │
                       │  (Auth, Onboarding,      │
                       │   Dashboard, MealPlan,   │
                       │   WebSocket Chat UI)     │
                       └────────────┬─────────────┘
                                    │ HTTP (REST) + WS (?token=<JWT>)
                                    ▼
                       ┌──────────────────────────┐
                       │   Nginx Reverse Proxy    │
                       │   (:80 / :443, /static/) │
                       └────────────┬─────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│               Django 5.2 + ASGI (Gunicorn + UvicornWorker)              │
│                                                                         │
│  HTTP Routes (/accounts/, /diet/, /accounts-oauth/)                     │
│   └─ DRF + SimpleJWT + django-allauth (Google OAuth)                    │
│                                                                         │
│  WebSocket Route (ws/chat/?token=<JWT>)                                 │
│   └─ JWTAuthMiddleware -> ChatBot (AsyncWebsocketConsumer)              │
│       ├─ Reads UserProfile targets + runs 3-question coaching flow      │
│       ├─ Calls Gemini 2.5 Flash for meal plans / 'regenerate'           │
│       └─ On 'confirm': converts plan to JSON -> saves DailyMeal         │
└──────────────┬────────────────────────────────────────┬─────────────────┘
               │                                        │
               ▼                                        ▼
  ┌─────────────────────────┐              ┌─────────────────────────┐
  │       PostgreSQL        │              │    Redis 7 (Broker)     │
  │  (Users, Profiles,      │              └────────────┬────────────┘
  │   FoodItems, DailyMeals │                           │
  │   & ChatMessages)       │                           ▼
  └─────────────────────────┘              ┌─────────────────────────┐
                                           │      Celery Worker      │
                                           │  (Async welcome/verify  │
                                           │   SMTP email tasks)     │
                                           └─────────────────────────┘
```

---

## Key Features

### 1. User Onboarding & Dynamic Macro Engine (`accounts`)
- **Custom Email-Based Auth (`CustomUser`)**: Replaces username login with email authentication, supporting JWT (`djangorestframework-simplejwt` with rotating & blacklisted refresh tokens) and Google OAuth (`django-allauth`).
- **Automatic BMR & Macro Calculation (`UserProfile.save`)**:
  - Computes maintenance calories using the **Mifflin-St Jeor** equation scaled by activity level (`sedentary` to `extra_active`).
  - Adjusts `goal_cals` based on user targets (`lose_1kg` through `gain_1kg` and `lean_bulk`).
  - Automatically computes daily **protein**, **fat**, **carbohydrate**, and **fibre** targets based on body weight, goal, gender, and weight-lifting status.
- **Async Welcome Emails**: Registration enqueues `send_welcome_email.delay(user.id, token)` via Celery + Redis so HTTP signup remains non-blocking.

### 2. Real-Time AI Nutrition Coaching (`chat`)
- **Authenticated WebSockets (`ws/chat/?token=<access_token>`)**: Custom `JWTAuthMiddleware` validates JWT tokens from the WebSocket query string before entering `ChatBot(AsyncWebsocketConsumer)`.
- **Conversational Flow & Commands**:
  - Walks authenticated users through fitness goal, dietary restrictions, and activity-level prompts while persisting user inputs in `ChatMessage`.
  - Queries the user's `UserProfile` nutrition targets and prompts **Gemini 2.5 Flash** (`google-genai`) to generate tailored breakfast, lunch, dinner, and snack plans.
  - Supports interactive **`regenerate`** (creates an alternative macro-matched plan without repeating dishes) and **`confirm`** (prompts Gemini to emit structured JSON and persists the plan to `DailyMeal`).

### 3. Meal & Ingredient Tracking (`diet`)
- Tracks `FoodItem`, `DailyMeal` (`manual` vs. `ai` sources), and `MealIngredient` records with automatic macro rollups (`DailyMeal.update_totals()`).
- JWT-protected CRUD endpoints for bulk/single food items, manual meals, AI-saved meals, and per-ingredient edits/deletions scoped to the requesting user.

### 4. Containerized Production Stack & CI/CD
- **Docker Compose (`backend/docker-compose.yml`)** orchestrates `web` (`gunicorn backend.asgi:application -k uvicorn.workers.UvicornWorker`), `celery`, `redis:7-alpine`, and `nginx:stable-alpine`.
- **GitHub Actions (`.github/workflows/cd.yaml`)** automates SSH deployment to the VM on pushes to `main`.

---

## Project Structure

```text
AI-Personal-Trainer-main/
├── .github/workflows/
│   └── cd.yaml                   # Automated SSH deployment workflow to VM
├── backend/
│   ├── accounts/                 # CustomUser, UserProfile (BMR/macro math), JWT & Celery email tasks
│   ├── backend/
│   │   ├── asgi.py               # ProtocolTypeRouter (HTTP + JWT-authenticated WebSocket)
│   │   ├── celery.py             # Celery app configuration
│   │   ├── jwt_middleware.py     # Query-string JWT auth middleware for Channels
│   │   ├── settings.py           # Django, DRF, SimpleJWT, Allauth, Postgres, Redis, Gemini settings
│   │   └── urls.py               # Root URL routing
│   ├── chat/
│   │   ├── consumers.py          # AsyncWebsocketConsumer with Gemini 2.5 Flash integration
│   │   ├── models.py             # ChatMessage persistence
│   │   └── routing.py            # WebSocket route (ws/chat/$)
│   ├── diet/                     # FoodItem, DailyMeal, MealIngredient models, serializers & views
│   ├── Dockerfile                # Python 3.11-slim image running Gunicorn + UvicornWorker
│   ├── docker-compose.yml        # web, celery, redis, and nginx services
│   ├── nginx.conf                # Reverse proxy & static file serving
│   ├── manage.py
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── api/                  # Axios instance and endpoint constants
    │   ├── components/           # AuthModal, ChatBox, MealCard, MessageBubble, Navbar, GoogleAuth
    │   ├── context/              # AuthContext
    │   ├── hooks/                # useAuth, useWebSocket
    │   └── pages/                # Home, Onboarding, Dashboard, MealPlan, Chat
    ├── package.json              # React 19, Vite 7, Tailwind CSS v4, React Router v7
    └── vite.config.js
```

---

## API & WebSocket Endpoints

### REST Endpoints
- **Auth & Profile (`/accounts/`, `/accounts-oauth/`):**
  - `POST /accounts/api/register/` — User registration (triggers async verification email)
  - `POST /accounts/token/` — Obtain JWT access & refresh pair
  - `POST /accounts/token/refresh/` — Refresh JWT access token
  - `GET / PUT / PATCH /accounts/api/profile/` — Retrieve or update user physical/dietary profile
  - `/accounts-oauth/` — Google OAuth routes via `django-allauth`
- **Diet & Meals (`/diet/` — JWT required):**
  - `GET / POST /diet/food-items/` — List or create food items (single or bulk)
  - `POST /diet/meals/create/` — Log a manual `DailyMeal`
  - `GET /diet/meals/<id>/` — Retrieve a user-owned meal
  - `POST /diet/meals/create/ai/` — Save an AI-generated meal
  - `DELETE /diet/meal/delete/<meal_id>/` — Delete a user-owned meal
  - `GET / PUT / PATCH / DELETE /diet/meal-ingredient/<id>/` — Manage individual meal ingredients

### WebSocket Endpoint
- `ws://<host>/ws/chat/?token=<jwt_access_token>` — Real-time Gemini coaching, `regenerate`, and `confirm` actions.

---

## Local Setup & Running

### Backend (Docker Compose — Recommended)
1. Navigate to `backend/` and create a `.env` file with your database, email, Google OAuth, and Gemini settings:
   ```env
   DB_NAME=FitnessChatbot
   DB_USER=postgres
   DB_PASSWORD=your_db_password
   DB_HOST=your_postgres_host
   DATABASE_PORT=5432
   GEMINI_API_KEY=your_gemini_api_key
   SOCIAL_AUTH_GOOGLE_CLIENT_ID=your_google_client_id
   SOCIAL_AUTH_GOOGLE_SECRET=your_google_client_secret
   EMAIL_HOST_USER=your_smtp_email
   EMAIL_HOST_PASSWORD=your_smtp_app_password
   ```
2. Build and start the stack:
   ```bash
   cd backend
   docker-compose up --build -d
   ```
3. Run migrations inside the `web` container:
   ```bash
   docker-compose exec web python manage.py migrate
   ```

### Backend (Manual Local Dev)
```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
gunicorn backend.asgi:application -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
# In a separate terminal (with Redis running):
celery -A backend worker --loglevel=info
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```
