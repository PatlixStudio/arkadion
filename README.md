# Arkadion

Speak and chat with 21 mythological, historical, and cosmic entities — each with its own unique voice, personality, and visual identity.

## Repositories

| Repo | Tech |
| --- | --- |
| `arkadion-backend` | NestJS + TypeORM + PostgreSQL (submodule) |
| `arkadion-frontend` | Angular + Angular Material M3 + SCSS (submodule) |

## Architecture

- **Frontend** (`arkadion-frontend`): Angular app with Material M3 light/dark theming, an entity dashboard, a Three.js 3D avatar placeholder with voice-driven talk animation, and voice/text chat via `MediaRecorder` + Socket.IO.
- **Backend** (`arkadion-backend`): NestJS API exposing entities, conversations, an LLM chain (Groq → OpenRouter → Ollama), and an audio proxy to Speaches (STT + TTS).
- **Infra** (`docker-compose.yml`): `postgres:16` for persistence and `ghcr.io/speaches-ai/speaches:latest-cpu` serving OpenAI-compatible `/v1/audio/transcriptions` (faster-whisper STT) and `/v1/audio/speech` (Kokoro TTS).

## Entities

21 entities across 5 categories — Mesopotamia (Enki, Enlil, Anu, Ninhursag), Ancient Egypt (Thoth, Ra, Osiris, Isis), Ancient Texts (Enoch, Noah, Hermes Trismegistus), Modern UFO Lore (Grey, Nordic, Mantis Being, Pleiadian, Reptilian, Arcturian), and History (Leonardo da Vinci, Nikola Tesla, Plato, Socrates). Each has a unique Kokoro voice, persona prompt, accent color, and emoji.

## Quick Start

```bash
cp .env.example .env   # fill in LLM keys
docker compose up -d   # postgres + speaches
cd arkadion-backend
cp .env.example .env
npm install
npm run start:dev
```

Backend: http://localhost:3000 (Socket.IO chat on `/chat`).
Speaches API: http://localhost:8969/v1.

Frontend (in `arkadion-frontend`): `npm install && npm start`.

## LLM Provider Chain

1. **Groq** (`GROQ_API_KEY`) — fast, ~1000 free requests/day
2. **OpenRouter** (`OPENROUTER_API_KEY`) — 50 free requests/day across many models
3. **Ollama** (local, `qwen2.5:7b`) — offline fallback
