# Multi-tool AI Platform — starter

A modular Node/Express backend and small demo interface for an AI application. Modules: general chat, optional web research, bounded tool calling (calculator, word-count, planning and user-approved memory actions), memory persistence to a local JSON file, PDF/text file extraction, voice transcription and speech generation, and specialized modes (tutor, planner, writer, analyst, research, creative and agent).

## Setup
1. Install Node.js 20+.
2. Extract this folder and run `npm install`.
3. Copy `.env.example` to `.env` and set `OPENAI_API_KEY` (API usage may cost money).
4. Run `npm start`.
5. Open `http://localhost:3000`.

## Endpoints
- `GET /health`
- `POST /api/chat` — `{messages:[{role,content}],sessionId?,research?,mode?}`
- `POST /api/assistant/:mode` — modes: tutor, planner, writer, analyst, research, creative, agent
- `POST /api/memory` — add/read/clear memory `{sessionId,action,text?}`
- `POST /api/files` — multipart form with `files` (PDF, TXT, Markdown, CSV, JSON); extracts text. Send extracted text with your subsequent chat.
- `POST /api/voice/transcribe` — multipart `audio` file (model API dependency)
- `POST /api/voice/speak` — `{text,voice?}` returns MP3

## Current boundaries
This is a prototype foundation, not a fully deployed product. Research uses the model's built-in web search tool when enabled and the selected model/API account supports it. The agent mode is a bounded tool-call loop, not an unrestricted autonomous agent. The included tools are local and low-risk; no external purchases, messaging, posting, financial transactions or other consequential actions are implemented. Image URL input in the current demo UI is not a full upload-to-vision workflow. Voice dictation in the demo UI uses browser speech recognition where available; server voice endpoints use model APIs.

Memory persists locally in `data/memory.json` but is keyed by caller-provided session IDs. This is **not authentication**. Do not deploy publicly without user authentication, server-side authorization, rate limits, CSRF protections where applicable, upload scanning, encryption and retention/deletion controls. Protect the data directory and never commit `.env` or user data.

For real users, particularly minors, implement consent, age-appropriate protections, clear data practices and parent/guardian involvement where applicable. Do not store sensitive information unnecessarily.
