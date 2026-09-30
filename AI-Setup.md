# AI Setup

The app works without AI. With a provider configured, these features light up:

| Feature | API route | What it does |
|---|---|---|
| **AI Maths Guru (tutor)** | `POST /api/tutor` | Explains the current concept in English, Telugu and Hindi (with transliteration), adapted to the child's class, plus a question to try and short read-aloud texts |
| **Extend a concept** | `POST /api/extend-concept` | A themed learning packet ("Magic Castle", "Cricket"…) with 10 new examples and 10 practice problems for the child's level |
| **Quiz hints** | `POST /api/quiz-hint` | A nudge for the current quiz question without giving the answer away |
| **Scribble analysis** | `POST /api/analyze-scribble` | Looks at what the child wrote or drew on the scratchpad and replies with a friendly mini-lesson in all three languages (needs a model that accepts images) |
| **Daily teaser** | `POST /api/daily-teaser` | A daily maths puzzle |
| **Story simplifier** | `POST /api/story-simplifier` | Turns a concept or word problem into a story in the chosen genre, with simple picture-like metaphors |
| **Concept illustration** | `POST /api/generate-image` | The AI writes an illustration prompt for the concept; the picture itself is rendered by the free Pollinations image service (`image.pollinations.ai`), so the prompt text leaves your server |
| **Deep dive** | `POST /api/deep-dive` | A longer, deeper explanation of a topic |

## Providers

| Provider | Key variable | Example models offered |
|---|---|---|
| **Google Gemini** (default) | `GEMINI_API_KEY` | Gemini Flash / Flash Lite / Pro |
| OpenRouter | `OPENROUTER_API_KEY` | Auto router, Claude, Llama, DeepSeek R1, Gemini, Mistral |
| Sarvam AI (Indic) | `SARVAM_API_KEY` | Sarvam models |
| OpenAI | `OPENAI_API_KEY` | GPT-4o, GPT-4o mini, o3-mini |
| Anthropic | `ANTHROPIC_API_KEY` | Claude Sonnet / Haiku |
| Groq | `GROQ_API_KEY` | Llama 3.3 70B, Mixtral, Gemma 2 |
| DeepSeek | `DEEPSEEK_API_KEY` | deepseek-chat, deepseek-reasoner |
| Mistral | `MISTRAL_API_KEY` | Mistral Small / Large |
| Ollama (local) | `OLLAMA_BASE_URL` | Any local model |

The model lists are defaults — pick any model the provider supports.

## Choosing a provider in the app

Open the **AI provider** settings (the provider badge), choose a provider and model, and press **Test** — the server calls
`POST /api/test-provider` and shows whether it connected. `GET /api/providers` tells the app which providers already have
a key on the server.

## Where keys live

- **Server keys (recommended)** — set them in `.env` (or AI Studio secrets). They stay on the server.
- **Personal key in the browser** — the settings dialog can also take a key. It is saved in that browser's local
  storage and sent to your server with each AI request, which then uses it instead of the server key. Use this only on
  your own device, and prefer server keys for any shared or public deployment.

AI answers are requested as JSON and parsed defensively; if a response can't be read, the feature reports an error and
the rest of the app carries on.
