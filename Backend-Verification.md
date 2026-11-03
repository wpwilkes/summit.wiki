
# Backend Verification

## Email Verification

Newly registered accounts must verify their email address before logging in. Registration generates a six-digit numeric verification code. The code is delivered through the console-based delivery adapter, while a hashed version is stored in the database.

### Components

| File | Responsibility |
|---|---|
| [verification.routes.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/auth/verification/verification.routes.ts) | Registers the verification and resend endpoints. |
| [verification.controllers.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/auth/verification/verification.controllers.ts) | Validates incoming requests and returns HTTP responses. |
| [verification.services.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/auth/verification/verification.services.ts) | Implements code verification, replacement, and account state checks. |
| [verification.repositories.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/auth/verification/verification.repositories.ts) | Updates verification hashes and account status using Prisma. |
| [verification.code.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/auth/verification/verification.code.ts) | Generates six-digit verification codes and HMAC-SHA256 hashes. |
| [verification.console.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/auth/verification/verification.console.ts) | Handles console-based delivery and test-only code retrieval. |
| [auth.services.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/auth/auth.services.ts) | Integrates verification with registration and login. |
| [auth.routes.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/auth/auth.routes.ts) | Mounts verification routes within the authentication router. |
| [schema.prisma](https://github.com/wpwilkes/summit/blob/develop/app/server/prisma/schema.prisma) | Defines the `User.codeHash` and `User.emailVerified` fields. |

### API Endpoints

| Method | Endpoint | Authentication  | Description |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Registers an unverified account and generates a verification code. |
| POST | `/api/auth/verify-email` | Public |  Verifies the submitted email and code. |
| POST | `/api/auth/resend-verifiction` | Public | Generates and delivers a replacement code. |
| POST | `/api/auth/login` | Public | Authenticates a verified account and issues a JWT. |

### Example Request

```http
POST /api/auth/verify-email
Content-Type: application/json

{
  "email": "reader@example.com",
  "code": "123456"
}
```

### Example Response

```json
{
  "message": "Email verified. You can now log in."
}
```

### Registration and Verification Flow

1. A user registers through `POST /api/auth/register`.
2. The authentication service creates the user with `emailVerified = false`.
3. A random six-digit verification code is generated.
4. The code is hashed using HMAC-SHA256 with `JWT_SECRET`.
5. The hashed code is stored in `User.codeHash`.
6. The delivery adapter prints the verification code to the server console.
7. The user submits the email and code through `POST /api/auth/verify-email`.
8. The verification service validates the submitted code against the stored hash.
9. On success, the account is marked as verified.
10. The user can subsequently log in and obtain a JWT.

### Verification Code Resending

The resend feature generates a replacement code for an unverified account.

The new code hash replaces the previous hash, invalidating the earlier code.

### Validation and Security

- Verification codes are generated using Node.js `crypto.randomInt`.
- Codes are stored as HMAC-SHA256 hashes rather than plaintext.
- Unverified accounts cannot log in.

## Data Model

The verification feature extends the `User` model with:

| Field | Description |
|---|---|
| `emailVerified` | Indicates whether the account has completed verification. |
| `codeHash` | Stores the hash of the current verification code. |

See [schema.prisma](https://github.com/wpwilkes/summit/blob/develop/app/server/prisma/schema.prisma).
