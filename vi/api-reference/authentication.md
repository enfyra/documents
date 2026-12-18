---
slug: endpoint-xac-thuc
---

# Endpoint xác thực

Mọi URL dùng base `{appUrl}/api`.

## POST /login

Xác thực bằng email và mật khẩu qua Enfyra app proxy. Ở chế độ SSR/cookie, app lưu Enfyra token trong httpOnly cookie cho bạn.

**URL:** `{appUrl}/api/login`

```json
{
  "email": "admin@example.com",
  "password": "your_password",
  "remember": false
}
```

| Field | Kiểu | Bắt buộc | Mô tả |
|-------|------|----------|-------|
| email | string | Có | Email người dùng |
| password | string | Có | Mật khẩu |
| remember | boolean | Không | `true` thì refresh token có thời hạn dài hơn, mặc định `false` |

Response `200`:

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "expTime": 1735689600000,
  "loginProvider": null
}
```

`POST /login` cũng đặt httpOnly cookie trên app origin. Với client tự quản lý token, gọi `{appUrl}/api/auth/login`; response JSON giống nhau nhưng không có tiện ích cookie session của app.

```bash
curl -X POST http://localhost:3000/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"1234"}'
```

Chỉ dùng `{appUrl}/api/auth/login` khi bạn chủ ý nhận raw backend token và tự quản lý chúng. Với Nuxt, Next hay SSR app khác, ưu tiên `{appUrl}/api/login`.

## POST /auth/logout

Hủy session hiện tại (refresh token).

**URL:** `{appUrl}/api/auth/logout`

Với manual-token client, gửi access token qua `Authorization: Bearer …` và refresh token trong JSON body. Browser app nên dùng `{appUrl}/api/logout`; endpoint này đọc rồi xóa httpOnly cookie sau khi server hủy session.

```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

| Field | Kiểu | Bắt buộc | Mô tả |
|-------|------|----------|-------|
| refreshToken | string | Có | Refresh token cần hủy |

Response `200`: thông báo thành công.

## POST /auth/refresh-token

Lấy access token mới từ refresh token.

**URL:** `{appUrl}/api/auth/refresh-token`

```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "expTime": 1735689600000,
  "loginProvider": null
}
```

Response `200` trả `accessToken`, `refreshToken`, `expTime`, `loginProvider`. Hãy thay cả hai token đã lưu bằng giá trị response; refresh-token rotation làm token bạn gửi hết hiệu lực.

## GET /auth/:provider

Khởi động đăng nhập OAuth và redirect người dùng đến trang ủy quyền của provider.

**URL:** `{appUrl}/api/auth/{provider}?redirect={redirectUrl}`

| Provider | Path |
|----------|------|
| Google | `{appUrl}/api/auth/google?redirect=...` |
| Facebook | `{appUrl}/api/auth/facebook?redirect=...` |
| GitHub | `{appUrl}/api/auth/github?redirect=...` |

| Query parameter | Bắt buộc | Mô tả |
|-----------------|----------|-------|
| redirect | Có | URL `http(s)` tuyệt đối để redirect sau OAuth thành công; phải URL-encode |
| cookieBridgePrefix | Không | Tiền tố app proxy dùng để đặt cookie trên caller origin. Mặc định `/api`; app thứ ba có thể dùng `/enfyra`. |

```
http://localhost:3000/api/auth/google?redirect=http%3A%2F%2Flocalhost%3A3000%2Fdashboard
```

Ví dụ app thứ ba:

```text
https://demo.enfyra.io/api/auth/google?redirect=https%3A%2F%2Fchat.example.com%2Fchat&cookieBridgePrefix=%2Fenfyra
```

Response: HTTP 302 redirect đến OAuth provider.

### Hợp đồng OAuth redirect

- `redirect` là bắt buộc và phải là URL `http(s)` tuyệt đối.
- Client truyền trang muốn quay lại sau đăng nhập.
- Với Nuxt, Next và SSR app khác, bắt đầu OAuth ở URL Enfyra app như `{enfyraAppUrl}/api/auth/:provider`, truyền `redirect` và `cookieBridgePrefix`.
- Nếu `enfyra_oauth_config.autoSetCookies = true`, backend redirect qua `{redirect.origin}{cookieBridgePrefix}/auth/set-cookies`, đặt auth cookie trên origin đó qua proxy response, rồi redirect đến `redirect`. Bỏ `cookieBridgePrefix` thì mặc định là `/api`.
- Nếu `autoSetCookies = false`, backend redirect đến `enfyra_oauth_config.appCallbackUrl` với `code` ngắn hạn, dùng một lần cùng `redirect` trên query string. Token không bao giờ nằm trên URL.

### OAuth Lifecycle Script

Mỗi record `enfyra_oauth_config` có thể khai báo một lifecycle script tùy chọn trong `sourceCode`. Enfyra chạy script đúng một lần cho mỗi lần đăng nhập OAuth thành công (gồm cả browser callback lẫn native `POST /auth/:provider/id-token`), sau khi resolve user và OAuth account đã persist nhưng trước khi tạo session. Script nằm trong database transaction do server sở hữu nên không cần tự mở scope `@TRANSACTION`.

- `@USER` là record `enfyra_user` đã persist và được resolve cho lần đăng nhập.
- `@DATA.oauth.event` là `user_created` khi lần đăng nhập này vừa insert user, hoặc `login` với OAuth identity đã liên kết.
- Nếu provider identity chưa liên kết nhưng email đã thuộc một Enfyra user, server trả conflict. OAuth login không tự liên kết account theo email.
- Với native ID-token login (`POST /auth/google/id-token`), `@DATA.oauth.token.type` là `'id_token'` và `@DATA.oauth.accessToken` là `''`.
- Return value bị bỏ qua. Hãy thay đổi dữ liệu qua `@REPOS` và không return giá trị.
- Nếu script throw, Enfyra rollback user, OAuth account, session, refresh-token hash và các repository mutation, đồng thời không trả Enfyra auth token.
- Các effect gọi trực tiếp qua `$fetch`, storage, cache, socket và flow trigger nằm ngoài database transaction nên không thể rollback.

OAuth context đã chuẩn hóa có cấu trúc:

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

`profile` không phụ thuộc provider. `claims` chứa các field đặc thù của provider chưa được biểu diễn trong profile chuẩn. `accessToken` chỉ tồn tại trong lần thực thi này; không log hoặc persist token nếu integration không có yêu cầu rõ ràng và cơ chế bảo vệ phù hợp.

Ví dụ sau giả định schema `enfyra_user` đã có các column non-system `name` và `avatar`:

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

## GET /auth/:provider/callback

OAuth provider redirect về đây sau khi người dùng chấp thuận. Backend đổi code thành token, rồi:

- redirect qua app proxy `{redirect.origin}{cookieBridgePrefix}/auth/set-cookies` khi `autoSetCookies = true`, hoặc
- redirect đến `appCallbackUrl` với exchange `code` dùng một lần khi `autoSetCookies = false`.

**URL:** `{appUrl}/api/auth/{provider}/callback?code=...&state=...`

Endpoint này thường do OAuth provider gọi, không gọi trực tiếp từ app.

### Ví dụ: Nuxt tự đặt cookie

```text
https://localhost:3000/api/auth/google?redirect=https%3A%2F%2Flocalhost%3A3000%2Fdashboard
```

Cho SSR flow này, bật `autoSetCookies` trong OAuth config. Tiền tố cookie bridge mặc định là `/api`, nên Enfyra redirect qua `/api/auth/set-cookies`; browser code không đọc OAuth token query parameter.

### Ví dụ: OAuth app thứ ba

App thứ ba proxy `/enfyra/**` tới base `/api/**` của Enfyra app. Nút login redirect browser đến:

```text
https://demo.enfyra.io/api/auth/google?redirect=https%3A%2F%2Fchat.example.com%2Fchat&cookieBridgePrefix=%2Fenfyra
```

Sau provider callback, Enfyra redirect tới:

```text
https://chat.example.com/enfyra/auth/set-cookies?code=...&redirect=https%3A%2F%2Fchat.example.com%2Fchat
```

URL này vẫn được proxy tới Enfyra. Enfyra trả `Set-Cookie` trên origin app thứ ba rồi redirect đến `redirect` gốc.

### Ví dụ: callback cho external client

Cấu hình:

- `redirectUri = https://api.example.com/auth/google/callback`
- `appCallbackUrl = https://client.example.com/oauth/callback`
- `autoSetCookies = false`

Sau đó gọi:

```text
https://admin.enfyra.com/api/auth/google?redirect=https%3A%2F%2Fclient.example.com%2Fafter-login
```

Callback nhận `?code=...&redirect=...`. Server của bạn phải đổi code ngay; không đưa token nhận được vào URL trình duyệt, log hay local storage.

## POST /auth/oauth/exchange

Đổi `code` ngắn hạn, dùng một lần từ OAuth callback thành token. Endpoint này dành cho trusted server của external app khi `autoSetCookies = false`.

**URL:** `{appUrl}/api/auth/oauth/exchange`

```bash
curl -X POST https://admin.enfyra.com/api/auth/oauth/exchange \
  -H "Content-Type: application/json" \
  -d '{"code":"CODE_FROM_THE_CALLBACK"}'
```

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "expTime": 1735689600000,
  "loginProvider": "google"
}
```

Code hết hạn sau 10 phút và bị dùng bởi lần exchange thành công đầu tiên. Xem token trả về là credential.

## POST /auth/:provider/id-token

Xác thực ứng dụng di động native trực tiếp bằng OpenID Connect ID token do provider ký mà không cần redirect qua trình duyệt. Hiện hỗ trợ `google`.

**URL:** `{appUrl}/api/auth/google/id-token`

```json
{
  "idToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6...",
  "nonce": "optional-expected-nonce"
}
```

| Field | Kiểu | Bắt buộc | Mô tả |
|-------|------|----------|-------|
| idToken | string | Có | OpenID Connect ID token ký bằng RS256 nhận từ Android Credential Manager hoặc iOS Google Sign-In |
| nonce | string | Không | Chuỗi nonce tùy chọn; khi truyền lên, Enfyra yêu cầu khớp chính xác với claim `nonce` trong token |

Response `200`:

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "expTime": 1735689600000,
  "loginProvider": "google"
}
```

```bash
curl -X POST https://admin.enfyra.com/api/auth/google/id-token \
  -H "Content-Type: application/json" \
  -d '{"idToken":"GOOGLE_ID_TOKEN","nonce":"OPTIONAL_NONCE"}'
```

### Cấu hình trên ứng dụng di động

1. Cấu hình Google OAuth trong `enfyra_oauth_config` bằng **Web application** OAuth Client ID và secret (`isEnabled = true`).
2. Trong **cùng Google Cloud project**, tạo thêm OAuth Client ID cho nền tảng native:
   - **Android**: khai báo package name và mã SHA-1 của chữ ký ứng dụng (debug và release).
   - **iOS**: khai báo bundle identifier của ứng dụng.
3. Khi yêu cầu ID token từ SDK di động, truyền **Web Client ID** (trùng với `clientId` trong `enfyra_oauth_config`) làm `serverClientId`:
   - **Android Credential Manager**: `GetGoogleIdOption.Builder().setServerClientId(WEB_CLIENT_ID)`
   - **iOS Google Sign-In**: cấu hình `serverClientID` bằng `WEB_CLIENT_ID`
4. Không đưa `clientSecret` vào ứng dụng di động. Gửi `idToken` nhận được tới `POST /api/auth/google/id-token`, lưu `accessToken` và `refreshToken` trong bộ nhớ bảo mật của thiết bị (EncryptedSharedPreferences / Keychain), đính kèm `Authorization: Bearer {accessToken}` khi gọi API và làm mới phiên qua `POST /api/auth/refresh-token`.
5. Với thiết bị không có Google Play Services, fallback về luồng OAuth trình duyệt (`GET /api/auth/google?redirect=...`).

### Kiểm tra bảo mật và Lifecycle Script

- Enfyra xác minh chữ ký RS256 bằng JWKS của Google (`https://www.googleapis.com/oauth2/v3/certs`), kiểm tra `iss`, `aud === enfyra_oauth_config.clientId`, `exp`, `email_verified === true` và `nonce` (nếu có).
- Nếu Google account chưa liên kết nhưng email đã tồn tại trên một Enfyra user khác, endpoint trả `409 Conflict` và không tự động gộp tài khoản.
- Toàn bộ bước tạo user, liên kết OAuth account, chạy lifecycle script `enfyra_oauth_config.sourceCode` (ví dụ gán role mặc định khi `user_created`), tạo session và nạp cache role đều chạy chung trong cùng một transaction do server quản lý như browser OAuth callback.
- Luồng native ID-token trả JSON trực tiếp, không dùng redirect trình duyệt hay Auth Origins.

## GET /me

Lấy profile của người dùng đã xác thực.

**URL:** `{appUrl}/api/me`  
**Header:** `Authorization: Bearer {accessToken}`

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

```bash
curl http://localhost:3000/api/me \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

Response `200` trả object người dùng gồm `id`, `email`, `name`, `isActive`, `role`, `createdAt`.

## PATCH /me

Cập nhật profile người dùng hiện tại, ví dụ tên hoặc mật khẩu.

**URL:** `{appUrl}/api/me`  
**Header:** `Authorization: Bearer {accessToken}`

```json
{
  "name": "New Name",
  "password": "new_password"
}
```

| Field | Kiểu | Mô tả |
|-------|------|-------|
| name | string | Tên hiển thị |
| password | string | Mật khẩu mới, sẽ được hash |

Response `200`: object người dùng đã cập nhật.
