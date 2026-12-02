<div align="center">
  <img src="client/public/CodeCollabLogo.jpeg" alt="CodeCollab Logo" width="96" height="96" />
  <h1>CodeCollab</h1>
  <p>
    <strong>A full-stack real-time collaborative technical interview and coding assessment platform.</strong>
  </p>
  <p>
    Live Monaco code synchronization · Peer-to-peer WebRTC video & audio · Judge0 multi-language execution · Session replay · Structured candidate evaluations
  </p>

  <p>
    <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19" />
    <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" alt="Vite 8" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
    <img src="https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white" alt="Express 5" />
    <img src="https://img.shields.io/badge/MongoDB-Mongoose_9-47A248?logo=mongodb&logoColor=white" alt="MongoDB" />
    <img src="https://img.shields.io/badge/Socket.IO-4-010101?logo=socketdotio&logoColor=white" alt="Socket.IO 4" />
  </p>
</div>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Architecture & Project Structure](#architecture--project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running Locally](#running-locally)
- [API Overview](#api-overview)
- [Testing](#testing)
- [Deployment](#deployment)
- [License](#license)

---

## Overview

**CodeCollab** brings together everything needed to run structured technical interviews and coding practice in one workspace. Candidates and interviewers collaborate inside a shared Monaco editor with live cursor presence and peer-to-peer WebRTC video/audio, execute solutions against visible and hidden test cases via Judge0, record the entire session for timeline replay, and complete structured hiring scorecards.

---

## Key Features

### Real-Time Collaborative Interview Room
- **Shared Monaco Editor**: Instant code, language, and cursor position synchronization across participants over authenticated Socket.IO rooms (`editor:change`, `editor:cursor`, `editor:language`).
- **WebRTC Video & Audio**: Built-in peer-to-peer audio/video calling with camera/mic state signaling (`webrtcSocket.js`) and saved local media preferences.
- **Room Lifecycle & Presence**: Join interviews securely with generated `CC-XXXXXXXX` room codes, live participant presence indicators, and interview timer/status controls (`scheduled`, `waiting`, `active`, `completed`, `cancelled`).

### Multi-Language Code Execution & Evaluation
- **Supported Languages**: JavaScript, Python, C++, and Java powered by **Judge0**.
- **Dual Execution Modes**: Supports both structured function-signature harnesses (`function` mode across primitives, arrays, and matrices) and standard input/output (`stdin` mode).
- **Run vs. Submit**: Test code against sample examples or run full submissions against visible and hidden test cases with per-case status, runtime, and memory metrics.

### Session Recording & Timeline Replay
- **Event Capture**: Automatically records editor code changes, language switches, and periodic snapshots into `ReplaySession` / `ReplayEvent` records.
- **Interactive Playback**: Scrub through the interview timeline at variable playback speeds (`InterviewReplay`), inspect individual events, and review submissions made during the session.

### Structured Evaluations & Role-Based Workflows
- **Role-Based Access Control (RBAC)**:
  - **Candidate**: Browse the problem library, run/submit solutions, join interviews by room code, view personal scorecards, and review submission history.
  - **Interviewer**: Create and schedule interviews, manage live rooms, submit structured rubrics (`technicalSkills`, `problemSolving`, `communication`, `codeQuality`, `codingScore`, `overallScore`, strengths, areas for improvement, and hiring recommendations: `strong_hire`, `hire`, `hold`, `no_hire`), and track evaluations.
  - **Admin**: Access platform-wide statistics, manage users and interviews, and create/edit problems along with visible and hidden test cases.
- **Real-Time Notifications**: Persistent notifications delivered instantaneously over Socket.IO (`notification:new`) for interview invites, room joins, and updates.
- **Auth & Account Security**: JWT authentication, bcrypt password hashing, Cloudinary avatar uploads, rate-limited auth/execution endpoints, and password reset emails via Resend.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 8, React Router DOM 7, Tailwind CSS v4, Monaco Editor (`@monaco-editor/react`), Socket.IO Client, Axios, Lucide React, React Hot Toast |
| **Backend** | Node.js, Express 5, Socket.IO 4, Mongoose 9 (MongoDB), Zod 4, JSON Web Tokens, bcryptjs |
| **Integrations** | Judge0 (sandboxed code execution), WebRTC (peer-to-peer media), Cloudinary (avatar storage), Resend (transactional password reset email) |
| **Security & Middleware** | Helmet, CORS allowlist, Express Rate Limit, Multer, Morgan |
| **Testing** | Jest 30, Supertest, `mongodb-memory-server`, Vitest 5, React Testing Library, Playwright |

---

## Architecture & Project Structure

```text
CodeCollab/
├── client/                         # React + Vite frontend
│   ├── public/                     # Static assets & SPA redirect rules (_redirects)
│   ├── src/
│   │   ├── components/             # UI modules (admin, auth, editor, interview-room, replay, etc.)
│   │   ├── context/                # AuthContext & LoadingContext
│   │   ├── hooks/                  # useAuth, useInterviewSocket, useWebRTC, useCodeExecution
│   │   ├── pages/                  # Route pages (auth, dashboard, interviews, problems, replay, submissions, admin)
│   │   └── services/               # Axios API & Socket.IO service wrappers
│   ├── .env.example                # Frontend environment variable template
│   ├── vercel.json                 # Vercel SPA rewrite configuration
│   └── package.json
│
└── server/                         # Express + Socket.IO backend
    ├── src/
    │   ├── config/                 # MongoDB connection & Cloudinary setup
    │   ├── controllers/            # Request handlers for all domain modules
    │   ├── middleware/             # Auth, RBAC, Zod validation, rate limiting, Multer upload, error handling
    │   ├── models/                 # Mongoose schemas (User, Problem, TestCase, InterviewSession, Submission, Execution, ReplaySession, ReplayEvent, InterviewEvaluation, Notification)
    │   ├── routes/                 # Express route definitions mounted under /api/*
    │   ├── schemas/                # Zod validation schemas
    │   ├── services/               # Judge0 client, execution harness, submission, replay, evaluation, notification services
    │   ├── socket/                 # Socket.IO room handler, WebRTC signaling, notification sockets
    │   ├── utils/                  # JWT helpers, Resend email sender, output comparator, input validation
    │   ├── app.js                  # Express app configuration & middleware
    │   └── server.js               # HTTP server & Socket.IO bootstrap
    ├── jest.config.js
    └── package.json
```

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- **MongoDB** instance (local or MongoDB Atlas)
- **Judge0** API instance (self-hosted or hosted Judge0 endpoint)
- **Cloudinary** account *(optional, for user avatar uploads)*
- **Resend** API key *(optional, for forgot/reset password emails)*

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/gurnoor926/code_collab.git
   cd code_collab
   ```

2. **Install server dependencies**

   ```bash
   cd server
   npm install
   ```

3. **Install client dependencies**

   ```bash
   cd ../client
   npm install
   ```

### Environment Variables

#### Server (`server/.env`)

Create a `.env` file inside `server/` with the following variables:

```env
PORT=3000
NODE_ENV=development

# Database
MONGO_URI=mongodb://localhost:27017/codecollab

# Authentication
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRES_IN=7d

# Frontend origin(s) for CORS & Socket.IO (comma-separated)
CLIENT_URL=http://localhost:5173

# Judge0 Code Execution Engine
JUDGE0_API_URL=http://localhost:2358

# Cloudinary (Avatar Uploads)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Resend (Password Reset Emails)
RESEND_API_KEY=your_resend_api_key
SMTP_FROM=CodeCollab <onboarding@resend.dev>
```

#### Client (`client/.env`)

Copy `client/.env.example` to `client/.env`:

```bash
cp client/.env.example client/.env
```

```env
VITE_API_URL=http://localhost:3000/api
VITE_SOCKET_URL=http://localhost:3000
```

### Running Locally

Start the backend and frontend in separate terminals:

**Terminal 1 — Backend (`server/`)**
```bash
cd server
npm run dev
```
> Runs with `nodemon` on `http://localhost:3000` (or `PORT`).

**Terminal 2 — Frontend (`client/`)**
```bash
cd client
npm run dev
```
> Runs Vite dev server on `http://localhost:5173`.

---

## API Overview

All backend routes are mounted under `/api` in `server/src/app.js`:

| Base Path | Purpose | Access |
| :--- | :--- | :--- |
| `/api/health` | Service health check | Public |
| `/api/auth` | Register (with avatar upload), login, current user (`/me`), password reset | Public / Authenticated |
| `/api/problems` | Browse problems (public) & create/update/delete problems (admin) | Public / Admin |
| `/api/test-cases` | Manage visible and hidden test cases for problems | Admin |
| `/api/interviews` | Create, list, join by room code, start, complete, and cancel sessions | Authenticated / Role-based |
| `/api/execution` | Ad-hoc code execution via Judge0 (`/run`, `/result/:token`) | Authenticated (rate-limited) |
| `/api/submissions` | Run against examples, submit against test cases, and fetch history | Authenticated |
| `/api/replays` | Start recording, log code/language changes & snapshots, paginate events | Authenticated |
| `/api/evaluations` | View evaluation dashboard, fetch scorecard, submit evaluation | Authenticated |
| `/api/notifications` | Fetch notifications, unread counts, mark read, delete | Authenticated |
| `/api/admin` | Platform analytics, users, interviews, and submissions overview | Admin |

---

## Testing

The project includes test tooling configured for backend unit/integration tests, frontend component tests, and end-to-end tests:

### Backend (`server/`)
```bash
cd server
npm test              # Run Jest suite (--runInBand)
npm run test:watch    # Run Jest in watch mode
npm run test:coverage # Generate coverage report
```

### Frontend (`client/`)
```bash
cd client
npm run test          # Vitest in watch mode
npm run test:run      # Run Vitest once
npm run test:coverage # Vitest coverage report
npm run test:e2e      # Playwright end-to-end tests
npm run lint          # ESLint check
```

> **Note**: Local test directories (`server/tests/`, `client/tests/`, `client/src/test/`) are excluded in `.gitignore`.

---

## Deployment

- **Frontend**: Ready for static SPA hosting on **Vercel** (`client/vercel.json`) or **Netlify** (`client/public/_redirects`). Build with `npm run build` inside `client/` and set `VITE_API_URL` and `VITE_SOCKET_URL` to your deployed backend URL.
- **Backend**: Deploy `server/` to any Node.js host supporting WebSockets (Render, Railway, Fly.io, AWS, etc.). Set `NODE_ENV=production` (which enables `trust proxy`), configure `CLIENT_URL` with your production frontend origin(s), and connect a managed MongoDB & Judge0 instance.

---

## License

This project is licensed under the **ISC License** — see [`server/package.json`](server/package.json) for details.
