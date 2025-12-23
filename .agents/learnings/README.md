# Learnings Directory

This directory stores documented solutions, patterns, and insights discovered during development. These learnings compound over time—each bug fixed, pattern discovered, or gotcha documented makes future development faster.

## Purpose

When you encounter and solve a problem, document it here so:
1. Future AI agents can learn from it
2. The same problem doesn't need to be solved twice
3. Patterns become institutionalized

## File Naming

Use descriptive names with dates:
```
2024-01-15-supabase-session-refresh.md
2024-01-20-drizzle-relation-queries.md
2024-02-01-nextjs-server-actions-redirect.md
```

## Learning Format

Each learning file should follow this structure:

```markdown
# [Brief Title]

**Date:** YYYY-MM-DD
**Category:** bug | pattern | gotcha | optimization | architecture

## Context

What were you trying to do? What was the situation?

## Problem

What went wrong or what challenge did you face?

## Solution

How did you fix it? Include code snippets if helpful.

## Key Insight

What's the reusable takeaway? What should someone remember?

## Related Files

- `path/to/relevant/file.ts`
- `path/to/another/file.ts`
```

## Categories

- **bug**: A bug you fixed and its root cause
- **pattern**: A coding pattern that worked well
- **gotcha**: A non-obvious behavior or edge case
- **optimization**: A performance improvement
- **architecture**: A design decision and its rationale

## Example Learning

See `_example.md` for a complete example.

## When to Add Learnings

Add a learning when you:
- Spend significant time debugging something
- Discover non-obvious behavior
- Find a pattern that should be reused
- Make an architectural decision worth documenting
- Fix a bug that could recur

**Don't add learnings for:**
- Trivial fixes
- One-off issues
- Standard patterns already in AGENTS.md files
