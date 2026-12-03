<p align="center">
  <img src="assets/banner.svg" alt="Diagravix AI Banner" width="100%" />
</p>

<h1 align="center">Diagravix AI</h1>

<p align="center">
  <strong>AI-powered natural-language-to-diagram platform with an interactive React Flow canvas, Zod-validated generation schemas, Firebase sharing, and six-format export.</strong>
</p>

<p align="center">
  <a href="https://diagravix-ai.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-diagravix--ai.vercel.app-6366F1?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a>
  <img src="https://img.shields.io/badge/Next.js-16-0F172A?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/React_Flow-v12-0F172A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Flow" />
  <img src="https://img.shields.io/badge/Groq_%2B_Gemini-AI_Fallback-0F172A?style=flat-square" alt="Groq and Gemini" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-0F172A?style=flat-square&logo=fastapi&logoColor=009688" alt="FastAPI" />
</p>

---

## Live Demo

- **Web Application:** [https://diagravix-ai.vercel.app/](https://diagravix-ai.vercel.app/)
- **Repository:** [https://github.com/Tusharjadhav2316-dev/diagravix-ai](https://github.com/Tusharjadhav2316-dev/diagravix-ai)

---

## Product Preview & Screenshots

<p align="center">
  <img src="public/og-image.png" alt="Diagravix AI Product Preview" width="760" />
</p>

Additional live editor captures are queued in [`assets/screenshots/`](assets/screenshots/README.md):

| View | Planned File | Route | Status |
| :--- | :--- | :--- | :--- |
| **Interactive Canvas Editor** | `assets/screenshots/editor.png` | `/editor` | Pending capture |
| **Multi-Format Export Menu** | `assets/screenshots/export-menu.png` | `/editor` | Pending capture |

---

## Introduction

Diagravix AI turns plain-English system or process descriptions into structured, editable diagrams. Rather than outputting static images, it validates AI-generated graphs against strict Zod schemas, auto-positions nodes, lets users refine diagrams interactively, and exports clean code or vector/print formats.

---

## Key Features

- **Natural-Language Generation (Groq Primary + Gemini Fallback):** Generates structured nodes, edges, and relationship labels via `lib/ai-engine.ts`, validating responses with `AIDiagramResponseSchema` (Zod).
- **Interactive React Flow Editor (`@xyflow/react`):** Drag-and-drop node editing, connection handles, minimap, zoom controls, properties panel, command palette, and auto-layout (`components/editor-canvas.tsx`, alongside legacy Konva canvas `components/diagram-canvas.tsx`).
- **Multiple Diagram Types:** Supports Flowchart, UML Class, Entity-Relationship (ER), Sequence, Mind Map, Architecture, and Generic diagrams (`features/diagram/diagram-types.ts`).
- **Six Export Formats (`lib/export/`):** Export diagrams directly to **PNG**, **SVG**, **PDF** (`jspdf`, `html-to-image`), **Mermaid**, **PlantUML**, and **JSON**.
- **Firebase Auth & Public Sharing:** Authenticated users save and manage diagrams in Firestore (`services/diagram-service.ts`) and publish read-only links at `/share/[id]`.

---

## AI Generation Architecture

```mermaid
flowchart LR
    Prompt["User Prompt + Diagram Type"] --> Rate["POST /api/diagram/generate<br/>IP Rate Limiter (10 req/min)"]
    Rate --> ZodReq["Zod Input Validation"]
    ZodReq --> Engine["lib/ai-engine.ts"]
    Engine -->|1. Primary| Groq["Groq Chat Completions"]
    Groq -->|On Error / Missing Key| Gemini["Gemini 2.5 Flash REST Fallback"]
    Groq --> Schema["Zod AIDiagramResponseSchema + Auto-Layout"]
    Gemini --> Schema
    Schema --> Canvas["React Flow Canvas (Zustand Store)"]
    Canvas --> Export["PNG / SVG / PDF / Mermaid / PlantUML / JSON"]
    Canvas --> FS["Firebase Auth & Firestore (/share/[id])"]
```

An optional companion FastAPI service (`backend/main.py`, configured in `vercel.json`) exposes `/api/generate-diagram`, `/api/enhance-diagram`, and `/health` using Groq (`llama-3.3-70b-versatile`).

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 16.0.0 (App Router), React 19.2.0, TypeScript, Tailwind CSS v4, Radix UI |
| **Diagram Canvas & State** | React Flow (`@xyflow/react`), Konva, Zustand, Zod |
| **AI Providers** | Groq API (primary), Google Gemini 2.5 Flash REST API (fallback) |
| **Exports** | `html-to-image` (PNG), custom SVG/Mermaid/PlantUML/JSON serializers, `jspdf` (PDF) |
| **Auth & Storage** | Firebase Authentication & Cloud Firestore (`firebase`, `firebase-admin`) |
| **Optional Python Service** | FastAPI, Uvicorn, Pydantic v2, Groq Python SDK (`backend/`) |

---

## Supported Diagram Types & Export Formats

- **Diagram Types:** Flowchart · UML Class · Entity-Relationship · Sequence · Mind Map · Architecture · Generic
- **Export Formats:** `PNG` · `SVG` · `PDF` · `Mermaid` · `PlantUML` · `JSON`

---

## Local Installation & Setup

### Prerequisites

- **Node.js** 18+ (20+ recommended) and `npm`
- **Python** 3.10+ (only needed if running the optional `backend/` FastAPI service)

### 1. Frontend Setup (Next.js)

```bash
git clone https://github.com/Tusharjadhav2316-dev/diagravix-ai.git
cd diagravix-ai
npm ci
# Create .env.local using the variables below
npm run dev
```

Open `http://localhost:3000/editor`.

### 2. Optional Backend Setup (FastAPI)

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Or run both simultaneously via the root script:

```bash
npm run dev:all
```

---

## Environment Variables

Configure `.env.local` in the project root (never commit real keys):

| Variable | Purpose | Placeholder |
| :--- | :--- | :--- |
| `GROQ_API_KEY` | Primary AI generation key (Next.js & FastAPI) | `your_groq_api_key` |
| `GEMINI_API_KEY` | Fallback AI generation key (`gemini-2.5-flash`) | `your_gemini_api_key` |
| `NEXT_PUBLIC_FIREBASE_API_KEY` | Firebase web client config | `your_firebase_api_key` |
| `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN` | Firebase Auth domain | `your-project.firebaseapp.com` |
| `NEXT_PUBLIC_FIREBASE_PROJECT_ID` | Firebase project ID | `your-project-id` |
| `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` | Firebase storage bucket | `your-project.appspot.com` |
| `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID` | Firebase sender ID | `your_sender_id` |
| `NEXT_PUBLIC_FIREBASE_APP_ID` | Firebase web app ID | `your_app_id` |
| `FIREBASE_SERVICE_ACCOUNT_B64` | Optional base64 Firebase Admin credentials | `your_base64_service_account` |
| `NEXT_PUBLIC_API_URL` / `NEXT_PUBLIC_BACKEND_URL` | Optional FastAPI backend URL | `http://localhost:8000` |

---

## Testing & Verification

No automated unit test suite is currently configured (only `scratch/test-generation.ts`). Code quality checks available in `package.json`:

```bash
npm run typecheck   # tsc --noEmit
npm run lint        # eslint .
npm run format      # prettier --check .
npm run build       # next build
```

---

## Future Improvements

- Add unit tests for `lib/export/*` (Mermaid, PlantUML, JSON) and `AIDiagramResponseSchema` normalization.
- Consolidate editor rendering by removing the superseded Konva canvas component (`components/diagram-canvas.tsx`) or documenting its exact role.
- Standardize on a single Node lockfile (`package-lock.json`) and add GitHub Actions CI for `typecheck`, `lint`, and `build`.
