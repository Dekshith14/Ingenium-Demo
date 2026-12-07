<div align="center">

# ingenium.

**Beyond Interviews. Discover Potential.**

*AI-Powered Interview Intelligence Platform*

[![Frontend: React + Vite](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-252429?style=flat-square)](https://react.dev/)
[![Backend: FastAPI](https://img.shields.io/badge/Backend-FastAPI-252429?style=flat-square)](https://fastapi.tiangolo.com/)
[![Database: Supabase PostgreSQL](https://img.shields.io/badge/Database-Supabase%20PostgreSQL-252429?style=flat-square)](https://supabase.com/)
[![Storage: Supabase Storage](https://img.shields.io/badge/Storage-Supabase%20Storage-252429?style=flat-square)](https://supabase.com/storage)

[Live Demo](#live-demo) · [Core Capabilities](#core-capabilities) · [Architecture](#system-architecture) · [Engineering Highlights](#engineering-highlights)

> **Repository Notice:** The production source code for **Ingenium** is maintained in a private repository. This showcase repository presents the platform architecture, capabilities, and technical design. Source walkthroughs are available on request.

</div>

---

## Overview

**Ingenium** is an enterprise-ready AI interview and hiring intelligence platform designed to automate technical screening, live coding assessments, behavioural evaluations, and candidate integrity verification.

Built for engineering teams and talent leaders, Ingenium replaces ad-hoc screening calls with structured, adaptive AI interviews and calibrated hiring dossiers backed by verbatim transcripts, benchmarked code execution, and proctoring audit trails.

---

## Brand & Design System

Ingenium features a dual-theme design system engineered for long-form recruiter and candidate workflows:

| Theme | Surface | Primary Accent | Character |
|---|---|---|---|
| **Dark Theme** | Matte Charcoal (`#252429`) | Official Lime (`#E3F49A`) | High-contrast instrument console |
| **Light Theme** | Warm Paper (`#F8F7F3`) | Monochromatic Charcoal (`#252429`) | Editorial, distraction-free workspace |

---

## Core Capabilities

### 1. Adaptive AI Technical & Behavioural Interviews
- Context-calibrated conversational interviewing grounded in the uploaded Job Description (PDF/DOCX/text).
- Dynamic difficulty calibration (`easy`, `medium`, `hard`) with a **strict 1-follow-up policy** per topic to prevent conversational loops.
- Dual-mode candidate response: **Live Voice (STT + Edge Neural TTS)** with seamless fallback to **typed responses**.

### 2. Multi-Language Live Coding Sandbox
- Integrated Monaco Editor supporting **Python, JavaScript, TypeScript, Java, and C++**.
- Automated public and hidden benchmark test suites with execution timeout guards and per-submission scoring (`coding_results`).

### 3. Real-Time Anti-Cheat & Proctoring
- Pre-interview device & environment verification (camera, microphone, network, fullscreen).
- On-device **MediaPipe** vision tracking for face presence, absence detection, and multiple-face alerts.
- Tab-switch, window-blur, and fullscreen-exit interception with server-verified warning counters, strike limits, and hash-chained event auditing (`proctoring_sessions`, `proctoring_events`).
- Persistent candidate session `.webm` video recording and recruiter playback.

### 4. Weighted Evaluation & Executive Hiring Dossiers
- Multi-dimensional scoring across **Technical Knowledge (35%)**, **Coding Ability (25%)**, **Problem Solving (15%)**, **Communication (10%)**, **Behavioral Traits (10%)**, and **Confidence (5%)**.
- Per-question AI rubric grading with ideal-answer comparison and verbatim answer citations.
- One-click **Print / PDF Executive Dossier** summarizing verdict, competency breakdown, coding complexity, and proctoring integrity.

### 5. Recruiter Operations & ATS Integration
- End-to-end interview creation wizard (hybrid JD + coding, JD-only, or coding-only).
- Configurable time-slot scheduling windows, duration limits, and shareable token-gated candidate links (`/take-interview?token=...`).
- Outbound ATS webhooks with signed dossier links and candidate stage updates.

---

## System Architecture

```mermaid
flowchart LR
  subgraph Client["Frontend (Vercel — React + Vite + TypeScript)"]
    UI["Recruiter Console & Candidate Room"]
    MP["MediaPipe Vision & Monaco IDE"]
  end

  subgraph API["Backend (Render — FastAPI + SQLAlchemy Async)"]
    Auth["JWT Auth & Invite-Token Guard"]
    Engine["Adaptive Interview & Scoring Engine"]
    Storage["StorageProvider Abstraction"]
    TTS["Edge Neural TTS"]
  end

  subgraph Infra["Data & External Services"]
    DB["Supabase PostgreSQL (Transaction Pooler :6543)"]
    Bucket["Supabase Storage (Private Bucket)"]
    LLM["Groq Cloud LLM"]
    Piston["Piston Code Execution Sandbox"]
  end

  Client -->|"HTTPS + Bearer JWT / x-invite-token"| API
  Auth --> DB
  Engine --> LLM
  Engine --> Piston
  Engine --> DB
  Storage -->|"Server-side apikey (sb_secret)"| Bucket
```

---

## Engineering Highlights

- **Infrastructure-Independent Provider Layer**:
  - **Database**: SQLAlchemy Async + `asyncpg` switches seamlessly between local PostgreSQL and Supabase PostgreSQL Transaction Pooler (`port 6543`, `statement_cache_size=0`, SSL enforced) via `DATABASE_URL`.
  - **Storage**: `StorageProvider` abstraction (`LocalStorageProvider` and `SupabaseStorageProvider`) switches via `STORAGE_PROVIDER`, supporting both legacy JWTs and modern `sb_secret_` API keys server-side.
- **Zero-Exposure Media Authorization**:
  - `GET /rest/v1/proctoring/video/{interview_id}` enforces recruiter ownership (`interview.user_id == current_user.id`) or matching `x-invite-token` before touching storage.
  - Frontend video playback fetches protected streams via `Authorization` headers into memory-managed `blob:` URLs—never exposing tokens in URLs or browser history.
- **Production Security Hardening**:
  - Startup guardrails reject insecure default `JWT_SECRET` values in production.
  - Validation error handlers redact raw request bodies to prevent credential leakage.
  - Strict CORS origin allowlist + regex scoping for production and preview deployments.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, Framer Motion, Monaco Editor, MediaPipe Tasks Vision, Recharts |
| **Backend** | Python, FastAPI, SQLAlchemy (Async), `asyncpg`, Pydantic, PyJWT, `bcrypt`, `httpx`, `edge-tts`, PyMuPDF, `python-docx` |
| **Database & Storage** | Supabase PostgreSQL (13 relational tables + triggers/constraints), Supabase Private Storage |
| **AI & Execution** | Groq LLM API, Piston Sandboxed Code Runner |
| **Deployment** | Vercel (Frontend), Render (Backend) |

---

## Live Demo

- **Production App:** `https://<your-vercel-domain>` *(replace with your live URL)*
- **Screenshots / Walkthrough:** *(Add your Light Mode, Dark Mode, Live Interview, and Executive Dossier screenshots here)*

---

<div align="center">

**Ingenium** — *Beyond Interviews. Discover Potential.*

</div>
