# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # First-time setup: install deps + generate Prisma client + run migrations
npm run dev          # Development server with Turbopack
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Run all tests with Vitest
npm run db:reset     # Reset SQLite database (--force, destructive)
```

Run a single test file:
```bash
npx vitest run src/lib/__tests__/file-system.test.ts
```

## Environment

Copy `.env.example` to `.env` and set:
- `ANTHROPIC_API_KEY` — optional; falls back to `MockLanguageModel` (generates static Counter/Form/Card components)
- `JWT_SECRET` — optional; defaults to `"development-secret-key"` in dev

## Architecture

UIGen is an AI-powered React component generator. Users chat with Claude, which generates React components into a **virtual in-memory file system** that renders in a live iframe preview.

### Data Flow

1. User types a message → `ChatContext` sends it to `POST /api/chat`
2. API streams back text + tool calls using Vercel AI SDK
3. Tool calls (`str_replace_editor`, `file_manager`) mutate the **VirtualFileSystem** held in `FileSystemContext`
4. `PreviewFrame` re-renders whenever the file system changes
5. On completion, the full chat history + serialized file system are saved to the SQLite DB via Prisma

### Key Abstractions

**`VirtualFileSystem`** (`src/lib/file-system.ts`)
- In-memory only — never writes to disk
- Full CRUD + rename; serializable to JSON for DB persistence
- Used by AI tools to create/edit files

**`FileSystemContext`** (`src/lib/contexts/file-system-context.tsx`)
- Holds the `VirtualFileSystem` instance in React state
- Exposes `handleToolCall()` so the chat system can apply AI-generated file operations

**`ChatContext`** (`src/lib/contexts/chat-context.tsx`)
- Wraps Vercel AI SDK's `useChat`
- Bridges tool-call callbacks → `FileSystemContext`

**`getLanguageModel()`** (`src/lib/provider.ts`)
- Returns real `claude-haiku-4-5` or `MockLanguageModel` (no API key)
- Mock simulates multi-step generation with pre-written JSX templates

### AI Tools

Defined in `src/lib/tools/`:
- `str_replace_editor` — view, create, str_replace, insert operations on files
- `file_manager` — rename, delete operations

The chat API allows up to **40 tool steps** (4 for mock provider).

### Layout

`src/app/main-content.tsx` renders three resizable panels:
- Left (35%): `ChatInterface`
- Right top (65%): `PreviewFrame` (iframe) or `CodeEditor` (Monaco)
- Right nested: `FileTree` (30%) + `CodeEditor` (70%)

### Routing

- `/` — home; redirects authenticated users to their latest project
- `/[projectId]` — project workspace
- `/api/chat` — streaming chat endpoint

### Database

Schema is defined in `prisma/schema.prisma` — reference it whenever you need to understand the database structure. Prisma + SQLite (`prisma/dev.db`). Two models:
- `User` — email/password auth
- `Project` — stores `messages` (JSON) and `data` (serialized VirtualFileSystem JSON)

### Authentication

JWT stored in HTTP-only cookie (7-day expiry). Middleware protects `/api/projects` and `/api/filesystem`. Anonymous use is supported — projects are not persisted without auth.

### Testing

Config: `vitest.config.mts`. Tests live in `__tests__/` subdirectories alongside source. Key test areas:
- `src/lib/__tests__/` — VirtualFileSystem logic
- `src/lib/contexts/__tests__/` — ChatContext, FileSystemContext
- `src/lib/transform/__tests__/` — JSX transformer
- `src/components/*/__ tests__/` — component tests with jsdom + Testing Library

TypeScript path alias: `@/*` → `./src/*`

## Code Style

Use comments sparingly. Only comment complex or non-obvious code.
