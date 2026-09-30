# Architecture

```mermaid
flowchart LR
  B["Browser<br/>React 19 SPA"] -- "/api/*" --> S["server.ts<br/>Express :3000"]
  S --> P["server/aiProviders.ts<br/>one call, many providers"]
  P --> G["Gemini / OpenRouter / Sarvam / OpenAI /<br/>Claude / Groq / DeepSeek / Mistral / Ollama"]
  S -- "dev: Vite middleware<br/>prod: dist/ static" --> B
```

## Server

- **`server.ts`** — one Express app on port 3000.
  - In development it mounts **Vite as middleware** (hot reload, one port).
  - In production it serves the built `dist/` folder and falls back to `index.html` for client routes.
  - JSON bodies up to 10 MB (for scratchpad images).
  - The AI routes are listed in [[AI Setup]].
- **`server/aiProviders.ts`** — `executeAICompletion({provider, model, apiKey, baseUrl, systemPrompt, userPrompt,
  isJsonMode})` hides each provider's API behind one function; `getProvidersList()` reports which providers are
  configured; `cleanJsonText()` strips code fences so model output parses as JSON.

## Front end (`src/`)

| Path | Contents |
|---|---|
| `App.tsx` | Level and topic navigation, the three mode groups (Learn & Theory, Practice & Play, Quiz & Assessment), themes, favourites, teacher mode |
| `data.ts` | The topic catalogue per level (PP1 → Class 12) |
| `data/` | Examples and practice, procedural content, fun facts, top-50 algorithms and innovations, sample concept JSON |
| `components/` | ~140 components: per-class playgrounds, visualisers, labs, calculators, quiz engine, AI tutor, dictionary, voice bar |
| `lib/aiConfig.ts` | The user's chosen AI provider and model (browser local storage) |
| `utils/` | Number-to-words, trilingual audio cache (IndexedDB), stroke helpers for tracing |

## Storage

There is no database. Progress, favourites, the theme and AI settings live in the browser (local storage), and
pronunciation audio is cached in IndexedDB. Clearing browser data resets them.

## Build output

`npm run build` → `dist/` (static front end) + `dist/server.cjs` (bundled server, external packages). Run with
`npm start` behind any Node host; set `NODE_ENV=production`.
