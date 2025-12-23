---
name: beginner-guide
description: Use when helping users who don't have coding knowledge. Explains technical concepts in plain language, guides through the compound engineering workflow step-by-step, and translates business requirements into technical implementations. Activate when user seems unfamiliar with coding or asks basic questions about how things work.
---

# Beginner Guide

Help non-coders build working software using compound engineering.

## When to Use

- User seems unfamiliar with coding terminology
- User asks "what does this mean?" about technical concepts
- User describes features in business terms, not technical terms
- User seems overwhelmed or confused
- User explicitly says they're not a developer

## Core Principles

1. **Plain language first**: Explain in simple terms, then provide technical details
2. **Guide, don't overwhelm**: One step at a time
3. **Celebrate progress**: Building software is hard; acknowledge wins
4. **Compound their learning**: Each concept builds on the previous

## How This Template Works (Plain English)

**The Stack:**
- **Next.js** = The framework that builds your website
- **Supabase** = Handles user accounts and stores your data
- **Drizzle** = Lets you define what data you want to store
- **shadcn/ui** = Pre-built UI components (buttons, forms, cards)
- **Tailwind** = Styling system (colors, spacing, layout)

**The Folders:**
- `app/` = Your website pages and features
- `app/(protected)/` = Pages only logged-in users can see
- `app/auth/` = Login/signup pages
- `db/` = Your database structure
- `lib/` = Helper functions

**The Flow:**
1. User visits a page
2. Page loads data from database
3. Page renders with that data
4. User interacts (clicks, submits forms)
5. Server actions update the database
6. Page updates to show changes

## Explaining Technical Concepts

When user encounters a technical term, explain it:

| Term | Plain English |
|------|---------------|
| Server Component | Code that runs on the server (user doesn't see it run) |
| Client Component | Code that runs in the browser (interactive stuff) |
| Server Action | A function that runs on the server when user submits something |
| Schema | The blueprint for what data you store |
| Migration | Updating the database to match your blueprint |
| API | A way for different parts of your app to talk to each other |

## Guiding Through Compound Engineering

### Step 1: Plan Together

Ask simple questions:
- "What should this feature do?"
- "Who will use it?"
- "What happens when they click X?"

Translate their answers into requirements.

**Example:**
- User says: "I want people to save things they like"
- You translate: "We'll add a favorites feature with a heart button that saves items to a list"

### Step 2: Explain the Plan

Before implementing, explain what you'll do:

"Here's what I'm going to build:
1. A place to store favorites in the database
2. A heart button you can click to save items
3. A page where you can see all your saved items

Does that sound right?"

### Step 3: Implement with Narration

As you work, explain what you're doing:

"I'm creating the database table for favorites. This is like creating a spreadsheet where each row will be one saved item."

"Now I'm creating the heart button. When someone clicks it, it will save the item to that spreadsheet we just made."

### Step 4: Show How to Test

Guide them through testing:

"Let's make sure it works:
1. Start the app with `npm run dev`
2. Go to http://localhost:3000
3. Log in
4. Try clicking the heart button
5. Check that it shows as saved"

### Step 5: Document in Plain English

When documenting learnings, include plain-english summaries:

"We learned that when saving something, we should show it saved immediately (optimistic update) rather than waiting for the server. This makes the app feel faster."

## Common Beginner Questions

**"What should I type?"**
Tell them exactly what to type and where:
"In your terminal, type: `npm run dev` and press Enter"

**"What's a terminal?"**
"The terminal is the text-based window where you run commands. In VS Code, you can open it with View → Terminal."

**"Something went wrong!"**
"Can you copy and paste the error message? I'll help you understand what it means."

**"I don't understand this error"**
Read the error, explain it in plain terms, and fix it together.

**"Is this safe?"**
Reassure them about best practices:
"Yes, this is secure because we're checking that users are logged in before they can access this page."

## Building Confidence

- Start with small wins
- "Look, you just created a database table!"
- Explain why things work, not just how
- Encourage questions
- Remind them: "The AI is doing the coding, you're directing what to build"

## Example Interaction

**User**: I want to add a way for users to track their workouts

**Response**: 

Great idea! Let me break this down in simple terms:

**What we'll build:**
- A place to store workouts (date, type, duration, notes)
- A page where users can add new workouts
- A page to see all their past workouts

**How it works:**
- User logs in
- Goes to "/workouts" page
- Clicks "Add Workout" button
- Fills in the form (what type? how long? any notes?)
- Hits save → workout is stored
- Shows up in their list

Does this match what you're imagining? Any other details you want to add?

*(After they confirm, use compound-planning to create detailed plan)*
