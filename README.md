# Acquisition API

Acquisition is a Node.js backend API for user authentication and account management. It uses Express, PostgreSQL/Supabase, Drizzle ORM, JWT cookies, and Arcjet security middleware.

## Features

- User sign-up, sign-in, and sign-out
- JWT-based authentication with protected user routes
- Role-based authorization for administrative actions
- PostgreSQL access through Drizzle ORM and the `postgres` client
- Supabase Cloud and Supabase Local development support
- Security headers with Helmet
- Request logging with Morgan and Winston
- Arcjet bot detection, shielding, and rate limiting
- Docker images and Docker Compose workflows

## Technology stack

- Node.js 20+
- Express 5
- PostgreSQL / Supabase
- Drizzle ORM and Drizzle Kit
- Jest and Supertest
- Docker and Docker Compose

## Project structure

```text
src/
├── app.js                 # Express application and route registration
├── index.js               # Loads environment variables and starts the server
├── server.js              # HTTP server entrypoint
├── config/                # Database, logger, and Arcjet configuration
├── controllers/           # Request handlers
├── middleware/            # Authentication and security middleware
├── models/                # Database schema definitions
├── routes/                # API route declarations
├── services/              # Business logic and integrations
├── utils/                 # Shared utilities, including JWT and cookies
└── validations/           # Request validation schemas

drizzle/                  # Generated SQL migrations
scripts/dev.sh            # Supabase Local + development workflow
scripts/prod.sh           # Production migration and Docker deployment workflow
Dockerfile                # Development and production image targets
docker-compose.dev.yml    # Development container configuration
docker-compose.prod.yml   # Production container configuration
```

## Prerequisites

- Node.js 20 or newer
- npm
- Docker Desktop with Docker Compose
- Supabase CLI for the local Supabase workflow

## Configuration

Environment files are intentionally ignored by Git. Create the required files locally:

- `.env.development` for local development
- `.env.production` for production deployment

Use the following variables:

```env
NODE_ENV=development
PORT=3000
HOST=0.0.0.0
LOG_LEVEL=debug

DATABASE_URL=postgres://user:password@host:5432/database
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your-publishable-key

JWT_SECRET=replace-with-a-long-random-secret
ARCJET_KEY=your-arcjet-key
```

Never commit real credentials, service-role keys, database URLs, or JWT secrets. Production should use `NODE_ENV=production` and a Supabase Cloud database URL.

## Install dependencies

```bash
npm ci
```

## Run locally without Docker

Start the API with Node's watch mode:

```bash
npm run dev
```

Start the production-style process:

```bash
npm start
```

The API listens on `http://localhost:3000` by default.

## Run with Docker

### Development

The development workflow starts Supabase Local, checks that its PostgreSQL port is available, applies Drizzle migrations, and starts the application container:

```bash
npm run dev:docker
```

The script requires `.env.development`, Docker, and the Supabase CLI. It refuses to run migrations unless `DATABASE_URL` points to a local database.

Useful commands:

```bash
docker compose -f docker-compose.dev.yml logs -f app
docker compose -f docker-compose.dev.yml down
supabase stop
```

### Production

The production workflow loads `.env.production`, verifies that migrations target Supabase Cloud, asks for confirmation before changing production data, runs migrations, and starts the production container:

```bash
npm run prod:docker
```

Useful commands:

```bash
docker compose -f docker-compose.prod.yml ps
docker compose -f docker-compose.prod.yml logs -f app
docker compose -f docker-compose.prod.yml down
```

The production image runs as a non-root user and includes a health check at `/health`.

## Database migrations

Generate a migration after changing the schema:

```bash
npm run db:generate
```

Apply committed migrations:

```bash
npm run db:migrate
```

Open Drizzle Studio:

```bash
npm run db:studio
```

Review the target `DATABASE_URL` before running migrations. The development and production helper scripts include environment safety checks.

## API endpoints

### General

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Basic service response |
| `GET` | `/health` | Health check with status, timestamp, and uptime |
| `GET` | `/api` | API status response |

### Authentication

| Method | Endpoint | Authentication |
|---|---|---|
| `POST` | `/api/auth/sign-up` | Public |
| `POST` | `/api/auth/sign-in` | Public |
| `POST` | `/api/auth/sign-out` | Public |

### Users

| Method | Endpoint | Authentication |
|---|---|---|
| `GET` | `/api/users` | Authenticated |
| `GET` | `/api/users/:id` | Authenticated |
| `PUT` | `/api/users/:id` | Authenticated |
| `DELETE` | `/api/users/:id` | Admin |

Requests that do not match a route return a JSON 404 response.

## Testing and quality checks

Run the test suite:

```bash
npm test
```

Run linting:

```bash
npm run lint
```

Check formatting:

```bash
npm run format:check
```

Apply formatting:

```bash
npm run format
```

## Docker validation

Validate both Compose files without starting services:

```bash
docker compose -f docker-compose.dev.yml config
docker compose -f docker-compose.prod.yml config
```

Build an image:

```bash
docker build --target development -t acquisition-dev .
docker build --target production -t acquisition-prod .
```