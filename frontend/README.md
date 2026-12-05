# MBB frontend

[Project overview](../README.md) · [Current architecture](../docs/architecture.md)

The React workspace serves MBB operators and administrators. Inbox supports conversation ownership, replies, notes, escalation, offer lookup, and order draft preparation. The Business workspace includes Products, Stock, Orders, exchange rates, and Customers. The [router](src/app/router.tsx) defines available routes and role restrictions.

The workspace is part of the actively developed MBB codebase. The setup below is for development and controlled validation. See the [project status](../README.md#project-status).

## Develop locally

Use a Node 22 release supported by the project dependencies. Run these commands from `frontend/`.

```powershell
npm ci
npm run typecheck
npm run lint
npm run test:run -- --maxWorkers=1
npm run build
```

`npm run dev` starts the Vite development server. `npm run test` runs Vitest in watch mode. The frontend suites use mocked HTTP contracts. For a real browser check against FastAPI and disposable PostgreSQL, use the [root README's regression command](../README.md#develop-locally).

## Run the authenticated workspace

Nginx builds the React bundle in a Node build stage and serves it alongside the same-origin FastAPI proxy. From the repository root, build the image with `docker compose build nginx`. Use `--build` when starting Compose after frontend changes. Choose the [Compose services and override](../README.md#develop-locally) for your environment.

- Serve the workspace over HTTPS so the browser can use its Secure session cookie.
- Enable `BROWSER_AUTH_ENABLED` and set `BROWSER_ALLOWED_ORIGIN` to the exact browser origin, including its port when applicable.
- Supply independent `BROWSER_SESSION_HMAC_SECRET`, `BROWSER_CSRF_HMAC_SECRET`, and `BROWSER_IDEMPOTENCY_HMAC_SECRET` values through the API environment.
- Provision operator accounts using the [backend account script](../backend/scripts/operator_accounts.py).

Browser routes can fall back to `index.html` for direct navigation. API requests, static asset misses, and explicit health routes retain their own responses. Manual reply acceptance requires Baileys mode. See the [local HTTPS validation report](../docs/bca2-slice3-validation.md) for the recorded Inbox workflow.

## Security rules

- API calls use relative same-origin URLs, `credentials: "same-origin"`, and `cache: "no-store"`.
- CSRF values exist only in the in-memory authentication provider and are replaced after session rotation.
- The secure HttpOnly cookie remains authoritative and is never read, written, or deleted by JavaScript.
- Authentication state and credentials are never stored in local storage, session storage, IndexedDB, service workers, or URLs.
- Session expiration removes protected frontend state. Authentication service failure is shown as unavailable, never as proof that the user is anonymous.
- The frontend has no direct access to PostgreSQL, Redis, Celery, Baileys, messaging providers, or other external capabilities.
- Response-header `X-Request-ID` takes precedence over a body request ID; only the safe normalized reference is presented.
- Only valid supported filters are serialized into the URL. Opaque cursors, phone values, previews, and other conversation data remain outside URLs and browser persistence.
- The queue renders the backend-masked phone as received, treats customer text as plain text, and replaces non-text previews with safe local media labels.
- Conversation details and history remain in React memory only. Message content is rendered as plain text, provider media locations are never exposed, and older-page cursors never enter the browser URL.
- Responsive context is a read-only modal drawer below the desktop breakpoint. It makes the application inert while open, traps keyboard focus, closes with Escape, and returns focus to its Details trigger.

## Code map

- `src/app/` defines routing and the application shell.
- `src/auth/` reconstructs identity through `GET /api/v1/auth/session` before showing protected routes.
- `src/api/` is the typed HTTP boundary. It applies request security defaults and centralizes session-expiry handling.
- `src/features/` contains Inbox and Business workflows. Inbox preserves list context, handles stale requests, and keeps pagination cursors in memory.
- `src/styles/` defines responsive layouts, focus treatments, and reduced-motion behavior.

## Dependency audit boundary

A recorded dependency audit flagged `GHSA-qwww-vcr4-c8h2` through `react-router@7.18.2`. The reviewed advisory states that it applies only to unstable React Server Component APIs. This frontend is a client-only Vite application using declarative `BrowserRouter` routes; it has no React Server Components, SSR, loaders, actions, or server-action endpoints, so the affected execution path is absent. Reassess this exception before introducing any server-rendering or RSC routing mode, and check the current dependency audit when updating the lockfile.
