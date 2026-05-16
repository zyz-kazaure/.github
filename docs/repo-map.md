# Repo Map

This file explains where code belongs.

## Areas

| Area | Folder | Owns |
|---|---|---|
| App shell | `src/app` | routes, layouts, app-level setup |
| Features | `src/features` | user-facing product areas |
| UI | `src/components/ui` | reusable buttons, inputs, modals, display components |
| Layout | `src/components/layout` | headers, sidebars, page structure |
| Services | `src/services` | API calls, database access, external integrations |
| Lib | `src/lib` | shared helpers and utilities |
| Types | `src/types` | shared TypeScript types |
| Tests | `tests` | test coverage |

## Rules

1. Find the existing owner before adding new code.
2. Prefer editing or replacing existing code over adding a parallel version.
3. If code is replaced, remove the old implementation in the same PR.
4. Do not create `new`, `old`, `final`, `v2`, or `backup` files.
5. If the correct location is unclear, update this file before adding the code.

## Change Flow

Issue → Scoped → Existing Code Found → Building → Cleanup → Testing → PR → Done
