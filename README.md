<div align="center">

<h1>ManahArogya</h1>

<p>
  <strong>🏆 2nd Runner-Up — WCE Hackathon 2026 (VISION 2026)</strong> &nbsp;·&nbsp; <em>WCE ACM Student Chapter</em>
</p>

<h3>AI-Powered Mental Wellness &amp; Therapy Support Platform</h3>

<p>
  Clinical self-assessments, facial emotion analysis, real-time voice therapy, AI coaching, and therapist care in one platform.<br />
  <sub>Team <b>Apex</b> &nbsp;·&nbsp; Walchand College of Engineering, Sangli &nbsp;·&nbsp; 20–21 March 2026</sub>
</p>

<br />

<p>
  <img src="docs/images/prize-distribution.jpg" alt="Prize Distribution Ceremony at VISION 2026 — Walchand College of Engineering, Sangli" width="52%" />&nbsp;&nbsp;<img src="docs/images/trophy-certificate.jpg" alt="2nd Runner-Up Trophy and Certificates — WCE Hackathon 2026" width="39%" />
  <br />
  <sub><b>VISION 2026 Prize Distribution Ceremony</b> &nbsp;·&nbsp; <b>2nd Runner-Up Trophy &amp; Certificates</b></sub>
</p>

<p>
  <sub><b>FastAPI</b> &nbsp;·&nbsp; <b>Next.js 16</b> &nbsp;·&nbsp; <b>Python 3.10+</b> &nbsp;·&nbsp; <b>SQLModel</b> &nbsp;·&nbsp; <b>LangGraph</b> &nbsp;·&nbsp; <b>Cerebras</b> &nbsp;·&nbsp; <b>DeepFace</b> &nbsp;·&nbsp; <b>LiveKit + Sarvam AI</b> &nbsp;·&nbsp; <b>Firebase</b></sub>
</p>

<p>
  <a href="#problem-statement">Problem Statement</a> &nbsp;·&nbsp;
  <a href="#key-features">Features</a> &nbsp;·&nbsp;
  <a href="#how-it-works">How It Works</a> &nbsp;·&nbsp;
  <a href="#high-level-architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#tech-stack">Tech Stack</a> &nbsp;·&nbsp;
  <a href="#developer-guide">Developer Guide</a> &nbsp;·&nbsp;
  <a href="#team">Team</a>
</p>

</div>

---

## Problem Statement

**Accessible, Continuous &amp; Emotion-Aware Mental Health Support**

Many students and individuals struggle to access timely mental health care and end up navigating stress, anxiety, or burnout alone:

- **Hesitation &amp; delayed screening:** Stigma and long wait times stop people from taking early screenings or talking to a professional.
- **No between-session support:** Standard therapy offers little daily continuity for mood check-ins, habits, or late-night voice support.
- **Fragmented workflows:** Assessments, community support, appointment booking, therapist notes, and safety alerts live in separate tools.

**Solution:** **ManahArogya** brings structured screenings, emotion-aware AI voice and chat companions, guided habit tracking, moderated peer support, and dedicated Therapist &amp; Admin portals into a single unified platform.

---

## Key Features

- **Clinical Assessments &amp; Insights** — Guided self-assessments (including PHQ-9 &amp; GAD-7 sessions) with automated scoring, session history, risk alerts, and daily AI insights.
- **Facial Emotion Analysis** — Real-time facial expression detection using DeepFace and OpenCV to complement mood logging and stream live emotion context into voice sessions.
- **AI Voice Therapy Companion** — Hands-free, emotion-aware voice conversations powered by LiveKit WebRTC rooms, Silero VAD, and Sarvam AI (STT, LLM, TTS).
- **Streaming AI Chatbot** — Multi-turn mental wellness assistant with saved conversation history, streaming replies, and safe fallbacks (LangGraph + Cerebras).
- **Habit Tracker, Exercises &amp; AI Coach** — Onboarding flow, daily completions, streaks, weekly/category analytics, calendar view, guided wellness exercises, and an AI habit coach.
- **Appointments &amp; Therapist Portal** — Counselor discovery, open slot booking, rescheduling with Google Calendar integration, prep checklists, plus a dedicated Therapist panel for patients, clinical notes, AI insights, and direct messaging.
- **Moderated Community, Resources &amp; Events** — Peer support posts, voting, comments, groups, mentors, AI-recommended resource library, and wellness events with reservation and waitlists.
- **Admin &amp; Safety Console** — User role management, ban controls, AI-assisted post moderation queue, therapist onboarding, events/resources CRUD, and high-risk alert resolution.

---

## How It Works

1. **Sign in &amp; assess:** Users sign in with Firebase Google Auth *(or quick local email sign-in)* and complete an initial mental wellness assessment (`PHQ-9` / `GAD-7`).
2. **Track mood &amp; habits:** Daily mood logs, personalized habit onboarding, guided exercises, and progress charts build an ongoing wellness profile.
3. **Talk or chat with AI:** Users interact with the streaming AI chatbot or start a LiveKit voice room where DeepFace shares live facial emotion context with the Sarvam AI voice worker.
4. **Connect with care:** Users browse curated resources, join peer groups/events, or book counselor appointments while therapists review insights and admins resolve safety alerts.

---

## High-Level Architecture

```mermaid
---
config:
  flowchart:
    diagramPadding: 56
---
flowchart LR
    subgraph Client["Web App (Next.js 16)"]
        UI["User, Therapist & Admin Portals"]
    end

    subgraph Backend["Backend (FastAPI)"]
        API["REST API (/api/v1)"]
        AGENTS["LangGraph AI Agents"]
        VISION["Emotion Service (DeepFace + OpenCV)"]
        DB[("SQLite / PostgreSQL")]
    end

    subgraph Worker["Voice Service"]
        VA["LiveKit Worker (Silero VAD + Sarvam AI)"]
    end

    subgraph External["External Services"]
        FB["Firebase Auth"]
        LLM["Cerebras LLM API"]
        LK["LiveKit Audio Rooms"]
        GCAL["Google Calendar API"]
    end

    UI <-->|"HTTPS JSON / SSE"| API
    UI <-->|"Auth tokens"| FB
    UI <-->|"WebRTC audio + emotion context"| LK
    API <--> DB
    API --> AGENTS
    API --> VISION
    AGENTS --> LLM
    API -->|"Room tokens"| LK
    API -->|"Booking sync"| GCAL
    LK <--> VA
```

---

## Tech Stack

| Area | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 16, React 19, Tailwind CSS v4, Radix UI, shadcn, Motion, Three.js, LiveKit Client, Axios |
| **Backend** | Python 3.10+, FastAPI, SQLModel, Pydantic v2, Uvicorn, Loguru |
| **Database** | SQLite (default `backend.db`), PostgreSQL (via `DATABASE_URL` / `psycopg`) |
| **AI &amp; Vision** | LangChain, LangGraph, Cerebras (`qwen-3-235b-a22b-instruct-2507`), DeepFace, OpenCV |
| **Voice** | LiveKit Agents, Sarvam AI (STT, `sarvam-105b-conversations`, TTS), Silero VAD |
| **Auth &amp; Integrations** | Firebase Authentication, Google Calendar API |
| **Deployment** | Render (`render.yaml`), Ubuntu EC2 (`systemd` + Nginx + cron, see `backend/README.md`) |

---

## Developer Guide

<details>
<summary><b>Run Locally (Quick Start)</b></summary>

Works locally out of the box without PostgreSQL using built-in SQLite (`backend/backend.db`). Resources and events are auto-seeded on startup.

**1. Backend API**

```bash
cd backend
python -m venv venv
# Windows: venv\Scripts\Activate.ps1 | Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

*(You can also install Python dependencies from the repo root using `pip install -r requirements.txt`.)*  
Runs at `http://127.0.0.1:8000` (Swagger docs at `/docs`).

**2. Frontend Web App**

```bash
cd frontend
npm install
npm run dev
```

Runs at `http://localhost:3000`. To point to a custom backend URL, create `frontend/.env.local` with `NEXT_PUBLIC_API_BASE_URL=http://127.0.0.1:8000/api/v1`.

**3. Voice Therapy Worker *(Optional)***

```bash
cd backend
python -m app.agents.voice_agent start
```

**4. Production Deployment**

For Ubuntu EC2 (`systemd`, Nginx, HTTPS, cron) setup steps, see [backend/README.md](backend/README.md). For Render blueprints, see [render.yaml](render.yaml).

</details>

<details>
<summary><b>Project Structure</b></summary>

```text
ManahArogya/
├── backend/
│   ├── app/
│   │   ├── agents/          # LangGraph agents & LiveKit voice worker
│   │   ├── core/            # Settings & logging
│   │   ├── database/        # SQLModel engine & models
│   │   ├── repositories/    # Data-access layer
│   │   ├── routers/         # FastAPI route modules (/api/v1)
│   │   ├── schemas/         # Pydantic request/response schemas
│   │   ├── services/        # Business logic, DeepFace, Google Calendar
│   │   └── main.py          # FastAPI entrypoint
│   ├── deploy/ec2/          # Bootstrap script, systemd units, Nginx & cron
│   ├── requirements.txt     # Python dependencies
│   └── README.md            # Backend & EC2 deployment guide
├── frontend/
│   ├── public/              # Static assets
│   ├── src/                 # Next.js App Router pages, components & lib
│   └── package.json         # Node dependencies
├── docs/images/             # Hackathon & project showcase photos
├── render.yaml              # Render web, worker & cron blueprint
└── requirements.txt         # Root entrypoint (-r backend/requirements.txt)
```

</details>

<details>
<summary><b>Environment Variables</b></summary>

Create `backend/.env` with the variables below (local SQLite `backend.db` is used automatically when `DATABASE_URL` is omitted):

| Variable | Used For |
| :--- | :--- |
| `DATABASE_URL` | External PostgreSQL URI *(falls back to local SQLite `SQLITE_FILE=backend.db`)* |
| `CEREBRAS_API_KEY` | AI chatbot, assessment analysis, habit coach, and resource recommendations |
| `CEREBRAS_MODEL` | LLM model override *(default `qwen-3-235b-a22b-instruct-2507`)* |
| `FIREBASE_PROJECT_ID`, `FIREBASE_PRIVATE_KEY`, `FIREBASE_CLIENT_EMAIL` | Firebase authentication verification |
| `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET` | Real-time LiveKit voice therapy rooms *(TTL via `LIVEKIT_TOKEN_TTL_MINUTES`, default `60`)* |
| `SARVAM_API_KEY` | Voice speech-to-text, conversational LLM, and text-to-speech |
| `GOOGLE_CALENDAR_CREDENTIALS` | Google Calendar service credentials JSON for appointment sync |
| `CRON_SECRET` | Header secret (`X-CRON-KEY`) for `/internal/cron/heartbeat` |
| `DEEPFACE_HOME` | Optional custom cache directory for DeepFace emotion models |
| `CORS_ORIGINS` | Allowed frontend origins *(JSON list, default `["*"]`)* |

Frontend (`frontend/.env.local`):

| Variable | Used For |
| :--- | :--- |
| `NEXT_PUBLIC_API_BASE_URL` | Backend API base URL (e.g. `http://127.0.0.1:8000/api/v1`) |

</details>

<details>
<summary><b>API Endpoints</b></summary>

All application routes are mounted under `/api/v1` (except service health endpoints).

| Area | Example Endpoints | Purpose |
| :--- | :--- | :--- |
| **System** | `GET /`, `GET /health`, `POST /internal/cron/heartbeat` | Service status, health checks &amp; scheduler heartbeat |
| **Auth &amp; Profile** | `POST /auth/login`, `GET /auth/me`, `GET` / `PATCH /profile/me` | Firebase/local login and user profile management |
| **Dashboard &amp; Insights** | `GET /dashboard`, `GET /insights/daily` | Aggregated wellness summary and daily AI insights |
| **Assessments** | `GET /assessments/catalog`, `POST /assessments/sessions`, `POST /assessments/submit`, `GET /assessments/history` | PHQ-9 / GAD-7 sessions, scoring, and history |
| **Mood &amp; Emotion** | `POST /mood/log`, `GET /mood/history`, `POST /emotion/analyze` | Mood check-ins and DeepFace facial emotion analysis |
| **AI Chat** | `GET` / `POST /chatbot/conversations`, `POST /chatbot/conversations/{id}/messages/stream` | Persistent AI conversations with streaming replies |
| **Voice** | `GET` / `POST /voice/token` | Issue LiveKit room token for voice therapy sessions |
| **Habits** | `GET` / `POST /habits/`, `POST /habits/{id}/complete`, `POST /habits/coach`, `POST /habits/onboarding/submit` | Habit CRUD, streaks, analytics, onboarding &amp; AI coach |
| **Appointments** | `GET /appointments/counselors`, `GET /appointments/open-slots`, `POST /appointments/book`, `POST /appointments/{id}/reschedule` | Counselor booking, rescheduling &amp; prep checklist |
| **Community** | `GET` / `POST /community/posts`, `POST /community/posts/{id}/vote`, `POST /community/posts/{id}/comments`, `GET /community/groups`, `GET /community/mentors` | Peer support discussions, groups &amp; mentors |
| **Resources &amp; Events** | `GET /resources/library`, `GET /resources/recommendations`, `GET /events`, `POST /events/{id}/reserve` | Curated library, AI recommendations &amp; event registration |
| **Therapist Portal** | `GET /therapist/stats`, `GET /therapist/appointments`, `PATCH /therapist/appointments/{id}/status`, `GET /therapist/patients/{id}/insights`, `GET` / `POST /therapist/chat/{id}` | Clinical dashboard, session notes, insights &amp; chat |
| **Admin Console** | `GET /admin/users`, `PATCH /admin/posts/{id}/approve`, `GET` / `POST /admin/therapists`, `GET /admin/alerts`, `PATCH /admin/alerts/{id}/resolve` | Moderation, role management, therapists &amp; alert resolution |

</details>

---

## Team

<div align="center">

**Team Apex** — 2nd Runner-Up, *WCE Hackathon 2026 (`VISION 2026`)*  
<sub>Organized by <b>WCE ACM Student Chapter</b></sub>

<br />

<img src="docs/images/hackathon-photobooth.jpg" alt="WCE Hackathon 2026 Photo Booth — Team Apex 2nd Runner-Up" width="38%" />
<br />
<sub>Walchand College of Engineering, Sangli &nbsp;·&nbsp; 20–21 March 2026</sub>

</div>
