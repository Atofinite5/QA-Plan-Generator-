# AGENT_USAGE.md

## Tools Used

- **OpenCode (Claude Code)** — Primary coding assistant used for:
  - Project scaffolding and Next.js setup with TypeScript, Tailwind CSS v4, App Router
  - Writing all TypeScript types, database layer (SQLite), AI workflow, and API routes
  - Building all React components (RequirementForm, TestCaseCard, CoverageSummary)
  - Creating all page layouts (landing page, plans list, plan detail)
  - Writing test files, README, and other documentation
  - Debugging ENOENT errors (missing public/favicon.ico, db.ts data directory fallback)
  - Redesigning UI from glass/gradient theme to clean black/white/grey theme
  - Switching AI provider from OpenAI to Groq and simplifying to Groq-only

- **Next.js 16 create-next-app** — Initial project bootstrap

- **better-sqlite3** — Local SQLite database for persistence

- **Groq API (llama-3.3-70b-versatile)** — AI test case generation (free tier, no credit card needed)

- **OpenAI SDK** — Used as the client library (Groq is OpenAI-compatible)

- **Vitest** — Unit test runner

- **Vercel** — Deployment platform

## Representative Prompts

1. **Project scaffolding**: "Set up a Next.js project with TypeScript, Tailwind CSS v4, App Router, and better-sqlite3"
2. **Database layer**: "Write a SQLite database layer for storing QA plans, test cases, and version snapshots using better-sqlite3"
3. **AI workflow**: "Create an AI module that takes requirements + acceptance criteria, retrieves relevant QA guidelines, and generates structured test cases via an LLM. Include a deterministic fallback generator that works without any API key"
4. **Coverage logic**: "Write a deterministic coverage calculator that maps test cases to acceptance criteria, highlights uncovered criteria, and detects duplicate/incomplete tests"
5. **UI components**: "Build TestCaseCard component with approve/reject/edit/reprioritize functionality, CoverageSummary with percentage bar, and RequirementForm with acceptance criteria management"
6. **Landing page**: "Redesign the landing page with a hero section, features, how-it-works, and the form integrated"
7. **Fix ENOENT**: "The app fails with ENOENT error when creating the data directory — make db.ts resilient with a fallback to system temp directory"
8. **Simplify theme**: "Strip all gradients, glass effects, animations, rounded corners. Use black, white, grey only with sharp edges"
9. **Switch to Groq**: "Change the AI provider from OpenAI to Groq. Make it Groq-only, remove other provider logic"
10. **README**: "Write a comprehensive README matching the style of a previous project with Mermaid flowcharts, architecture diagrams, API reference, and full documentation"

## Work Delegated to Agents

- **Entire codebase generation**: All source files were written by OpenCode based on high-level task descriptions
- **Type definitions**: Generated from the Option A problem statement requirements
- **AI prompt engineering**: System prompt and buildUserPrompt templates for the LLM to output structured JSON test cases
- **CSS/styling**: All Tailwind utility classes throughout (no custom CSS beyond globals.css)
- **Testing**: Coverage calculation and duplicate/incomplete detection unit tests
- **Documentation**: README.md, AGENT_USAGE.md, .env.example all generated via OpenCode

## Important Agent Mistakes / Rejected Suggestions

1. **Initial ORM suggestion** — Agent suggested Prisma/Drizzle for the database. Rejected in favor of raw better-sqlite3 for simplicity. No complex migrations needed for this scope.
2. **Vercel Postgres for deployment** — Agent suggested using Vercel Postgres. Rejected because it requires external DB setup. SQLite with tmpdir fallback keeps the project self-contained and deployable anywhere.
3. **Fancy UI theme** — Agent initially used gradient text, glass morphism, floating animations, and cyan/purple accents. User requested a complete redesign to black/white/grey with sharp edges — replaced all styling.
4. **Multi-provider AI config** — Agent initially created a generic multi-provider system (OpenAI, Groq, OpenRouter). User requested to strip it down to Groq-only for simplicity.
5. **OpenAI dependency** — Initially used OpenAI's API. Replaced with Groq (free tier) since the OpenAI SDK is API-compatible — only the baseURL and model changed.

## How I Verified Generated Output

1. **TypeScript compilation** — `npm run build` passes with zero type errors
2. **Build** — `npx next build` succeeds with all routes registered correctly
3. **Unit tests** — 6/6 coverage calculation tests pass (vitest)
4. **Lint** — `npx eslint` passes with zero errors (only pre-existing warnings)
5. **Manual testing** — Ran dev server and verified:
   - Requirement form submits and generates test cases
   - Test cases render with expand/collapse, approve/reject buttons work
   - Coverage percentage and uncovered criteria display correctly
   - Duplicate and incomplete test warnings show up
   - Plans list and plan detail pages load correctly
   - Error states display properly (missing fields, network errors)
6. **Production verification** — Built and deployed to Vercel, confirmed both `/` and `/favicon.ico` return 200
7. **Groq API** — Verified AI generation works end-to-end with `GROQ_API_KEY` set in Vercel environment variables
8. **Fallback generator** — Confirmed the app works without any API key using the template-based deterministic fallback
