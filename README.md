# Sahayak AI

**Your Memory. Your Routine. Your People.**

An AI-assisted cognitive engagement, daily routine support, and family/caregiver coordination web platform built for elderly users.

🌐 **Live Demo:** [sahayakx-ai.netlify.app](https://sahayakx-ai.netlify.app/)

---

## Overview

**Sahayak AI** is a full-stack web application designed to support elderly individuals experiencing memory-related difficulties while keeping family members, caregivers, and healthcare providers connected through role-based dashboards.

> **Note:** Sahayak AI is an assistive engagement and routine-support application. It does **not** diagnose, treat, or provide medical cures for dementia or any medical condition.

---

## Problem Statement

Elderly individuals dealing with memory challenges often struggle to remember daily routines (such as hydration, medication reminders, and appointments) and can feel isolated from family. Meanwhile, family members and caregivers often lack a simple, unified way to coordinate reminders, share personal memories, and stay notified when help is needed.

---

## Features

### Elderly Portal
- **My Day / Care Timeline:** Daily routine tracking for hydration, medication, and scheduled activities.
- **Cognitive Games:** Custom-built accessible games (such as memory matching, pattern games, and story/photo activities) in `/play`.
- **AI Voice & Chat Assistant:** Natural language navigation and conversational assistance powered by Google Gemini (`@google/generative-ai`), Web Speech API, and browser speech synthesis.
- **Multilingual Support:** Interface and voice/text workflows designed to support English and Indian languages.
- **Family Connection & SOS Help:** Messaging, WebRTC video calls (`simple-peer`), shared family photo memories, and help/SOS alert triggers.

### Family, Caregiver & Healthcare Portals
- **Role-Based Access Control (RBAC):** Dedicated routes and views for `elderly`, `family`, `caregiver`, `healthcare`, and `admin` roles (`/family`, `/caregiver`, `/healthcare`, `/admin`).
- **Real-Time Notifications:** Live alerts and updates powered by Socket.io and Web Push.
- **Care Notes & Adherence Tracking:** Shared notes, appointment management, and game/routine engagement trends.

---

## Technology Stack

- **Frontend:** Next.js, React, TypeScript, CSS Modules, Framer Motion, TanStack React Query, Recharts, Lucide Icons, PWA support (`@ducanh2912/next-pwa`)
- **Backend:** Node.js, Express, TypeScript (`tsx`), Socket.io
- **Architecture:** Monolithic Express runtime (`sahayak-backend/server.ts`) mounting modular services (`auth-service`, `healthcare-service`, `game-service`, `ai-service`, `notification-service`), with workspace/Docker Compose support
- **Database & Cache:** Prisma ORM (`@prisma/client`), PostgreSQL (Docker/production) / SQLite (local development), Redis (`ioredis`)
- **AI & Realtime:** Google Gemini API (`@google/generative-ai`), Web Speech API, `google-tts-api` / `node-edge-tts`, `simple-peer` (WebRTC)
- **Deployment & CI:** Netlify (frontend), Docker Compose, GitHub Actions CI (`tsc --noEmit`, ESLint, `next build`, `prisma generate`)

---

## Architecture

```text
Next.js Frontend (Port 3000)
   │  REST API + JWT Auth + WebRTC Signaling
   ▼
Express Backend / Monolith Server (Port 8000)
   ├── Auth Service (JWT, bcryptjs, RBAC)
   ├── Healthcare Service (Routines, Care Notes, Reminders, Redis)
   ├── Game Service (Cognitive Games & Session History)
   ├── AI Service (Google Gemini + Voice/TTS Helpers)
   └── Notification Service (Socket.io Real-Time Alerts)
   │
   ▼
Prisma ORM ──► PostgreSQL / SQLite
```

---

## Project Structure

```text
Sahayak-AI/
├── .env.example                 # Template for environment variables
├── .github/workflows/ci.yml     # GitHub Actions CI pipeline
├── docs/                        # API, architecture, setup, roles, testing docs
├── sahayak-backend/
│   ├── server.ts                # Monolith server mounting all 5 services
│   ├── docker-compose.yml       # Multi-service Docker Compose setup
│   ├── api-gateway/             # Express HTTP proxy gateway
│   ├── packages/database/       # Shared Prisma schema & client
│   └── services/                # auth, healthcare, game, ai, notification services
└── sahayak-frontend/
    └── src/app/                 # Role portals (my-day, play, family, caregiver, healthcare, etc.)
```

---

## Prerequisites

- **Node.js** v20+ and **npm**
- **Git**
- **Google Gemini API key** (for AI assistant features, available from Google AI Studio)
- *(Optional)* **Docker Desktop** & **PostgreSQL / Redis** if running containerized services

---

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/PrakharAgarwal-gif/Sahayak-AI.git
   cd Sahayak-AI
   ```

2. **Install backend and frontend dependencies:**
   ```bash
   cd sahayak-backend
   npm install

   cd ../sahayak-frontend
   npm install
   ```

---

## Configuration

Copy `.env.example` to `.env` inside `sahayak-backend/` and `.env.local` inside `sahayak-frontend/`. Use safe local or placeholder values — never commit real keys:

```env
# Database (SQLite for quick local run, or PostgreSQL connection string)
DATABASE_URL="file:./dev.db"

# Authentication
JWT_SECRET="replace-with-a-long-random-secret"

# Frontend URLs
NEXT_PUBLIC_APP_NAME="Sahayak AI"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
NEXT_PUBLIC_API_URL="http://localhost:8000"
NEXT_PUBLIC_SOCKET_URL="http://localhost:8005"

# Google Gemini API (replace with your own key locally)
GEMINI_API_KEY="your-google-gemini-api-key"
AI_API_KEY="your-google-gemini-api-key"
```

---

## Running the Project

### On Windows (PowerShell)

**Terminal 1 — Backend:**
```powershell
cd sahayak-backend
npx prisma generate --schema=packages/database/prisma/schema.prisma
npm run dev
```

**Terminal 2 — Frontend:**
```powershell
cd sahayak-frontend
npm run dev
```

Open **`http://localhost:3000`** in your browser.  
*(Demo accounts are configured on the login screen for testing different roles during demonstrations.)*

---

## API Information

Core backend endpoints are documented in [docs/api.md](docs/api.md) and served under `http://localhost:8000/api`:
- `POST /auth/login` — Authenticate and issue a JWT token
- `GET /users/me` — Fetch the authenticated user's profile and preferences
- `GET /patients` & `GET /patients/:id` — Authorized patient summaries for family/caregiver/healthcare roles
- `GET /notifications` & `POST /notifications/hydration` — Routine alerts and hydration logging

---

## My Contribution

- **Technical Integration:** Connected frontend Next.js modules with backend Express services and real-time Socket.io notifications.
- **API & Database Coordination:** Worked on backend service endpoints, Prisma database schema alignment, and migration toward PostgreSQL + monolithic server deployment.
- **Module Wiring:** Helped bridge AI voice/routine workflows, role-based portals, and frontend state management.

---

## Screenshots

*Live preview is available at [sahayakx-ai.netlify.app](https://sahayakx-ai.netlify.app/).*  
*(Screenshots of the Elderly, Family, Caregiver, and Healthcare dashboards can be added under `docs/screenshots/`.)*

---

## Testing

Automated CI checks run on push and pull requests via `.github/workflows/ci.yml`:
- `npx prisma generate` (backend Prisma client generation)
- `npx tsc --noEmit` (frontend TypeScript type checking)
- `npm run lint` (frontend ESLint checks)
- `npm run build` (production Next.js build verification)

Additional manual/integration testing guidance is documented in [docs/testing.md](docs/testing.md).

---

## Future Improvements

- Add Playwright/Jest end-to-end automated tests for critical user flows
- Expand dedicated PostgreSQL migration scripts and production health checks
- Add UI screenshots directly to the repository README
- Consolidate duplicate repository copies and remove unused placeholder files

---

## Author

**Prakhar Agarwal**  
B.Tech Computer Science Engineering (DevOps Specialisation) — Bennett University

---

## Connect

- **GitHub:** [github.com/PrakharAgarwal-gif](https://github.com/PrakharAgarwal-gif)
- **LinkedIn:** [linkedin.com/in/prakhar-agarwal-86b130203](https://www.linkedin.com/in/prakhar-agarwal-86b130203/)
