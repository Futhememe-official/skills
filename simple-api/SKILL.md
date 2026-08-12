# Skill: API Base Template (Fastify + Better Auth + Prisma)

## Description

Use this skill when the user wants to create a new API project from scratch using the standard stack: **Fastify + Better Auth + Prisma + Zod + TypeScript**.

---

## Stack

| Layer                 | Technology                                       |
| --------------------- | ------------------------------------------------ |
| HTTP Framework        | Fastify v5                                       |
| Authentication        | Better Auth v1.6 (email/password + OAuth)        |
| ORM                   | Prisma + PostgreSQL                              |
| Validation            | Zod + fastify-type-provider-zod                  |
| Documentation         | @fastify/swagger + @scalar/fastify-api-reference |
| Environment variables | @t3-oss/env-nextjs                               |
| Runtime               | tsx (dev) + tsup (build)                         |
| Package manager       | pnpm                                             |

---

## Setup Checklist

- [ ] 1. Initialize project with pnpm and configure TypeScript
- [ ] 2. Create folder structure
- [ ] 3. Install dependencies
- [ ] 4. Configure environment variables (`src/env/index.ts`)
- [ ] 5. Configure Prisma and base schema (`prisma/schema.prisma`)
- [ ] 6. Configure Docker Compose for PostgreSQL
- [ ] 7. Configure Prisma client (`src/lib/prisma.ts`)
- [ ] 8. Configure Better Auth (`src/lib/auth.ts`)
- [ ] 9. Create custom error classes
- [ ] 10. Create global error handler (`src/http/error-handler.ts`)
- [ ] 11. Create auth middleware (`src/http/middlewares/auth.ts`)
- [ ] 12. Create Fastify type declarations (`@types/fastify.d.ts`)
- [ ] 13. Build main server (`src/http/server.ts`)
- [ ] 14. Create example route (`src/http/routes/example/`)
- [ ] 15. Configure scripts in `package.json`
- [ ] 16. Configure ESLint and Prettier
- [ ] 17. Create `.env` and `.gitignore`

Note: Check the better-auth documentation for more details on how to configure OAuth and authentication routes. https://better-auth.com/llms.txt

---

## Folder Structure

```
project-root/
├── @types/
│   └── fastify.d.ts          # FastifyRequest augmentation
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── src/
│   ├── env/
│   │   └── index.ts          # Env vars validation with Zod
│   ├── lib/
│   │   ├── auth.ts           # Better Auth instance
│   │   └── prisma.ts         # PrismaClient instance
│   ├── http/
│   │   ├── server.ts         # Fastify server entry point
│   │   ├── error-handler.ts  # Global error handler
│   │   ├── middlewares/
│   │   │   └── auth.ts       # Auth plugin (getCurrentUserId)
│   │   └── routes/
│   │       ├── _errors/
│   │       │   ├── bad-request-error.ts
│   │       │   └── unauthorized-error.ts
│   │       └── example/
│   │           ├── index.ts
│   │           └── some-route.ts
│   └── utils/
├── docker-compose.yml
├── package.json
├── tsconfig.json
├── tsup.config.ts
├── eslint.js
├── prettier.mjs
└── .env
```

---

## Base Files to Generate

### `package.json` (scripts)

```json
{
  "scripts": {
    "dev": "pnpm env:load tsx watch src/http/server.ts",
    "build": "tsup",
    "start": "node dist/http/server.js",
    "db:seed": "pnpm env:load prisma db seed",
    "db:migrate": "pnpm env:load prisma migrate dev",
    "db:studio": "pnpm env:load prisma studio",
    "env:load": "dotenv -e .env --"
  }
}
```

### Dependencies

```bash
# Prod
pnpm add fastify @fastify/cors @fastify/jwt @fastify/swagger @fastify/swagger-ui \
  fastify-plugin fastify-type-provider-zod \
  @scalar/fastify-api-reference \
  @prisma/client better-auth \
  @t3-oss/env-nextjs zod

# Dev
pnpm add -D prisma tsx tsup typescript @types/node \
  dotenv-cli @faker-js/faker \
  @rocketseat/eslint-config eslint-plugin-simple-import-sort prettier
```

### `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "outDir": "dist",
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src", "@types"]
}
```

### `tsup.config.ts`

```ts
import { defineConfig } from "tsup";

export default defineConfig({
  entry: ["src/http/server.ts"],
  format: ["esm"],
  outDir: "dist",
});
```

### `docker-compose.yml`

```yaml
version: "3.7"
services:
  pg:
    image: bitnami/postgresql:latest
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=docker
      - POSTGRES_PASSWORD=docker
      - POSTGRES_DB=<project_name>
```

### `.env`

```env
SERVER_PORT=3333
DATABASE_URL="postgresql://docker:docker@localhost:5432/<project_name>"
BETTER_AUTH_SECRET=<generate with: openssl rand -base64 32>
BETTER_AUTH_URL=http://localhost:3333
JWT_SECRET=<generate with: openssl rand -base64 32>
GITHUB_OAUTH_CLIENT_ID=
GITHUB_OAUTH_CLIENT_SECRET=
```

### `src/env/index.ts`

```ts
import { createEnv } from "@t3-oss/env-nextjs";
import { z } from "zod";

export const env = createEnv({
  server: {
    PORT: z.coerce.number().default(3333),
    DATABASE_URL: z.url(),
    BETTER_AUTH_SECRET: z.string(),
    BETTER_AUTH_URL: z.url(),
    JWT_SECRET: z.string(),
    GITHUB_OAUTH_CLIENT_ID: z.string(),
    GITHUB_OAUTH_CLIENT_SECRET: z.string(),
  },
  client: {},
  shared: {},
  runtimeEnv: {
    PORT: process.env.SERVER_PORT,
    DATABASE_URL: process.env.DATABASE_URL,
    BETTER_AUTH_SECRET: process.env.BETTER_AUTH_SECRET,
    BETTER_AUTH_URL: process.env.BETTER_AUTH_URL,
    JWT_SECRET: process.env.JWT_SECRET,
    GITHUB_OAUTH_CLIENT_ID: process.env.GITHUB_OAUTH_CLIENT_ID,
    GITHUB_OAUTH_CLIENT_SECRET: process.env.GITHUB_OAUTH_CLIENT_SECRET,
  },
  emptyStringAsUndefined: true,
});
```

### `prisma/schema.prisma`

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// Required Better Auth models:
model User {
  id            String    @id
  name          String
  email         String    @unique
  emailVerified Boolean   @default(false)
  image         String?
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @default(now()) @updatedAt
  sessions      Session[]
  accounts      Account[]
  members       Member[]
  invitations   Invitation[]
  @@map("user")
}

model Session {
  id                   String   @id
  expiresAt            DateTime
  token                String   @unique
  createdAt            DateTime @default(now())
  updatedAt            DateTime @updatedAt
  ipAddress            String?
  userAgent            String?
  userId               String
  user                 User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  activeOrganizationId String?
  @@map("session")
}

model Account {
  id                    String    @id
  accountId             String
  providerId            String
  userId                String
  user                  User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  accessToken           String?
  refreshToken          String?
  idToken               String?
  accessTokenExpiresAt  DateTime?
  refreshTokenExpiresAt DateTime?
  scope                 String?
  password              String?
  createdAt             DateTime  @default(now())
  updatedAt             DateTime  @updatedAt
  @@map("account")
}

model Verification {
  id         String   @id
  identifier String
  value      String
  expiresAt  DateTime
  createdAt  DateTime @default(now())
  updatedAt  DateTime @default(now()) @updatedAt
  @@map("verification")
}

model Organization {
  id          String       @id
  name        String
  slug        String       @unique
  logo        String?
  createdAt   DateTime
  metadata    String?
  members     Member[]
  invitations Invitation[]
  @@map("organization")
}

model Member {
  id             String       @id
  organizationId String
  organization   Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  userId         String
  user           User         @relation(fields: [userId], references: [id], onDelete: Cascade)
  role           String
  createdAt      DateTime
  @@map("member")
}

model Invitation {
  id             String       @id
  organizationId String
  organization   Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  email          String
  role           String?
  status         String
  expiresAt      DateTime
  inviterId      String
  user           User         @relation(fields: [inviterId], references: [id], onDelete: Cascade)
  @@map("invitation")
}
```

### `src/lib/prisma.ts`

```ts
import { PrismaClient } from "@prisma/client";

export const prisma = new PrismaClient({
  log: ["query"],
});
```

### `src/lib/auth.ts`

```ts
import { betterAuth } from "better-auth";
import { prismaAdapter } from "better-auth/adapters/prisma";
import { organization, openAPI } from "better-auth/plugins";
import { prisma } from "./prisma";
import { env } from "@/env";

export const auth = betterAuth({
  database: prismaAdapter(prisma, {
    provider: "postgresql",
  }),
  emailAndPassword: {
    enabled: true,
  },
  socialProviders: {
    github: {
      clientId: env.GITHUB_OAUTH_CLIENT_ID,
      clientSecret: env.GITHUB_OAUTH_CLIENT_SECRET,
    },
  },
  plugins: [organization(), openAPI()],
  session: {
    expiresIn: 60 * 60 * 24 * 7, // 7 days
    updateAge: 60 * 60 * 24, // renews every 1 day
  },
  trustedOrigins: ["http://localhost:3000"],
});
```

### `src/http/routes/_errors/bad-request-error.ts`

```ts
export class BadRequestError extends Error {
  constructor(message: string) {
    super(message ?? "bad request");
  }
}
```

### `src/http/routes/_errors/unauthorized-error.ts`

```ts
export class UnauthorizedError extends Error {}
```

### `src/http/error-handler.ts`

```ts
import type { FastifyInstance } from "fastify";
import { ZodError } from "zod";
import { BadRequestError } from "./routes/_errors/bad-request-error";
import { UnauthorizedError } from "./routes/_errors/unauthorized-error";

type FastifyErrorHandler = FastifyInstance["errorHandler"];

export const errorHandler: FastifyErrorHandler = (error, request, reply) => {
  if (error instanceof ZodError) {
    return reply.status(400).send({
      message: "Validation error",
      errors: error.flatten().fieldErrors,
    });
  }
  if (error instanceof BadRequestError) {
    return reply.status(400).send({ message: error.message });
  }
  if (error instanceof UnauthorizedError) {
    return reply.status(401).send({ message: error.message });
  }
  console.error(error);
  return reply.status(500).send({ message: "Internal server error" });
};
```

### `src/http/middlewares/auth.ts`

```ts
import { FastifyInstance } from "fastify";
import { fastifyPlugin } from "fastify-plugin";
import { UnauthorizedError } from "../routes/_errors/unauthorized-error";
import { auth } from "@/lib/auth";

export const authMiddleware = fastifyPlugin(async (app: FastifyInstance) => {
  app.addHook("preHandler", async (request) => {
    request.getCurrentUserId = async () => {
      try {
        const session = await auth.api.getSession({
          headers: request.headers,
        });
        if (!session?.user?.id) {
          throw new UnauthorizedError("Invalid auth token");
        }
        return session.user.id;
      } catch {
        throw new UnauthorizedError("Invalid auth token");
      }
    };
  });
});
```

### `@types/fastify.d.ts`

```ts
import "fastify";

declare module "fastify" {
  export interface FastifyRequest {
    getCurrentUserId(): Promise<string>;
  }
}
```

### `src/http/server.ts`

```ts
import fastify from "fastify";
import {
  jsonSchemaTransform,
  serializerCompiler,
  validatorCompiler,
  ZodTypeProvider,
} from "fastify-type-provider-zod";
import { errorHandler } from "./error-handler";
import fastifySwagger from "@fastify/swagger";
import fastifyCors from "@fastify/cors";
import { env } from "@/env";
import { auth } from "@/lib/auth";
import fastifyScalar from "@scalar/fastify-api-reference";

const app = fastify().withTypeProvider<ZodTypeProvider>();

app.setSerializerCompiler(serializerCompiler);
app.setValidatorCompiler(validatorCompiler);
app.setErrorHandler(errorHandler);

app.register(fastifySwagger, {
  openapi: {
    info: {
      title: "<Project Name>",
      description: "<Project description>",
      version: "0.1.0",
    },
    components: {
      securitySchemes: {
        bearerAuth: {
          type: "http",
          scheme: "bearer",
          bearerFormat: "JWT",
        },
      },
    },
  },
  transform: jsonSchemaTransform,
});

app.register(fastifyScalar, {
  routePrefix: "/reference",
});

app.register(fastifyCors, {
  origin: ["http://localhost:3000"],
  credentials: true,
  methods: ["GET", "POST", "PUT", "DELETE", "OPTIONS", "PATCH"],
  allowedHeaders: ["Content-Type", "Authorization"],
});

// Auth handler (Better Auth wildcard)
app.route({
  method: ["GET", "POST"],
  url: "/api/auth/*",
  async handler(request, reply) {
    try {
      const url = new URL(request.url, `http://${request.headers.host}`);
      const headers = new Headers();
      Object.entries(request.headers).forEach(([key, value]) => {
        if (value) headers.append(key, value.toString());
      });
      const req = new Request(url.toString(), {
        method: request.method,
        headers,
        body: request.body ? JSON.stringify(request.body) : undefined,
      });
      const response = await auth.handler(req);
      reply.status(response.status);
      response.headers.forEach((value, key) => reply.header(key, value));
      reply.send(response.body ? await response.text() : null);
    } catch {
      reply
        .status(500)
        .send({ error: "Internal authentication error", code: "AUTH_FAILURE" });
    }
  },
});

// Register routes here:
// app.register(myRoute)

app.listen({ port: env.PORT }).then(() => {
  console.log(`HTTP Server running on port ${env.PORT}`);
});
```

### Exemplo de rota protegida (`src/http/routes/example/get-me.ts`)

```ts
import { FastifyInstance } from "fastify";
import { ZodTypeProvider } from "fastify-type-provider-zod";
import z from "zod";
import { prisma } from "@/lib/prisma";
import { authMiddleware } from "@/http/middlewares/auth";
import { BadRequestError } from "../_errors/bad-request-error";

export async function getMe(app: FastifyInstance) {
  app
    .withTypeProvider<ZodTypeProvider>()
    .register(authMiddleware)
    .get(
      "/me",
      {
        schema: {
          tags: ["users"],
          summary: "Get authenticated user",
          security: [{ bearerAuth: [] }],
          response: {
            200: z.object({
              user: z.object({
                id: z.string(),
                name: z.string().nullable(),
                email: z.email(),
              }),
            }),
          },
        },
      },
      async (request, reply) => {
        const userId = await request.getCurrentUserId();

        const user = await prisma.user.findUnique({
          select: { id: true, name: true, email: true },
          where: { id: userId },
        });

        if (!user) throw new BadRequestError("User not found.");

        return reply.send({ user });
      },
    );
}
```

---

## Setup Commands After Creating the Files

```bash
# 1. Start the database
docker compose up -d

# 2. Generate Prisma client and run migrations
pnpm db:migrate

# 3. Run in dev mode
pnpm dev

# 4. Access documentation
# http://localhost:3333/reference
```

---

## Important Conventions

- Every protected route uses `.register(authMiddleware)` before its handlers
- Business errors = `BadRequestError` or `UnauthorizedError` (never `throw new Error`)
- Schema validation always with `Zod` inline in the route
- Environment variables always via `env` imported from `@/env`
- Imports use the `@/` alias mapped to `./src/`
- Routes grouped by domain under `src/http/routes/<domain>/`
- Each route module exports an `async function routeName(app: FastifyInstance)`
