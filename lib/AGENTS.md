# Lib Directory - AGENTS.md

## Structure

```
lib/
└── utils.ts    # Shared utilities (cn function for Tailwind)
```

## Patterns

### Adding Utilities

Place shared, reusable functions here. Keep them:
- Pure (no side effects)
- Well-typed
- Tested

### The `cn()` Function

Merge Tailwind classes with proper precedence:

```tsx
import { cn } from "@/lib/utils";

// Basic usage
<div className={cn("p-4 bg-white", isActive && "bg-blue-500")} />

// Override classes
<div className={cn("text-sm", className)} />  // className can override text-sm

// Conditional classes
<div className={cn(
  "base-styles",
  variant === "primary" && "bg-blue-500 text-white",
  variant === "secondary" && "bg-gray-200 text-gray-800",
  disabled && "opacity-50 cursor-not-allowed"
)} />
```

### Common Utility Patterns

```tsx
// Date formatting
export function formatDate(date: Date): string {
  return new Intl.DateTimeFormat("en-US", {
    year: "numeric",
    month: "short",
    day: "numeric",
  }).format(date);
}

// Slug generation
export function slugify(text: string): string {
  return text
    .toLowerCase()
    .replace(/[^\w\s-]/g, "")
    .replace(/\s+/g, "-");
}

// Debounce
export function debounce<T extends (...args: unknown[]) => unknown>(
  fn: T,
  delay: number
): (...args: Parameters<T>) => void {
  let timeoutId: NodeJS.Timeout;
  return (...args) => {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => fn(...args), delay);
  };
}
```

## Adding New Utilities

1. Add function to `lib/utils.ts` (or create a new file for large utilities)
2. Export with proper TypeScript types
3. Add tests in corresponding `.test.ts` file
4. Use the `@/lib/` import alias
