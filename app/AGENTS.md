# App Directory - AGENTS.md

## Structure

```
app/
├── (protected)/     # Auth-required pages (wrapped by middleware)
├── auth/            # Auth flows (login, signup, callback)
├── lib/             # App-specific utilities (Supabase clients)
├── layout.tsx       # Root layout with providers
├── page.tsx         # Landing page (public)
└── globals.css      # Global styles (Tailwind)
```

## Patterns

### Creating New Pages

**Protected pages** (require auth):
```
app/(protected)/dashboard/page.tsx
app/(protected)/settings/page.tsx
```

**Public pages**:
```
app/pricing/page.tsx
app/about/page.tsx
```

### Server Components (Default)

Pages are Server Components by default. Use for:
- Data fetching
- SEO content
- Static content

```tsx
// app/(protected)/dashboard/page.tsx
import { createClient } from "@/app/lib/supabase/server";

export default async function DashboardPage() {
  const supabase = await createClient();
  const { data: user } = await supabase.auth.getUser();
  // Fetch data, render
}
```

### Client Components

Add `"use client"` directive when you need:
- useState, useEffect, event handlers
- Browser APIs
- Interactive UI

```tsx
"use client";

import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```

### Supabase Usage

**Server-side** (pages, route handlers, server actions):
```tsx
import { createClient } from "@/app/lib/supabase/server";
const supabase = await createClient();
```

**Client-side** (components with "use client"):
```tsx
import { createClient } from "@/app/lib/supabase/client";
const supabase = createClient();
```

### UI Components

Use shadcn/ui from `@/components/ui/`:
```tsx
import { Button } from "@/components/ui/button";
import { Card, CardHeader, CardTitle, CardContent } from "@/components/ui/card";
```

Add new shadcn components via:
```bash
npx shadcn@latest add [component-name]
```

### Form Handling

Use Server Actions for forms:
```tsx
// app/(protected)/profile/actions.ts
"use server";

import { createClient } from "@/app/lib/supabase/server";

export async function updateProfile(formData: FormData) {
  const supabase = await createClient();
  // Update logic
}
```

### Loading & Error States

```
app/(protected)/dashboard/
├── page.tsx
├── loading.tsx    # Suspense boundary
└── error.tsx      # Error boundary (must be "use client")
```

## Common Gotchas

- Always `await createClient()` on server (it's async in Next.js 15+)
- Route groups like `(protected)` don't affect the URL path
- Middleware in `middleware.ts` handles session refresh automatically
- Use `redirect()` from `next/navigation` for server-side redirects
