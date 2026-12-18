# Authentication Endpoints

All URLs use the base: `{appUrl}/api`

## POST /login

Authenticate with email and password through the Enfyra app proxy. In SSR/cookie mode, the app stores Enfyra tokens in httpOnly cookies for you.

**URL:** `{appUrl}/api/login`

**Request Body:**
```json
{
  "email": "admin@example.com",
  "password": "your_password",
  "remember": false
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| email | string | Yes | User email |
| password | string | Yes | User password |
| remember | boolean | No | If true, refresh token lasts longer (default: false) |

**Response (200):**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "expTime": 1735689600000,
  "loginProvider": null
}
```

`POST /login` also sets httpOnly cookies on the app origin. For a token-managed client, call `{appUrl}/api/auth/login` instead; it returns the same JSON but does not provide the app's cookie-session convenience.

**Example:**
```bash
curl -X POST http://localhost:3000/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"1234"}'
```

Use `{appUrl}/api/auth/login` only when you intentionally want the raw backend token response and will manage tokens yourself. For Nuxt, Next, or other SSR apps, prefer `{appUrl}/api/login`.

---

## POST /auth/logout

Invalidate the current session (refresh token).

**URL:** `{appUrl}/api/auth/logout`

For a manual token client, send the access token as `Authorization: Bearer …` and the refresh token in the JSON body. Browser apps should use `{appUrl}/api/logout`; it reads the httpOnly cookies and clears them after the server invalidates the session.

**Request Body:**
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| refreshToken | string | Yes | The refresh token to invalidate |

**Response (200):** Success message.

---

## POST /auth/refresh-token

Get a new access token using a refresh token.

**URL:** `{appUrl}/api/auth/refresh-token`

**Request Body:**
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Response (200):**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "expTime": 1735689600000,
  "loginProvider": null
}
```

Replace both stored tokens with the response values. Refresh-token rotation invalidates the token you submitted.

---

## GET /auth/:provider

Initiate OAuth login. Redirects the user to the provider's authorization page.

**URL:** `{appUrl}/api/auth/{provider}?redirect={redirectUrl}`

| Provider | Path |
|----------|------|
| Google | `{appUrl}/api/auth/google?redirect=...` |
| Facebook | `{appUrl}/api/auth/facebook?redirect=...` |
| GitHub | `{appUrl}/api/auth/github?redirect=...` |

**Query Parameters:**
| Parameter | Required | Description |
|-----------|----------|-------------|
| redirect | Yes | Absolute `http(s)` URL to redirect after OAuth success (must be URL-encoded) |
| cookieBridgePrefix | No | App proxy prefix used to set cookies on the caller origin. Defaults to `/api`. Use this for third apps, e.g. `/enfyra`. |

**Example:**
```
http://localhost:3000/api/auth/google?redirect=http%3A%2F%2Flocalhost%3A3000%2Fdashboard
```

Third app example:

```text
https://demo.enfyra.io/api/auth/google?redirect=https%3A%2F%2Fchat.example.com%2Fchat&cookieBridgePrefix=%2Fenfyra
```

**Response:** HTTP 302 redirect to the OAuth provider.

### OAuth Redirect Contract

- `redirect` is required and must be an absolute `http(s)` URL.
- The client should pass the page it wants to return to after login.
- For Nuxt, Next, and other SSR apps, start OAuth on the Enfyra app URL, such as `{enfyraAppUrl}/api/auth/:provider`, and pass `redirect` plus `cookieBridgePrefix`.
- If `enfyra_oauth_config.autoSetCookies = true`, the backend redirects through `{redirect.origin}{cookieBridgePrefix}/auth/set-cookies`, sets auth cookies for that origin through the proxy response, then redirects to `redirect`. If `cookieBridgePrefix` is omitted, the prefix defaults to `/api`.
- If `enfyra_oauth_config.autoSetCookies = false`, the backend redirects to `enfyra_oauth_config.appCallbackUrl` with a short-lived, single-use `code` and `redirect` on the query string. It never places tokens in the URL.

### OAuth Lifecycle Script

Each `enfyra_oauth_config` record can define one optional `sourceCode` lifecycle script. Enfyra runs it once for every successful OAuth login (both browser callbacks and native `POST /auth/:provider/id-token` logins), after resolving the persisted user and OAuth account and before creating the session. The script runs inside the server-owned database transaction; it does not need to open its own `@TRANSACTION` scope.

- `@USER` is the resolved persisted `enfyra_user` record.
- `@DATA.oauth.event` is `user_created` when this login inserted the user, or `login` for an existing linked OAuth identity.
- An unlinked provider identity whose email already belongs to an Enfyra user returns a conflict. OAuth login never links accounts by email automatically.
- For native ID-token logins (`POST /auth/google/id-token`), `@DATA.oauth.token.type` is `'id_token'` and `@DATA.oauth.accessToken` is `''`.
- Return values are ignored. Perform database changes through `@REPOS` and do not return a value.
- If the script throws, Enfyra rolls back the user, OAuth account, session, refresh-token hash, and repository mutations, then returns no Enfyra auth tokens.
- Direct `$fetch`, storage, cache, socket, and flow-trigger effects are external to the database transaction and cannot be rolled back.

The normalized OAuth context is:

```ts
@DATA.oauth = {
  event: 'user_created' | 'login',
  provider: 'google' | 'facebook' | 'github',
  profile: {
    providerUserId: string,
    email: string,
    emailVerified: boolean | null,
    name: string | null,
    givenName: string | null,
    familyName: string | null,
    username: string | null,
    avatarUrl: string | null,
    profileUrl: string | null,
    locale: string | null,
  },
  claims: Record<string, unknown>,
  accessToken: string,
  token: {
    type: string | null,
    scopes: string[],
    expiresAt: string | null,
  },
}
```

`profile` is provider-independent. `claims` contains provider-specific fields not represented by the normalized profile. `accessToken` is ephemeral for this execution; do not log it or persist it unless your integration explicitly requires and protects it.

The following example assumes that your `enfyra_user` schema has non-system `name` and `avatar` columns:

```ts
if (@DATA.oauth.event === 'user_created') {
  await @REPOS.enfyra_user.update({
    id: @USER.id,
    data: {
      name: @DATA.oauth.profile.name,
      avatar: @DATA.oauth.profile.avatarUrl,
    },
  })
}
```

---

## GET /auth/:provider/callback

OAuth callback. The provider redirects here after the user authorizes. The backend exchanges the code for tokens and then:

- redirects through the app proxy `{redirect.origin}{cookieBridgePrefix}/auth/set-cookies` when `autoSetCookies = true`, or
- redirects to `appCallbackUrl` with a one-time exchange `code` when `autoSetCookies = false`.

**URL:** `{appUrl}/api/auth/{provider}/callback?code=...&state=...`

This endpoint is typically called by the OAuth provider, not directly by your app.

### Example: Nuxt auto cookie flow

```text
https://localhost:3000/api/auth/google?redirect=https%3A%2F%2Flocalhost%3A3000%2Fdashboard
```

For this SSR flow, enable `autoSetCookies` in the OAuth config. The default cookie bridge prefix is `/api`, so Enfyra redirects through `/api/auth/set-cookies`; browser code does not read OAuth token query params.

### Example: third app OAuth flow

The third app proxies `/enfyra/**` to the Enfyra app `/api/**` base. The login button redirects the browser to:

```text
https://demo.enfyra.io/api/auth/google?redirect=https%3A%2F%2Fchat.example.com%2Fchat&cookieBridgePrefix=%2Fenfyra
```

After the provider callback, Enfyra redirects to:

```text
https://chat.example.com/enfyra/auth/set-cookies?code=...&redirect=https%3A%2F%2Fchat.example.com%2Fchat
```

That URL is still proxied to Enfyra. Enfyra responds with `Set-Cookie` on the third app origin and redirects to the original `redirect`.

### Example: External client callback flow

Configure:

- `redirectUri = https://api.example.com/auth/google/callback`
- `appCallbackUrl = https://client.example.com/oauth/callback`
- `autoSetCookies = false`

Then call:

```text
https://admin.enfyra.com/api/auth/google?redirect=https%3A%2F%2Fclient.example.com%2Fafter-login
```

The callback receives `?code=...&redirect=...`. Your server must exchange the code immediately; do not put the returned tokens into browser URLs, logs, or local storage.

## POST /auth/oauth/exchange

Exchange the short-lived, single-use code from an OAuth callback for tokens. This endpoint is intended for the trusted server of an external application when `autoSetCookies = false`.

**URL:** `{appUrl}/api/auth/oauth/exchange`

```bash
curl -X POST https://admin.enfyra.com/api/auth/oauth/exchange \
  -H "Content-Type: application/json" \
  -d '{"code":"CODE_FROM_THE_CALLBACK"}'
```

**Response (200):**

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "expTime": 1735689600000,
  "loginProvider": "google"
}
```

The code expires after 10 minutes and is consumed by the first successful exchange. Treat the returned tokens as credentials.

---

## POST /auth/:provider/id-token

Authenticate a native mobile client directly with a provider-signed OpenID Connect ID token without redirecting through a browser. Currently supports `google`.

**URL:** `{appUrl}/api/auth/google/id-token`

**Request Body:**
```json
{
  "idToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6...",
  "nonce": "optional-expected-nonce"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| idToken | string | Yes | Google-signed RS256 OpenID Connect ID token obtained from Android Credential Manager or iOS Google Sign-In |
| nonce | string | No | Optional nonce string; when provided, Enfyra requires an exact match against the token's `nonce` claim |

**Response (200):**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "expTime": 1735689600000,
  "loginProvider": "google"
}
```

**Example:**
```bash
curl -X POST https://admin.enfyra.com/api/auth/google/id-token \
  -H "Content-Type: application/json" \
  -d '{"idToken":"GOOGLE_ID_TOKEN","nonce":"OPTIONAL_NONCE"}'
```

### Mobile Client Setup

1. Configure Google OAuth in `enfyra_oauth_config` using your **Web application** OAuth Client ID and secret (`isEnabled = true`).
2. In the **same Google Cloud project**, create a matching native OAuth Client ID:
   - **Android**: package name plus the app signing certificate SHA-1 fingerprint (debug and release).
   - **iOS**: app bundle identifier.
3. Request the ID token in the mobile SDK using the **Web Client ID** (the same `clientId` stored in `enfyra_oauth_config`) as `serverClientId`:
   - **Android Credential Manager**: `GetGoogleIdOption.Builder().setServerClientId(WEB_CLIENT_ID)`
   - **iOS Google Sign-In**: configure `serverClientID` with `WEB_CLIENT_ID`
4. Never embed `clientSecret` in the mobile app. Submit the returned `idToken` to `POST /api/auth/google/id-token`, store `accessToken` and `refreshToken` in secure platform storage (EncryptedSharedPreferences / Keychain), send `Authorization: Bearer {accessToken}` on API calls, and rotate sessions with `POST /api/auth/refresh-token`.
5. On devices without Google Play Services, fall back to browser OAuth (`GET /api/auth/google?redirect=...`).

### Verification and Lifecycle Guarantees

- Enfyra verifies the RS256 signature against Google's JWKS (`https://www.googleapis.com/oauth2/v3/certs`), checks `iss`, `aud === enfyra_oauth_config.clientId`, `exp`, `email_verified === true`, and optional exact `nonce`.
- An unlinked Google identity whose email already belongs to an existing Enfyra user returns `409 Conflict` instead of auto-linking.
- User creation, account linking, the `enfyra_oauth_config.sourceCode` lifecycle script (such as default role assignment on `user_created`), session creation, and role-cache priming run through the exact same server-owned transaction as browser OAuth callbacks.
- Native ID-token login returns JSON directly and does not use browser redirects or Auth Origins.

---

## GET /me

Get the current authenticated user's profile.

**URL:** `{appUrl}/api/me`

**Headers:** `Authorization: Bearer {accessToken}`

**Response (200):**
```json
{
  "statusCode": 200,
  "message": "Success",
  "data": {
    "id": 1,
    "email": "admin@example.com",
    "name": "Admin",
    "isActive": true,
    "role": { "id": 1, "name": "Admin" },
    "createdAt": "2024-01-15T10:00:00.000Z"
  }
}
```

**Example:**
```bash
curl http://localhost:3000/api/me \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

---

## PATCH /me

Update the current user's profile (e.g. name, password).

**URL:** `{appUrl}/api/me`

**Headers:** `Authorization: Bearer {accessToken}`

**Request Body:**
```json
{
  "name": "New Name",
  "password": "new_password"
}
```

| Field | Type | Description |
|-------|------|-------------|
| name | string | Display name |
| password | string | New password (will be hashed) |

**Response (200):** Updated user object.

---
