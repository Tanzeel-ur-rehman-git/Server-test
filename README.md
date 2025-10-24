# Local Node.js + MongoDB Server

A minimal Node.js HTTP server that runs on your local machine and connects to a MongoDB Atlas cluster (or any MongoDB deployment) using the official Node.js driver. It responds with JSON for the root path (`/`), health checks, and a collection listing endpoint backed by the database.

## Features

- Lightweight Node HTTP server (no Express required).
- Friendly JSON payload on `/` with uptime and timestamp.
- Health endpoint (`/health`) and MongoDB-aware health endpoint (`/health/db`).
- Collection listing endpoint (`/api/collections`) powered by MongoDB.
- Local-first authentication APIs for email/password workflows with an optional FCM token.
- Structured request logging that records every API hit with method, status, and duration.
- Built-in `.well-known` endpoints for iOS Universal Links and Android App Links metadata.
- Graceful shutdown that closes the HTTP server and MongoDB client.

## Prerequisites

- [Node.js](https://nodejs.org/) v18 or later

## Getting Started

Install dependencies and start the server:

```bash
npm install
npm run start
```

The server listens on [http://localhost:3000](http://localhost:3000). When you bind to `0.0.0.0` you can also reach it from other devices on the same network via `http://<your-ip>:3000` (make sure your firewall allows the traffic).

Every HTTP request is logged to the configured logger (defaults to `console.info`), including the method, path, response status, latency, and remote IP address.

### Environment variables

Copy `.env.example` to `.env` (or export the variables in your shell) and set the MongoDB connection string:

```
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster-hostname>/<database>?retryWrites=true&w=majority
MONGODB_DB_NAME=<optional-database-name>
PORT=3000
HOST=0.0.0.0
```

- `MONGODB_URI` (required) – your Atlas connection string with credentials. MongoDB SRV URLs are fully supported.
- `MONGODB_DB_NAME` (optional) – overrides the database parsed from the URI.
- `MONGODB_USE_MEMORY` (optional) – set to `false` (default) to persist data in MongoDB; switch to `true` only for temporary in-memory demos.
- `PORT` (optional) – HTTP port (defaults to `3000`).
- `HOST` (optional) – interface/IP to bind (defaults to `0.0.0.0` for all IPv4 interfaces; use `::` for IPv6).

> ⚠️ Keep credentials secure. Never commit your real `.env` file to source control.

## Development Mode

Automatically restart the server on file changes:

```bash
npm run dev
```

## Endpoints

| Method | Path              | Description                                          |
|--------|-------------------|------------------------------------------------------|
| GET    | `/`               | Returns welcome message + uptime and timestamp       |
| GET    | `/health`         | Simple process-level health check                    |
| GET    | `/health/db`      | Verifies MongoDB connectivity via `ping` command     |
| GET    | `/.well-known/apple-app-site-association` | Returns iOS Universal Link configuration |
| GET    | `/.well-known/assetlinks.json` | Returns Android App Links configuration |
| GET    | `/api/collections`| Lists up to 20 collection names from the configured DB |
| POST   | `/api/auth/signup`| Registers a user (email + password + optional FCM token/profile/status) |
| POST   | `/api/auth/login` | Authenticates a user with email/password + optional FCM token     |
| GET    | `/users/me/referrals` | Returns referral summary (active/inactive invites, counts, points) |
| POST   | `/users/me/referrals/apply` | Apply a referral code after signup to claim bonus points |
| GET    | `/users/me/points/store` | Lists available point-store items with user balance |
| GET    | `/users/me/points/activity` | Returns point activity timeline with optional date filters |
| POST   | `/users/me/points/redeem` | Redeems a store item, deducting points |
| POST   | `/users/me/points/share` | Shares points with one of your invitees |
| POST   | `/users/me/points/reward-ad` | Awards points for watching a rewarded ad |
| DELETE | `/users/me` | Permanently deletes the authenticated user's account, sessions, and files |

### Auth request examples

#### Signup

```json
POST /api/auth/signup
{
	"username": "Jane Doe",
	"email": "jane@example.com",
	"password": "secret123",
	"confirmPassword": "secret123",
	"fcmToken": "optional-fcm-token",
	"profilePicture": "https://example.com/avatar.png",
	"userStatus": "pending",
	"provider": "google",
	"referralCode": "INVITER1" // optional
}
```

Successful responses include a sanitized `user` object (without password hashes), a `referralCode` at both the top level and on `user.referralCode`, and a running `points` balance plus a `sessionToken` UUID you can use to track sessions on the client. When `userStatus` is omitted it defaults to `"active"`. If you pass a `provider` string, it is stored as-is and returned on `user.authProvider`; otherwise it defaults to `"local"`. If you provide an FCM token, the response echoes it back on `user.fcmToken` so you can confirm the saved value.

#### Login

```json
POST /api/auth/login
{
	"email": "jane@example.com",
	"password": "secret123",
	"fcmToken": "optional-fcm-token"
}
```

On login the server verifies the stored password hash, updates the user's last-login metadata, stores the provided FCM token (if any), and returns a fresh `sessionToken`. Responses also include the persisted `referralCode` (both at the top level and on `user.referralCode`) and the user's current `points` balance. The `userStatus` saved during signup (or the default) is included in the response so clients can adjust their UI accordingly, along with the most recent FCM token on `user.fcmToken` and the saved provider on `user.authProvider`.

### Referral & points

- Every user receives a unique `referralCode` during signup. Share it to earn `REFERRAL_INVITE_POINTS` (default 100) whenever a new user signs up or later applies the code.
- Invited users automatically receive bonus points worth `REFERRAL_BONUS_RATIO` (default 50%) of the invite reward.
- `GET /users/me/referrals` summarizes invite performance and groups invitees into **Active** (last login within `REFERRAL_ACTIVE_DAYS`) and **Non Active** buckets.
- Users who skipped the code during signup can still apply it later via `POST /users/me/referrals/apply` and earn their bonus once.
- The full point activity timeline is available via `GET /users/me/points/activity`. Pass `?date=today` for today's activity, `?date=2024-06-01` for a single day, or a range such as `?startDate=2024-06-01&endDate=2024-06-15`. Use the optional `limit` query parameter to cap returned entries (default 100, max 500). Each entry includes the action type, credit/debit indicator, point delta, running balance, and reference metadata so mobile clients can render a detailed feed.
- Points can be redeemed from the profile “Point Store” (`GET /users/me/points/store`, `POST /users/me/points/redeem`), shared with invited friends (`POST /users/me/points/share`), earned by watching rewarded ads (`POST /users/me/points/reward-ad`), or wiped entirely when the user deletes their account (`DELETE /users/me`).

### Deep link metadata

The server automatically serves the JSON documents required for React Native deep linking:

- `/.well-known/apple-app-site-association` — iOS Universal Link metadata. The current payload uses a placeholder Apple Team ID (`TEAMID_PLACEHOLDER`) paired with the bundle identifier `com.mindretreat`. Replace the team ID with your real value before submitting to Apple.
- `/.well-known/assetlinks.json` — Android App Links metadata. It references the package `com.mindretreat` and ships with both debug and release SHA-256 fingerprints:
  - Debug: `0C:63:54:16:0C:F7:49:32:73:A8:8B:C3:48:D0:75:99:EC:4B:AF:18:A4:25:34:0E:F6:A3:2E:5D:9D:C0:B0:34`
  - Release: `FA:C6:17:45:DC:09:03:78:6F:B9:ED:E6:2A:96:2B:39:9F:73:48:F0:BB:6F:89:9B:83:32:66:75:91:03:3B:9C`

You can override the values served by these endpoints using environment variables. The server exposes the following variables (set them in `.env` or your environment):

- `IOS_TEAM_ID` — Apple Team ID used to construct the `appID` (defaults to `TEAMID_PLACEHOLDER`).
- `IOS_BUNDLE_ID` — iOS app bundle identifier (defaults to `com.mindretreat`).
- `IOS_UNIVERSAL_LINK_PATHS` — comma- or newline-separated list of paths for universal links (defaults to `*`).
- `ANDROID_APP_PACKAGE` — Android package name used in `assetlinks.json` (defaults to `com.mindretreat`).
- `ANDROID_SHA256_FINGERPRINTS` — comma- or newline-separated SHA-256 certificate fingerprints (defaults to both debug + release fingerprints shown above).
- `ANDROID_APP_RELATION` — comma- or newline-separated relation entries (defaults to `delegate_permission/common.handle_all_urls`).

Both endpoints:

- Always respond with `Content-Type: application/json` and HTTP `200` for GET/HEAD requests.
- Set `Cache-Control: public, max-age=3600` (1 hour). Redeploy after updating IDs or fingerprints to invalidate caches.
- Must be reachable over HTTPS for production verification by Apple and Google. Local HTTP is fine for Android intent-filter testing, but Apple requires public HTTPS.

### Error handling

Common error cases return structured JSON with an `error` message and the relevant HTTP status code:

- Missing or malformed fields (e.g., empty email, invalid format, short password) return `400 Bad Request` with a descriptive message.
- Re-using an existing email during signup returns `409 Conflict` with `"Email already exists"`.
- Login attempts with an unknown email return `401 Unauthorized` with `"Invalid credentials"`.
- Entering the wrong password for a known email returns `401 Unauthorized` with `"Password is incorrect"`.

You can rely on these messages to show user-friendly errors in your client application. Additional details may be included in the response body when relevant (for example, unsupported content types).

## Testing

Run Node's built-in test runner:

```bash
npm test
```

The test suite exercises the HTTP endpoints using stubbed database handlers, so it runs without requiring a live MongoDB instance.
