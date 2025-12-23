# Database Directory - AGENTS.md

## Structure

```
db/
├── schema.ts    # Drizzle schema definitions
└── index.ts     # Database client export
```

## Patterns

### Defining Tables

```tsx
// db/schema.ts
import { pgTable, uuid, text, timestamp } from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: uuid("id").primaryKey().defaultRandom(),
  email: text("email").notNull().unique(),
  name: text("name"),
  createdAt: timestamp("created_at").defaultNow().notNull(),
  updatedAt: timestamp("updated_at").defaultNow().notNull(),
});

// Infer types from schema
export type User = typeof users.$inferSelect;
export type NewUser = typeof users.$inferInsert;
```

### Common Column Types

```tsx
import {
  pgTable,
  uuid,
  text,
  varchar,
  integer,
  boolean,
  timestamp,
  jsonb,
} from "drizzle-orm/pg-core";

// UUID primary key (recommended)
id: uuid("id").primaryKey().defaultRandom(),

// Text fields
name: text("name"),
email: text("email").notNull().unique(),
description: text("description"),

// Limited length
slug: varchar("slug", { length: 255 }).notNull(),

// Numbers
count: integer("count").default(0),

// Booleans
isActive: boolean("is_active").default(true),

// Timestamps
createdAt: timestamp("created_at").defaultNow().notNull(),
updatedAt: timestamp("updated_at").defaultNow().notNull(),

// JSON
metadata: jsonb("metadata").$type<{ key: string }>(),
```

### Relations

```tsx
import { relations } from "drizzle-orm";

export const posts = pgTable("posts", {
  id: uuid("id").primaryKey().defaultRandom(),
  authorId: uuid("author_id").references(() => users.id).notNull(),
  title: text("title").notNull(),
});

export const postsRelations = relations(posts, ({ one }) => ({
  author: one(users, {
    fields: [posts.authorId],
    references: [users.id],
  }),
}));

export const usersRelations = relations(users, ({ many }) => ({
  posts: many(posts),
}));
```

### Querying

```tsx
import { db } from "@/db";
import { users, posts } from "@/db/schema";
import { eq, and, desc } from "drizzle-orm";

// Select all
const allUsers = await db.select().from(users);

// Select with filter
const user = await db.select().from(users).where(eq(users.id, id));

// Select with relations
const userWithPosts = await db.query.users.findFirst({
  where: eq(users.id, id),
  with: { posts: true },
});

// Insert
const [newUser] = await db.insert(users).values({ email }).returning();

// Update
await db.update(users).set({ name }).where(eq(users.id, id));

// Delete
await db.delete(users).where(eq(users.id, id));
```

## Workflow

### Adding New Tables

1. Define table in `db/schema.ts`
2. Generate migration: `npm run db:generate`
3. Apply migration: `npm run db:migrate`

### Quick Schema Push (Development)

Skip migrations for rapid iteration:
```bash
npm run db:push
```

## Common Gotchas

- Always export types: `export type X = typeof table.$inferSelect`
- Use `.returning()` to get inserted/updated rows
- Relations require both the table definition AND the relations definition
- UUID is preferred over serial for primary keys (better for distributed systems)
- Remember to run `db:generate` after schema changes
