# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# First-time setup (installs deps, generates Prisma client, runs migrations)
npm run setup

# Development server (Windows-compatible via cross-env)
npm run dev

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Reset database
npm run db:reset
```

## Architecture

UIGen is a Next.js 15 App Router application that lets users generate React components via AI chat, with a live in-browser preview.

### Routes

- `/` — Homepage. Authenticated users are redirected to their most recent project (or a new one is created). Anonymous users see the main UI with no project.
- `/[projectId]` — Project view. Loads project data from the database and passes it to `MainContent`.

### UI Layout (`src/app/main-content.tsx`)

Two-panel resizable layout:
- **Left panel**: `ChatInterface` — AI chat, sends messages to `/api/chat`
- **Right panel**: Toggle between `PreviewFrame` (live component preview) and a code view with `FileTree` + `CodeEditor`

### Virtual File System (`src/lib/file-system.ts`)

All AI-generated files live in an in-memory `VirtualFileSystem` — nothing is written to disk. The VFS is serialized to JSON and stored in the `Project.data` column in SQLite. Two React contexts wrap it:

- `FileSystemProvider` (`src/lib/contexts/file-system-context.tsx`) — exposes VFS operations and handles incoming tool calls from the AI
- `ChatProvider` (`src/lib/contexts/chat-context.tsx`) — wraps Vercel AI SDK's `useChat`, serializes the VFS and sends it with each request

### AI Integration (`src/app/api/chat/route.ts`)

Uses Vercel AI SDK `streamText` with two tools the model can call:

- `str_replace_editor` — create/str_replace/insert operations on virtual files
- `file_manager` — rename/delete operations on virtual files

Tool calls are processed client-side in `FileSystemProvider.handleToolCall`, which updates the VFS and triggers a preview refresh.

**Provider selection** (`src/lib/provider.ts`): Uses `claude-haiku-4-5` when `ANTHROPIC_API_KEY` is set; falls back to `MockLanguageModel` (static pre-scripted responses) when no key is present.

### Live Preview (`src/components/preview/PreviewFrame.tsx`)

Transforms VFS files client-side using `@babel/standalone` (JSX + TypeScript), builds an import map, and injects everything into a sandboxed `<iframe>` via `srcdoc`. The entry point is auto-detected: `/App.jsx` → `/App.tsx` → `/index.jsx` → etc.

### Auth (`src/lib/auth.ts`)

Custom JWT auth using `jose`. Sessions stored as httpOnly cookies (`auth-token`), valid 7 days. Passwords hashed with `bcrypt`. The middleware at `src/middleware.ts` only protects `/api/projects` and `/api/filesystem` routes — the `/api/chat` route is intentionally open to anonymous users.

### Database

Schema defined in [prisma/schema.prisma](prisma/schema.prisma). SQLite via Prisma. Two models:
- `User` — email + hashed password
- `Project` — stores `messages` (JSON array) and `data` (serialized VFS) as strings; `userId` is optional to support anonymous sessions

Prisma client is generated to `src/generated/prisma/`. Always consult `prisma/schema.prisma` to understand data structure before working with database queries.

### Windows Note

The npm scripts use `cross-env` to set `NODE_OPTIONS` cross-platform (required for the `node-compat.cjs` shim that removes `localStorage`/`sessionStorage` globals on Node 25+ during SSR).
