# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server with Turbopack
npm run build        # Production build
npm run test         # Run Vitest unit tests
npm run lint         # ESLint checks
npm run setup        # Install deps + generate Prisma client + run migrations
npm run db:reset     # Reset database
```

Tests live in `src/lib/__tests__/`. Run a single test file with `npx vitest run src/lib/__tests__/<file>`.

## Architecture

UIGen is an AI-powered React component generator with live preview. Users describe a component in chat, Claude generates code via tool calls, and the result is previewed live in an iframe.

### Key Data Flow

1. User submits prompt → `ChatInterface` → `POST /api/chat`
2. API route streams Claude responses with tool calls (`str_replace_editor`, `file_manager`)
3. Frontend receives tool calls → `FileSystemProvider` updates the virtual file system (in-memory, no disk writes)
4. File changes trigger `PreviewFrame` to re-transpile with Babel and refresh the iframe
5. On completion, project is saved to SQLite via Prisma (authenticated users only)

### Virtual File System

All generated code lives in an in-memory virtual file system (`src/lib/file-system.ts`). Every project has `/App.jsx` as its entry point. Files use `@/` as the import alias prefix. The JSX transformer (`src/lib/transform/jsx-transformer.ts`) uses Babel to convert JSX to JS for the iframe preview with an import map.

### Auth

JWT-based sessions stored in HttpOnly cookies (7-day expiry). Anonymous users can generate components but projects are not persisted. `src/lib/auth.ts` handles session creation/validation; server actions in `src/actions/index.ts` handle project CRUD.

### AI Provider

`src/lib/provider.ts` wraps `@ai-sdk/anthropic` (Claude Haiku by default). If `ANTHROPIC_API_KEY` is not set, a mock provider is used that returns placeholder responses. The system prompt driving generation is in `src/lib/prompts/generation.tsx`.

### Database

Prisma with SQLite (`prisma/dev.db`). Two models: `User` (email/password) and `Project` (stores messages and file system state as JSON blobs). After schema changes, run `npx prisma migrate dev` and `npx prisma generate`.

### UI Structure

- `src/app/main-content.tsx` — top-level layout: chat panel (left) + preview/code tabs (right)
- `src/components/chat/` — chat UI, uses `ChatProvider` which wraps Vercel AI SDK's `useChat`
- `src/components/preview/PreviewFrame.tsx` — iframe-based live preview
- `src/components/editor/` — Monaco code editor + file tree
- `src/components/ui/` — shadcn/ui primitives (New York style, Lucide icons)
