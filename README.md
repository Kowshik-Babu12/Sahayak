# Sahayak — multilingual student support portal (hackathon demo, Track 04)

Sravani types in Telugu *"ఈ సెమిస్టర్ ఫీజు కట్టలేకపోతున్నాను"*. Sahayak asks two simple questions, finds the support she
qualifies for (and kindly explains one she doesn't), helps her apply with documents, and she watches the scholarship
office approve it, in Telugu, on her phone.

**The AI talks, rules decide, humans approve.** All names, colleges, schemes and documents are fictional demo data.

## Setup (under 10 steps)

1. `npm install`
2. Copy `.env.example` to `.env` and set `DATABASE_URL` (any PostgreSQL 14+).
   No Postgres? Run `npm run db:start` in a separate terminal. It starts a local embedded PostgreSQL on port 5432
   that matches the default `DATABASE_URL`.
3. `npx prisma migrate deploy`
4. `npm run seed` (≈2 s: users, schemes, PDFs, pre-computed embeddings, demo queue)
5. `npm run dev`
6. Open **http://localhost:3000/demo**, click **Reset demo**, then use **Next demo step**.

Logins: student roll `GVC26BCOM014`, OTP `123456` (shown on screen in demo mode). Staff use password `demo1234` with
`prasad@gvc.demo` (Scholarship), `lakshmi@gvc.demo` (Accounts), `venkat@gvc.demo` (Hostel), `meera@gvc.demo`
(Counsellor on duty), `suresh@gvc.demo` (Head counsellor) and `admin@gvc.demo` (Admin).

Tests: `npm run test` runs Vitest (rule engine, safety, consent, reply guard). `npm run e2e` runs Playwright on the full
journey, the safety route and the role checks. Run `npx playwright install chromium` once first. Set
`E2E_BASE_URL=http://localhost:3100` to test a server that is already running.

For a live demo, prefer `npm run build && npm start`: it's faster and has no dev-compile pauses.

## Demo mode and resilience

`DEMO_MODE=true` (the default) uses a mock LLM and a local hashing embedder, so the demo works with **no internet and
no API key**. The scripted agent still calls the real tools: the rule engine, database writes, SSE and the audit log.
Only the wording is scripted. With `DEMO_MODE=false` and `LLM_PROVIDER=openai|anthropic` + `LLM_API_KEY`, a real model
drives the same tools. If it fails or takes longer than 8 s, the scripted driver takes over and the fallback is logged.

## How it is built

| Area | Where |
|---|---|
| Rule engine (pure, unit-tested, no LLM) | `lib/rules/engine.ts` |
| Facts + confirmation of profile data | `lib/rules/facts.ts`, `lib/eligibility.ts` |
| Chat agent, tools, system prompt | `lib/agent/` (`orchestrator.ts`, `tools.ts`, `system-prompt.ts`) |
| Reply guard (amounts/dates must be in tool output) | `lib/agent/guard.ts` |
| LLM client (mock / OpenAI-compatible / Anthropic) | `lib/llm/index.ts` |
| Hybrid retrieval (tsvector + vectors, RRF) | `lib/kb/` |
| Safety: 6-language phrase lists + classifier | `lib/safety/` (`signals/*.json` are editable in Admin) |
| Consent, privacy, retention | `lib/consent.ts`, `lib/privacy.ts`, `lib/retention.ts` |
| AI update agent (proposes) / publisher (only approved) | `lib/updates/agent.ts` / `lib/updates/publisher.ts` |
| Demo reset, scripted steps | `lib/demo.ts`, `app/demo/` |

Routes: `/student/*` (mobile-first PWA), `/staff`, `/counsellor`, `/admin/*`, `/demo`.

## Notes and deliberate choices

- **Sensitive fields are encrypted.** Category, family income and disability details are stored together in one
  AES-256-GCM encrypted column (`student_profiles.sensitive_enc`). Counselling notes and resolution notes are encrypted
  too. Every read goes through `lib/sensitive.ts` and is audited.
- **pgvector is optional.** If the extension is installed, the migration adds `embedding_vec vector(256)` and
  retrieval uses it. Otherwise retrieval uses full-text search plus in-app cosine similarity over `float8[]`. The
  admin overview shows which mode is active.
- **Confirm before relying on profile data.** In chat, the bot confirms the year of study and family income before
  using them ("I can see you are in 1st year B.Com. Is that right?"). It never asks for anything a rule doesn't need.
  It never asks for sensitive facts without `SENSITIVE_DATA` consent.
- **Translation is honest offline.** Staff notes use a reviewed phrase book (the quick notes). Free text without a
  real LLM is shown as "no offline translation" rather than invented.
- **Side-by-side demo in one browser.** In demo mode only, `/demo` sets one signed cookie per role ("lanes"), so the
  phone and the office dashboard can show different users in the same browser.
- **No real messages are sent.** SMS and WhatsApp are mock rows in the `notifications` table.
- **Check the helpline numbers before any live demo.** The seed has Tele-MANAS 14416 and Emergency 112. Edit them in
  Admin → Helplines.
- **Daily jobs:** run `npm run retention` for chat retention (default 180 days). The update agent runs from Admin →
  AI update agent. URL sources are only fetched when `DEMO_MODE=false`.
