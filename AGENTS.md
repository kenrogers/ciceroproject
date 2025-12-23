# AGENTS.md

> **Compound Engineering Philosophy**: Each feature makes the next feature easier to build. Every bug, failed test, or problem-solving insight gets documented and reused.

## Commands

- `npm run dev` - Start dev server
- `npm run build` - Build for production (also runs type checking)
- `npm run lint` - Run ESLint
- `npm run test` - Run tests with Vitest
- `npm run db:generate` - Generate Drizzle migrations
- `npm run db:migrate` - Run migrations
- `npm run db:push` - Push schema to database

## Compound Engineering Loop

Follow this loop for all features:

1. **Plan** → Research codebase patterns, check learnings, create detailed plan
2. **Work** → Write tests first (TDD), implement with minimal code
3. **Review** → Verify quality, run all checks
4. **Compound** → Document learnings in `.agents/learnings/`

## Architecture

- **Next.js 16** app with App Router, React 19, TypeScript 5, **shadcn/ui** components
- **Supabase** for auth (SSR pattern via `@supabase/ssr`), Postgres database
- **Drizzle ORM** for type-safe database access; schema in `db/schema.ts`, client in `db/index.ts`
- Route groups: `app/(protected)/` for auth-required pages, `app/auth/` for auth flows
- Middleware in `middleware.ts` handles session refresh via Supabase

## Code Style

- Use `@/*` path aliases for imports (e.g., `@/db`, `@/lib/utils`)
- Use `cn()` from `lib/utils.ts` for merging Tailwind classes
- Strict TypeScript enabled; avoid `any`
- Tailwind CSS v4 for styling with `tw-animate-css`
- Use camelCase for variables/functions, PascalCase for components/types

## Before Starting Work

1. **Check learnings**: Read `.agents/learnings/` for relevant patterns and past solutions
2. **Research codebase**: Look at similar existing code before implementing
3. **Consult sub-folder AGENTS.md**: Check `app/AGENTS.md`, `db/AGENTS.md`, `lib/AGENTS.md` for domain-specific guidance

## After Completing Work

1. **Run verification**: `npm run build && npm run lint && npm run test`
2. **Document learnings**: Add new insights to `.agents/learnings/` if you discovered something reusable
3. **Update AGENTS.md files**: If you established a new pattern, document it

## Learnings Directory

The `.agents/learnings/` directory contains documented solutions and patterns:
- Bugs fixed and their root causes
- Patterns that worked well
- Gotchas and edge cases discovered
- Performance optimizations found

See `.agents/learnings/README.md` for the format.
