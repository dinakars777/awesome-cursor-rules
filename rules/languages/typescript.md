# TypeScript Rules

Cursor rules for TypeScript projects with strict typing and modern patterns.

## General Principles

- Use TypeScript strict mode
- Prefer interfaces over types for objects
- Use const assertions where appropriate
- Leverage utility types (Partial, Pick, Omit, etc.)
- Avoid `any` - use `unknown` if type is truly unknown

## Type Definitions

```typescript
// Good: Clear interface definitions
interface User {
  id: string;
  name: string;
  email: string;
  createdAt: Date;
}

// Good: Use utility types
type PartialUser = Partial<User>;
type UserWithoutEmail = Omit<User, 'email'>;

// Bad: Using any
const user: any = { id: 1, name: "John" };
```

## Function Typing

```typescript
// Good: Explicit return types
function getUser(id: string): Promise<User | null> {
  return db.users.findById(id);
}

// Good: Generic functions
function identity<T>(value: T): T {
  return value;
}

// Bad: Implicit any
function process(data) {
  return data.map(item => item.value);
}
```

## Modern TypeScript Features

```typescript
// Good: Const assertions
const routes = ['/', '/about', '/contact'] as const;
type Route = typeof routes[number]; // '/' | '/about' | '/contact'

// Good: Template literal types
type HTTPMethod = 'GET' | 'POST' | 'PUT' | 'DELETE';
type Endpoint = `/${string}`;
type APIRoute = `${HTTPMethod} ${Endpoint}`;

// Good: Satisfies operator (TS 4.9+)
const config = {
  host: 'localhost',
  port: 3000,
} satisfies Config;
```

## What to Avoid

- ❌ Using `any` type
- ❌ Type assertions without good reason: `as SomeType`
- ❌ Non-null assertions: `value!`
- ❌ Disabling strict mode
- ❌ Ignoring TypeScript errors with `@ts-ignore`

## Example .cursorrules

```
# TypeScript Project Rules

## TypeScript Configuration
- Use strict mode (all strict flags enabled)
- Target ES2022 or later
- Use "moduleResolution": "bundler"
- Enable "noUncheckedIndexedAccess"

## Type Definitions
- Prefer interfaces for object shapes
- Use type for unions, intersections, primitives
- Always define return types for functions
- Use generics for reusable code
- Avoid any - use unknown if type is uncertain

## Code Patterns
- Use const assertions for literal types
- Leverage utility types (Partial, Pick, Omit, etc.)
- Use template literal types for string patterns
- Use satisfies operator for type checking
- Prefer readonly for immutable data

## Naming Conventions
- Interfaces: PascalCase (User, UserProfile)
- Types: PascalCase (UserId, APIResponse)
- Enums: PascalCase (UserRole, Status)
- Type parameters: Single uppercase letter or PascalCase (T, TData)

## Error Handling
- Use discriminated unions for result types
- Type errors explicitly
- Use type guards for narrowing

## What NOT to do
- Don't use any type
- Don't use @ts-ignore (use @ts-expect-error with explanation)
- Don't use non-null assertions (!) unless absolutely necessary
- Don't disable strict mode
- Don't use var (use const/let)
```
