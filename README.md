<div align="center">

# TalentRank AI — AI Recruiter & Candidate Ranker

**An intelligent full-stack recruitment platform that analyzes job descriptions, parses multi-format resumes, evaluates candidates across a weighted 5-pillar rubric, ranks talent into prioritized tiers, and generates tailored interview kits & executive briefings.**

![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.21-000000?style=flat-square&logo=express&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-API-4285F4?style=flat-square&logo=google&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [Key Features](#key-features)
- [Tech Stack & Architecture](#tech-stack--architecture)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Scoring Rubric & Ranking Tiers](#scoring-rubric--ranking-tiers)
- [Available Scripts](#available-scripts)
- [Security & GitHub Best Practices](#security--github-best-practices)
- [License](#license)

---

## Overview

Manual resume screening is slow, inconsistent, and hard to audit across hiring teams. **TalentRank AI** streamlines the end-to-end technical and executive recruiting workflow:

1. **Paste or select a Job Description** — AI extracts must-have requirements, nice-to-haves, core tech stack, and builds a normalized 5-pillar scoring rubric.
2. **Ingest Resumes in Bulk** — Upload `.pdf`, `.docx`, `.txt`, `.md`, or `.json` resumes (or paste raw text) into the evaluation queue.
3. **Evaluate & Rank Candidates** — Each candidate is objectively scored against the rubric with verifiable evidence, must-have audits, risk flags, and personalized outreach/rejection drafts.
4. **Compare, Interview & Brief** — Inspect side-by-side competency charts, run live phone-screen interviews with AI-generated probing questions, and export executive reports in Markdown, CSV, or JSON.

---

## Screenshots

### Active Rankings & Tiered Leaderboard
![Active Rankings Leaderboard](docs/screenshots/leaderboard.png)

### Job Analysis & 5-Pillar Scoring Rubric
![Job Analysis and 5-Pillar Scoring Rubric](docs/screenshots/job-analysis.png)

### Multi-Format Resume Ingestion & Batch Queue
![Candidate Resume Ingestion and Batch Queue](docs/screenshots/resume-ingestion.png)

---

## Key Features

### 1. Job Analysis & Dynamic 5-Pillar Rubric Builder
- Paste any unstructured job description to automatically extract role metadata, seniority, required years of experience, responsibilities, must-have vs. nice-to-have requirements, and core tech stack (`POST /api/analyze-job`).
- Interactive weight sliders for the 5 evaluation dimensions that automatically normalize to `100%` (`1.0`).
- Built-in sample role presets (`src/data/sampleData.ts`) for rapid testing.

### 2. Multi-Format Resume Ingestion & Fault-Tolerant Batch Queue
- Drag-and-drop upload or manual text paste supporting **`.pdf`**, **`.docx`**, **`.txt`**, **`.md`**, and **`.json`** files (up to **8 MB** per file).
- Binary `.pdf` (`pdf-parse`) and `.docx` (`mammoth`) files are safely extracted server-side (`POST /api/parse-resume`), while plain-text formats are read directly in the browser.
- Sequential batch evaluation pipeline with live progress indicator and isolated error handling so a single failed file never discards completed evaluations.

### 3. Tiered Candidate Leaderboard
- Automatically ranks candidates into 4 hiring tiers with verdicts (`Strong Hire`, `Hire`, `Leaning Hire`, `Hold / Re-evaluate`, `Reject`).
- Real-time search, tier/verdict filtering, dimension-specific sorting, and compact table vs. detailed card view modes.

### 4. Competency Matrix & Visual Analytics
- Side-by-side comparison table highlighting the top scorer in each dimension.
- Interactive **Recharts** bar and radar charts to visualize candidate tradeoffs at a glance.

### 5. Deep Candidate Dossier Modal
- **Scorecard Tab**: 5-pillar score breakdown, rationales, evidence found, and missing/weak areas.
- **Must-Haves Tab**: Requirement-by-requirement verification (`MET`, `PARTIAL`, `NOT_MET`) backed by resume quotes.
- **Interview Tab**: Tailored probing questions with difficulty tags (`Standard`, `Challenging`, `Deep Dive`), recruiter intent, positive signals, and red flags.
- **Communications Tab**: Ready-to-send personalized Outreach Email, constructive Rejection Email, and internal Recruiter Notes with one-click copy.
- **Raw Resume Tab**: Full extracted resume text for verification.

### 6. screenshots
![alt text](<Screenshot 2026-12-05 122105.png>)
![alt text](<Screenshot 2026-12-05 122128.png>)
![alt text](<Screenshot 2026-12-05 122158.png>)
![alt text](<Screenshot 2026-12-05 122214.png>)
![alt text](<Screenshot 2026-12-05 122214-1.png>)

### 7. Live Phone Screen Interview Kit Runner
- Interactive interview runner with 1–5 star ratings per probe, positive/red-flag signal checkboxes, live average score calculation, per-question notes, overall verdict selector, and Markdown interview notes export.

### 8. Executive Briefing & Multi-Format Export
- Cross-candidate strategic synthesis (`POST /api/synthesize-ranking`) covering Top Candidate Highlights, Market Fit Assessment, Hiring Risks & Tradeoffs, and Recommended Next Steps.
- One-click **Export Report** modal supporting **Markdown (`.md`)**, **CSV (`.csv`)**, and **JSON (`.json`)**.

### 9. Preloaded Benchmark Demo
- Launches with an offline-ready benchmark dataset (5 realistic candidate profiles evaluated for a Senior Full-Stack AI Engineer role) so you can explore the full UI immediately before adding an API key.

---

## Tech Stack & Architecture

| Layer | Technology |
| --- | --- |
| **Frontend** | React 19, TypeScript 5.8, Tailwind CSS v4, Lucide Icons, Recharts, Canvas Confetti |
| **Build & Dev Server** | Vite 6 (`@vitejs/plugin-react`, `@tailwindcss/vite`), `tsx`, `esbuild` |
| **Backend** | Express 4 (`server.ts`) serving API routes + Vite middleware (dev) / static `dist/` (prod) |
| **AI Engine** | `@google/genai` SDK with structured JSON schema outputs & automatic model fallback chain |
| **Document Parsing** | `pdf-parse` (PDF extraction), `mammoth` (DOCX extraction) |

### Resilient Gemini Fallback Chain
`server.ts` wraps all Gemini API calls with transient-error retries (`429`, `500`, `502`, `503`, `504`) and automatic model fallback in the following order:

`gemini-3.8-flash` → `gemini-3.6-flash` → `gemini-3.5-flash-lite` → `gemini-2.5-flash`

You can prepend a preferred model at any time using the `GEMINI_MODEL` environment variable.

---

## Project Structure

```text
ai-recruiter-app/
├── docs/
│   └── screenshots/
│       ├── job-analysis.png            # Job Analysis & 5-Pillar Rubric UI
│       ├── leaderboard.png             # Tiered Candidate Leaderboard UI
│       └── resume-ingestion.png        # Multi-format Resume Ingestion UI
├── src/
│   ├── components/
│   │   ├── CandidateDossierModal.tsx   # 5-tab detailed candidate evaluation modal
│   │   ├── CompetencyMatrix.tsx        # Side-by-side table & Recharts visualizations
│   │   ├── ExecutiveSummaryView.tsx    # Strategic hiring committee memo & synthesis
│   │   ├── ExportModal.tsx             # Markdown, CSV, and JSON report exporter
│   │   ├── Header.tsx                  # Standalone top navigation header component
│   │   ├── InterviewKitRunner.tsx      # Live phone-screen scoring & notes runner
│   │   ├── JobProfileEditor.tsx        # JD AI analyzer, presets & weight sliders
│   │   ├── Leaderboard.tsx             # Filterable, sortable tiered candidate rankings
│   │   └── ResumeIngestion.tsx         # Multi-format file upload & batch queue
│   ├── data/
│   │   └── sampleData.ts               # Benchmark job profiles, resumes & sample report
│   ├── App.tsx                         # Main application layout, state & batch pipeline
│   ├── index.css                       # Tailwind CSS v4 entry stylesheet
│   ├── main.tsx                        # React 19 root mount
│   └── types.ts                        # Shared TypeScript interfaces & domain models
├── server.ts                           # Express backend, Gemini integration & file parsers
├── index.html                          # HTML shell & Google Fonts metadata
├── package.json                        # Scripts & dependencies
├── package-lock.json                   # Locked dependency tree
├── tsconfig.json                       # TypeScript compiler configuration
├── vite.config.ts                      # Vite + Tailwind + React configuration
├── .env.example                        # Environment variable template
├── .gitignore                          # Git ignore rules (protects secrets & build artifacts)
└── LICENSE                             # MIT License
```

---

## Prerequisites

- **Node.js** `>= 18.x` (Node 20+ recommended)
- **npm** `>= 9.x`
- A **Google Gemini API Key** from [Google AI Studio](https://aistudio.google.com/apikey) (required for live AI analysis; the built-in Benchmark Demo works without an API key)

---

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/mahtoakash304-cmd/ai-recruiter-app.git
cd ai-recruiter-app
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment Variables
Copy `.env.example` to `.env` and add your Gemini API key:

```bash
# macOS / Linux
cp .env.example .env

# Windows PowerShell
Copy-Item .env.example .env
```

Edit `.env`:
```env
GEMINI_API_KEY="your_actual_gemini_api_key"
```

### 4. Run in Development Mode
Starts the Express API server with integrated Vite HMR middleware on port `3000`:
```bash
npm run dev
```
Open **[http://localhost:3000](http://localhost:3000)** in your browser.

### 5. Build & Run in Production
```bash
npm run build
NODE_ENV=production npm start
```
On Windows PowerShell:
```powershell
npm run build
$env:NODE_ENV="production"; npm start
```

---

## Environment Variables

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `GEMINI_API_KEY` | **Yes** (for live AI) | — | Google Gemini API key used by `server.ts` for JD analysis, candidate scoring, and briefing synthesis. |
| `GEMINI_MODEL` | No | Fallback chain | Preferred Gemini model ID to try first before falling back across Flash models. |
| `PORT` | No | `3000` | Port for the Express HTTP server. |
| `NODE_ENV` | No | `development` | Set to `production` to serve prebuilt static assets from `dist/` instead of Vite dev middleware. |
| `DISABLE_HMR` | No | `false` | Set to `true` to disable Vite HMR and file watching during automated/CI runs. |

---

## API Reference

All API routes return JSON (including `400`, `404`, `413`, `422`, `429`, `500`, and `503` error responses).

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/health` | Health check returning `{ status, hasApiKey, timestamp }`. |
| `POST` | `/api/parse-resume` | Extracts plain text from base64-encoded `.pdf` or `.docx` files (max 8 MB raw file / 20 MB JSON payload). |
| `POST` | `/api/analyze-job` | Analyzes a raw `jobText` string and returns a structured `JobProfile` with normalized `scoringWeights`. |
| `POST` | `/api/evaluate-candidate` | Evaluates `resumeText` against a `jobProfile` and returns a complete `CandidateEvaluation` (scores, checks, interview kit, emails). |
| `POST` | `/api/synthesize-ranking` | Synthesizes an `ExecutiveBriefing` across the ranked `candidates` array. |
| `POST` | `/api/batch-evaluate` | Evaluates an array of `resumes` in parallel for fast lightweight summaries. |

---

## Scoring Rubric & Ranking Tiers

### Default 5-Pillar Weights
| Dimension | Default Weight | What It Evaluates |
| --- | --- | --- |
| **Technical Skills** | `35%` | Stack alignment, architecture depth, hands-on engineering proof |
| **Experience & Seniority** | `25%` | Years of relevant impact, ownership scope, progression |
| **Domain & Industry Fit** | `20%` | AI/ML, enterprise SaaS, or domain-specific production exposure |
| **Soft Skills & Leadership** | `12%` | Mentorship, cross-functional communication, technical leadership |
| **Education & Certifications** | `8%` | Degrees, relevant certifications, continuous technical rigor |

### Tier Assignment Thresholds
| Score Range | Tier | Default Verdict |
| --- | --- | --- |
| `88.0 – 100.0%` | `TIER_1_TOP_SHORTLIST` | Strong Hire |
| `75.0 – 87.9%` | `TIER_2_STRONG_CONTENDER` | Hire / Leaning Hire |
| `60.0 – 74.9%` | `TIER_3_HOLD_RESERVE` | Leaning Hire / Hold / Re-evaluate |
| `< 60.0%` | `TIER_4_DO_NOT_PROCEED` | Reject |

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts Express + Vite dev server (`tsx server.ts`) at `http://localhost:3000`. |
| `npm run build` | Builds frontend (`vite build`) and bundles backend (`esbuild server.ts`) into `dist/`. |
| `npm start` | Runs the compiled production server (`node dist/server.cjs`). |
| `npm run preview` | Previews the Vite frontend production bundle. |
| `npm run lint` | Runs TypeScript type-checking (`tsc --noEmit`). |
| `npm run typecheck` | Alias for `tsc --noEmit`. |
| `npm run clean` | Removes the `dist/` build directory cross-platform. |

---

## Security & GitHub Best Practices

- **Never commit `.env` or `.env.local`**: `.gitignore` is configured to ignore `.env`, `.env.*` (except `.env.example`), `node_modules/`, `dist/`, and OS/editor files.
- **Server-side API Key**: `GEMINI_API_KEY` is read strictly on the Express backend (`server.ts`) and is never exposed to the client bundle.
- **Upload Guardrails**: Resume uploads are capped at `8 MB` per file (`20 MB` JSON payload limit) with MIME/extension validation.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
