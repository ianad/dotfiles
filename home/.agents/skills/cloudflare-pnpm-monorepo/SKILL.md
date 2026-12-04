---
name: cloudflare-pnpm-monorepo
description: Conventions for pnpm monorepos on the Cloudflare Workers + Drizzle + Hono + Better Auth + TanStack Start stack. Use when working in such a repo (packages/data-ops, apps/data-service, apps/user-application).
---

# Cloudflare pnpm Monorepo

- Workspace structure: `packages/` for shared libs, `apps/` for deployable services
- Use `pnpm --filter <workspace>` for workspace-scoped commands (test, build, etc.)
- Test framework: Vitest; Workers tests use `cloudflare:test` helpers
- **data-ops** (shared): Drizzle ORM, Zod schemas in `src/zod-schema/`, queries in `src/queries/`
- **data-service** (Hono on Workers): routes in `src/routes/`, `createDb(env)` per request, admin auth via `x-admin-api-key`, validate with `@hono/zod-validator`
- **user-application** (React + TanStack Start): Shadcn `new-york` style, server functions via `createServerFn`, `@/*` → `src/*`
- Auth: Better Auth with Drizzle adapter (supports PG, MySQL, D1)
- Setup: in Claude Code, use the `project-setup-guide` agent (`~/.claude/agents/`) for interactive database + auth initialization
