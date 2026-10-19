
## User Authentication

The backend implements JWT-based authentication using Express.js,
Zod, Argon2, and Prisma ORM. Authentication logic is organized into
separate layers to maintain separation of concerns.

### Components

| File | Responsibility |
|---|---|
| `auth.routes.ts` | Defines authentication endpoints and applies authentication middleware. |
| `auth.controllers.ts` | Validates HTTP requests using Zod, invokes services, and constructs HTTP responses. |
| `auth.service.ts` | Implements registration, login, password hashing, password verification, and JWT generation. |
| `auth.repositories.ts` | Provides Prisma database operations for user creation and lookup. |
| `auth.middleware.ts` | Validates JWT bearer tokens and identifies authenticated users. |

### Authentication Endpoints

The base authentication API is `api/auth/`.

| Endpoint | Method | Authentication | Description |
|---|---|---|---|
| login | POST | Public | Authenticates credentials and returns a JWT. |
| register | POST | Public | Creates a user account and returns a JWT. |
| me | GET | Required | Returns the authenticated user's information. |

Endpoint paths are defined centrally in `AUTH_CONTRACTS` which is defined in the `shared` package of summit.

### Registration

1. The registration controller validates the request using Zod.
2. The service normalizes the email address and username.
3. The repository checks for existing emails and usernames.
4. Argon2 hashes the supplied password.
5. Prisma creates the user record in PostgreSQL.
6. The service generates a signed JWT.
7. The controller returns the user information and token with HTTP 201.

### Login

1. The login controller validates the request using Zod.
2. The service retrieves the user by email.
3. Argon2 verifies the supplied password against the stored hash.
4. The service generates a signed JWT with a 24-hour expiration.
5. The controller returns the authenticated user and token with HTTP 200.

### Protected Routes

Protected endpoints use the `requireAuth` middleware.

1. Extract the JWT from the `Authorization` header.
2. Verify the `Bearer` authentication scheme.
3. Validate the JWT signature and expiration using `JWT_SECRET`.
4. Extract the user ID from the token's `sub` claim.
5. Attach the user ID to the Express request.
6. Continue to the protected controller.

Requests with missing, invalid, or expired tokens are rejected
with HTTP 401.

### Security Features

| Technology | Purpose |
|---|---|
| Zod | Runtime request and response validation. |
| Argon2 | Secure password hashing and verification. |
| JWT | Signed authentication tokens valid for 24 hours. |
| Authentication Middleware | Restricts access to protected endpoints. |
| Prisma ORM | Type-safe user creation and database lookup. |
| Environment Variables | Stores the JWT signing secret outside application source code. |

### Source Code

[Authentication Implementation](https://github.com/wpwilkes/summit/tree/develop/app/server/src/auth)


### Visualization 

<img width="1500" height="900" alt="image" src="https://github.com/user-attachments/assets/91a8238a-554e-42f5-b628-94982e791bbe" />
