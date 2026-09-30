# Getting Started

## Requirements

- Node.js 18+ (or Bun — a `bun.lock` is included)
- A **Gemini API key** for the AI features (optional: everything else works without AI)

## Run locally

```bash
git clone https://github.com/baluavalamca/BalVikasMath.git
cd BalVikasMath
npm install
cp .env.example .env        # then edit .env
npm run dev                 # http://localhost:3000
```

`npm run dev` starts one Express server (`server.ts`) that serves the API **and** the React app through Vite's
middleware, so there's a single port: **3000**.

## Configure `.env`

| Variable | Needed for |
|---|---|
| `GEMINI_API_KEY` | The default AI provider (Gemini). In Google AI Studio this is injected from the Secrets panel |
| `OPENROUTER_API_KEY`, `SARVAM_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GROQ_API_KEY`, `DEEPSEEK_API_KEY`, `MISTRAL_API_KEY` | Optional alternative providers |
| `OLLAMA_BASE_URL` | Local models through Ollama (default `http://localhost:11434`) |
| `APP_URL` | The public URL when hosted |

Only set the providers you use. Never commit `.env` (it's in `.gitignore`); `.env.example` has placeholders only.

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | Development server with hot reload (`tsx server.ts`) |
| `npm run build` | Builds the React app to `dist/` and bundles the server to `dist/server.cjs` |
| `npm start` | Production: serves `dist/` and the API from `dist/server.cjs` |
| `npm run lint` | Type-checks the project (`tsc --noEmit`) |

## First steps in the app

1. Pick a **class** (PP1 → Class 12) and a **topic** from the roadmap, or search with the topic search overlay.
2. Choose how to learn it — lesson, textbook, story, chalkboard, poster or flashcards ([[Features]]).
3. Switch to **Practice & Play** for games and playgrounds, then **Quiz & Assessment**.
4. Mark favourites; completed topics are remembered in the browser.
