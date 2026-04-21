# AI Pedagog Pro

AI Pedagog Pro is a premium teacher-only AI lesson planning and pedagogical resource platform for schools in Uzbekistan.

It includes:
- secure teacher login
- protected dashboard and workspace shell
- subject library with articles, videos, methodology notes, and scholar / Scopus / YouTube shortcuts
- AI 45-minute lesson planning with Gemini on the server
- saved lessons, favorites, search, export, and print flows
- AI methodology assistant with persistent conversations
- Prisma + SQLite local persistence with seeded demo content

## Stack

- Next.js App Router
- TypeScript
- Tailwind CSS
- shadcn-style UI primitives
- Framer Motion
- Lucide React
- Prisma ORM
- SQLite
- Zod
- React Hook Form
- secure cookie auth with `jose`

## Environment

Only one external environment variable is used.

Create a `.env.local` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

If `GEMINI_API_KEY` is missing, the planner and assistant still return structured local fallback content so the product remains usable for local evaluation.

## Install

```bash
npm install
```

## Database Setup

Generate Prisma client, create the SQLite schema, and seed demo data:

```bash
npm run db:setup
```

Note: the SQLite file is created at `C:\Users\Public\AI_Pedagog_Pro\dev.db` to avoid Windows path issues with the current workspace location.

## Run Development Server

```bash
npm run dev
```

Open `http://localhost:3000`.

## Production Build Check

```bash
npm run build
```

## Demo Login

- Email: `teacher@school.uz`
- Password: `teacher123`

## Available Scripts

```bash
npm run dev
npm run build
npm run start
npm run db:push
npm run db:seed
npm run db:setup
npm run prisma:generate
```

## Project Highlights

- `/login`: credentials-based teacher sign-in
- `/dashboard`: premium dashboard with stats, subjects, quick actions, and recent activity
- `/subjects`: subject grid
- `/subjects/[slug]`: overview, articles, videos, methodology, and AI planner entry
- `/planner`: planner index
- `/planner/new`: AI lesson generation workspace
- `/planner/[id]`: saved lesson detail with export and refinement tools
- `/assistant`: AI methodology assistant with persistent chat history
- `/resources`: global resource library
- `/saved-lessons`: searchable lesson archive
- `/favorites`: favorited lesson plans
- `/settings`: teacher preferences and app configuration

## Seeding

The seed includes:
- 10 school subjects
- multiple resources for every subject
- methodology notes
- 3 example lesson plans
- 1 demo teacher account
- 1 starter assistant conversation

## Notes

- Authentication is teacher-only; there is no public sign-up flow.
- Additional teachers can be created later through code or direct database insertion.
- Gemini calls are server-side only.
- AI lesson output is validated with Zod.
- Export is available through print, copy, markdown, and text flows.
