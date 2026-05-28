# Real Estate CRM — Phased Development Plan

> Project: 197-real-estate-crm · Created: 2026-05-25
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | TypeScript | Full-stack coverage (API + frontend + mobile via React Native); strong typing prevents data model drift; first-class OpenAPI codegen support; largest CRM developer ecosystem (HubSpot, Salesforce SDKs) is JS/TS-native |
| API framework | Fastify | Fastest Node.js HTTP framework; native OpenAPI/JSON Schema support via `@fastify/swagger`; plugin architecture maps cleanly to domain modules; built-in request validation |
| Database | PostgreSQL 16 | JSONB for flexible MLS data (1,700+ RESO fields); GIN indexes for search preferences and tag arrays; GiST for geospatial property queries; Row-Level Security for multi-tenancy; `gen_random_uuid()` for distributed ID generation |
| ORM / query builder | Drizzle ORM | Type-safe SQL with zero runtime overhead; generates migrations from schema; JSONB column support; avoids the N+1 pitfalls of active-record ORMs |
| Migration tool | Drizzle Kit | Integrated with Drizzle ORM; generates SQL migration files; supports push-based development for rapid iteration |
| Task queue | BullMQ (Redis-backed) | Handles async workloads: speed-to-lead auto-response, MLS sync polling, AI scoring jobs, drip campaign scheduling; delayed jobs, retries, and rate limiting built-in |
| Cache / pub-sub | Redis 7 | Session store, API rate limiting, real-time WebSocket pub-sub for live pipeline updates, BullMQ backing store |
| Frontend | Next.js 15 (App Router) | React Server Components for data-heavy dashboards; server actions reduce API surface; built-in auth patterns; excellent mobile-responsive defaults |
| UI component library | shadcn/ui + Tailwind CSS | Unstyled primitives allow CRM-specific design system; Kanban board, data tables, and timeline components without vendor lock-in |
| Mobile | React Native + Expo | Code sharing with web frontend via shared TypeScript types and API client; Expo EAS for iOS/Android builds |
| AI / LLM | Anthropic Claude API (claude-sonnet-4-20250514) | Best-in-class structured output for contract review and NLQ parsing; prompt caching reduces cost for repeated schema context; tool use for CRM actions |
| Email delivery | Resend | Developer-first API; React Email for template rendering; webhook callbacks for open/click tracking; generous free tier |
| SMS delivery | Twilio | Industry standard; two-way SMS; TCPA compliance features (opt-out handling); consent receipt webhook |
| File storage | S3-compatible (MinIO self-hosted / AWS S3 cloud) | Transaction documents, property photos, call recordings; presigned URLs for secure direct uploads |
| Authentication | Lucia Auth + Oslo | Lightweight, framework-agnostic; session-based (no JWT complexity); OAuth 2.0 provider support for SSO; PKCE for mobile |
| Containerisation | Docker + Docker Compose | Self-hosted deployment target; compose for local dev with PostgreSQL, Redis, MinIO |
| Testing framework | Vitest | Fast, ESM-native, compatible with Vite/Next.js; built-in mocking; coverage reporting |
| E2E testing | Playwright | Cross-browser; network interception for API mocking; mobile viewport testing |
| Code quality | ESLint + Prettier + TypeScript strict mode | Standard toolchain; `typescript-eslint` with strict rules; Prettier for formatting |
| Package manager | pnpm | Workspace support for monorepo; strict dependency resolution; disk-efficient |
| API documentation | OpenAPI 3.1 via `@fastify/swagger` | Auto-generated from route schemas; Scalar for interactive docs; client SDK generation via `openapi-typescript` |
| Monorepo tool | Turborepo | pnpm workspace orchestration; parallel task execution; remote caching |

### Project Structure

```
real-estate-crm/
├── package.json                          # pnpm workspace root
├── turbo.json                            # Turborepo config
├── docker-compose.yml                    # PostgreSQL, Redis, MinIO, API, web
├── Dockerfile.api                        # API server image
├── Dockerfile.web                        # Next.js web image
├── .env.example
├── packages/
│   ├── db/                               # Drizzle schema, migrations, seed
│   │   ├── src/
│   │   │   ├── schema/                   # Table definitions by domain
│   │   │   │   ├── organisations.ts
│   │   │   │   ├── users.ts
│   │   │   │   ├── contacts.ts
│   │   │   │   ├── properties.ts
│   │   │   │   ├── pipelines.ts
│   │   │   │   ├── deals.ts
│   │   │   │   ├── transactions.ts
│   │   │   │   ├── communications.ts
│   │   │   │   ├── campaigns.ts
│   │   │   │   ├── activities.ts
│   │   │   │   ├── consents.ts
│   │   │   │   ├── lead-routing.ts
│   │   │   │   └── audit.ts
│   │   │   ├── migrations/
│   │   │   ├── seed.ts
│   │   │   └── index.ts                  # Re-exports all schemas
│   │   ├── drizzle.config.ts
│   │   └── package.json
│   ├── shared/                           # Shared types, utils, constants
│   │   ├── src/
│   │   │   ├── types/                    # Domain types (Contact, Deal, Property, etc.)
│   │   │   ├── constants/                # Pipeline stages, lead sources, etc.
│   │   │   ├── validators/               # Zod schemas for API validation
│   │   │   └── utils/                    # Date helpers, phone formatters, etc.
│   │   └── package.json
│   └── ai/                               # AI service layer
│       ├── src/
│       │   ├── lead-scoring/
│       │   ├── nlq/                      # Natural language query engine
│       │   ├── contract-review/
│       │   ├── message-drafting/
│       │   └── prompts/                  # Prompt templates
│       └── package.json
├── apps/
│   ├── api/                              # Fastify API server
│   │   ├── src/
│   │   │   ├── server.ts                 # Fastify instance, plugin registration
│   │   │   ├── plugins/                  # Auth, rate-limit, multi-tenancy, error handling
│   │   │   ├── routes/
│   │   │   │   ├── auth/
│   │   │   │   ├── contacts/
│   │   │   │   ├── properties/
│   │   │   │   ├── deals/
│   │   │   │   ├── transactions/
│   │   │   │   ├── communications/
│   │   │   │   ├── campaigns/
│   │   │   │   ├── activities/
│   │   │   │   ├── pipelines/
│   │   │   │   ├── lead-routing/
│   │   │   │   ├── ai/
│   │   │   │   ├── mls/
│   │   │   │   └── webhooks/
│   │   │   ├── services/                 # Business logic layer
│   │   │   ├── jobs/                     # BullMQ job processors
│   │   │   └── middleware/
│   │   ├── test/
│   │   └── package.json
│   ├── web/                              # Next.js frontend
│   │   ├── src/
│   │   │   ├── app/
│   │   │   │   ├── (auth)/               # Login, register, forgot password
│   │   │   │   ├── (dashboard)/          # Authenticated layout
│   │   │   │   │   ├── contacts/
│   │   │   │   │   ├── pipeline/
│   │   │   │   │   ├── properties/
│   │   │   │   │   ├── transactions/
│   │   │   │   │   ├── campaigns/
│   │   │   │   │   ├── analytics/
│   │   │   │   │   └── settings/
│   │   │   │   └── layout.tsx
│   │   │   ├── components/
│   │   │   │   ├── ui/                   # shadcn/ui primitives
│   │   │   │   ├── contacts/
│   │   │   │   ├── pipeline/
│   │   │   │   ├── properties/
│   │   │   │   └── shared/
│   │   │   ├── hooks/
│   │   │   ├── lib/                      # API client, auth helpers
│   │   │   └── styles/
│   │   └── package.json
│   └── mobile/                           # React Native / Expo
│       ├── src/
│       ├── app.json
│       └── package.json
└── scripts/
    ├── mls-sync.ts                       # RESO Web API sync script
    └── seed-demo.ts                      # Demo data seeder
```

---

## Phase 1: Foundation — Project Scaffolding & Database Schema

### Purpose
Establish the monorepo structure, configure all tooling, implement the database schema, and create the Docker Compose development environment. After this phase, developers can run `pnpm dev` and have a fully functional local stack with PostgreSQL, Redis, and an API server returning health checks. The database schema implements Data Model Suggestion 3 (Hybrid Relational + JSONB), chosen for its balance of relational integrity on core fields, JSONB flexibility for jurisdiction-specific and MLS data, and lower table count (17 tables vs 35 in full normalisation), which accelerates MVP delivery.

### Tasks

#### 1.1 — Monorepo Scaffolding

**What**: Initialise the pnpm workspace, Turborepo config, ESLint, Prettier, TypeScript, and CI-ready scripts.

**Design**:

Root `package.json`:
```json
{
  "name": "real-estate-crm",
  "private": true,
  "scripts": {
    "dev": "turbo dev",
    "build": "turbo build",
    "test": "turbo test",
    "lint": "turbo lint",
    "typecheck": "turbo typecheck",
    "db:migrate": "pnpm --filter @recrm/db migrate",
    "db:seed": "pnpm --filter @recrm/db seed"
  },
  "devDependencies": {
    "turbo": "^2.x",
    "typescript": "^5.5",
    "eslint": "^9.x",
    "prettier": "^3.x",
    "@typescript-eslint/eslint-plugin": "^8.x",
    "@typescript-eslint/parser": "^8.x"
  }
}
```

`turbo.json`:
```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "dev": { "cache": false, "persistent": true },
    "build": { "dependsOn": ["^build"], "outputs": ["dist/**", ".next/**"] },
    "test": { "dependsOn": ["^build"] },
    "lint": {},
    "typecheck": { "dependsOn": ["^build"] }
  }
}
```

`pnpm-workspace.yaml`:
```yaml
packages:
  - "packages/*"
  - "apps/*"
```

Shared `tsconfig.base.json`:
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "./dist",
    "rootDir": "./src"
  }
}
```

**Testing**:
- `Unit: pnpm install completes without errors`
- `Unit: pnpm lint runs across all packages without errors`
- `Unit: pnpm typecheck passes with zero errors`
- `Unit: pnpm build produces dist/ output in each package`
- `Unit: turbo.json task graph resolves correctly (turbo run build --dry)`

---

#### 1.2 — Docker Compose Development Environment

**What**: Create Docker Compose configuration for local development with PostgreSQL 16, Redis 7, and MinIO.

**Design**:

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: recrm
      POSTGRES_USER: recrm
      POSTGRES_PASSWORD: recrm_dev
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U recrm"]
      interval: 5s
      timeout: 3s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s

  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - miniodata:/data

volumes:
  pgdata:
  miniodata:
```

`.env.example`:
```env
DATABASE_URL=postgresql://recrm:recrm_dev@localhost:5432/recrm
REDIS_URL=redis://localhost:6379
S3_ENDPOINT=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
S3_BUCKET=recrm-files
SESSION_SECRET=change-me-in-production
ANTHROPIC_API_KEY=sk-ant-...
RESEND_API_KEY=re_...
TWILIO_ACCOUNT_SID=AC...
TWILIO_AUTH_TOKEN=...
TWILIO_PHONE_NUMBER=+1...
```

**Testing**:
- `Integration: docker compose up -d starts all services without errors`
- `Integration: PostgreSQL accepts connections on port 5432`
- `Integration: Redis responds to PING on port 6379`
- `Integration: MinIO console accessible on port 9001`
- `Integration: docker compose down --volumes cleans up completely`

---

#### 1.3 — Database Schema Implementation

**What**: Implement the full Hybrid Relational + JSONB schema (Data Model Suggestion 3) using Drizzle ORM with all indexes.

**Design**:

Drizzle schema example for contacts (representative of the pattern for all tables):

```typescript
// packages/db/src/schema/contacts.ts
import { pgTable, uuid, varchar, integer, text, timestamptz, jsonb, boolean, index } from "drizzle-orm/pg-core";
import { sql } from "drizzle-orm";
import { organisations } from "./organisations";
import { users } from "./users";

export const contacts = pgTable("contacts", {
  id: uuid("id").primaryKey().defaultRandom(),
  orgId: uuid("org_id").notNull().references(() => organisations.id),
  firstName: varchar("first_name", { length: 100 }),
  lastName: varchar("last_name", { length: 100 }),
  email: varchar("email", { length: 255 }),
  phonePrimary: varchar("phone_primary", { length: 30 }),
  contactType: varchar("contact_type", { length: 50 }).notNull(),
  buyerSeller: varchar("buyer_seller", { length: 20 }),
  leadSource: varchar("lead_source", { length: 100 }),
  leadScore: integer("lead_score").default(0),
  leadTemperature: varchar("lead_temperature", { length: 20 }),
  assignedUserId: uuid("assigned_user_id").references(() => users.id),
  lastContactedAt: timestamptz("last_contacted_at"),
  nextFollowupAt: timestamptz("next_followup_at"),
  tags: text("tags").array().default(sql`'{}'`),
  details: jsonb("details").notNull().default({}),
  searchPreferences: jsonb("search_preferences").default({}),
  aiInsights: jsonb("ai_insights").default({}),
  customFields: jsonb("custom_fields").default({}),
  createdAt: timestamptz("created_at").notNull().defaultNow(),
  updatedAt: timestamptz("updated_at").notNull().defaultNow(),
}, (table) => [
  index("idx_contacts_org").on(table.orgId),
  index("idx_contacts_assigned").on(table.orgId, table.assignedUserId),
  index("idx_contacts_email").on(table.orgId, table.email),
  index("idx_contacts_phone").on(table.orgId, table.phonePrimary),
  index("idx_contacts_type").on(table.orgId, table.contactType),
  index("idx_contacts_score").on(table.orgId, table.leadScore),
]);

// TypeScript type for JSONB columns (validated by Zod at API boundary)
export type ContactDetails = {
  phoneSecondary?: string;
  address?: {
    line1?: string;
    line2?: string;
    city?: string;
    state?: string;
    postalCode?: string;
    country?: string;
  };
  dateOfBirth?: string;          // ISO 8601 date
  preferredContactMethod?: "email" | "sms" | "phone" | "any";
  leadSourceDetail?: string;
  referralSourceContactId?: string;
  preApprovalAmount?: number;
  preApprovalLender?: string;
  notes?: string;
};

export type ContactSearchPreferences = {
  minPrice?: number;
  maxPrice?: number;
  minBedrooms?: number;
  minBathrooms?: number;
  propertyTypes?: string[];      // RESO PropertyType values
  targetZips?: string[];
  targetCities?: string[];
  targetNeighborhoods?: string[];
  moveTimeline?: "immediate" | "1-3months" | "3-6months" | "6-12months" | "12plus";
  financingType?: "cash" | "conventional" | "fha" | "va" | "other";
  mustHaves?: string[];
  dealBreakers?: string[];
};

export type ContactAiInsights = {
  scoreFactors?: Record<string, number>;
  predictedTimeline?: string;
  recommendedAction?: string;
  lastScoredAt?: string;         // ISO 8601 datetime
  modelVersion?: string;
};
```

Full table list (17 tables, matching Data Model Suggestion 3):

| # | Table | Schema File |
|---|-------|-------------|
| 1 | organisations | organisations.ts |
| 2 | users | users.ts |
| 3 | teams | users.ts |
| 4 | team_members | users.ts |
| 5 | contacts | contacts.ts |
| 6 | properties | properties.ts |
| 7 | pipelines | pipelines.ts |
| 8 | deals | deals.ts |
| 9 | transactions | transactions.ts |
| 10 | documents | transactions.ts |
| 11 | communications | communications.ts |
| 12 | campaigns | campaigns.ts |
| 13 | campaign_enrolments | campaigns.ts |
| 14 | communication_consents | consents.ts |
| 15 | activities | activities.ts |
| 16 | lead_routing_rules | lead-routing.ts |
| 17 | audit_log | audit.ts |

Seed script creates a demo organisation, admin user, sample pipeline stages, and 5 sample contacts.

**Testing**:
- `Unit: Drizzle schema compiles without TypeScript errors`
- `Integration: drizzle-kit generate produces migration SQL`
- `Integration: drizzle-kit push applies schema to local PostgreSQL`
- `Integration: seed script inserts demo data without constraint violations`
- `Integration: all 17 tables exist with correct columns and indexes (query information_schema)`
- `Integration: GIN index on contacts.tags enables array containment queries`
- `Integration: GiST index on properties enables geospatial point queries`
- `Unit: ContactDetails, ContactSearchPreferences type definitions are correctly exported`

---

#### 1.4 — API Server Bootstrap

**What**: Create the Fastify API server with health check, OpenAPI spec generation, error handling, and request logging.

**Design**:

```typescript
// apps/api/src/server.ts
import Fastify from "fastify";
import fastifySwagger from "@fastify/swagger";
import fastifySwaggerUI from "@fastify/swagger-ui";
import fastifyCors from "@fastify/cors";
import { env } from "./config";

export async function buildServer() {
  const app = Fastify({
    logger: {
      level: env.LOG_LEVEL,
      transport: env.NODE_ENV === "development"
        ? { target: "pino-pretty" }
        : undefined,
    },
    genReqId: () => crypto.randomUUID(),
  });

  // OpenAPI 3.1 spec generation
  await app.register(fastifySwagger, {
    openapi: {
      info: {
        title: "Real Estate CRM API",
        version: "0.1.0",
        description: "AI-native, open-source CRM for real estate",
      },
      servers: [{ url: `http://localhost:${env.PORT}` }],
      components: {
        securitySchemes: {
          session: { type: "apiKey", in: "cookie", name: "session" },
        },
      },
    },
  });

  await app.register(fastifyCors, { origin: env.CORS_ORIGINS, credentials: true });

  // Health check
  app.get("/health", {
    schema: {
      response: {
        200: {
          type: "object",
          properties: {
            status: { type: "string", enum: ["ok"] },
            timestamp: { type: "string", format: "date-time" },
            version: { type: "string" },
          },
        },
      },
    },
  }, async () => ({
    status: "ok" as const,
    timestamp: new Date().toISOString(),
    version: "0.1.0",
  }));

  // Global error handler
  app.setErrorHandler((error, request, reply) => {
    const statusCode = error.statusCode ?? 500;
    request.log.error({ err: error, requestId: request.id }, "Request error");
    reply.status(statusCode).send({
      error: error.name,
      message: statusCode < 500 ? error.message : "Internal Server Error",
      statusCode,
      requestId: request.id,
    });
  });

  return app;
}
```

Configuration schema:
```typescript
// apps/api/src/config.ts
import { z } from "zod";

const envSchema = z.object({
  NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
  PORT: z.coerce.number().default(3001),
  LOG_LEVEL: z.enum(["fatal", "error", "warn", "info", "debug", "trace"]).default("info"),
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url(),
  SESSION_SECRET: z.string().min(32),
  CORS_ORIGINS: z.string().transform(s => s.split(",")).default("http://localhost:3000"),
});

export const env = envSchema.parse(process.env);
export type Env = z.infer<typeof envSchema>;
```

**Testing**:
- `Unit: envSchema rejects missing DATABASE_URL with ZodError`
- `Unit: envSchema accepts valid .env.example values`
- `Unit: envSchema coerces PORT string to number`
- `Integration: GET /health returns 200 with { status: "ok", timestamp, version }`
- `Integration: GET /docs serves OpenAPI Scalar documentation`
- `Integration: invalid route returns 404 with { error, message, statusCode }`
- `Integration: thrown error in handler returns 500 with requestId, no stack trace in production mode`

---

## Phase 2: Authentication, Multi-Tenancy & Core CRUD

### Purpose
Implement user authentication (session-based), organisation multi-tenancy with Row-Level Security patterns, and CRUD APIs for the three foundational entities: organisations, users, and contacts. After this phase, a user can register, create an organisation, invite team members, and manage a contact database through the API.

### Tasks

#### 2.1 — Authentication System

**What**: Implement session-based authentication with email/password registration, login, logout, and password reset.

**Design**:

```typescript
// apps/api/src/plugins/auth.ts
import { FastifyInstance } from "fastify";
import fp from "fastify-plugin";
import { Lucia } from "lucia";
import { DrizzlePostgreSQLAdapter } from "@lucia-auth/adapter-drizzle";
import { db } from "@recrm/db";
import { users, sessions } from "@recrm/db/schema";

// Session table (add to db schema)
// sessions: pgTable("sessions", {
//   id: varchar("id", { length: 255 }).primaryKey(),
//   userId: uuid("user_id").notNull().references(() => users.id),
//   expiresAt: timestamptz("expires_at").notNull(),
// })

declare module "fastify" {
  interface FastifyRequest {
    user: { id: string; orgId: string; role: string } | null;
    session: { id: string } | null;
  }
}

// Route schemas
// POST /api/auth/register
type RegisterBody = {
  email: string;
  password: string;        // min 8 chars, validated by Zod
  firstName: string;
  lastName: string;
  organisationName: string;
};
// Response: 201 { user: { id, email, firstName, lastName }, organisation: { id, name, slug } }

// POST /api/auth/login
type LoginBody = { email: string; password: string };
// Response: 200 { user: { id, email, firstName, lastName, role, orgId } }
// Set-Cookie: session=<session_id>; HttpOnly; Secure; SameSite=Lax

// POST /api/auth/logout
// Response: 200 { success: true }
// Clear session cookie

// GET /api/auth/me
// Response: 200 { user } | 401 { error: "Unauthorized" }

// POST /api/auth/forgot-password
type ForgotPasswordBody = { email: string };
// Response: 200 { message: "If account exists, reset email sent" }
// (constant-time response to prevent enumeration)

// POST /api/auth/reset-password
type ResetPasswordBody = { token: string; password: string };
// Response: 200 { success: true }
```

Password hashing uses Argon2id via `@node-rs/argon2` (OWASP recommendation, NIST SP 800-63B compliant).

**Testing**:
- `Unit: password hash produces different output for same input (salt)`
- `Unit: password verify returns true for correct password, false for incorrect`
- `Integration: POST /api/auth/register with valid data returns 201, creates org and user`
- `Integration: POST /api/auth/register with existing email returns 409`
- `Integration: POST /api/auth/register with weak password returns 400 with validation errors`
- `Integration: POST /api/auth/login with correct credentials returns 200 and sets session cookie`
- `Integration: POST /api/auth/login with wrong password returns 401`
- `Integration: GET /api/auth/me with valid session returns user object`
- `Integration: GET /api/auth/me without session returns 401`
- `Integration: POST /api/auth/logout clears session cookie, subsequent /me returns 401`
- `Integration: POST /api/auth/forgot-password with non-existent email still returns 200 (timing-safe)`

---

#### 2.2 — Multi-Tenancy Middleware

**What**: Implement organisation-scoped data isolation so every database query automatically filters by the authenticated user's `org_id`.

**Design**:

```typescript
// apps/api/src/plugins/multi-tenancy.ts
import fp from "fastify-plugin";
import { FastifyInstance, FastifyRequest } from "fastify";

// Decorate every request with orgId derived from authenticated user session
export default fp(async (app: FastifyInstance) => {
  app.decorateRequest("orgId", null);

  app.addHook("preHandler", async (request: FastifyRequest) => {
    if (request.user) {
      request.orgId = request.user.orgId;
    }
  });
});

declare module "fastify" {
  interface FastifyRequest {
    orgId: string | null;
  }
}

// Service layer pattern: every query function takes orgId as first parameter
// apps/api/src/services/contacts.service.ts
export class ContactsService {
  async list(orgId: string, filters: ContactFilters): Promise<PaginatedResult<Contact>> {
    return db
      .select()
      .from(contacts)
      .where(and(
        eq(contacts.orgId, orgId),   // Always filter by org
        ...this.buildFilters(filters)
      ))
      .limit(filters.limit ?? 50)
      .offset(filters.offset ?? 0);
  }
}
```

Pagination response envelope:
```typescript
type PaginatedResult<T> = {
  data: T[];
  pagination: {
    total: number;
    limit: number;
    offset: number;
    hasMore: boolean;
  };
};
```

**Testing**:
- `Unit: multi-tenancy hook sets orgId from authenticated user`
- `Unit: unauthenticated request has orgId = null`
- `Integration: user A cannot see contacts created by user B in different org`
- `Integration: user A in same org as user B can see shared contacts`
- `Integration: API calls without authentication to org-scoped routes return 401`

---

#### 2.3 — Organisation & User Management CRUD

**What**: REST API endpoints for managing organisations, users (agents), teams, and team membership.

**Design**:

Endpoints:
```
GET    /api/organisations/:id          → Organisation details
PATCH  /api/organisations/:id          → Update org settings, branding
POST   /api/organisations/:id/invite   → Invite user by email (sends invite email)

GET    /api/users                      → List users in org (paginated)
GET    /api/users/:id                  → User profile
PATCH  /api/users/:id                  → Update user profile
DELETE /api/users/:id                  → Deactivate user (soft delete)

POST   /api/teams                      → Create team
GET    /api/teams                      → List teams in org
PATCH  /api/teams/:id                  → Update team
POST   /api/teams/:id/members          → Add member
DELETE /api/teams/:id/members/:userId  → Remove member
```

Organisation update schema:
```typescript
const updateOrganisationSchema = z.object({
  name: z.string().min(1).max(255).optional(),
  phone: z.string().max(30).optional(),
  email: z.string().email().optional(),
  website: z.string().url().optional(),
  timezone: z.string().optional(),
  settings: z.object({
    branding: z.object({
      logoUrl: z.string().url().optional(),
      primaryColour: z.string().regex(/^#[0-9a-fA-F]{6}$/).optional(),
    }).optional(),
    jurisdiction: z.string().max(10).optional(),
    speedToLead: z.object({
      enabled: z.boolean(),
      maxDelaySeconds: z.number().int().min(0).max(300),
    }).optional(),
  }).optional(),
  address: z.object({
    line1: z.string().optional(),
    line2: z.string().optional(),
    city: z.string().optional(),
    state: z.string().optional(),
    postalCode: z.string().optional(),
    country: z.string().max(2).default("US"),
  }).optional(),
});
```

**Testing**:
- `Unit: updateOrganisationSchema validates hex colour codes`
- `Unit: updateOrganisationSchema rejects speedToLead.maxDelaySeconds > 300`
- `Integration: GET /api/organisations/:id returns org with settings JSONB`
- `Integration: PATCH /api/organisations/:id updates settings.branding.primaryColour`
- `Integration: POST /api/organisations/:id/invite creates pending user with 'agent' role`
- `Integration: non-admin user cannot invite → 403`
- `Integration: GET /api/users returns paginated user list for current org only`
- `Integration: DELETE /api/users/:id sets is_active=false, does not hard delete`
- `Integration: POST /api/teams creates team, POST /api/teams/:id/members adds user to team`

---

#### 2.4 — Contact Management CRUD

**What**: Full CRUD for contacts with filtering, search, tagging, and custom fields.

**Design**:

Endpoints:
```
POST   /api/contacts                   → Create contact
GET    /api/contacts                   → List contacts (filtered, paginated, sorted)
GET    /api/contacts/:id               → Contact detail with timeline
PATCH  /api/contacts/:id               → Update contact
DELETE /api/contacts/:id               → Soft delete contact
POST   /api/contacts/:id/tags          → Add tags
DELETE /api/contacts/:id/tags/:tag     → Remove tag
POST   /api/contacts/merge             → Merge duplicate contacts
GET    /api/contacts/search            → Full-text search across name, email, phone
```

Contact filter schema:
```typescript
const contactFiltersSchema = z.object({
  contactType: z.enum(["lead", "prospect", "active_client", "past_client", "referral_source", "vendor", "other"]).optional(),
  buyerSeller: z.enum(["buyer", "seller", "both", "investor", "renter"]).optional(),
  leadSource: z.string().optional(),
  leadTemperature: z.enum(["hot", "warm", "cold", "dead"]).optional(),
  leadScoreMin: z.number().int().min(0).max(100).optional(),
  leadScoreMax: z.number().int().min(0).max(100).optional(),
  assignedUserId: z.string().uuid().optional(),
  tags: z.array(z.string()).optional(),          // contacts with ALL these tags
  lastContactedBefore: z.string().datetime().optional(),
  lastContactedAfter: z.string().datetime().optional(),
  nextFollowupBefore: z.string().datetime().optional(),
  search: z.string().max(200).optional(),        // full-text search
  sort: z.enum(["created_at", "updated_at", "lead_score", "last_contacted_at", "next_followup_at", "first_name", "last_name"]).default("created_at"),
  order: z.enum(["asc", "desc"]).default("desc"),
  limit: z.number().int().min(1).max(200).default(50),
  offset: z.number().int().min(0).default(0),
});
```

Contact merge logic:
```typescript
// POST /api/contacts/merge
type MergeContactsBody = {
  primaryId: string;     // contact to keep
  duplicateIds: string[]; // contacts to merge into primary
  fieldResolution?: Record<string, "primary" | "duplicate">; // per-field choice
};
// 1. Copy any non-null fields from duplicates to primary where primary is null
// 2. Merge tags arrays (union)
// 3. Re-assign all communications, deals, activities from duplicates to primary
// 4. Soft-delete duplicate contacts
// 5. Log merge in audit_log
```

**Testing**:
- `Unit: contactFiltersSchema validates leadScoreMin <= leadScoreMax`
- `Unit: contactFiltersSchema rejects limit > 200`
- `Integration: POST /api/contacts creates contact with tags array and searchPreferences JSONB`
- `Integration: GET /api/contacts with tags filter returns only contacts having all specified tags`
- `Integration: GET /api/contacts with leadScoreMin=70 returns only high-score contacts`
- `Integration: GET /api/contacts/search?q=sarah finds contacts by first name, last name, email, and phone`
- `Integration: PATCH /api/contacts/:id updates details JSONB without overwriting unmodified fields`
- `Integration: POST /api/contacts/:id/tags adds tag to array, GET returns updated tags`
- `Integration: POST /api/contacts/merge merges two contacts, reassigns communications, soft-deletes duplicate`
- `Integration: contact created in org A is not visible via org B API calls`
- `Integration: audit_log entry created for contact create, update, merge, and delete`

---

## Phase 3: Pipeline, Deals & Property Management

### Purpose
Implement the core sales pipeline (Kanban board backend), deal tracking, property/listing management, and the property-contact interest linkage. After this phase, agents can manage buyer and seller pipelines, track deals from initial inquiry through closing, and link contacts to properties they are interested in.

### Tasks

#### 3.1 — Pipeline & Stage Management

**What**: CRUD for pipelines and their stages (stored as JSONB array within the pipeline row per Data Model 3).

**Design**:

```typescript
// Pipeline stage type (stored in pipelines.stages JSONB)
type PipelineStage = {
  id: string;              // UUID generated client-side
  name: string;
  order: number;
  colour: string;          // hex
  isClosedWon?: boolean;
  isClosedLost?: boolean;
};

// Endpoints
// POST   /api/pipelines              → Create pipeline with initial stages
// GET    /api/pipelines              → List pipelines for org
// GET    /api/pipelines/:id          → Pipeline detail with stage list
// PATCH  /api/pipelines/:id          → Update pipeline name/type
// PUT    /api/pipelines/:id/stages   → Replace full stages array (reorder, add, remove)
// DELETE /api/pipelines/:id          → Delete pipeline (only if no deals reference it)
```

Default pipeline seed:
```typescript
const DEFAULT_BUYER_STAGES: PipelineStage[] = [
  { id: crypto.randomUUID(), name: "New Lead", order: 1, colour: "#94a3b8" },
  { id: crypto.randomUUID(), name: "Contacted", order: 2, colour: "#60a5fa" },
  { id: crypto.randomUUID(), name: "Showing Scheduled", order: 3, colour: "#34d399" },
  { id: crypto.randomUUID(), name: "Offer Submitted", order: 4, colour: "#fbbf24" },
  { id: crypto.randomUUID(), name: "Under Contract", order: 5, colour: "#f97316" },
  { id: crypto.randomUUID(), name: "Closed Won", order: 6, colour: "#22c55e", isClosedWon: true },
  { id: crypto.randomUUID(), name: "Closed Lost", order: 7, colour: "#ef4444", isClosedLost: true },
];
```

**Testing**:
- `Unit: default buyer pipeline has 7 stages with correct order`
- `Integration: POST /api/pipelines creates pipeline with stages JSONB`
- `Integration: PUT /api/pipelines/:id/stages reorders stages, persists new order`
- `Integration: DELETE /api/pipelines/:id with existing deals returns 409 Conflict`
- `Integration: DELETE /api/pipelines/:id without deals succeeds`
- `Integration: new org gets default buyer and seller pipelines on registration`

---

#### 3.2 — Deal Management

**What**: CRUD for deals (opportunities) in the pipeline with stage transitions, deal value tracking, and financial metadata.

**Design**:

```typescript
// Endpoints
// POST   /api/deals                   → Create deal (links contact, pipeline, stage)
// GET    /api/deals                    → List deals (filtered by pipeline, stage, assigned user)
// GET    /api/deals/:id               → Deal detail with contact and property info
// PATCH  /api/deals/:id               → Update deal (including stage transitions)
// PATCH  /api/deals/:id/stage         → Move deal to new stage (dedicated endpoint for Kanban drag-drop)
// DELETE /api/deals/:id               → Soft-close deal as lost

// Stage transition endpoint
type MoveStageBody = {
  stageId: string;
  lostReason?: string;     // required if moving to a closedLost stage
};
// Validates stageId exists in pipeline.stages JSONB
// Records stage change timestamp for "days in stage" calculation
// Triggers action plans on specific stage transitions

// Deal filters
const dealFiltersSchema = z.object({
  pipelineId: z.string().uuid().optional(),
  stageId: z.string().uuid().optional(),
  assignedUserId: z.string().uuid().optional(),
  dealType: z.enum(["buy", "sell", "lease", "invest"]).optional(),
  isClosed: z.boolean().optional(),
  isWon: z.boolean().optional(),
  expectedCloseAfter: z.string().date().optional(),
  expectedCloseBefore: z.string().date().optional(),
  minValue: z.number().optional(),
  maxValue: z.number().optional(),
  sort: z.enum(["created_at", "updated_at", "deal_value", "expected_close_date"]).default("created_at"),
  order: z.enum(["asc", "desc"]).default("desc"),
  limit: z.number().int().min(1).max(200).default(50),
  offset: z.number().int().min(0).default(0),
});
```

**Testing**:
- `Integration: POST /api/deals creates deal linked to contact and pipeline`
- `Integration: PATCH /api/deals/:id/stage moves deal to new stage, updates updatedAt`
- `Integration: moving deal to closedLost stage without lostReason returns 400`
- `Integration: moving deal to closedWon stage sets isClosed=true, isWon=true, actualCloseDate`
- `Integration: GET /api/deals with pipelineId filter returns only deals in that pipeline`
- `Integration: deal value and commission stored in financials JSONB`
- `Integration: audit_log records stage transitions with old and new stage`

---

#### 3.3 — Property & Listing Management

**What**: CRUD for properties with RESO Data Dictionary field alignment, media management, and geospatial queries.

**Design**:

```typescript
// Endpoints
// POST   /api/properties               → Create property (manual entry)
// GET    /api/properties                → List properties (filtered, paginated)
// GET    /api/properties/:id            → Property detail with full mls_data JSONB
// PATCH  /api/properties/:id            → Update property
// DELETE /api/properties/:id            → Remove property
// GET    /api/properties/nearby         → Geospatial search (lat, lng, radius)

// Property filter schema
const propertyFiltersSchema = z.object({
  standardStatus: z.enum(["Active", "Pending", "Closed", "Withdrawn", "Expired"]).optional(),
  propertyType: z.string().optional(),
  minPrice: z.number().optional(),
  maxPrice: z.number().optional(),
  minBedrooms: z.number().int().optional(),
  minBathrooms: z.number().int().optional(),
  city: z.string().optional(),
  stateProvince: z.string().optional(),
  postalCode: z.string().optional(),
  minLivingArea: z.number().int().optional(),
  maxLivingArea: z.number().int().optional(),
  minYearBuilt: z.number().int().optional(),
  mlsSource: z.string().optional(),
  sort: z.enum(["list_price", "list_date", "days_on_market", "living_area", "created_at"]).default("created_at"),
  order: z.enum(["asc", "desc"]).default("desc"),
  limit: z.number().int().min(1).max(200).default(50),
  offset: z.number().int().min(0).default(0),
});

// Nearby search
// GET /api/properties/nearby?lat=34.1478&lng=-118.1445&radiusMiles=5&standardStatus=Active
// Uses PostgreSQL point distance: WHERE point(longitude, latitude) <-> point(:lng, :lat) < :radiusDegrees
```

Contact-property interest tracking:
```typescript
// POST   /api/contacts/:id/interests    → Record interest in a property
// GET    /api/contacts/:id/interests    → List properties a contact is interested in
// GET    /api/properties/:id/interests  → List contacts interested in a property

type ContactPropertyInterest = {
  contactId: string;
  propertyId: string;
  interestType: "viewed" | "saved" | "showing_requested" | "showed" | "offered";
  notes?: string;
};
// Stored as rows in a contact_property_interests junction table
// (This is an exception to the pure JSONB approach — the many-to-many
// relationship benefits from relational queries and is queried frequently)
```

**Testing**:
- `Integration: POST /api/properties creates property with RESO-aligned fields`
- `Integration: GET /api/properties with minPrice/maxPrice filters returns correct range`
- `Integration: GET /api/properties/nearby returns properties within radius, ordered by distance`
- `Integration: PATCH /api/properties/:id updates mls_data JSONB without overwriting existing keys`
- `Integration: POST /api/contacts/:id/interests links contact to property`
- `Integration: GET /api/properties/:id/interests returns all interested contacts sorted by lead score`
- `Integration: property with standard_status="Closed" includes close_price and close_date`
- `Fixture-based: import 50 RESO-formatted properties, verify all fields mapped correctly`

---

## Phase 4: Communication Engine & TCPA Compliance

### Purpose
Build the email and SMS communication layer with drip campaign support, open/click tracking, two-way messaging, and TCPA/CAN-SPAM compliant consent management. After this phase, agents can send individual and bulk messages, create automated drip campaigns, and the system enforces consent requirements before any outbound communication.

### Tasks

#### 4.1 — Communication Consent System

**What**: Implement per-channel, per-sender consent tracking that enforces the 2025 TCPA one-to-one consent rule before any outbound SMS is sent.

**Design**:

```typescript
// Consent state machine
// States: no_consent → express_written → revoked
//         no_consent → express_oral → revoked
//         no_consent → implied → revoked
// TCPA 2025 Rule: SMS requires express_written consent specific to the sending agent (consented_to_user_id)

// Endpoints
// POST   /api/consents                  → Record consent grant
// GET    /api/consents/:contactId       → List all consents for a contact
// POST   /api/consents/:id/revoke       → Revoke consent (opt-out)
// GET    /api/consents/check            → Check if consent exists for channel+contact+sender

type ConsentCheckQuery = {
  contactId: string;
  channel: "email" | "sms" | "phone";
  sendingUserId?: string;  // required for SMS (TCPA one-to-one)
};

type ConsentCheckResponse = {
  allowed: boolean;
  consentType?: string;
  consentGivenAt?: string;
  reason?: string;          // "no_consent_recorded" | "consent_revoked" | "wrong_sender"
};

// Consent enforcement middleware
// Before any outbound communication, the service layer calls ConsentService.check()
// If not allowed, the communication is blocked and logged
```

**Testing**:
- `Unit: ConsentService.check returns allowed=true for active express_written consent`
- `Unit: ConsentService.check returns allowed=false for revoked consent`
- `Unit: SMS to contact with consent for Agent A but not Agent B returns allowed=false for Agent B`
- `Integration: POST /api/consents records consent with timestamp and IP`
- `Integration: POST /api/consents/:id/revoke sets is_active=false, records revocation timestamp`
- `Integration: attempting to send SMS without consent returns 403 with reason`
- `Integration: email consent does not require per-sender specificity (CAN-SPAM is opt-out model)`

---

#### 4.2 — Email Sending & Tracking

**What**: Integrate Resend for transactional and marketing email delivery with open/click tracking via webhook callbacks.

**Design**:

```typescript
// apps/api/src/services/email.service.ts
import { Resend } from "resend";

export class EmailService {
  private resend: Resend;

  async sendEmail(params: {
    orgId: string;
    contactId: string;
    userId: string;
    to: string;
    subject: string;
    html: string;
    text: string;
    campaignId?: string;
    trackOpens?: boolean;    // default: true
    trackClicks?: boolean;   // default: true
    unsubscribeUrl: string;  // CAN-SPAM required
  }): Promise<string> {
    // 1. Check consent (email: implied/express OK for CAN-SPAM opt-out model)
    // 2. Send via Resend API
    // 3. Store communication record with status='sent'
    // 4. Return communication ID
  }
}

// Webhook handler for Resend events
// POST /api/webhooks/resend
// Events: email.delivered, email.opened, email.clicked, email.bounced, email.complained
// Updates communication record status and timestamps
// Signature verification via Resend webhook signing key
```

CAN-SPAM compliance checklist (enforced by EmailService):
1. Sender identified (From header matches org/user)
2. Subject line is non-deceptive
3. Physical address included in footer
4. Unsubscribe link present and functional
5. Opt-out honoured within 10 business days

**Testing**:
- `Unit (mocked Resend): sendEmail calls Resend.emails.send with correct parameters`
- `Unit (mocked Resend): email without unsubscribeUrl throws validation error`
- `Integration (mocked Resend): email sent creates communication record with status='sent'`
- `Integration: webhook with email.opened event updates communication opened_at timestamp`
- `Integration: webhook with email.bounced event updates communication status and campaign enrolment`
- `Integration: webhook with invalid signature returns 401`
- `Unit: email HTML includes physical address and unsubscribe link (CAN-SPAM)`

---

#### 4.3 — SMS Sending & Two-Way Messaging

**What**: Integrate Twilio for outbound SMS with two-way messaging via webhook, enforcing TCPA consent before every send.

**Design**:

```typescript
// apps/api/src/services/sms.service.ts
export class SmsService {
  async sendSms(params: {
    orgId: string;
    contactId: string;
    userId: string;         // the sending agent
    to: string;
    body: string;
    campaignId?: string;
  }): Promise<string> {
    // 1. Check TCPA consent: express_written, specific to userId
    // 2. If no consent, throw ConsentRequiredError (do NOT send)
    // 3. Send via Twilio
    // 4. Store communication record
    // 5. Return communication ID
  }
}

// Inbound SMS webhook
// POST /api/webhooks/twilio/inbound
// 1. Look up contact by phone number
// 2. If "STOP" → auto-revoke SMS consent, reply with confirmation
// 3. Store as inbound communication record
// 4. Trigger notification to assigned agent
```

**Testing**:
- `Unit (mocked Twilio): sendSms with valid consent sends message`
- `Unit (mocked Twilio): sendSms without consent throws ConsentRequiredError`
- `Unit (mocked Twilio): sendSms with consent for different agent throws ConsentRequiredError`
- `Integration: inbound "STOP" message revokes consent and sends opt-out confirmation`
- `Integration: inbound non-STOP message creates communication record and links to contact`
- `Integration: inbound from unknown number creates new contact with type='lead'`

---

#### 4.4 — Drip Campaign Engine

**What**: Campaign CRUD with step sequencing, contact enrolment, and a BullMQ-driven scheduler that sends messages at the configured delays.

**Design**:

```typescript
// Campaign steps stored in campaigns.steps JSONB array
type CampaignStep = {
  order: number;
  channel: "email" | "sms";
  delayHours?: number;
  delayDays?: number;
  subject?: string;         // email only
  body: string;             // supports {{first_name}}, {{agent_name}}, {{property_address}} templates
};

// Endpoints
// POST   /api/campaigns                   → Create campaign with steps
// GET    /api/campaigns                   → List campaigns
// GET    /api/campaigns/:id               → Campaign detail with stats
// PATCH  /api/campaigns/:id               → Update campaign (draft/paused only)
// POST   /api/campaigns/:id/activate      → Activate campaign
// POST   /api/campaigns/:id/pause         → Pause campaign
// POST   /api/campaigns/:id/enrol         → Enrol contacts (batch)
// DELETE /api/campaigns/:id/enrol/:contactId → Remove contact from campaign

// BullMQ job: campaign-step-sender
// Runs every minute, queries campaign_enrolments where:
//   status='active'
//   AND next_step_due_at <= now()
// For each due enrolment:
//   1. Get current step from campaign.steps[current_step]
//   2. Render template with contact data
//   3. Send via EmailService or SmsService (consent checked)
//   4. Increment current_step
//   5. If current_step >= steps.length → mark enrolment completed
//   6. Else calculate next_step_due_at from delay
```

**Testing**:
- `Unit: template rendering replaces {{first_name}} with contact.firstName`
- `Unit: template rendering handles missing variables gracefully (empty string)`
- `Integration: POST /api/campaigns creates campaign with 3 steps`
- `Integration: activating campaign changes status from draft to active`
- `Integration: enrolling 5 contacts creates 5 enrolment records with status='active'`
- `Integration (mocked BullMQ): campaign step sender processes due enrolments, sends email, increments step`
- `Integration: enrolment reaching final step is marked completed`
- `Integration: contact with revoked consent is skipped and marked as 'bounced' enrolment`
- `Integration: pausing campaign prevents step sender from processing its enrolments`

---

## Phase 5: Speed-to-Lead & Lead Routing

### Purpose
Implement the speed-to-lead automation engine (sub-60-second auto-response on new lead arrival) and configurable lead routing rules (round-robin, ZIP-code, lead-source). This is the primary competitive differentiator cited in the features analysis. After this phase, incoming leads from webhooks are automatically assigned to agents, and an instant auto-response is sent within seconds.

### Tasks

#### 5.1 — Lead Ingestion Webhooks

**What**: Webhook endpoints that receive leads from Zillow, Realtor.com, Facebook Lead Ads, and a generic format, normalise them into the contact schema, and enqueue routing.

**Design**:

```typescript
// Endpoints
// POST /api/webhooks/leads/zillow       → Zillow lead format
// POST /api/webhooks/leads/realtor      → Realtor.com format
// POST /api/webhooks/leads/facebook     → Facebook Lead Ad webhook
// POST /api/webhooks/leads/generic      → Generic JSON format (for Zapier/custom)

// Generic lead ingestion schema (all source-specific webhooks normalise to this)
type IncomingLead = {
  firstName: string;
  lastName?: string;
  email?: string;
  phone?: string;
  leadSource: string;          // "zillow" | "realtor_com" | "facebook" | "website" | "custom"
  leadSourceDetail?: string;   // campaign name, listing URL, etc.
  propertyMlsId?: string;      // if lead is about a specific listing
  propertyAddress?: string;
  message?: string;            // lead's inquiry message
  receivedAt: string;          // ISO 8601
};

// Lead ingestion flow:
// 1. Validate and normalise webhook payload to IncomingLead
// 2. Deduplicate: check if contact with same email or phone exists
//    - If exists: update existing contact, add to activity timeline
//    - If new: create contact with type='lead'
// 3. Enqueue BullMQ job: 'lead-routing' with contactId
// 4. Return 200 immediately (processing is async)
```

**Testing**:
- `Integration: Zillow webhook with valid payload creates contact with leadSource='zillow'`
- `Integration: Facebook Lead Ad webhook maps fbclid and form fields to contact details`
- `Integration: duplicate lead (same email) updates existing contact instead of creating new one`
- `Integration: lead about a specific MLS listing links contact to property via interest record`
- `Integration: webhook with invalid payload returns 400 and does not create contact`
- `Integration: webhook returns 200 within 100ms (async processing)`

---

#### 5.2 — Lead Routing Engine

**What**: Evaluate routing rules in priority order and assign incoming leads to agents based on ZIP code, lead source, round-robin, or custom JSONB conditions.

**Design**:

```typescript
// apps/api/src/services/lead-routing.service.ts
export class LeadRoutingService {
  async routeLead(orgId: string, contactId: string): Promise<string | null> {
    // 1. Load active routing rules for org, sorted by priority DESC
    // 2. For each rule, evaluate conditions against contact data:
    //    - zip_code: contact's address ZIP in rule.config.conditions.zip_codes[]
    //    - lead_source: contact.leadSource matches rule.config.conditions.lead_source
    //    - price_range: contact.searchPreferences.maxPrice in range
    //    - custom: evaluate JSONB condition expression
    // 3. First matching rule → select agent from assignments:
    //    - round_robin: pick agent with oldest last_assigned_at
    //    - weighted: pick based on weight distribution
    // 4. Assign contact to selected agent (update assigned_user_id)
    // 5. If rule has auto_response.enabled: enqueue 'speed-to-lead-response' job
    // 6. Return assigned user ID (or null if no rules matched → assign to default)
    return assignedUserId;
  }
}

// BullMQ job processor: 'lead-routing'
// Priority: HIGH (processed before campaign steps)
// Retries: 3 with exponential backoff
```

**Testing**:
- `Unit: ZIP code rule matches contact with matching postal code`
- `Unit: lead source rule matches contact with matching leadSource`
- `Unit: round-robin selects agent with oldest last_assigned_at`
- `Unit: weighted assignment distributes leads proportionally over 100 iterations`
- `Unit: no matching rules assigns to org default user`
- `Integration: incoming lead triggers routing, contact.assignedUserId is set within 2 seconds`
- `Integration: routing creates audit_log entry with rule ID and assigned agent`

---

#### 5.3 — Speed-to-Lead Auto-Response

**What**: Send an automated SMS or email response within 60 seconds of lead arrival, using the template from the matched routing rule.

**Design**:

```typescript
// BullMQ job: 'speed-to-lead-response'
// Delay: rule.config.auto_response.delay_seconds (default: 0 = immediate)
// Max delay: 60 seconds (enforced by validation)

// Job processor:
// 1. Load contact data
// 2. Load auto-response template from routing rule
// 3. Render template with contact.firstName, property address, agent name
// 4. Check consent (for SMS: must have express_written consent, OR this is first contact
//    where implied consent from inquiry form submission is valid — configurable per org)
// 5. Send via EmailService or SmsService
// 6. Record communication
// 7. Create task for assigned agent: "Follow up with {{first_name}} — new lead from {{source}}"
// 8. Update contact.lastContactedAt

// Metrics tracked:
// - Time from lead webhook received to auto-response sent (target: < 60s)
// - Time from lead webhook to first human response (tracked separately)
```

**Testing**:
- `Integration (mocked email/SMS): new lead → auto-response sent within 5 seconds`
- `Integration: auto-response delay_seconds=30 delays message by ~30 seconds`
- `Integration: auto-response creates communication record and follow-up task`
- `Integration: auto-response without consent for SMS sends email fallback instead`
- `Integration: speed-to-lead metric recorded in audit_log`
- `Unit: template rendering includes agent name and property address when available`

---

## Phase 6: Transaction Coordination

### Purpose
Implement the transaction management module that takes a deal from contract execution through closing, with checklist tracking, document management, deadline monitoring, and a client-facing portal. This addresses the key underserved area identified in the features survey: most CRMs require separate tools (Dotloop, SkySlope) for transaction coordination.

### Tasks

#### 6.1 — Transaction Lifecycle Management

**What**: Create and manage transactions with status tracking, milestone dates, and deadline monitoring.

**Design**:

Transaction state machine:
```
pending → under_contract → inspection → appraisal → financing → clear_to_close → closed
                                                                                ↘ fell_through
    Any state except closed → cancelled
```

```typescript
// Endpoints
// POST   /api/transactions                     → Create from deal (or standalone)
// GET    /api/transactions                     → List transactions (filtered by status)
// GET    /api/transactions/:id                 → Transaction detail (full JSONB: parties, financing, deadlines, checklist)
// PATCH  /api/transactions/:id                 → Update transaction fields
// PATCH  /api/transactions/:id/status          → Advance status (validates transition)
// GET    /api/transactions/:id/timeline        → Activity timeline for transaction

// Status transition validation
const VALID_TRANSITIONS: Record<string, string[]> = {
  pending: ["under_contract", "cancelled"],
  under_contract: ["inspection", "cancelled", "fell_through"],
  inspection: ["appraisal", "cancelled", "fell_through"],
  appraisal: ["financing", "cancelled", "fell_through"],
  financing: ["clear_to_close", "cancelled", "fell_through"],
  clear_to_close: ["closed", "cancelled", "fell_through"],
};

// Deadline monitoring BullMQ job: 'check-transaction-deadlines'
// Runs hourly
// For each active transaction:
//   Parse deadlines JSONB, find any deadline within 48 hours or overdue
//   Send notification to assigned agent and TC
```

**Testing**:
- `Unit: status transition from inspection to financing is allowed`
- `Unit: status transition from inspection to closed is rejected`
- `Unit: status transition from closed to anything is rejected`
- `Integration: POST /api/transactions creates transaction linked to deal and property`
- `Integration: PATCH /api/transactions/:id/status advances from under_contract to inspection`
- `Integration: advancing to closed sets actual_closing_date`
- `Integration (mocked BullMQ): deadline within 48 hours triggers notification`
- `Integration: overdue deadlines returned in GET /api/transactions with overdue flag`

---

#### 6.2 — Transaction Checklist

**What**: Manage checklist items within the transaction's JSONB checklist array, with completion tracking and due date management.

**Design**:

```typescript
// Checklist stored in transactions.checklist JSONB array
type ChecklistItem = {
  id: string;
  title: string;
  description?: string;
  due?: string;            // ISO 8601 date
  completed: boolean;
  completedAt?: string;    // ISO 8601 datetime
  completedBy?: string;    // user ID
  category?: string;       // "inspection", "financing", "title", "closing"
};

// Endpoints
// POST   /api/transactions/:id/checklist           → Add checklist item
// PATCH  /api/transactions/:id/checklist/:itemId    → Update item (title, due, complete/uncomplete)
// DELETE /api/transactions/:id/checklist/:itemId    → Remove item
// POST   /api/transactions/:id/checklist/template   → Apply checklist template (buyer, seller, rental)

// Checklist templates
const BUYER_CHECKLIST_TEMPLATE: Omit<ChecklistItem, "id">[] = [
  { title: "Receive signed purchase agreement", category: "contract", completed: false },
  { title: "Submit earnest money deposit", category: "contract", completed: false },
  { title: "Order home inspection", category: "inspection", completed: false },
  { title: "Review inspection report", category: "inspection", completed: false },
  { title: "Negotiate repairs/credits", category: "inspection", completed: false },
  { title: "Submit loan application", category: "financing", completed: false },
  { title: "Order appraisal", category: "financing", completed: false },
  { title: "Receive appraisal report", category: "financing", completed: false },
  { title: "Obtain loan approval", category: "financing", completed: false },
  { title: "Order title search", category: "title", completed: false },
  { title: "Review title report", category: "title", completed: false },
  { title: "Obtain homeowner's insurance", category: "closing", completed: false },
  { title: "Final walkthrough", category: "closing", completed: false },
  { title: "Sign closing documents", category: "closing", completed: false },
  { title: "Record deed and disburse funds", category: "closing", completed: false },
];
```

**Testing**:
- `Integration: POST /api/transactions/:id/checklist/template applies buyer template (15 items)`
- `Integration: PATCH /api/transactions/:id/checklist/:itemId marks item complete with timestamp`
- `Integration: completing all items returns 100% completion in transaction detail`
- `Integration: overdue uncompleted items flagged in GET response`
- `Unit: checklist template generates unique IDs for each item`

---

#### 6.3 — Document Management

**What**: Upload, categorise, and retrieve transaction documents with S3-compatible storage and presigned upload URLs.

**Design**:

```typescript
// Endpoints
// POST   /api/transactions/:id/documents/upload-url  → Get presigned S3 upload URL
// POST   /api/transactions/:id/documents              → Register uploaded document metadata
// GET    /api/transactions/:id/documents              → List documents for transaction
// GET    /api/documents/:id/download-url              → Get presigned download URL
// DELETE /api/documents/:id                           → Remove document

type DocumentUploadRequest = {
  fileName: string;
  mimeType: string;
  fileSizeBytes: number;
  documentType: "contract" | "addendum" | "disclosure" | "inspection_report" |
                "appraisal" | "title_report" | "insurance" | "closing_statement" | "other";
};

// Presigned URL flow:
// 1. Client requests upload URL with file metadata
// 2. Server generates presigned PUT URL (5 min expiry)
// 3. Client uploads directly to S3/MinIO
// 4. Client calls POST /documents to register the file
// 5. Server verifies the file exists in S3 and stores metadata in documents table
```

**Testing**:
- `Integration (mocked S3): presigned URL generated with correct bucket and key`
- `Integration: document registration stores metadata and returns document record`
- `Integration: GET /api/transactions/:id/documents returns all documents sorted by type`
- `Integration: presigned download URL expires after 1 hour`
- `Integration: DELETE removes document metadata and S3 object`
- `Unit: document type validation rejects unknown types`

---

## Phase 7: Web Frontend — Core Dashboard

### Purpose
Build the Next.js web application with authentication, contact list/detail views, pipeline Kanban board, transaction dashboard, and responsive layout. After this phase, agents have a fully functional web interface for daily CRM operations.

### Tasks

#### 7.1 — Authentication & Layout Shell

**What**: Login/register pages, session management, sidebar navigation, and responsive layout shell.

**Design**:

```typescript
// apps/web/src/app/(auth)/login/page.tsx
// - Email + password form
// - Calls POST /api/auth/login
// - Redirects to /pipeline on success
// - Shows error messages for invalid credentials

// apps/web/src/app/(dashboard)/layout.tsx
// Sidebar navigation:
//   - Pipeline (deals Kanban)
//   - Contacts
//   - Properties
//   - Transactions
//   - Campaigns
//   - Analytics
//   - Settings
// Top bar: user avatar, org name, notification bell, search

// Session management via server components:
// - GET /api/auth/me on every page load (RSC)
// - Redirect to /login if 401
// - Pass user context to client components via React Context
```

**Testing**:
- `E2E (Playwright): visit /login → enter credentials → redirected to /pipeline`
- `E2E: visit /pipeline without auth → redirected to /login`
- `E2E: sidebar navigation links route to correct pages`
- `E2E: responsive layout collapses sidebar to hamburger menu on mobile viewport`
- `E2E: logout clears session, redirects to login`

---

#### 7.2 — Contact List & Detail Views

**What**: Paginated contact table with filters, search, and a contact detail page with activity timeline.

**Design**:

Contact list page (`/contacts`):
- Data table with columns: Name, Email, Phone, Type, Score, Source, Assigned To, Last Contact, Tags
- Filter sidebar: contact type, buyer/seller, lead source, temperature, score range, assigned agent, tags
- Search bar with debounced server-side search
- Bulk actions: assign to agent, add tag, enrol in campaign
- Infinite scroll or pagination controls

Contact detail page (`/contacts/:id`):
- Header: name, photo, score badge, temperature indicator
- Tabs: Overview, Timeline, Properties, Deals, Communications
- Overview: contact info, search preferences, custom fields, AI insights
- Timeline: chronological list of all activities, communications, stage changes
- Properties: linked property interests with interest type
- Quick actions: call, email, SMS, create task, add note

```typescript
// Client component state
type ContactListState = {
  contacts: Contact[];
  filters: ContactFilters;
  sort: { field: string; order: "asc" | "desc" };
  pagination: { offset: number; limit: number; total: number };
  selectedIds: Set<string>;
  isLoading: boolean;
};
```

**Testing**:
- `E2E: contact list loads and displays contacts from API`
- `E2E: search for "sarah" filters list to matching contacts`
- `E2E: filter by tags shows only contacts with selected tags`
- `E2E: clicking contact row navigates to detail page`
- `E2E: contact detail shows timeline with communications and activities`
- `E2E: bulk select 3 contacts → assign to agent → all 3 updated`

---

#### 7.3 — Pipeline Kanban Board

**What**: Drag-and-drop Kanban board for managing deals across pipeline stages.

**Design**:

Pipeline page (`/pipeline`):
- Pipeline selector dropdown (switch between buyer, seller, investor pipelines)
- Kanban columns: one per stage, ordered by stage.order
- Deal cards: contact name, property address, deal value, days in stage, assigned agent avatar
- Drag-and-drop: move deal card between columns → calls PATCH /api/deals/:id/stage
- Add deal button: opens modal to create new deal
- Deal card click: opens deal detail slide-over panel
- Column counts: number of deals and total value per stage

```typescript
// Uses @dnd-kit/core for drag-and-drop
// Optimistic update: move card immediately, revert on API failure

// Deal card component
type DealCardProps = {
  id: string;
  contactName: string;
  propertyAddress?: string;
  dealValue?: number;
  daysInStage: number;
  assignedAgent: { name: string; avatarUrl?: string };
  expectedCloseDate?: string;
};
```

**Testing**:
- `E2E: pipeline loads with correct columns and deal cards`
- `E2E: drag deal from "New Lead" to "Contacted" → stage updated in database`
- `E2E: drag to "Closed Lost" → prompt for lost reason → stage updated`
- `E2E: add new deal via modal → card appears in first column`
- `E2E: pipeline selector switches between buyer and seller pipelines`
- `E2E: column header shows deal count and total value`

---

#### 7.4 — Transaction Dashboard

**What**: Transaction list with status filters, detail view with checklist progress, deadline alerts, and document management.

**Design**:

Transaction list page (`/transactions`):
- Status tabs: All | Active | Closing This Week | Overdue
- Table: property address, buyer/seller names, status, closing date, checklist progress bar, overdue items count
- Click row → transaction detail page

Transaction detail page (`/transactions/:id`):
- Header: property address, status badge, closing date, progress bar
- Parties section: buyer, seller, agents, TC, lender, title company
- Deadlines section: visual timeline of key dates with overdue highlighting
- Checklist section: grouped by category, check/uncheck items, add new items
- Documents section: upload, categorise, download documents
- Financing section: loan type, amount, rate, appraisal status

**Testing**:
- `E2E: transaction list shows active transactions with progress bars`
- `E2E: "Overdue" tab filters to transactions with past-due deadlines`
- `E2E: checklist item check/uncheck updates immediately with optimistic UI`
- `E2E: document upload via drag-and-drop stores file and shows in list`
- `E2E: deadline within 48 hours highlighted in orange, overdue in red`

---

## Phase 8: AI Features — Lead Scoring, NLQ & Message Drafting

### Purpose
Implement the AI-native differentiators: predictive lead scoring using engagement signals, natural language pipeline queries, and AI-generated follow-up message drafts. These features use Claude via the Anthropic API with prompt caching for cost efficiency. After this phase, agents receive AI-powered lead rankings, can query their pipeline in plain English, and get draft messages tailored to each lead.

### Tasks

#### 8.1 — AI Lead Scoring Engine

**What**: Score leads 0-100 based on engagement signals (email opens, property views, response speed, market timing) using a Claude-powered scoring model with configurable weights.

**Design**:

```typescript
// packages/ai/src/lead-scoring/scorer.ts
import Anthropic from "@anthropic-ai/sdk";

type LeadSignals = {
  emailOpenRate: number;         // 0-1
  emailClickRate: number;        // 0-1
  propertyViewCount: number;
  showingsCompleted: number;
  avgResponseTimeMinutes: number;
  daysSinceLastContact: number;
  daysSinceFirstContact: number;
  searchPreferences: ContactSearchPreferences | null;
  moveTimeline: string | null;   // from search_preferences
  preApprovalAmount: number | null;
  communicationCount: number;
};

type LeadScoreResult = {
  score: number;                 // 0-100
  temperature: "hot" | "warm" | "cold" | "dead";
  factors: Record<string, number>;  // per-factor contribution to score
  recommendedAction: string;     // "Schedule showing for 789 Pine St"
  predictedTimeline: string;     // "30-60 days"
  modelVersion: string;
};

// Scoring approach: structured output from Claude with factor weights
// System prompt includes the scoring rubric as a schema
// Lead signals are provided as user message context
// Claude returns a structured JSON response

// BullMQ job: 'score-leads'
// Runs every 6 hours for all active leads
// Also triggered on specific events: email opened, property viewed, showing completed
// Batch scoring: up to 20 leads per Claude API call using prompt caching
// Stores result in contacts.ai_insights JSONB and contacts.lead_score column
```

**Testing**:
- `Unit (mocked Claude): lead with high email engagement and recent showing scores 80+`
- `Unit (mocked Claude): lead with no activity in 60 days scores below 20`
- `Unit (mocked Claude): lead with pre-approval and immediate move timeline scores higher`
- `Integration: scoring job updates contacts.lead_score and contacts.ai_insights`
- `Integration: scoring triggered when email.opened event received for a lead`
- `Integration: batch scoring of 20 leads completes within 10 seconds`
- `Unit: scoring uses prompt caching (system prompt cached, only lead signals vary)`

---

#### 8.2 — Natural Language Query Engine

**What**: Allow agents to query their pipeline using plain English (e.g., "show me all buyers looking in the $600K range who haven't been contacted in 30 days") and return structured results.

**Design**:

```typescript
// packages/ai/src/nlq/query-engine.ts

// POST /api/ai/query
type NlqRequest = { query: string };
type NlqResponse = {
  interpretation: string;     // "Contacts where buyer_seller='buyer', maxPrice near 600000, lastContactedAt > 30 days ago"
  sql: string;                // generated SQL (for transparency, not executed directly)
  results: Contact[];         // actual query results
  resultCount: number;
  suggestedFollowUp?: string; // "Would you like to enrol these contacts in a drip campaign?"
};

// NLQ pipeline:
// 1. Send natural language query + database schema context to Claude
// 2. Claude generates a structured filter object (NOT raw SQL — safety)
// 3. Filter object is validated against ContactFilters Zod schema
// 4. Validated filters applied to ContactsService.list()
// 5. Results returned with interpretation

// Schema context (prompt-cached):
// Includes contacts table columns, JSONB field structures, valid enum values
// Cached as system prompt prefix — only the user's query varies per request

type GeneratedFilters = z.infer<typeof contactFiltersSchema> & {
  searchPreferencesFilter?: {
    minPrice?: number;
    maxPrice?: number;
    targetZips?: string[];
    propertyTypes?: string[];
  };
  daysWithoutContact?: number;
};
```

**Testing**:
- `Unit (mocked Claude): "buyers in 90210" generates filter {buyerSeller: "buyer", targetZips: ["90210"]}`
- `Unit (mocked Claude): "hot leads not contacted in 2 weeks" generates {leadTemperature: "hot", daysWithoutContact: 14}`
- `Unit (mocked Claude): "deals closing this month" generates deal filter with date range`
- `Integration: POST /api/ai/query returns contacts matching natural language query`
- `Integration: ambiguous query returns interpretation for user confirmation`
- `Integration: query that would return > 200 results is paginated`
- `Unit: generated filters are validated against Zod schema before execution (no SQL injection)`

---

#### 8.3 — AI Message Drafting

**What**: Generate personalised follow-up email and SMS drafts based on lead profile, communication history, pipeline stage, and matched properties.

**Design**:

```typescript
// POST /api/ai/draft-message
type DraftMessageRequest = {
  contactId: string;
  channel: "email" | "sms";
  context?: string;           // optional agent instruction: "mention the price reduction on Oak St"
};

type DraftMessageResponse = {
  subject?: string;            // email only
  body: string;
  tone: string;                // "professional", "friendly", "urgent"
  referencedProperties?: string[];  // property IDs mentioned
  disclaimers?: string[];     // any compliance notes
};

// Context assembled for Claude:
// - Contact profile (name, type, score, preferences, last 5 communications)
// - Current deal stage (if any)
// - Matched properties (from search preferences)
// - Recent market data (if available)
// - Agent tone preferences (from user profile)
// - Channel constraints (SMS: 160 char segments; email: longer form)

// agents can edit the draft before sending (was_edited flag in ai_content_log)
```

**Testing**:
- `Unit (mocked Claude): email draft for buyer with showing history references the property`
- `Unit (mocked Claude): SMS draft is under 320 characters (2 segments)`
- `Unit (mocked Claude): draft for cold lead includes re-engagement language`
- `Integration: POST /api/ai/draft-message returns draft within 3 seconds`
- `Integration: draft stores record in ai_content_log with was_used=false`
- `Integration: sending the draft updates ai_content_log.was_used=true`
- `Unit: draft includes unsubscribe mention for email channel`

---

## Phase 9: MLS/RESO Integration

### Purpose
Implement MLS listing data synchronisation via the RESO Web API (or SimplyRETS as an aggregator) so that property data is automatically imported and linked to lead profiles. After this phase, listing data flows into the CRM without manual entry, and contacts receive alerts when properties matching their search criteria are listed.

### Tasks

#### 9.1 — RESO Web API Client

**What**: Build a client that authenticates with MLS providers via OAuth 2.0 and fetches property data using OData v4 queries aligned with the RESO Data Dictionary 2.x.

**Design**:

```typescript
// packages/ai/../mls/reso-client.ts (placed in a new packages/mls package)

export class ResoClient {
  constructor(private config: {
    baseUrl: string;          // MLS provider's RESO Web API endpoint
    clientId: string;
    clientSecret: string;
    tokenUrl: string;         // OAuth 2.0 token endpoint
    scope?: string;
  }) {}

  // OAuth 2.0 Client Credentials flow (RESO RCP-026)
  async authenticate(): Promise<string> {
    // POST to tokenUrl with client_id/client_secret
    // Cache access_token until expires_in
    return accessToken;
  }

  // Fetch properties using OData v4 query syntax
  async getProperties(params: {
    filter?: string;          // OData $filter: "StandardStatus eq 'Active'"
    select?: string[];        // OData $select: ["ListingId", "ListPrice", "City"]
    orderBy?: string;         // OData $orderby: "ListPrice desc"
    top?: number;             // OData $top: 200
    skip?: number;            // OData $skip: 0
  }): Promise<ResoPropertyResponse> {
    // GET {baseUrl}/Property?$filter=...&$select=...
    // Returns OData JSON response with @odata.count and value[]
  }

  // Fetch single property by ListingKey
  async getProperty(listingKey: string): Promise<ResoProperty> {
    // GET {baseUrl}/Property('{listingKey}')
  }
}

// RESO Data Dictionary mapping (subset of 1700+ fields)
type ResoProperty = {
  ListingId: string;
  ListingKey: string;
  StandardStatus: "Active" | "Pending" | "Closed" | "Withdrawn" | "Expired";
  PropertyType: string;
  ListPrice: number;
  ClosePrice?: number;
  City: string;
  StateOrProvince: string;
  PostalCode: string;
  // ... 40+ additional mapped fields
  // All unmapped fields stored in properties.mls_data JSONB
};
```

**Testing**:
- `Unit (mocked HTTP): authenticate obtains access token via client credentials`
- `Unit (mocked HTTP): getProperties builds correct OData query string`
- `Unit (mocked HTTP): expired token triggers re-authentication`
- `Integration (mocked HTTP): full sync of 100 properties maps all RESO fields correctly`
- `Unit: unmapped RESO fields stored in mls_data JSONB without data loss`

---

#### 9.2 — MLS Sync Job & Property Matching

**What**: Scheduled BullMQ job that syncs new and updated listings from MLS, and matches them against contact search preferences to generate alerts.

**Design**:

```typescript
// BullMQ job: 'mls-sync'
// Schedule: every 15 minutes
// 1. Query RESO API for properties modified since last sync (ModificationTimestamp > lastSync)
// 2. Upsert into properties table (match on mls_source + mls_id)
// 3. For each new/price-changed property:
//    a. Query contacts with matching search_preferences (price range, property type, ZIP)
//    b. Create property interest records (type: 'matched')
//    c. Enqueue notification for matched contacts' assigned agents
// 4. Update lastMlsSyncAt on each property

// Property matching query (using JSONB operators):
// SELECT c.* FROM contacts c
// WHERE c.org_id = :orgId
//   AND c.buyer_seller IN ('buyer', 'both')
//   AND c.contact_type IN ('lead', 'prospect', 'active_client')
//   AND (c.search_preferences->>'maxPrice')::numeric >= :listPrice
//   AND (c.search_preferences->>'minPrice')::numeric <= :listPrice
//   AND c.search_preferences->'targetZips' ? :postalCode
```

**Testing**:
- `Integration (mocked RESO): sync imports 50 new listings, creates property records`
- `Integration (mocked RESO): updated listing price is reflected in existing property`
- `Integration: new listing matching buyer's search preferences creates interest record`
- `Integration: agent receives notification about matched property for their lead`
- `Integration: sync only fetches properties modified since last run`
- `Integration: sync handles pagination (>200 results per query)`
- `Unit: property matching correctly evaluates price range and ZIP code criteria`

---

## Phase 10: Activities, Tasks & Calendar Integration

### Purpose
Implement the unified activities system (tasks, appointments, showings, notes) with due-date tracking, Google/Outlook calendar sync, and action plan automation. After this phase, agents have a complete task management workflow with automated follow-up reminders.

### Tasks

#### 10.1 — Activities CRUD & Task Management

**What**: Unified CRUD for tasks, appointments, showings, and notes with due-date sorting, completion tracking, and overdue alerts.

**Design**:

```typescript
// Endpoints
// POST   /api/activities                     → Create activity
// GET    /api/activities                     → List activities (filtered by type, user, date, status)
// GET    /api/activities/:id                 → Activity detail
// PATCH  /api/activities/:id                 → Update activity (including complete/uncomplete)
// DELETE /api/activities/:id                 → Remove activity

// GET    /api/activities/today               → Today's tasks and appointments for current user
// GET    /api/activities/overdue             → Overdue tasks for current user

const activityFiltersSchema = z.object({
  activityType: z.enum(["task", "appointment", "showing", "note", "call_log", "email_log"]).optional(),
  userId: z.string().uuid().optional(),
  contactId: z.string().uuid().optional(),
  dealId: z.string().uuid().optional(),
  isCompleted: z.boolean().optional(),
  dueBefore: z.string().datetime().optional(),
  dueAfter: z.string().datetime().optional(),
  priority: z.enum(["low", "medium", "high", "urgent"]).optional(),
  sort: z.enum(["due_date", "created_at", "priority"]).default("due_date"),
  order: z.enum(["asc", "desc"]).default("asc"),
  limit: z.number().int().min(1).max(200).default(50),
  offset: z.number().int().min(0).default(0),
});
```

**Testing**:
- `Integration: POST /api/activities creates task linked to contact and deal`
- `Integration: PATCH /api/activities/:id with isCompleted=true sets completedAt`
- `Integration: GET /api/activities/today returns only today's uncompleted tasks`
- `Integration: GET /api/activities/overdue returns tasks with due_date < now and not completed`
- `Integration: showing activity includes property details in JSONB`

---

#### 10.2 — Action Plan Engine

**What**: Configurable multi-step automated follow-up templates triggered by events (new lead, showing completed, contract signed).

**Design**:

```typescript
// Action plans stored as two tables:
// action_plans: id, org_id, name, trigger_event, is_active
// action_plan_steps: id, action_plan_id, step_order, action_type, delay_minutes, template_body, ...

// Trigger events:
type ActionPlanTrigger =
  | "new_lead"
  | "showing_completed"
  | "contract_signed"
  | "deal_stage_changed"
  | "lead_scored_hot"
  | "no_contact_7_days"
  | "no_contact_30_days";

// Step action types:
type ActionPlanStepType = "email" | "sms" | "task" | "wait" | "condition";

// Endpoints
// POST   /api/action-plans                → Create action plan with steps
// GET    /api/action-plans                → List action plans
// PATCH  /api/action-plans/:id            → Update plan
// POST   /api/action-plans/:id/activate   → Activate
// POST   /api/action-plans/:id/deactivate → Deactivate
// POST   /api/action-plans/:id/test       → Test plan with a specific contact (dry run)

// BullMQ: event-driven triggers
// When a trigger event occurs (e.g., new lead created):
// 1. Find active action plans with matching trigger_event
// 2. For each matching plan, start executing steps sequentially
// 3. Wait steps delay execution of subsequent steps
// 4. Condition steps evaluate JSONB expressions to branch
```

**Testing**:
- `Integration: new lead event triggers "new_lead" action plan`
- `Integration: action plan sends email at step 1, waits 4 hours, creates task at step 3`
- `Integration: condition step evaluating lead_score > 50 skips to correct branch`
- `Integration: deactivated action plan is not triggered by events`
- `Integration: test endpoint executes plan in dry-run mode without sending real messages`

---

## Phase 11: Analytics & Reporting Dashboard

### Purpose
Build the analytics dashboard with agent performance metrics, pipeline velocity reporting, lead source ROI, and speed-to-lead measurements. After this phase, brokers and team leads can measure agent productivity, identify bottleneck pipeline stages, and evaluate which lead sources produce the highest conversion rates.

### Tasks

#### 11.1 — Agent Performance Metrics API

**What**: Aggregate agent activity data into performance metrics for configurable time periods.

**Design**:

```typescript
// GET /api/analytics/agent-performance
type AgentPerformanceQuery = {
  userId?: string;         // specific agent, or all agents in org
  periodStart: string;     // ISO 8601 date
  periodEnd: string;       // ISO 8601 date
  groupBy?: "day" | "week" | "month";
};

type AgentPerformanceMetrics = {
  userId: string;
  userName: string;
  period: { start: string; end: string };
  leadsReceived: number;
  leadsContactedWithin60s: number;
  avgResponseTimeSeconds: number;
  callsMade: number;
  emailsSent: number;
  smsSent: number;
  showingsCompleted: number;
  dealsCreated: number;
  dealsClosed: number;
  totalVolume: number;         // total deal value
  totalCommission: number;
  avgDaysToClose: number;
  conversionRate: number;      // deals closed / leads received
};

// Computed from:
// - communications table (calls, emails, SMS)
// - activities table (showings)
// - deals table (created, closed, values)
// - contacts table (lead assignment timestamps)
// - audit_log (speed-to-lead timing)
```

**Testing**:
- `Integration: agent with 10 leads and 3 closed deals shows 30% conversion rate`
- `Integration: speed-to-lead metric calculated from lead creation to first communication`
- `Integration: groupBy="month" returns monthly aggregated data`
- `Integration: request for all agents returns array sorted by total volume desc`
- `Integration: empty period returns zero metrics, not errors`

---

#### 11.2 — Pipeline & Lead Source Analytics API

**What**: Pipeline velocity metrics (avg days per stage, conversion by stage) and lead source ROI reporting.

**Design**:

```typescript
// GET /api/analytics/pipeline-velocity
type PipelineVelocityResponse = {
  pipelineId: string;
  pipelineName: string;
  stages: Array<{
    stageId: string;
    stageName: string;
    avgDaysInStage: number;
    dealsCurrentlyInStage: number;
    totalDealValue: number;
    conversionToNextStage: number;  // percentage
  }>;
  overallAvgDaysToClose: number;
  overallConversionRate: number;
};

// GET /api/analytics/lead-source-roi
type LeadSourceRoiResponse = {
  sources: Array<{
    leadSource: string;
    totalLeads: number;
    convertedToDeals: number;
    closedDeals: number;
    totalRevenue: number;
    totalCommission: number;
    costPerLead?: number;        // if ad spend tracking configured
    roi?: number;                // (commission - cost) / cost
    avgDaysToConvert: number;
    conversionRate: number;
  }>;
};
```

**Testing**:
- `Integration: pipeline velocity shows avg 3 days in "New Lead" stage from test data`
- `Integration: stage with 0 deals shows avgDaysInStage as null, not error`
- `Integration: lead source ROI shows Zillow with highest conversion rate`
- `Integration: closed deal contributes to both totalRevenue and totalCommission for its source`

---

#### 11.3 — Analytics Dashboard Frontend

**What**: Web dashboard pages for agent performance, pipeline velocity, and lead source ROI with charts and date range controls.

**Design**:

Analytics page (`/analytics`):
- Date range picker (presets: This Week, This Month, This Quarter, Custom)
- Tabs: Agent Performance | Pipeline | Lead Sources
- Agent Performance tab:
  - Summary cards: total leads, avg response time, deals closed, total volume
  - Agent comparison table with sparkline trends
  - Speed-to-lead chart (bar: % responding within 60s, 5min, 30min, 1hr, 24hr)
- Pipeline tab:
  - Funnel visualisation (stage → stage conversion rates)
  - Avg days per stage bar chart
  - Stalled deals table (deals in same stage > 14 days)
- Lead Sources tab:
  - ROI table sortable by conversion rate, volume, and commission
  - Source comparison bar chart

Charts use Recharts (React-based, SSR-compatible, well-maintained).

**Testing**:
- `E2E: analytics page loads with default "This Month" data`
- `E2E: changing date range updates all charts and tables`
- `E2E: agent performance table shows all agents with correct metrics`
- `E2E: pipeline funnel shows decreasing bar widths from first to last stage`
- `E2E: lead source table sortable by clicking column headers`

---

## Phase 12: AI Contract Review & Advanced Features

### Purpose
Implement the advanced AI features that represent the strongest differentiators: AI contract review with key date extraction and clause flagging, geographic farming with predictive seller scoring, and market snapshot report generation. These are the "Nice-to-have (backlog)" features that push the product beyond parity with incumbents.

### Tasks

#### 12.1 — AI Contract Review

**What**: When a contract document is uploaded to a transaction, automatically extract key dates, contingencies, and flag non-standard clauses using Claude.

**Design**:

```typescript
// packages/ai/src/contract-review/reviewer.ts

type ContractReviewResult = {
  status: "reviewed" | "flagged" | "error";
  reviewedAt: string;
  keyDatesExtracted: Record<string, string>;  // { "closing": "2026-06-30", "inspection_deadline": "2026-06-01" }
  contingencies: Array<{
    type: string;             // "inspection", "financing", "appraisal", "sale_of_home"
    description: string;
    deadline?: string;
    status: "active" | "waived" | "satisfied";
  }>;
  flags: Array<{
    severity: "info" | "warning" | "critical";
    clause: string;           // section reference
    description: string;
    recommendation?: string;
  }>;
  summary: string;            // 2-3 sentence plain-English summary
};

// Pipeline:
// 1. Document uploaded to transaction with type "contract" or "addendum"
// 2. BullMQ job 'contract-review' enqueued
// 3. Extract text from PDF (pdf-parse library)
// 4. Send to Claude with system prompt containing contract review rubric
// 5. Claude returns structured ContractReviewResult
// 6. Store result in transactions.ai_review JSONB
// 7. If any critical flags: notify assigned agent and TC
// 8. Auto-populate transaction deadlines from extracted dates
```

**Testing**:
- `Unit (mocked Claude): standard purchase agreement extracts closing date, inspection deadline`
- `Unit (mocked Claude): non-standard repair credit clause flagged as warning`
- `Unit (mocked Claude): missing inspection contingency flagged as critical`
- `Integration: contract upload triggers review job`
- `Integration: extracted dates auto-populate transaction.deadlines JSONB`
- `Integration: critical flag sends notification to assigned agent`
- `Unit: PDF text extraction handles multi-page contracts`

---

#### 12.2 — Market Snapshot Reports

**What**: Generate personalised market update reports for past-client database nurture, referencing local market statistics and recent sales from MLS data.

**Design**:

```typescript
// POST /api/ai/market-snapshot
type MarketSnapshotRequest = {
  contactId: string;          // generate for specific contact
  // OR
  contactFilter?: {           // generate for multiple contacts matching filter
    contactType: "past_client";
    postalCodes?: string[];
  };
};

type MarketSnapshotReport = {
  contactId: string;
  subject: string;            // email subject line
  htmlBody: string;           // rendered HTML report
  stats: {
    medianListPrice: number;
    medianSalePrice: number;
    avgDaysOnMarket: number;
    newListingsCount: number;
    closedSalesCount: number;
    priceChangePercent: number;  // YoY
    inventoryMonths: number;
  };
  featuredListings: Array<{
    mlsId: string;
    address: string;
    price: number;
    photoUrl?: string;
  }>;
};

// BullMQ scheduled job: 'market-snapshot-generator'
// Runs monthly (configurable per org)
// For each past_client:
//   1. Determine target area from client's property address or search preferences
//   2. Query local market stats from properties table
//   3. Generate personalised report via Claude
//   4. Send via email (with unsubscribe link)
```

**Testing**:
- `Unit (mocked Claude): report for Pasadena 91101 includes local median price and DOM`
- `Unit (mocked Claude): report references contact by first name`
- `Integration: batch generation for 10 past clients produces 10 unique reports`
- `Integration: report includes 3-5 featured listings from contact's area`
- `Integration: report email includes CAN-SPAM compliant unsubscribe link`

---

#### 12.3 — Predictive Seller Scoring (Geographic Farming)

**What**: AI-powered identification of homeowners in a target geographic area who are most likely to list their property within 90 days, based on MLS turnover patterns and property data signals.

**Design**:

```typescript
// POST /api/ai/seller-scoring
type SellerScoringRequest = {
  targetArea: {
    postalCodes?: string[];
    city?: string;
    boundingBox?: { neLat: number; neLng: number; swLat: number; swLng: number };
  };
  timeframeMonths: number;    // 3, 6, or 12
};

type SellerScoringResult = {
  area: string;
  propertiesAnalysed: number;
  highProbability: Array<{
    propertyId: string;
    address: string;
    ownerName?: string;
    score: number;            // 0-100 likelihood to list
    signals: string[];        // ["owned 7+ years", "equity gain > 40%", "neighborhood turnover high"]
    estimatedValue: number;
    lastSaleDate?: string;
    lastSalePrice?: number;
  }>;
};

// Scoring signals (from MLS data + public records when available):
// - Years of ownership (longer = higher probability of listing)
// - Recent neighborhood turnover rate
// - Price appreciation since purchase (equity motivation)
// - Property tax assessment increases
// - Comparable sales in immediate vicinity
// - Seasonal patterns (spring listing season)
```

**Testing**:
- `Unit (mocked Claude): property owned 10+ years in high-turnover area scores above 70`
- `Unit (mocked Claude): recently purchased property (< 2 years) scores below 20`
- `Integration: scoring request returns ranked list of properties in target ZIP`
- `Integration: results include estimatedValue based on comparable sales`
- `Unit: bounding box filter correctly limits to geographic area`

---

## Phase Summary & Dependencies

```
Phase 1:  Foundation (Scaffolding, DB, Docker, API bootstrap) ─── required by everything
    │
Phase 2:  Auth, Multi-Tenancy & Core CRUD ─── requires Phase 1
    │
    ├── Phase 3:  Pipeline, Deals & Properties ─── requires Phase 2
    │       │
    │       ├── Phase 4:  Communication Engine & TCPA ─── requires Phase 2
    │       │       │
    │       │       └── Phase 5:  Speed-to-Lead & Lead Routing ─── requires Phase 4
    │       │
    │       └── Phase 6:  Transaction Coordination ─── requires Phase 3
    │
    ├── Phase 7:  Web Frontend — Core Dashboard ─── requires Phases 3, 4, 6
    │
    ├── Phase 8:  AI Features (Scoring, NLQ, Drafting) ─── requires Phases 2, 3, 4
    │
    ├── Phase 9:  MLS/RESO Integration ─── requires Phase 3
    │
    ├── Phase 10: Activities, Tasks & Calendar ─── requires Phase 2
    │
    ├── Phase 11: Analytics & Reporting ─── requires Phases 3, 4, 7
    │
    └── Phase 12: AI Contract Review & Advanced Features ─── requires Phases 6, 8, 9

Parallelism opportunities:
  - Phases 3 and 4 can be developed concurrently after Phase 2
  - Phases 8, 9, and 10 can be developed concurrently after Phase 3
  - Phase 7 can begin as soon as Phase 3 API is stable (frontend can mock missing APIs)
  - Phase 11 can begin once Phase 7 frontend shell exists and Phases 3-4 provide data
```

---

## Definition of Done (per phase)

1. All tasks in the phase are implemented with production-quality code.
2. All unit tests pass (`pnpm test`).
3. All integration tests pass against local Docker services.
4. ESLint reports zero errors (`pnpm lint`).
5. TypeScript strict mode reports zero errors (`pnpm typecheck`).
6. Docker build succeeds for all affected services (`docker compose build`).
7. New features work end-to-end via API (verified by integration tests or manual curl).
8. New API endpoints appear in the auto-generated OpenAPI spec at `/docs`.
9. Database migrations are generated and apply cleanly to a fresh database.
10. New environment variables documented in `.env.example`.
11. No secrets or credentials committed to source control.
12. Audit log entries created for all data mutations.
13. Multi-tenancy verified: data from org A is not accessible by org B.
