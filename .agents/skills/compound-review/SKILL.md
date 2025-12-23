---
name: compound-review
description: Use after completing any feature or bugfix to verify quality and capture learnings. Runs verification checks, reviews code quality, and documents insights for future use. Essential final step in compound engineering workflow.
---

# Compound Review

Verify quality and capture learnings after completing work.

## When to Use

- After implementing a feature
- After fixing a bug
- Before considering work "done"
- When user asks "is this ready?" or "review my changes"

## Review Process

### Step 1: Run Verification Checks

Execute these commands and fix any issues:

```bash
npm run build    # Type checking + build
npm run lint     # Linting
npm run test     # Tests
```

All must pass before proceeding.

### Step 2: Code Quality Review

Check the implementation against these criteria:

**Correctness**
- [ ] Does it meet all requirements?
- [ ] Does it handle edge cases?
- [ ] Does it handle errors gracefully?

**Patterns**
- [ ] Follows existing codebase patterns?
- [ ] Uses established utilities (cn, etc.)?
- [ ] Consistent with AGENTS.md guidelines?

**Security**
- [ ] No secrets or keys exposed?
- [ ] Proper auth checks on protected routes?
- [ ] Input validation on server actions?

**Performance**
- [ ] No unnecessary re-renders?
- [ ] Efficient database queries?
- [ ] Appropriate use of Server vs Client components?

**Maintainability**
- [ ] Clear, readable code?
- [ ] Types properly defined?
- [ ] No commented-out code left behind?

### Step 3: Document Learnings

If you discovered something reusable during this work:

1. Create a new file in `.agents/learnings/`
2. Use the format from `.agents/learnings/README.md`
3. Include:
   - What the problem/pattern was
   - How you solved it
   - The key insight for next time

**Ask yourself:**
- Did I spend significant time debugging something?
- Did I discover non-obvious behavior?
- Is there a pattern here that should be reused?
- Did I make a decision that's worth explaining?

### Step 4: Update AGENTS.md (if needed)

If you established a new pattern that should be standard:
- Update the relevant AGENTS.md file
- Add it under "Patterns" section
- Keep it concise with a code example

### Step 5: Summarize for User

Provide a brief summary:

```markdown
## Review Complete ✓

**Verification:**
- Build: ✓ passed
- Lint: ✓ passed  
- Tests: ✓ passed

**What was built:**
- [Brief description of changes]

**Files changed:**
- `path/to/file1.ts` - [what changed]
- `path/to/file2.tsx` - [what changed]

**Learnings documented:**
- [Link to learning file, if created]
```

## Review Checklist Template

```markdown
## Review: [Feature Name]

### Verification
- [ ] `npm run build` passes
- [ ] `npm run lint` passes
- [ ] `npm run test` passes

### Quality
- [ ] Requirements met
- [ ] Edge cases handled
- [ ] Errors handled gracefully
- [ ] Follows codebase patterns
- [ ] Types properly defined
- [ ] No security issues
- [ ] No performance issues

### Compound
- [ ] Learnings documented (if applicable)
- [ ] AGENTS.md updated (if new pattern)
```

## Example Review

**After implementing user favorites:**

```markdown
## Review Complete ✓

**Verification:**
- Build: ✓ passed
- Lint: ✓ passed
- Tests: ✓ 4 tests passed

**What was built:**
- Favorites feature allowing users to save/remove favorites
- FavoriteButton component with optimistic updates
- Favorites page at /favorites

**Files changed:**
- `db/schema.ts` - added favorites table
- `app/(protected)/favorites/actions.ts` - server actions
- `app/(protected)/favorites/page.tsx` - favorites list
- `components/FavoriteButton.tsx` - toggle button

**Learnings documented:**
- `.agents/learnings/2024-01-20-optimistic-updates-pattern.md`
  - Documented the pattern for optimistic UI updates with server actions
```
