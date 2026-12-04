# GSAT AI

AI-powered SAT preparation platform for Brazilian student-athletes targeting 1200+ scores for scholarships.

## Tech Stack

- **Next.js 16** (App Router) + TypeScript
- **Supabase** (PostgreSQL + Auth + RLS)
- **Tailwind CSS** + shadcn/ui
- **OpenAI API** (GPT-4o) for question generation
- **Stripe** for payments

## Getting Started

### Prerequisites

- Node.js 18+
- A [Supabase](https://supabase.com) project
- An [OpenAI](https://platform.openai.com) API key
- A [Stripe](https://stripe.com) account

### Setup

1. Install dependencies:
```bash
npm install
```

2. Copy environment variables:
```bash
cp .env.example .env.local
```

3. Fill in your keys in `.env.local`

4. Run the database migrations in your Supabase SQL editor (files in `supabase/migrations/`)

5. Start the dev server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Project Structure

```
src/
  app/           # Pages and API routes (Next.js App Router)
  components/    # React components (ui/, layout/, practice/, vocabulary/, etc.)
  lib/           # Shared utilities (supabase/, ai/, stripe/)
  types/         # TypeScript type definitions
  hooks/         # Custom React hooks
  middleware.ts  # Auth route protection
supabase/
  migrations/    # SQL migrations (run in order)
```

## Features

- **AI Question Generator** — Generates practice questions targeting student weaknesses
- **Vocabulary Builder** — Flashcards and quizzes with spaced repetition and PT translations
- **Practice Sessions** — 1000+ SAT questions by topic and difficulty
- **Progress Dashboard** — Estimated score, accuracy, streaks
- **Gamification** — Points, streaks, leaderboard
- **Stripe Payments** — Checkout → webhook → automatic account creation

## Process, What I Learned & Next Steps

### Process

GSAT AI is a Next.js 16 App Router app written in TypeScript. The public landing page and `/login` sit next to an authenticated shell (`/dashboard`, `/practice`, `/vocabulary`, `/review`, `/leaderboard`, `/profile`). `src/middleware.ts` uses `@supabase/ssr` cookies to send anonymous visitors on those routes to `/login`.

The database is six SQL files in `supabase/migrations/`, meant to be run in order: students, a Digital SAT question table (math and reading & writing topics, difficulty, and source), practice sessions and attempts, vocabulary with per-student review intervals, points and streaks, then row-level security. Route handlers under `src/app/api/` check the session and parse bodies with Zod.

Question generation calls OpenAI `gpt-4o` in JSON mode. The prompt in `src/lib/ai/prompts.ts` includes the topic, difficulty, accuracy from the `student_topic_performance` view, and stems of recent misses. Generated items are validated (four choices, A–D) and inserted with the Supabase service-role client, because authenticated users only have `SELECT` on active questions. The same request opens an `ai_generated` practice session.

Stripe is a signed webhook at `/api/webhooks/stripe`. On `checkout.session.completed`, `handleCheckoutCompleted` creates a confirmed Supabase auth user, a `students` row (`subscription_status: active`), and a `student_gamification` row. Login is email and password through `/api/auth/login`.

### What I learned

- Row-level security and the service role split the write path. Students manage their own profile, sessions, attempts, vocabulary progress, and point history. Question inserts and admin user creation go through `createServiceClient()`.
- Weak topics come from the `student_topic_performance` materialized view, which aggregates attempts by student, section, and topic. `/api/progress/weaknesses` keeps rows under 70% accuracy, and `/review` asks the generator for ten medium questions on that topic.
- Spaced repetition here is a few fields on `student_vocabulary`. A correct answer doubles `current_interval_hours` and advances mastery (`new` → `learning` → `reviewing` → `mastered`). A miss sets the interval back to one hour. Portuguese text is the `portuguese_translation` column on `vocabulary_words`.
- The dashboard “estimated score” is the formula in `/api/progress`: `400 + (correct / answered) × 1200`, capped at 1600. Points shown there come from `student_gamification`, which answer submission updates directly (`+10` per correct question).
- Parsing the model with Zod (`GenerateResponseSchema`) rejects a malformed JSON object before any row is written.

### Next steps

- `questions` and `vocabulary_words` are created empty. Topic practice responds with “No questions available for this selection” until rows are loaded, and the migrations do not include the “1000+” bank described on the landing page.
- Nothing in the repo creates a Stripe Checkout Session. `NEXT_PUBLIC_STRIPE_PRICE_ID` is only in `.env.example`, and the landing “Get Started” buttons do not start checkout. The webhook handles `checkout.session.completed` and logs every other event type.
- After payment, the temporary password is written to the server log. `src/lib/stripe/webhooks.ts` still has a TODO to email those credentials (Resend or Supabase). There is no signup page; accounts are created in that webhook.
- `PROMPTS.GENERATE_VOCABULARY_QUIZ` and the `gpt-4o-mini` / study-plan entries in `AI_MODELS` are unused. The vocabulary quiz on `/vocabulary` builds distractors in the browser from other definitions in the current set.
- The `point_action` enum and `POINTS` map include streak bonuses, daily login, and weakness improvement, but the API only inserts `question_correct`, `session_complete`, and `vocabulary_mastered`. Completing a session also calls the RPC `increment_gamification_counters`, which is not defined in the migrations.
- `recharts` is listed in `package.json` and is not imported. Profile reads name, email, target score, exam date, and subscription status, and does not edit them.

## License

[MIT](LICENSE) — Copyright (c) 2026 Teodoro Trevisan
