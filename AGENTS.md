# AGENTS.md

Christmas Critter Casting Call: an Express + TypeScript demo where a pet photo and personality quiz become a role casting and a generated costume image. The casting call is controlled by a LaunchDarkly AI config (key `christmas-critters`) through `@launchdarkly/ai-server` `1.x` and `@launchdarkly/ai-openai-messages` `1.x` with an attached online judge; LaunchDarkly observability and session replay record every decision. Everything lives in `server.ts` (backend, three model calls) and `public/index.html` (the whole UI, inline JS and CSS).

## Setup and commands

- Node 20.6+ (`engines.node >=20.6.0`). `npm install`, then `cp .env.template .env`. `LD_SDK_KEY` (or legacy `LAUNCHDARKLY_SDK_KEY`), `LAUNCHDARKLY_CLIENT_ID`, and `OPENAI_API_KEY` are required; `LAUNCHDARKLY_AI_CONFIG_KEY` defaults to `christmas-critters`.
- OpenTelemetry trace peers (`@opentelemetry/sdk-trace-node`, `@opentelemetry/exporter-trace-otlp-http`, etc.) are declared in `package.json` (or you can install `@launchdarkly/ai-otel` instead); if any OpenTelemetry peer is missing, `@launchdarkly/ai-server` logs a warning and disables AI span export. Do not attach `@launchdarkly/observability-node`'s `new Observability()` plugin to the same `init()` call, as its global `TracerProvider` collides with `@launchdarkly/ai-server`'s `ConversationIdSpanProcessor`.
- `npm start` runs `ts-node server.ts` on port 3000; `npm run dev` adds nodemon reload.
- `package-lock.json` and compiled `*.js` are gitignored on purpose; commit only `.ts`, `.json`, and markdown sources.

## Verification

There is no unit test suite and no lint config. End-to-end verification:

1. `npx tsc --noEmit` passes (`strict` is enabled).
2. `npm start` starts cleanly and `GET /api/health` returns `200`.
3. `GET /api/test-ld` returns `chatAvailable: true` with `variationKey: "festive"` when the config is enabled in LaunchDarkly.
4. A `POST /api/cast` through the UI completes and returns the role, explanation, costume image, and judge score (`judgeScore`).

## Names are contracts

Tutorial readers configure these in LaunchDarkly, so the same strings appear in the docs tutorial, `README.md`, and `server.ts`. Renaming one means renaming all three.

- AI config key: `christmas-critters`
- Variation key: `festive`
- Context: `{ kind: "user", key: "christmas-critter-director", name: "Holiday User" }`
- Template variables: `petName`, `petType`, `breed`, `personality`, `appearance`, `distinctiveFeatures`, `expression`, `fullDescription`

## The three-call architecture

Only the middle call is under LaunchDarkly control. Keep that boundary when changing prompts or models.

1. **Vision parser** (`server.ts`, static OpenAI call): describes the uploaded photo. Hardcoded for consistency.
2. **Casting and prompt builder** (`@launchdarkly/ai-server` `config({ key, handler: createOpenAIMessagesHandler() }).invoke(...)`): decides the role, writes the image prompt, and runs attached online judges. Content capture on spans is enabled by default in `1.x`; opt out via `configure({ options: { captureContent: false } })`.
3. **Image generation** (`server.ts`, static OpenAI images call): renders the costume from the prompt.

## LaunchDarkly gotchas

- `@launchdarkly/ai-server` `1.x` does not auto-load `.env`; `server.ts` calls `dotenv.config()` explicitly at startup.
- When `christmas-critters` is disabled or LaunchDarkly is unreachable, `server.ts` catches the error and falls back to a direct OpenAI call so the app stays up while `GET /api/test-ld` reports `chatAvailable: false`.
- `@launchdarkly/ai-openai-messages` uses the OpenAI Responses API (`max_output_tokens`) and automatically maps `max_tokens`, `max_completion_tokens`, or `max_output_tokens` from the AI config's model parameters.

## Docs in the repo

`DAY_8_OBSERVABLE_LLMS.md` and `SUGGESTED_REWRITE_DAY_8_OBSERVABLE_LLMS.md` are historical drafts kept for reference. The canonical published tutorial lives at `https://launchdarkly.com/docs/tutorials/observability-multimodal-agents`.
