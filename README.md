# QA Plan Generator

AI-powered test case generation from requirements. Describe a feature, get structured test cases with coverage analysis — in seconds.

**Author:** Bhargav  
**Stack:** Next.js · SQLite (better-sqlite3) · Groq (llama-3.3-70b-versatile) · OpenAI SDK  
**Live:** [qa-assistant-eight.vercel.app](https://qa-assistant-eight.vercel.app)

---

## Table of Contents

- [Executive Summary](#1-executive-summary)
- [System Architecture](#2-system-architecture)
- [Core Workflow](#3-core-workflow)
- [API Reference](#4-api-reference)
- [Module Map](#5-module-map)
- [Tech Stack Rationale](#6-tech-stack-rationale)
- [Data Model](#7-data-model)
- [Local Setup](#8-local-setup)
- [Testing](#9-testing)
- [Deployment](#10-deployment)
- [Production Hardening](#11-production-hardening)
- [Trade-offs & Known Limits](#12-trade-offs--known-limits)
- [Project Layout](#13-project-layout)

---

## 1. Executive Summary

| What it does | A developer pastes a requirement + acceptance criteria. The system generates 8–15 structured test cases across test types (unit, API, integration, e2e, Playwright, manual), maps each to its covered criteria, and surfaces gaps, duplicates, and incomplete tests — all in one round trip. |
|---|---|
| Why it's interesting | The AI is a suggestion engine, not an oracle. Every test case can be approved, rejected, or edited before saving. Coverage is calculated deterministically — zero LLM involvement — so the metrics are reproducible and auditable. |
| What's grounded | Each test case includes `mappedCriteria` — explicit 1-based indices of the acceptance criteria it covers. The coverage report tells you exactly which criteria are uncovered, partially covered, or fully covered. |
| What's tested | 6 vitest unit tests against the coverage calculator and duplicate/incomplete detectors. All green. |
| What works first-try | `cp .env.example .env`, set `GROQ_API_KEY`, `npm run dev`. The fallback generator works with no API key at all (template-based). |

---

## 2. System Architecture

### 2.1 Component Diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Browser — Next.js App Router (React 19)                                │
│                                                                          │
│  Landing Page           → RequirementForm + features                    │
│  Results View           → CoverageSummary + TestCaseCard list            │
│  Plans List             → /plans — all saved plans                       │
│  Plan Detail            → /plans/[id] — full plan with editing           │
└────────────────────────────┬─────────────────────────────────────────────┘
                             │  fetch() /api/*
┌────────────────────────────▼─────────────────────────────────────────────┐
│  Next.js API Routes (Serverless Functions)                               │
│                                                                          │
│  POST /api/plans                                                         │
│    └── generateTestCases()  ── Groq (LLM) ── parseAIResponse()          │
│    └── savePlan()            ── SQLite (better-sqlite3)                  │
│    └── calculateCoverage()   ── pure function (no LLM)                   │
│                                                                          │
│  PATCH /api/plans/[id]/test-cases/[tcId]                                 │
│    └── updateTestCase()     ── SQLite                                    │
│                                                                          │
│  POST /api/plans/[id]/versions                                           │
│    └── saveVersion()        ── SQLite (full snapshot)                    │
└────────────────────────────┬─────────────────────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │  SQLite         │
                    │  qa-assistant.db│
                    │  ├─ plans       │
                    │  ├─ test_cases  │
                    │  └─ versions    │
                    └─────────────────┘
```

### 2.2 Two-Layer Brain

The system separates AI generation from deterministic analysis — this is the core design decision.

| Layer | What | Responsibility | Testable? |
|---|---|---|---|
| Layer 1 (LLM) | `ai.ts` → `generateTestCases()` | Takes requirement + criteria → proposes test cases | Stochastic (test only parsing) |
| Layer 2 (Deterministic) | `coverage.ts` → `calculateCoverage()`, `findDuplicateTests()`, `findIncompleteTests()` | Scores coverage, flags duplicates, finds incomplete tests | ✅ 6 unit tests, all green |

**Why split them?** The LLM is great at generating human-readable, varied test cases. It is bad at precise arithmetic like "does criterion #3 have ≥2 tests mapped to it". That job belongs to a pure function. The split means coverage percentages are reproducible across LLM providers, models, and prompt changes.

---

## 3. Core Workflow

```
  ┌─────────────┐     ┌──────────────┐     ┌───────────────┐
  │ 1. INPUT     │────►│ 2. AI GEN    │────►│ 3. ANALYSE   │
  │  Title       │     │  Groq API    │     │  Coverage    │
  │  Requirement │     │  → test cases│     │  Duplicates  │
  │  ACs         │     │  → assumptions│    │  Incomplete  │
  │  Impl. notes │     │  → warnings  │     │              │
  └─────────────┘     └──────────────┘     └──────┬────────┘
                                                  │
                                          ┌──────▼────────┐
                                          │ 4. REVIEW      │
                                          │  Approve       │
                                          │  Reject        │
                                          │  Edit          │
                                          │  Reprioritise  │
                                          └──────┬────────┘
                                                  │
                                          ┌──────▼────────┐
                                          │ 5. SAVE       │
                                          │  Versioned    │
                                          │  snapshot     │
                                          └───────────────┘
```

**Step-by-step:**
1. **Input** — Developer fills title, requirement/user story, acceptance criteria (one per line), optional implementation summary
2. **AI Generation** — System retrieves relevant QA guidelines from knowledge base, sends to Groq LLM with strict JSON schema
3. **Analysis** — Coverage scored deterministically; duplicates flagged by title + mapped criteria overlap; incomplete tests detected
4. **Review** — Each test case has Approve/Reject buttons, inline editing, priority dropdown
5. **Save** — Plan saved to SQLite; version snapshot optional on save

---

## 4. API Reference

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/plans` | List all plans (summary) |
| `POST` | `/api/plans` | Create plan (generate + save) |
| `GET` | `/api/plans/[id]` | Get full plan detail |
| `PATCH` | `/api/plans/[id]/test-cases/[tcId]` | Update single test case |
| `GET` | `/api/plans/[id]/versions` | List version history |
| `POST` | `/api/plans/[id]/versions` | Create version snapshot |

### POST /api/plans

```json
// Request
{
  "title": "Password Reset Flow",
  "requirement": "As a user, I want to reset my password...",
  "acceptanceCriteria": [
    "User receives password reset email within 30 seconds",
    "Reset link expires after 15 minutes"
  ],
  "implementationSummary": "Added PasswordResetController with SendGrid..."
}

// Response
{
  "plan": { /* QAPlan with testCases, status, version */ },
  "coverage": { /* CoverageReport */ },
  "duplicates": [ /* flagged overlaps */ ],
  "incomplete": [ /* tests missing steps/title */ ],
  "assumptions": ["No implementation summary was provided..."],
  "warnings": ["Unstated requirements may not be tested"]
}
```

---

## 5. Module Map

```
src/
├── app/
│   ├── api/
│   │   ├── plans/
│   │   │   ├── route.ts           ← POST (create) + GET (list)
│   │   │   └── [id]/
│   │   │       ├── route.ts       ← GET plan detail
│   │   │       ├── test-cases/
│   │   │       │   └── [tcId]/
│   │   │       │       └── route.ts  ← PATCH test case
│   │   │       └── versions/
│   │   │           └── route.ts   ← GET/POST versions
│   ├── plans/
│   │   ├── page.tsx               ← Plans list page
│   │   └── [id]/
│   │       └── page.tsx           ← Plan detail page
│   ├── page.tsx                   ← Landing + form + results
│   ├── layout.tsx                 ← Root layout (header + footer)
│   └── globals.css                ← Global styles
├── components/
│   ├── RequirementForm.tsx        ← Input form (title, req, ACs, impl)
│   ├── TestCaseCard.tsx           ← Test case display + approve/reject/edit
│   └── CoverageSummary.tsx        ← Coverage % + breakdown + gaps
└── lib/
    ├── types.ts                   ← All TypeScript types
    ├── db.ts                      ← SQLite (better-sqlite3) operations
    ├── ai.ts                      ← LLM generation + deterministic fallback
    ├── coverage.ts                ← Coverage calculation + duplicate detection
    ├── coverage.test.ts           ← 6 unit tests
    └── qa-knowledge-base.ts       ← QA guidelines for prompt context
```

Every module has one job. `ai.ts` owns the LLM interaction and fallback. `coverage.ts` owns deterministic analysis. `db.ts` owns persistence. Components own rendering.

---

## 6. Tech Stack Rationale

| Layer | Chosen | Why |
|---|---|---|
| Frontend framework | Next.js 16 (App Router) | Server-side API routes + client UI in one project. No separate backend server needed. |
| UI | Tailwind CSS 4 | Utility-first, dark-mode native, no component library overhead. |
| Database | better-sqlite3 | Zero-config, synchronous (perfect for serverless functions), embeddable. |
| LLM provider | Groq (llama-3.3-70b-versatile) | Generous free tier, fast inference, native OpenAI SDK compatibility. Falls back to deterministic generator if no key. |
| LLM SDK | OpenAI SDK | Groq, OpenRouter, DeepSeek, and local Ollama all expose OpenAI-compatible endpoints — same SDK works for all. |
| Testing | Vitest | Fast, native ESM, Jest-compatible API. |

### Why Groq over OpenAI

| Criterion | Groq (llama-3.3-70b) | OpenAI (gpt-4o-mini) |
|---|---|---|
| Free tier | ✅ Generous (thousands of requests/day) | 🟡 Trial credit only |
| OpenAI SDK compatible | ✅ Identical API surface | ✅ Native |
| Open weights | ✅ Llama-3.3 is public | ❌ Closed |
| Latency | ✅ Sub-second TTFT (LPU hardware) | 🟡 Standard GPU |
| JSON mode | ✅ `response_format: { type: "json_object" }` | ✅ |

Switching providers is a one-line env change:

```
# Groq (default)
GROQ_API_KEY=gsk-...
AI_MODEL=llama-3.3-70b-versatile
AI_BASE_URL=https://api.groq.com/openai/v1

# OpenAI
OPENAI_API_KEY=sk-...
AI_MODEL=gpt-4o-mini
AI_BASE_URL=https://api.openai.com/v1
```

The `openai` npm package accepts `baseURL` — no code changes needed.

---

## 7. Data Model

### 7.1 SQLite Schema

```sql
-- Core entity: a test plan
CREATE TABLE plans (
  id          TEXT PRIMARY KEY,            -- UUID
  title       TEXT NOT NULL,
  requirement TEXT NOT NULL,
  acceptance_criteria  TEXT NOT NULL DEFAULT '[]',  -- JSON array
  implementation_summary TEXT NOT NULL DEFAULT '',
  status      TEXT NOT NULL DEFAULT 'draft',        -- draft | reviewed | finalized
  version     INTEGER NOT NULL DEFAULT 1,
  created_at  TEXT NOT NULL,
  updated_at  TEXT NOT NULL
);

-- Test cases belong to a plan
CREATE TABLE test_cases (
  id              TEXT PRIMARY KEY,        -- UUID
  plan_id         TEXT NOT NULL,
  type            TEXT NOT NULL,            -- unit | api | integration | e2e | playwright | manual
  title           TEXT NOT NULL,
  description     TEXT NOT NULL DEFAULT '',
  preconditions   TEXT NOT NULL DEFAULT '',
  steps           TEXT NOT NULL DEFAULT '[]',  -- JSON array
  expected_result TEXT NOT NULL DEFAULT '',
  mapped_criteria TEXT NOT NULL DEFAULT '[]',  -- JSON array of 1-based indices
  status          TEXT NOT NULL DEFAULT 'proposed',  -- proposed | approved | rejected
  priority        TEXT NOT NULL DEFAULT 'medium',   -- high | medium | low
  reasoning       TEXT NOT NULL DEFAULT '',
  FOREIGN KEY (plan_id) REFERENCES plans(id) ON DELETE CASCADE
);

-- Version snapshots for plan history
CREATE TABLE versions (
  id             TEXT PRIMARY KEY,         -- UUID
  plan_id        TEXT NOT NULL,
  version_number INTEGER NOT NULL,
  snapshot       TEXT NOT NULL,            -- Full JSON snapshot of the plan
  created_at     TEXT NOT NULL,
  FOREIGN KEY (plan_id) REFERENCES plans(id) ON DELETE CASCADE
);
```

### 7.2 TypeScript Types

```typescript
interface QAPlan {
  id: string
  title: string
  requirement: string
  acceptanceCriteria: string[]
  testCases: TestCase[]
  status: 'draft' | 'reviewed' | 'finalized'
  version: number
}

interface TestCase {
  id: string
  type: TestType             // unit | api | integration | e2e | playwright | manual
  title: string
  description: string
  steps: string[]
  expectedResult: string
  mappedCriteria: number[]   // 1-based indices into acceptanceCriteria
  status: TestStatus         // proposed | approved | rejected
  priority: Priority         // high | medium | low
  reasoning: string
}

interface CoverageReport {
  totalCriteria: number
  coveredCriteria: number[]       // criteria with ≥2 tests
  partiallyCoveredCriteria: number[]  // criteria with exactly 1 test
  uncoveredCriteria: number[]     // criteria with 0 tests
  coveragePercentage: number
  testCount: number
}
```

---

## 8. Local Setup

**Prerequisites:** Node.js 18+

```bash
# 1. Install dependencies
npm install

# 2. Configure environment (optional — fallback works without a key)
cp .env.example .env
# Set GROQ_API_KEY for AI generation (get one free at https://console.groq.com)
# Without a key, the app uses the built-in template-based fallback

# 3. Run development server
npm run dev

# 4. Open browser
open http://localhost:3000
```

**Environment variables (.env):**

```
# Required only for AI-powered generation
GROQ_API_KEY=gsk-...

# Optional overrides
AI_MODEL=llama-3.3-70b-versatile     # Default model
AI_BASE_URL=https://api.groq.com/openai/v1  # Custom endpoint (Ollama, etc.)
```

---

## 9. Testing

```bash
npm test
```

6 tests, all green. They cover:

| Test | What it proves |
|---|---|
| `test empty criteria` | Coverage returns 0% when no criteria exist |
| `test full coverage` | 100% when every criterion has ≥2 tests |
| `test partial coverage` | Metrics split correctly between covered/partial/uncovered |
| `test rejected tests excluded` | Rejected tests don't contribute to coverage |
| `test duplicate detection by title` | Tests with identical titles are flagged |
| `test incomplete detection` | Tests missing steps/title are flagged |

These tests call no LLM. They test pure functions in `coverage.ts` — deterministic, fast, reproducible.

---

## 10. Deployment

Deployed on **Vercel** (free tier):

```bash
npm i -g vercel
vercel --prod
```

Set `GROQ_API_KEY` in Vercel project environment variables (Production) for AI-powered generation. Without it, the deployed app uses the deterministic fallback.

The SQLite database lives in `/tmp` on Vercel serverless functions — data persists per function instance but is lost on cold starts. For persistent data, switch to a managed Postgres or SQLite-over-HTTP service (Turso, etc.).

---

## 11. Production Hardening

| Area | Plan |
|---|---|
| Persistent DB | Replace better-sqlite3 with Turso (SQLite-over-HTTP) or Postgres via Prisma |
| Auth | Add NextAuth.js or Clerk for user-owned plans |
| Rate limiting | Vercel WAF or Upstash Ratelimit on `/api/plans` |
| Streaming | Stream LLM response chunk-by-chunk so the UI renders progressively |
| Diff viewer | Side-by-side version comparison with highlighted additions/removals |
| Export | PDF/CSV export of test plans |
| Test execution | Link test cases to real CI runs (Playwright, Vitest) |
| Multi-model eval | Run same input against Groq + OpenAI + local, compare outputs side-by-side |

---

## 12. Trade-offs & Known Limits

- **SQLite on Vercel is ephemeral.** The database writes to the serverless function's filesystem. Data survives warm instances but is lost on cold starts or redeploys. A 20-line swap to Turso or Neon would fix this.
- **No streaming.** The LLM response blocks the request until complete. `response_format: { type: "json_object" }` forces the model to emit the full structured object at once, which is intentional for the JSON parse step but means the user waits 2–4 seconds for the full result.
- **Coverage is test-count-based, not assertion-based.** A criterion with ≥2 mapped tests is "covered" — we don't inspect the test content. A more sophisticated check would evaluate step completeness, assertion quality, or even run the tests against a mock.
- **No drag-and-drop reordering.** Test case ordering is submission order. The edit UI is a simple textarea list, not a drag-and-drop interface.
- **Groq JSON mode is strict.** The `response_format: { type: "json_object" }` option forces valid JSON but some models occasionally drop fields or add extra ones. The `parseAIResponse` function handles this defensively with `.map()` and fallbacks.

---

## 13. Project Layout

```
QA-Plan-Generator/
├── README.md                       ← you are here
├── package.json
├── next.config.ts
├── tsconfig.json
├── eslint.config.mjs
├── postcss.config.mjs
├── .env.example                    ← env template (no secrets)
├── .gitignore
├── data/                           ← SQLite DB (gitignored)
├── public/
│   └── favicon.ico
└── src/
    ├── app/
    │   ├── layout.tsx              ← root layout (header, footer)
    │   ├── globals.css             ← Tailwind v4 global styles
    │   ├── page.tsx                ← landing page + form + results
    │   ├── favicon.ico
    │   ├── plans/
    │   │   ├── page.tsx            ← /plans — list all saved plans
    │   │   └── [id]/
    │   │       └── page.tsx        ← /plans/[id] — plan detail
    │   └── api/
    │       └── plans/
    │           ├── route.ts        ← POST create, GET list
    │           └── [id]/
    │               ├── route.ts    ← GET plan
    │               ├── test-cases/[tcId]/route.ts  ← PATCH test case
    │               └── versions/route.ts  ← GET/POST versions
    ├── components/
    │   ├── RequirementForm.tsx     ← input form
    │   ├── TestCaseCard.tsx        ← test case w/ approve/reject/edit
    │   └── CoverageSummary.tsx     ← coverage metrics
    └── lib/
        ├── types.ts                ← all TypeScript types
        ├── db.ts                   ← SQLite operations
        ├── ai.ts                   ← Groq generation + fallback
        ├── coverage.ts             ← coverage calculator
        ├── coverage.test.ts        ← 6 unit tests
        └── qa-knowledge-base.ts    ← QA guidelines for prompts
```
