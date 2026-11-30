# CLAUDE.md — @ghayma/sdk (Ghayma-SDK)

> **Source of truth — Ghayma-Architect.** Before changing platform behavior, read the relevant page in the Ghayma-Architect repo (sibling folder `Ghayma-Architect/`); update it in the same work-cycle after merging a behavior change. Every PR here carries the `Ghayma-Architect updated / not needed` checkbox.

## Project overview

`@ghayma/sdk` is the runtime SDK an app running on Ghayma imports. Two entry points:

- **Server** (`@ghayma/sdk`) holds a project API key (`gsk_…`): auth-app user administration, storage helpers, database connection details.
- **Client** (`@ghayma/sdk/client`) runs in the browser: `GhaymaAuth` end-user login, sessions, 2FA, against the auth service (`auth.ghayma.tech`) with an app slug. It never holds the project key.

Infrastructure management (creating or deleting buckets, databases and auth apps, rotation, expose, backups) is NOT in this package: it lives in the console and the `ghayma` CLI. Zero runtime dependencies; native `fetch` (Node 18+).

**The repo is public** (GitHub `bz-reda/Ghayma-SDK`; the local folder is `Admin-SDK/` and `package.json` still points at an older repository URL). Nothing internal goes into code, comments, tests or PRs.

## Rules that always apply

The workspace root `CLAUDE.md` holds the full version. In short:
- Customers' apps import this. A change to a request, a response type or an env name is a breaking change until proven otherwise. Discovery → plan → the maintainer's approval → phased commits.
- Work in a worktree cut from a fresh `origin/main`, one session per worktree. One PR for the change; the maintainer merges. Never push to `main`, never merge.
- **Publishing is the maintainer's step** (`npm publish`, 2FA). Never publish, and never bump the version unless asked. Tags lag the published version: read `package.json` and `CHANGELOG.md`, not the tags.
- No `Co-Authored-By` or AI attribution in commits, PRs or repo content.

## Commands

```bash
npm run build              # tsup: ESM + CJS + .d.ts
npm run dev                # watch mode
npm run typecheck          # type-check src
npm run typecheck:contract # also type-check test/types.contract.ts
npm test                   # typecheck:contract + build + node --test (test/*.test.mjs, test/client/*.test.mjs)
```

No linter. CI (`ci`, GitHub-hosted, Node 22): `npm ci`, `npm run typecheck`, `npm test`.

**Contract tests (`test/`)**: zero-dependency, Node's built-in runner, and they run the **built `dist/`**.
- `test/contract.test.mjs` stubs `globalThis.fetch` and asserts the request the SDK sends and the value it returns from a real backend payload. Add a case whenever a method touches a request field, a query parameter or a response wrapper key.
- `test/types.contract.ts` assigns real backend payloads to the SDK's response types. Excess-property checking makes it a two-way pin: a missing property means the SDK invented a field, an excess one means the SDK lacks a field the backend sends.
- `test/fixtures.mjs` holds the payloads, each cited to the Go struct it was transcribed from. **Update them when `../paas-api` changes a response.**
- `test/client/` holds the client entry's suites; `test/client-ip.test.mjs` checks both entries export the same `getClientIp`.

## Architecture

```
src/
├── http.ts             # HttpClient + GhaymaError + ClientConfig (credential resolution, warning)
├── index.ts            # Ghayma facade (server entry), re-exports the server public API
├── client-ip.ts        # getClientIp / IP_LITERAL, shared by BOTH entries: keep it free of server-only code
├── client/             # Browser entry (@ghayma/sdk/client)
│   ├── index.ts        #   GhaymaAuth; never imports http.ts or the server modules
│   ├── client.ts       #   auth-service HTTP client (X-Ghayma-Server-Key / X-Ghayma-Client-IP)
│   ├── token.ts        #   TokenManager (memory / localStorage)
│   ├── lock.ts         #   cross-tab refresh lock: Web Locks, localStorage lease as fallback
│   ├── pkce.ts         #   PKCE (storage key ghayma_pkce_verifier)
│   └── types.ts
├── storage/            # StorageClient: buckets, credentials, objects, presigned URLs, download
├── auth/               # AuthClient: auth-app USER administration (users, roles, reset links, stats)
└── database/           # DatabaseClient: list/get, credentials, connection, metrics
```

**Key pattern:** `Ghayma` is the server facade. It creates one `HttpClient` and injects it into `StorageClient`, `AuthClient` and `DatabaseClient`; every HTTP concern (credential header, retries, timeouts, error parsing) lives in `HttpClient`. The client entry is independent.

**Build:** tsup builds five entries (`index`, `storage/index`, `auth/index`, `database/index`, `client/index`) to ESM and CJS with declarations, source maps, tree-shaking and code splitting. The exports map allows `@ghayma/sdk/storage`, `/auth`, `/database`, `/client`.

## Key conventions

- All API paths follow `/api/v1/{resource}/{id}/{action}`. Default hosts: `https://api.ghayma.tech` (server), `https://auth.ghayma.tech` (client).
- **Credential**: `apiKey` → deprecated `apiToken` → `GHAYMA_API_KEY`. An account token (`gh_` / `et_`) still works but warns once per process.
- **Base URL**: explicit `baseUrl` → `GHAYMA_API_URL` → a legacy env name → the default. An empty variable counts as unset.
- **Client server key**: explicit `serverKey` → `GHAYMA_AUTH_SERVER_KEY_<SLUG>` → `GHAYMA_AUTH_SERVER_KEY` → the two legacy names, and never in a browser (a `serverKey` passed in a browser throws). The slug suffix is uppercased with every character outside `[A-Z0-9]` turned into `_`.
- **Visitor address**: `X-Ghayma-Server-Key` and `X-Ghayma-Client-IP` are sent together or not at all, and only when the address passes the IP-literal check. `getClientIp` reads `x-real-ip` only.
- **Retries**: 5xx and network errors only, exponential backoff with jitter (defaults: 30 s timeout, 2 retries). `rawFetch` is the streaming path (downloads), with its own 300 s timeout.
- `GhaymaError` carries `message`, `status`, `code`, `details`.
- **Databases**: engines are `postgres`, `mongodb`, `valkey`. `getCredentials` / `getConnection` return only the calling site's own credential and work in-cluster only; the backend answers `409 no_own_credential`, `403 site_key_required`, `403 not_connected` or `410 shared_credentials_retired` otherwise.
- **Legacy compatibility.** Remove one of these when you come across it, once nothing still uses it, and say in the PR how you know (published versions, the platform's injected env names, the apps that import the alias). What cannot be checked counts as possible use and stays:
  - The deprecated aliases `EspaceTech` (for `Ghayma`), `EspaceError` (for `GhaymaError`) and `EspaceAuth` (for `GhaymaAuth`).
  - The legacy env names read as silent fallbacks. Keep them in code and tests; never in the README, public JSDoc, error messages or the CHANGELOG.
  - The session storage key `espace_auth_session` and its lock name `espace_auth_session:lock`. Renaming either signs every end user out, and their browsers cannot be checked: this one stays until a migration reads the old key.
- The server entry targets Node and edge runtimes, the client entry browsers (and servers holding a `serverKey`). Both use `globalThis` and guard `process.env`.
- After a release that changes the client entry, the `@ghayma/auth` alias package (`../Auth-SDK`) follows, and `../Docs/content/sdk/` is updated.
- `docs/superpowers/plans/` holds dated plans and is not shipped (`files`: `dist`, README, CHANGELOG, LICENSE).
