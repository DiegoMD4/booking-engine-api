# AGENTS.md

## Hard rules (user-imposed)

- **No code changes without explicit authorization.** Do not create, edit, delete, move or generate any project file (source, config, tests, docs, scripts) unless the user has explicitly approved that specific change. Default to read-only: investigate, propose a plan or diff, and wait for approval before touching anything.
- **No commits or pushes without permission.** Never run `git commit`, `git push`, `git merge`, `git rebase`, `git reset`, or create branches/tags unless the user explicitly asks in that turn. Read-only git (`status`, `diff`, `log`, `show`) is allowed.

## Stack & version pins

- NestJS 11 + TypeScript, emitted as **CommonJS**, on Node **20.19.0** (`.nvmrc`, `engines >=20.19.0`). Jest 30 here cannot `require()` ESM-only packages below Node 24.9.
- Keep `@nestjs/swagger` on **11.x** and `@nestjs/config` on **4.x**:
  - `npm i @nestjs/swagger` resolves v12, which peer-requires Nest 12.
  - `@nestjs/config@latest` is v12, ESM-only; e2e then fails with `Must use import to load ES Module`.
- TypeScript runs with `strictNullChecks` + `noImplicitAny` (no blanket `"strict": true`). Keep `isolatedModules`/`module: nodenext` in mind.

## Commands

```bash
npm run start:dev                    # watch server, PORT from .env (default 3000)
npm run build                        # nest build -> dist/ (deletes dist first)
npm run lint                         # eslint --fix: rewrites files
npx tsc --noEmit -p tsconfig.json    # typecheck (no npm script exists)
npm test                             # unit specs colocated in src/**/*.spec.ts
npm test -- app.controller.spec.ts   # one spec file
npm test -- -t "getHello"            # one test by name
npm run test:e2e                     # separate config: test/jest-e2e.json
```

## Runtime wiring (easy to break)

- `src/main.ts` is the only place that sets the global prefix `/api` and mounts Swagger at `/api/docs` (JSON at `/api/docs-json`). Swagger **requires `useGlobalPrefix: true`**; without it the docs 404 despite the prefix.
- E2E tests bootstrap `AppModule` directly and therefore bypass `main.ts`: no `/api` prefix, no Swagger. The current e2e asserts `GET /`. If you add global pipes/filters/interceptors in `main.ts`, mirror them in tests or extract a shared `configureApp(app)`.
- `.env` is gitignored; create it with `cp .env.example .env`. `ConfigModule.forRoot({ isGlobal: true })` loads it; `main.ts` falls back to port 3000.

## Conventions & state

- Domain modules live in `src/<domain>/` and are registered in `AppModule.imports`; unit specs sit next to the code, e2e tests in `test/`.
- Only the base `AppModule` exists: no database, auth, `class-validator`/`ValidationPipe`, or config schema yet. Add them explicitly rather than assuming they are wired.
- API-facing text (Swagger descriptions, README) is Spanish; code identifiers are English.
