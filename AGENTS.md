# AGENTS.md

Christmas Critter Casting Call: an Express + TypeScript demo where a pet photo and personality quiz become a nativity-role casting and a generated costume image. The casting call is a LaunchDarkly AI Config (key `christmas-critters`) with an attached judge; LaunchDarkly observability and session replay record every decision. Everything lives in two files: `server.ts` (backend, three model calls) and `public/index.html` (the whole UI, inline JS and CSS).

## Setup and commands

- Node 18+. `npm install`, then `cp .env.template .env`. `LAUNCHDARKLY_SDK_KEY` and `LAUNCHDARKLY_CLIENT_ID` are required; `OPENAI_API_KEY` enables vision parsing and image generation; `LAUNCHDARKLY_AI_CONFIG_KEY` defaults to `christmas-critters`.
- `npm start` runs `ts-node server.ts` on port 3000; `npm run dev` adds nodemon reload.
- There is no test suite and no lint config. Verification is `npx tsc --noEmit` (must pass; `strict` is on) plus a manual run: `GET /api/health`, `GET /api/test-ld` to confirm the AI Config is served, then a full `/api/cast` through the UI. A cast takes 15–40 s.
- `package-lock.json` and compiled `*.js` are gitignored on purpose; commit only the `.ts` sources.

## The three-call architecture

Only the middle call is under LaunchDarkly control. Keep that boundary when changing prompts or models.

1. **Vision parser** (`server.ts`, static OpenAI call): describes the uploaded photo. Hardcoded for consistency.
2. **Casting and prompt builder** (LaunchDarkly AI Config `christmas-critters`, variation `festive`): decides the role and writes the image prompt. Prompt, model, and judge live in the LaunchDarkly dashboard; the code only supplies the variables `petName`, `petType`, `breed`, `personality`, `appearance`, `distinctiveFeatures`, `expression`, `fullDescription`. Adding a variable means adding it in both the code and the config's prompt.
3. **Image generation** (static OpenAI images call): renders the costume from the prompt.

The line-number ranges in the README's "Code locations" section drift; search `server.ts` for the call rather than trusting them, and update the README when you move code.

## LaunchDarkly gotchas

- The config must be enabled with a default or targeting rule serving `festive`. When it is not served, `server.ts` catches the error and falls back to a hardcoded direct-OpenAI prompt, so the app keeps working while LaunchDarkly sees nothing. `GET /api/test-ld` is how you tell the two apart.
- Newer OpenAI models take `max_completion_tokens`, not `max_tokens`, in the config's model parameters.
- The evaluation context is a single fixed user (`christmas-critter-director`), so per-user targeting will look broken until the context is made per-request.

## Docs in the repo

`DAY_8_OBSERVABLE_LLMS.md` and `SUGGESTED_REWRITE_DAY_8_OBSERVABLE_LLMS.md` are blog drafts, kept for reference. Other drafts (`BLOG_POST.md`, `COMPLETION_VS_AGENT_MODE.md`, `DAY_9_*`) are gitignored; new drafts follow that pattern.
