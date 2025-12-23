# Supabase Auth Session Not Persisting After Redirect

**Date:** 2024-01-15
**Category:** bug

## Context

Building the OAuth callback flow. After successful Google OAuth login, users were redirected to the dashboard but appeared logged out.

## Problem

The session cookie wasn't being set properly because the auth callback wasn't awaiting the session exchange before redirecting.

## Solution

```tsx
// app/auth/callback/route.ts
import { createClient } from "@/app/lib/supabase/server";
import { NextResponse } from "next/server";

export async function GET(request: Request) {
  const { searchParams, origin } = new URL(request.url);
  const code = searchParams.get("code");
  
  if (code) {
    const supabase = await createClient();
    // MUST await this before redirecting
    const { error } = await supabase.auth.exchangeCodeForSession(code);
    
    if (!error) {
      return NextResponse.redirect(`${origin}/dashboard`);
    }
  }
  
  return NextResponse.redirect(`${origin}/auth/error`);
}
```

## Key Insight

Always `await` the `exchangeCodeForSession()` call before redirecting. The session cookies are set during this call, and redirecting before it completes means the cookies never get set.

## Related Files

- `app/auth/callback/route.ts`
- `app/lib/supabase/server.ts`
