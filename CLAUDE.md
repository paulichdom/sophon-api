# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Sophon API — a NestJS backend implementing the [RealWorld](https://realworld-docs.netlify.app/) spec (a Medium.com-style social blogging platform), plus an AI article-generation feature on top of the spec (via Vercel AI SDK + Gemini).

## Commands

```bash
# install
npm install

# local Postgres (docker-compose, reads DB_* from .env.development)
npm run start:db:dev

# dev server (NODE_ENV=development, watch mode)
npm run start:dev

# build
npm run build

# lint (eslint --fix over src/apps/libs/test)
npm run lint
npm run format          # prettier --write

# unit tests (jest, rootDir=src, matches *.spec.ts)
npm run test
npm run test:watch
npm run test:cov
npm run test:debug      # node --inspect-brk, --runInBand

# run a single unit test file or by name
npx cross-env NODE_ENV=test jest path/to/file.spec.ts
npx cross-env NODE_ENV=test jest -t "test name"

# e2e tests (jest config test/jest-e2e.json, matches *.e2e-spec.ts, needs a running DB)
npm run test:e2e

# TypeORM migrations (dev/prod variants use the matching .env file)
npm run typeorm:dev -- migration:generate src/database/migrations/<Name>
npm run migration:generate:dev
npm run migration:run:dev
npm run migration:revert:dev
```

Requires `.env.development` / `.env.test` / `.env.production` (gitignored, loaded via `ConfigModule.forRoot({ envFilePath: '.env.${NODE_ENV}' })`) with: `DB_TYPE`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`, `COOKIE_KEY`, `PORT`, `LOCAL_CLIENT_ORIGIN`, `SOPHON_CLIENT_ORIGIN`. The AI article-generation feature (`ArticleProvider`, `@ai-sdk/google`) additionally needs a Google Generative AI API key available to the `ai-sdk` provider.

## Architecture

**Module layout**: one NestJS module per domain concept under `src/models/{user,article,profile,role,comment,tag}/`, each with its own `*.module.ts`, `*.controller.ts`, `*.service.ts`, `entities/`, `dto/`. `AppModule` (`src/app.module.ts`) wires these together, registers `ConfigModule`, `TypeOrmModule` (via `TypeOrmConfigService`), `EventEmitterModule`, and applies a global `ValidationPipe` (`whitelist`, `forbidNonWhitelisted`, `transform`) through `APP_PIPE` rather than in `main.ts`, for testability.

**Auth model — session-based, not stateless JWT-in-header despite `@nestjs/jwt` being present**:

- `AuthService.login` issues a JWT, but the actual session is a signed cookie (`cookie-session`, keyed by `COOKIE_KEY`, applied globally in `AppModule.configure()`) carrying `session.userId`.
- `CurrentUserMiddleware` (applied per-request, not per-route) reads `session.userId`, loads the full `User` (with `profile`/`roles`), and attaches it as `req.currentUser`.
- `AuthGuard` (`common/guards/auth.guard.ts`) just checks `request.session.userId` truthiness — it does not itself load the user.
- `@CurrentUser()` param decorator reads `request.currentUser` (populated by the middleware above), so routes that need the user object rely on the middleware having run, not the guard.
- `AdminGuard` checks `request.currentUser.admin`.
- Passwords are hashed with `scrypt` + a random salt, stored as `salt.hash` — duplicated in both `AuthService.register` and `UserService.update`.

**Response shaping**: the `@Serialize(SomeDto)` decorator (`common/interceptors/serialize.interceptor.ts`) wraps a route with a `class-transformer` interceptor that runs the handler's return value through `plainToInstance(dto, data, { excludeExtraneousValues: true })`. DTOs used for output (e.g. `ArticleDto`, `ArticleListDto`) mark exposed fields with `@Expose()`; this is the mechanism for controlling what an entity serializes to over HTTP, not manual field picking in services.

**Domain relationships**: `User` 1–1 `ProfileEntity` (created together in `UserService.create`, alongside default `Role.EDITOR`/`Role.GHOST` roles). `User` self-referencing many-to-many for `following`/`followers` (see `ProfileService.follow`/`unfollow`, which update both sides inside a single `EntityManager.transaction`). `Article` belongs to a `User` (author) and has many-to-many `Tag`s; favoriting is a many-to-many between `User` and `Article`. All entities extend `BaseEntity` (`models/shared/base.entity.ts`) for `id`/`createdAt`/`updatedAt`.

**Database**: Postgres via TypeORM. `TypeOrmConfigService` (`src/config/typeorm.config.ts`) drives runtime config off `NODE_ENV`: `synchronize` is on for everything except production, and `migrationsRun` is true only for `test`/`production`. `src/database/data-source.ts` is the separate `DataSource` used by the TypeORM CLI (`typeorm:dev`/`typeorm:prod` scripts) and loads env vars itself via `dotenv` rather than Nest's `ConfigService`, since it runs outside the Nest app context.

**AI article generation**: `src/models/article/article.provider.ts` (`ArticleProvider`) calls `generateObject` from the `ai` package against Gemini (`@ai-sdk/google`), constrained by a Zod schema in `schemas/generate-article.schema.ts` and a system prompt in `src/ai-sdk/prompts/generate-article.prompt.ts`. Exposed via `POST /articles/generate`, gated by `AuthGuard`. Model IDs are centralized in `src/ai-sdk/models.ts`.

**API surface**: global prefix `api/v1` (set in `main.ts`), Swagger UI mounted at `/api` (`@nestjs/swagger`, `nest-cli.json` has the swagger plugin enabled for decorator inference). CORS is restricted to `LOCAL_CLIENT_ORIGIN`/`SOPHON_CLIENT_ORIGIN` with `credentials: true` (required for the cookie session to work cross-origin).
