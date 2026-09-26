# Auth & Roles

## Identity provider

`auth-astro` (Auth.js) handles the OAuth flow — redirects, token exchange, callback, session cookie. The identity provider is **bloc** (`rest.bloc.net`), the climbing club's membership backend, not a generic named Auth.js provider — it's a hand-rolled `OAuthConfig` (`src/auth.ts`) built against bloc's specific endpoints and response shape (`account/listmypages`, `profileTypeId` person-profile selection, etc.). Moving to a different identity provider later means writing a new config in that shape, not a one-line change.

There's no `sessions` table — Auth.js manages its own signed JWT session cookie. On sign-in, `upsertSignedInUser` writes the user to the `users` table, failing closed if `id`/`email` are missing. The `jwt`/`session` callbacks persist the bloc access token and `bloc.{mobile,hasUnpaidFees,userIsMember,...}` into the session.

`session.bloc.*` is snapshotted onto the checkout form so a moderator can review it later even after the member's live session ends — see [[Moderator Flow|Moderator-Flow]]. As of the last check, `hasUnpaidFees`/`userIsMember` always come back `null` from bloc — a confirmed external API defect, not a local bug. See [[Bloc API Integration|Bloc-API-Integration]] for the investigation.

## Role gate (temporary allowlist)

Bloc doesn't expose a role endpoint yet, so admin/moderator status is a **temporary hardcoded allowlist** of bloc user ids, not a live external lookup:

```ts
// src/lib/auth.ts
export type Role = 'admin' | 'moderator' | 'member';

const ADMIN_USER_IDS = parseIdAllowlist(import.meta.env.ADMIN_USER_IDS);       // comma-separated
const MODERATOR_USER_IDS = parseIdAllowlist(import.meta.env.MODERATOR_USER_IDS);

export async function getRole(userId: string): Promise<Role> {
  // 30s in-memory cache (size-capped, simple LRU via Map re-insertion), then:
  return ADMIN_USER_IDS.has(userId) ? 'admin' : MODERATOR_USER_IDS.has(userId) ? 'moderator' : 'member';
}
```

`validateSession()` decodes the Auth.js JWT cookie directly via `@auth/core/jwt`'s `getToken()` (not `auth-astro`'s `getSession()`, which serves the same shape to client JS — this must stay server-only) and resolves the role. `getRole()`'s shape (`userId in, Role out, cached`) deliberately mirrors what a real `getRoleFromExternalApi(accessToken, cacheKey)` would look like, so swapping the body for a live bloc role lookup later shouldn't require touching `validateSession()` or the middleware.

## Middleware (auth + role gate)

Matches against Astro's own resolved `ctx.routePattern` (e.g. `/moderator/orders/[id]`), not raw `ctx.url.pathname` — Astro's auth guide warns that pathname string-matching can be bypassed by a configured `base`, URL encoding, or duplicate slashes; `routePattern` has no such gap.

```ts
// src/middleware/prefixes.ts
export const MEMBER_ROUTE_PREFIXES = ['/cart', '/checkout', '/orders', '/reservation', '/api/reservation', '/api/orders'];
export const MOD_ROUTE_PREFIXES = ['/moderator'];
export const ADMIN_ROUTE_PREFIXES = ['/admin', '/api/wizard', '/api/pickup-days'];
```

API callers hitting a protected, unauthenticated route get a plain 401 (redirecting into OAuth login would send Auth.js's callback back to a POST-only route with a GET, which 404s); page routes get redirected to `/auth/login?next=...`. Moderator routes reject `member`; admin routes require exactly `admin`.

`/api/wizard/*`, `/api/pickup-days/*`, `/api/reservation`, and `/api/orders` are each listed here **and** re-implement their own inline role/auth check — this middleware gate is defense-in-depth for those routes, not their only protection.

## Manually testing the login flow

- `.env` needs real `BLOC_APPID` / `OAUTH_CLIENT_SECRET`, a matching `AUTH_SECRET`, and `REDIRECT_URL` set to whatever origin bloc actually redirects back to — **it must exactly match the redirect URI registered with bloc** (`{REDIRECT_URL}api/auth/callback/bloc}`), or it fails before you even see a login screen.
- Start the dev server with `--host 0.0.0.0` if bloc's redirect target isn't `localhost`/`127.0.0.1` (e.g. a docker-internal address) — Astro's dev server only binds to loopback by default.
- Tail `.astro/dev.log` filtered for `error|warn|callback|signin|session|bloc|token|listmypages|forbidden|redirect` for a live, low-noise stream. Multi-line JSON payloads get clipped by that filter — read the raw log directly for those.
- Click through: `/auth/login` (optionally `?next=/cart`) → sign in with bloc → land back on the app → check `/api/auth/session` (safe to read/share — never carries the raw bloc access token, only `user.{id,name,email}` and `bloc.{mobile,hasUnpaidFees,userIsMember,...}`).
- To check route/role gating: visit a protected route while logged out and confirm the redirect; test `/admin/items` with a non-admin account (should 403) and an admin-allowlisted account (should load).
- `/api/debug/myaccount` and `/api/debug/listmypersonprofiles` are permanent tools (not scratch code) for viewing bloc's raw response for your own account — see `src/lib/blocDebug.ts` for the hard rule that this only ever wraps your-own-account endpoints.
- Sessions only refresh `token.bloc` on an actual new sign-in (Auth.js only passes a fresh `profile` then) — editing your data on bloc's side won't show up in `/api/auth/session` until you log in fresh, in a cleared cookie jar or private window (there's no logout page built yet).

### Known, still-open items

- First-ever login attempt once failed with a 403 on `account/listmypages`; every attempt since has succeeded with no code change in between — cause never diagnosed.
- The profile-selection fallback (`profileTypeId === 0 ?? profiles[0]`) has only been exercised against single-profile accounts — the ambiguous-fallback path is unverified against a real multi-profile bloc account.
- The token endpoint's client-auth method and the auto-added `scope=openid profile email` are both unconfirmed as *correct* for bloc, just not yet observed to fail.
- `hasUnpaidFees`/`userIsMember` come back `null` from bloc for every account tested — see [[Bloc API Integration|Bloc-API-Integration]].
