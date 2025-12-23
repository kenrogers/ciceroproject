---
name: compound-planning
description: Use when starting any new feature, bugfix, or significant change. Creates detailed implementation plans by researching codebase patterns, checking learnings, and documenting approach before writing code. Essential first step in compound engineering workflow.
---

# Compound Planning

Transform feature ideas into detailed, actionable implementation plans.

## When to Use

- Starting a new feature
- Planning a bugfix
- Before any significant code change
- When user says "I want to build..." or "help me plan..."

## Planning Process

### Step 1: Understand the Request

Clarify what the user wants:
- What should it do?
- Who will use it?
- What's the expected behavior?

Ask clarifying questions if the request is vague. Non-coders may not know technical details—help them articulate requirements.

### Step 2: Research the Codebase

Before planning, understand existing patterns:

1. **Check learnings**: Read `.agents/learnings/` for relevant past solutions
2. **Check AGENTS.md files**: Read `app/AGENTS.md`, `db/AGENTS.md`, `lib/AGENTS.md`
3. **Find similar code**: Search for existing features that do something similar
4. **Understand the stack**: This is Next.js + Supabase + Drizzle + shadcn/ui

### Step 3: Create the Plan

Write a detailed plan covering:

```markdown
## Feature: [Name]

### Overview
Brief description of what we're building.

### Requirements
- [ ] Requirement 1
- [ ] Requirement 2
- [ ] Requirement 3

### Technical Approach

**Database changes** (if any):
- New tables or columns needed
- Relationships to existing tables

**API/Server Actions** (if any):
- Server actions needed
- Validation logic

**UI Components** (if any):
- Pages to create/modify
- Components to build
- User interactions

### Implementation Steps

1. [ ] First step (with brief explanation)
2. [ ] Second step
3. [ ] Third step
...

### Testing Strategy
- What tests will verify this works?
- Edge cases to consider

### Potential Gotchas
- Things that might go wrong
- Edge cases to handle
```

### Step 4: Get User Approval

Present the plan to the user. Wait for approval before implementing.

## Example Planning Session

**User**: "I want users to be able to save favorite items"

**Plan**:

```markdown
## Feature: User Favorites

### Overview
Allow authenticated users to save items as favorites and view their favorites list.

### Requirements
- [ ] Users can add items to favorites
- [ ] Users can remove items from favorites  
- [ ] Users can view their favorites list
- [ ] Favorites persist across sessions

### Technical Approach

**Database**:
- Create `favorites` table with `userId`, `itemId`, timestamps
- Foreign keys to `users` and `items` tables

**Server Actions**:
- `addToFavorites(itemId)` - add item to user's favorites
- `removeFromFavorites(itemId)` - remove from favorites
- `getFavorites()` - get user's favorites list

**UI**:
- Heart icon button on item cards (toggle favorite)
- `/favorites` page showing user's favorites

### Implementation Steps

1. [ ] Add favorites table to db/schema.ts
2. [ ] Run db:generate and db:migrate
3. [ ] Create server actions in app/(protected)/favorites/actions.ts
4. [ ] Create FavoriteButton component
5. [ ] Add favorites page at app/(protected)/favorites/page.tsx
6. [ ] Write tests for server actions

### Testing Strategy
- Test adding/removing favorites
- Test unauthorized access (should fail)
- Test duplicate favorites handling

### Potential Gotchas
- Race condition if user clicks rapidly
- Handle case where item is deleted but still favorited
```

## Output

After planning, use the todo_write tool to track implementation steps. Mark the plan as the first completed item.
