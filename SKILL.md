---
description: Code quality standards — function design, reusability, error handling, and TypeScript best practices
globs: "**/*.ts,**/*.js"
alwaysApply: false
---

# Code Quality Standards

## Function Size & Decomposition

- Keep methods short and focused. A method that exceeds roughly 40 lines is a signal to decompose it into smaller, well-named helpers.
- Each function should do exactly one thing. If you find yourself describing it as "X and Y", split it into two functions.
- Extract conditionally-executed blocks into named private helpers rather than leaving them as inline bodies inside a longer method. The calling site should read like plain English.
- When a `switch` or branching block has many non-trivial cases, delegate each case to its own method or use a lookup/strategy pattern rather than growing the block inline.

## Reusability & DRY

- Before writing a new helper, search the codebase for existing utilities — the logic you need may already exist in a shared service or utility module.
- Any logic used in two or more places must be extracted to a shared location:
  - Generic helpers (string, date, ID manipulation) belong in a general-purpose utility layer.
  - Domain-specific shared logic belongs in a dedicated shared module.
- Never duplicate query-building, data-transformation, or mapping patterns. Establish a consistent pattern and reuse it.
- Array and collection transformations that appear in multiple places should become named utility functions.

## Error Handling

- Let errors propagate to the application's global error handler unless you have a specific, intentional recovery strategy at that call site.
- Use error suppression only for non-critical side-effects (alerts, analytics, cache warming) that must not interrupt the main execution flow.
- Never silently swallow errors with empty catch blocks. At minimum, log them.
- Log errors with structured context — include relevant identifiers (entity IDs, user IDs, method name) so logs are actionable. Avoid string concatenation in log calls; pass structured objects.
- Use your project's designated logger consistently. Never use `console.log` in production code.

## TypeScript Strictness

- Avoid `any`. Use proper types, interfaces, or generics. If a prototype genuinely requires `any`, mark it with a `// TODO: type this` comment.
- All public service methods must have explicit return type annotations.
- Mark injected dependencies as `readonly` in constructors.
- Prefer `const` over `let`. Use `let` only when reassignment is genuinely required.
- Use optional chaining (`?.`) and nullish coalescing (`??`) instead of verbose manual null or undefined checks.
- Use the project's shared enum definitions for all status values, types, and other constants. Never hardcode magic strings or numbers inline.

## Naming

- Name things by their role and layer. Be consistent with the conventions already established in the codebase — services, repositories, controllers, and components should all follow the same pattern.
- Method names should start with a verb that describes the action (`get`, `create`, `assign`, `send`).
- Boolean-returning methods should use a predicate prefix (`is*`, `has*`, `should*`, `can*`).
- File names should reflect the domain and layer they belong to, using a consistent separator (e.g. `orders.service.ts`, `orders.repository.ts`).

## Code Organization Within a File

1. Imports — grouped by origin (framework, third-party, internal), separated by blank lines.
2. Class decorator.
3. Constructor with dependency injection.
4. Public methods first, then private helpers.
5. Keep related methods adjacent to each other — a reader should not have to scroll past unrelated code to understand a flow.