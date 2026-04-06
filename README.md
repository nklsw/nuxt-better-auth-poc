# Nuxt 4 + better-auth Reference Implementation

A minimal reference implementation demonstrating how to integrate [better-auth](https://www.better-auth.com/) with a Nuxt 4 fullstack application, with proper support for both **Server-Side Rendering (SSR)** and **Client-Side Rendering (CSR)**.

## Quick Start

```bash
# Install dependencies
pnpm install

# Create the .env file
cp .env.example .env  # or create it manually (see below)

# Run database migrations
pnpm drizzle-kit push

# Start the dev server
pnpm dev
```

### Environment Variables

Create a `.env` file in the project root:

```env
BETTER_AUTH_SECRET=your-secret-key       # A random secret for signing tokens
BETTER_AUTH_URL=http://localhost:3000     # Base URL of your app
DB_FILE_NAME=file:local.db               # SQLite database file path
```

## Architecture Overview

```
Browser                          Server (Nuxt/Nitro)
  |                                  |
  |  1. Request /dashboard           |
  |--------------------------------->|
  |                                  |  2. Middleware: authClient.useSession(useFetch)
  |                                  |     -> internal fetch to /api/auth/get-session
  |                                  |     -> better-auth checks cookie, returns session
  |                                  |
  |  3. HTML with session data       |
  |<---------------------------------|
  |                                  |
  |  4. Hydration: session state     |
  |     transferred to client        |
  |                                  |
  |  5. Client-side navigation       |
  |     (useSession uses cached      |
  |      data from useFetch)         |
```

## How It Works

### 1. Server-Side Auth Configuration (`lib/auth.ts`)

The server-side auth instance is configured with better-auth and the Drizzle adapter for SQLite:

```ts
export const auth = betterAuth({
  database: drizzleAdapter(db, { provider: "sqlite", schema: { ...schema } }),
  emailAndPassword: { enabled: true, requireEmailVerification: false },
});
```

### 2. API Route Handler (`server/api/auth/[...all].ts`)

A catch-all Nitro handler delegates all `/api/auth/*` requests to better-auth:

```ts
export default defineEventHandler((event) => {
  return auth.handler(toWebRequest(event));
});
```

This exposes endpoints like `/api/auth/sign-in/email`, `/api/auth/sign-up/email`, `/api/auth/get-session`, etc.

### 3. Client-Side Auth (`lib/auth-client.ts`)

The Vue-specific auth client auto-detects the API at `/api/auth`:

```ts
import { createAuthClient } from "better-auth/vue";
export const authClient = createAuthClient({});
export const { signIn, signOut, signUp, useSession } = authClient;
```

### 4. SSR-Compatible Session Fetching

The key pattern that makes auth work across SSR and CSR is passing `useFetch` to `useSession`:

```ts
const { data: session } = await authClient.useSession(useFetch);
```

**Why this matters:**

- During **SSR**, `useFetch` makes an internal server-side request to `/api/auth/get-session`, forwarding the browser's cookies. The session data is serialized into the HTML payload.
- During **CSR hydration**, `useFetch` reuses the data already fetched during SSR (no duplicate request).
- During **client-side navigation**, `useFetch` makes a client-side fetch to the same endpoint.

### 5. Auth Middleware (`app/middleware/00.auth.global.ts`)

A global middleware protects routes and redirects:

```ts
export default defineNuxtRouteMiddleware(async (to) => {
  const { data: loggedIn } = await authClient.useSession(useFetch);

  if (to.path.startsWith("/dashboard") && !loggedIn.value) {
    return navigateTo("/login");
  }
  if ((to.path.startsWith("/login") || to.path.startsWith("/register")) && loggedIn.value) {
    return navigateTo("/dashboard");
  }
});
```

The `00.` prefix ensures this middleware runs before any others.

### 6. Post-Login Navigation

After login/registration, the app uses `navigateTo('/dashboard', { external: true })`:

```ts
await navigateTo("/dashboard", { external: true });
```

The `external: true` flag forces a **full page reload** instead of a client-side navigation. This is necessary because better-auth sets an HTTP-only cookie on the sign-in response, but Nuxt's client-side router would navigate before the cookie is available for the next SSR request. A full reload ensures the cookie is sent with the initial SSR request to `/dashboard`.

## Project Structure

```
lib/
  auth.ts                    # Server-side better-auth configuration
  auth-client.ts             # Client-side Vue auth client

server/
  api/auth/[...all].ts       # Catch-all API route for better-auth
  db/schema/auth.ts          # Drizzle ORM schema (user, session, account, verification)
  db/migrations/             # Database migrations
  utils/db.ts                # Database client (libsql/SQLite)

app/
  middleware/00.auth.global.ts  # Global auth guard middleware
  pages/
    index.vue                # Landing page
    login.vue                # Login form with Zod validation
    register.vue             # Registration form with Zod validation
    dashboard.vue            # Protected page (shows SSR vs CSR indicator)

drizzle.config.ts            # Drizzle Kit configuration
nuxt.config.ts               # Nuxt configuration
.env                         # Environment variables
```

## Key Considerations

### SSR + Auth Cookie Forwarding

When `useFetch` runs on the server during SSR, Nuxt automatically forwards the incoming request's cookies to internal API calls. This is what allows the session check to work during SSR without any extra configuration.

### Session Caching with `useFetch`

By passing `useFetch` to `useSession`, the session data participates in Nuxt's data fetching lifecycle:

- Data is fetched once during SSR and transferred to the client via the payload
- Subsequent client-side navigations may reuse cached data or re-fetch as needed
- This prevents the "flash of unauthenticated content" that would happen with client-only session fetching

### Database Schema

The database schema in `server/db/schema/auth.ts` follows better-auth's expected structure with four tables:

- **user** - User accounts (email, name, etc.)
- **session** - Active sessions with tokens and expiry
- **account** - Auth provider accounts (email/password or OAuth)
- **verification** - Email verification tokens

### Adding Protected Routes

To protect additional routes, extend the middleware check:

```ts
const isProtected = to.path.startsWith("/dashboard") || to.path.startsWith("/settings");
```

Or use a route meta approach for more flexibility.

## Tech Stack

- **Nuxt 4** - Vue fullstack framework
- **better-auth** - Authentication library
- **Drizzle ORM** - TypeScript ORM
- **libsql/SQLite** - Database
- **Nuxt UI** - UI component library
- **Zod** - Schema validation
