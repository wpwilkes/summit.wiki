
## API Integration Testing

The backend uses Node.js Test Runner, Supertest, and the
Node.js assertion library to verify API functionality. To run the integration tests, make sure the server and database are running in docker, and then execute `npm run test:integration:docker` from the `app/server/` directory.

### Test Coverage

| Test Suite | Tests | Functionality |
|---|---:|---|
| Authentication | 5 | Registration, login, and JWT authentication |
| Connectivity | 2 | Server and PostgreSQL connectivity |
| **Total** | **7** | **API integration tests** |

### Manual Testing

API endpoints can also be tested directly from a terminal
using cURL.

The backend must be running before executing manual tests.
The examples below assume `http://localhost:3000`.

#### Server Health Check

```bash
curl -i http://localhost:3000/api/ping/server
```

Expected response: `200 OK`

#### Database Health Check

```bash
curl -i http://localhost:3000/api/ping/database
```

Expected response: `200 OK`

#### User Registration

```bash
curl -i -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","username":"testuser","password":"securepass123"}'
```

Expected response: `201 Created`

#### User Login

```bash
curl -i -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"securepass123"}'
```

Expected response: `200 OK`

#### Authenticated User

Replace `<JWT>` with the token returned by registration
or login.

```bash
curl -i http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer <JWT>"
```

Expected response: `200 OK`

#### Missing Authentication

```bash
curl -i http://localhost:3000/api/auth/me
```

Expected response: `401 Unauthorized`

#### Invalid Credentials

```bash
curl -i -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"wrongpassword"}'
```

Expected response: `500 Internal Server Error`

