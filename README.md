# Full-Stack Learning Notes

Full-stack development learning notes from real project work — covering React, NestJS, TypeScript, and the modern web development toolchain.

## Contents

### [Frontend-Backend Handbook](./frontend-backend-handbook.md)

A comprehensive guide compiled from hands-on ticket work (LQ-26, LQ-105, LQ-141), covering 14 topics with concept explanations, annotated code examples, and real application scenarios.

| # | Topic | Key Concepts |
|---|-------|-------------|
| 1 | Project Architecture | Monorepo, Turborepo, pnpm workspaces, frontend-backend collaboration |
| 2 | TypeScript Basics | Type annotations, destructuring, generics, type inference |
| 3 | Zod (Runtime Validation) | Schema definition, `safeParse`, `coerce`, `refine`, shared schemas |
| 4 | React Core Concepts | Components, `useState`, `useEffect`, `forwardRef`, conditional rendering |
| 5 | React Router | Route config, nested routes, `<Outlet />`, breadcrumbs |
| 6 | TanStack Query | `useQuery`, `useMutation`, `invalidateQueries`, cache management |
| 7 | react-hook-form | `useForm`, `zodResolver`, `FormField`, form submission with mutations |
| 8 | apiFetch (HTTP Client) | JWT injection, 401 refresh, JSON parsing, response envelope extraction |
| 9 | NestJS Architecture | Modules, Controllers, Services, decorators, dependency injection |
| 10 | TypeORM Entities | Entity definition, naming conventions, three-artifact rule |
| 11 | Database Migrations | Auto-generated migrations, up/down pattern, migration pitfalls |
| 12 | Testing | Vitest, React Testing Library, Jest, mocking, coverage requirements |
| 13 | Git Workflow | Branch strategy, commit conventions, merge conflict resolution |
| 14 | CI/CD Pipeline | GitHub Actions, lint/type-check/test/coverage, self-hosted runners |

### [File Upload Deep Dive](./file-upload-deep-dive.md)

A deep dive into building a full-stack file upload feature with S3 presigned URLs, compiled from the Single File Upload Flow ticket.

| # | Topic | Key Concepts |
|---|-------|-------------|
| 1 | S3 & Presigned URLs | S3/MinIO, presigned upload flow (3-step), fileKey, document registration |
| 2 | TypeScript `Record` | `Record<K, V>`, utility types comparison (`Partial`, `Pick`, `Omit`) |
| 3 | MIME Types | MIME ↔ extension mapping, browser `file.type`, `<input accept>` |
| 4 | Zod Advanced | `.refine()`, `z.nativeEnum()`, `safeParse` vs `parse`, `z.infer` |
| 5 | Barrel Exports | `index.ts` pattern, monorepo package consumption, `.js` extension |
| 6 | NestJS DI — Symbol | `@Inject(Symbol)`, interface injection, `@Global()` modules |
| 7 | Atomic DB Updates | `createQueryBuilder`, SQL expression in `.set()`, race condition prevention |
| 8 | NestJS Guards & Roles | `@UseGuards`, `@Roles`, hierarchy-based RolesGuard, `@CurrentUser` |
| 9 | NestJS Modules | `forFeature`, `imports`/`providers`/`exports`, AppModule registration |
| 10 | TanStack Query Mutations | `mutate` vs `mutateAsync`, `invalidateQueries`, orchestrating multi-step |
| 11 | XHR vs fetch | Upload progress tracking, `xhr.upload.progress`, Promise wrapping |
| 12 | Drag and Drop | `dragover`/`dragleave`/`drop`, `preventDefault`, hidden file input + ref |
| 13 | Frontend RBAC | Conditional rendering, `&&` short-circuit, dual protection (UI + API) |
| 14 | Testing Tricks | `overrideGuard`, `vi.hoisted`, `getByRole` vs `queryByRole` |

## Tech Stack Covered

- **Frontend:** React 19, Vite, Tailwind CSS 4, TanStack Query v5, react-hook-form, Zustand, shadcn/ui
- **Backend:** NestJS 11, TypeORM, PostgreSQL, Zod validation
- **Tooling:** TypeScript, pnpm, Turborepo, Vitest, Jest, GitHub Actions

## About

These notes are written in Chinese (Simplified) with English code examples and technical terms. They are designed to be beginner-friendly, explaining each concept from scratch with real-world code from an actual SaaS project.
