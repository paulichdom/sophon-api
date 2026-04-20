# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Sophon API is a NestJS-based backend implementing the [RealWorld](https://github.com/gothinkster/realworld) spec — a Medium.com-style social blogging platform. It uses PostgreSQL (via TypeORM), cookie-session authentication, JWT tokens, and Google Gemini for AI article generation.

## Commands

```bash
# Start the PostgreSQL database (Docker required)
npm run start:db:dev

# Run in development watch mode
npm run start:dev

# Build for production
npm run build

# Lint and auto-fix
npm run lint

# Run unit tests (NODE_ENV=test)
npm run test

# Run a single test file
npm run test -- --testPathPattern=article.service

# Run tests in watch mode
npm run test:watch

# Run e2e tests
npm run test:e2e

# Generate a TypeORM migration
npm run migration:generate:dev -- src/database/migrations/MigrationName

# Run pending migrations
npm run migration:run:dev

# Revert the last migration
npm run migration:revert:dev
```

Swagger UI is available at `http://localhost:3010/api` in development. All routes are prefixed with `/api/v1`.

## Environment Configuration

The app loads `.env.{NODE_ENV}` at startup (e.g. `.env.development`, `.env.test`, `.env.production`). Required variables:

- `DB_TYPE`, `DB_NAME`, `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`
- `COOKIE_KEY` — signs the cookie session
- `JWT_SECRET`
- `GOOGLE_GENERATIVE_AI_API_KEY` — for AI article generation
- `LOCAL_CLIENT_ORIGIN`, `SOPHON_CLIENT_ORIGIN` — CORS allowed origins
- `PORT` (default 3000; dev uses 3010)

In **test** and **production** environments, `migrationsRun: true` and `synchronize: false`. In **development**, `synchronize: true` (schema auto-synced, no migrations needed).

## Architecture

### Module Structure

Domain logic lives in `src/models/`, each with a standard NestJS module layout:

```
src/
  auth/           # AuthService (registration + login logic, password hashing)
  ai-sdk/         # AI model constants and prompts
  common/
    guards/       # AuthGuard (session), AdminGuard
    interceptors/ # SerializeInterceptor
    constants/
  config/         # TypeOrmConfigService
  database/
    data-source.ts       # DataSource for TypeORM CLI
    migrations/          # All schema migrations
  models/
    shared/base.entity.ts  # BaseEntity with id, createdAt, updatedAt
    user/
    article/
    profile/
    role/
    comment/
    tag/
```

### Authentication Flow

Authentication is **session-based** (cookie-session), not JWT-only:

1. On login/register, `session.userId` is set.
2. `CurrentUserMiddleware` runs globally on every request, looks up `session.userId`, and attaches the `User` to `req.currentUser`.
3. `AuthGuard` simply checks that `req.session.userId` is truthy.
4. The `@CurrentUser()` decorator reads `req.currentUser` in controllers.
5. JWT tokens are also issued on login and returned in the response body (used by clients as a Bearer token alternative), but the session is the primary auth mechanism server-side.

### Response Serialization

Controllers use `@Serialize(SomeDto)` (defined in `src/common/interceptors/serialize.interceptor.ts`) to control response shape. This wraps `SerializeInterceptor` which calls `plainToInstance(dto, data, { excludeExtraneousValues: true })`. DTOs use `@Expose()` from `class-transformer` to whitelist fields.

### Data Model Relationships

- `User` ↔ `ProfileEntity`: 1:1 (`@JoinColumn` on User). Profile holds `username`, `bio`, `image`. Username is stored on both `User.username` and `ProfileEntity.username` and must be kept in sync.
- `User` → `Article[]`: 1:many (author relationship).
- `User` ↔ `Article`: many-to-many favorites (`user_favorited_articles` join table).
- `User` ↔ `User`: self-referential many-to-many follow/unfollow (`user_followers` join table, managed via TypeORM transactions in `ProfileService`).
- `Article` ↔ `Tag`: many-to-many (`article_tags`). Tags are created or reused by name (lowercased + trimmed).
- `Article` → `CommentEntity[]`: 1:many with cascade delete.
- `User` ↔ `RoleEntity`: many-to-many (`user_roles`), eager-loaded.

### AI Article Generation

`ArticleProvider` (`src/models/article/article.provider.ts`) uses the Vercel AI SDK (`ai`) with `@ai-sdk/google` to call Gemini 2.0 Flash and generate a structured article object validated against a Zod schema (`src/models/article/schemas/generate-article.schema.ts`).
