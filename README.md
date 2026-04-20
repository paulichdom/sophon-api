# Sophon API

A RESTful backend for a social blogging platform (Medium.com clone), built on the [RealWorld](https://github.com/gothinkster/realworld) spec. Features article management, user profiles, follow/unfollow, favorites, comments, tags, and AI-assisted article generation via Google Gemini.

## Tech Stack

- **Framework:** NestJS (TypeScript)
- **Database:** PostgreSQL + TypeORM
- **Auth:** Cookie-session + JWT
- **AI:** Vercel AI SDK + Google Gemini 2.0 Flash
- **Docs:** Swagger (auto-generated)

## Prerequisites

- Node.js >= 20
- Docker (for local PostgreSQL)

## Getting Started

**1. Install dependencies**

```bash
npm install
```

**2. Configure environment**

Copy `.env.development` and fill in your values. Required variables:

```env
NODE_ENV=development
PORT=3010

DB_TYPE=postgres
DB_NAME=
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=
DB_PASSWORD=

COOKIE_KEY=
JWT_SECRET=
GOOGLE_GENERATIVE_AI_API_KEY=

LOCAL_CLIENT_ORIGIN=http://localhost:5173
SOPHON_CLIENT_ORIGIN=
```

**3. Start the database**

```bash
npm run start:db:dev
```

**4. Start the server**

```bash
npm run start:dev
```

The API is available at `http://localhost:3010/api/v1`.  
Swagger UI is at `http://localhost:3010/api`.

## Scripts

| Script | Description |
|---|---|
| `npm run start:dev` | Start in watch mode (development) |
| `npm run build` | Compile to `dist/` |
| `npm run start:prod` | Run compiled production build |
| `npm run lint` | Lint and auto-fix |
| `npm run test` | Run unit tests |
| `npm run test:e2e` | Run end-to-end tests |
| `npm run test:cov` | Run tests with coverage report |

## Database Migrations

```bash
# Generate a new migration
npm run migration:generate:dev -- src/database/migrations/MigrationName

# Apply pending migrations
npm run migration:run:dev

# Revert the last migration
npm run migration:revert:dev
```

> In development, `synchronize: true` is active — migrations are not required locally. Migrations run automatically in test and production environments.

## API Overview

All endpoints are prefixed with `/api/v1`.

| Resource | Base path |
|---|---|
| Users / Auth | `/api/v1/users` |
| Profiles | `/api/v1/profiles` |
| Articles | `/api/v1/articles` |
| Comments | `/api/v1/articles/:slug/comments` |
| Tags | `/api/v1/tags` |
| Roles | `/api/v1/roles` |

## License

UNLICENSED — private project.
