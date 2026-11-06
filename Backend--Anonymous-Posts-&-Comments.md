
# Backend Anonymous Posts & Comments

## Overview

Summit supports anonymous publication of posts, comments, and replies.

Users must be authenticated to create content, but they may choose to hide their public identity by setting `isAnonymous` to `true`.

Anonymous publication does not remove ownership. The backend retains the author's user ID internally for authorization, while excluding identifying information from public API responses.

### Features

- Authenticated users can create anonymous posts.
- Authenticated users can create anonymous comments and replies.
- Anonymity is optional and defaults to `false`.
- Each post, comment, and reply controls anonymity independently.
- Anonymous content can still be edited or deleted by its creator.
- Other users cannot modify anonymous content they do not own.
- Public API responses omit the author's ID and username for anonymous content.

---

## 1. Database Schema

**File:** `app/server/prisma/schema.prisma`

The `Post` and `Comment` Prisma models include an `isAnonymous` field.

### Post Model

```prisma
isAnonymous Boolean @default(false) @map("is_anonymous")
```

### Comment Model

```prisma
isAnonymous Boolean @default(false) @map("is_anonymous")
```

Both fields are stored as booleans and default to `false`.

The existing `authorId` fields remain required. This allows Summit to preserve ownership information without exposing it publicly.

Replies are stored in the `Comment` model using the existing `parentId` relationship. Therefore, no separate Reply model or database field is required.

---

## 2. Shared API Contracts

Summit uses the `@summit/shared` package to define request and response schemas using Zod.

### Posts

**File:** `app/shared/src/posts/posts.schemas.ts`

The post creation request accepts an optional anonymity flag:

```typescript
isAnonymous: z.boolean().optional()
```

The post schema includes:

```typescript
isAnonymous: z.boolean(),
authorId: z.int().positive().optional(),
authorUsername: z.string().optional(),
```

### Comments and Replies

**File:** `app/shared/src/comments/comments.schemas.ts`

The comment schema includes:

```typescript
isAnonymous: z.boolean(),
authorId: z.int().positive().optional(),
authorUsername: z.string().optional(),
```

The comment creation request includes:

```typescript
isAnonymous: z.boolean().optional()
```

The reply creation contract reuses the comment creation contract:

```typescript
export const CreateReplyRequestSchema = CreateCommentRequestSchema;
```

This allows comments and replies to support anonymity without duplicating request schemas.

## 3. API Endpoints

The existing API endpoints support anonymous publication. 

Anonymity is controlled through the request body rather than a separate endpoint.

---

## 4. Anonymous Posts

### Create an Anonymous Post

**Endpoint:** `POST /api/posts`

**Authentication:** Required

Example request:

```bash
curl -X POST http://localhost:3000/api/posts \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "communityId": 1,
    "title": "Anonymous Post",
    "body": "This post hides my identity.",
    "isAnonymous": true
  }'
```

**Expected Status:** `201 Created`

Example response (illustrative):

```json
{
  "post": {
    "id": 42,
    "communityId": 1,
    "title": "Anonymous Post",
    "body": "This post hides my identity.",
    "isAnonymous": true,
    "votes": 0,
    "createdAt": "2026-11-06T15:00:00.000Z"
  }
}
```

Notice that neither `authorId` nor `authorUsername` appears in the response.

### Create a Normal Post

Set `isAnonymous` to `false`, or omit the field entirely.

```bash
curl -X POST http://localhost:3000/api/posts \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "communityId": 1,
    "title": "Normal Post",
    "body": "This post displays my identity.",
    "isAnonymous": false
  }'
```

Normal posts include the author's ID and username in the response.

### Retrieve an Anonymous Post

```bash
curl -X GET http://localhost:3000/api/posts/42
```

**Expected Status:** `200 OK`

The response continues to exclude identifying author information, even when retrieved without authentication.

The same anonymity behavior applies to post feeds and search results.

---

## 5. Anonymous Comments

### Create an Anonymous Comment

**Endpoint:** `POST /api/posts/:postId/comments`

**Authentication:** Required

Example:

```bash
curl -X POST http://localhost:3000/api/posts/42/comments \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "body": "This is an anonymous comment.",
    "isAnonymous": true
  }'
```

**Expected Status:** `201 Created`

Example response (illustrative):

```json
{
  "comment": {
    "id": 15,
    "postId": 42,
    "parentId": null,
    "body": "This is an anonymous comment.",
    "isAnonymous": true,
    "votes": 0,
    "deleted": false,
    "createdAt": "2026-11-06T15:05:00.000Z"
  }
}
```

The author remains associated with the comment internally, but the response does not contain their ID or username.

### Normal Comments

Setting `isAnonymous` to `false` creates a normal comment.

```json
{
  "body": "This is a normal comment.",
  "isAnonymous": false
}
```

Normal comment responses include the author's identifying information.

---

## 6. Anonymous Replies

**Endpoint:** `POST /api/comments/:commentId/replies`

**Authentication:** Required

Replies use the same anonymity functionality as top-level comments.

Example:

```bash
curl -X POST http://localhost:3000/api/comments/15/replies \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "body": "This is an anonymous reply.",
    "isAnonymous": true
  }'
```

**Expected Status:** `201 Created`

Example response (illustrative):

```json
{
  "comment": {
    "id": 16,
    "postId": 42,
    "parentId": 15,
    "body": "This is an anonymous reply.",
    "isAnonymous": true,
    "votes": 0,
    "deleted": false,
    "createdAt": "2026-11-06T15:10:00.000Z"
  }
}
```

The `parentId` identifies the comment being replied to.

Each comment and reply has an independent anonymity setting. For example, a normal comment can receive an anonymous reply.

---

## 7. Authorization and Security

Anonymous posting does not bypass authentication or authorization.

### Authentication

The existing `requireAuth` middleware remains active on all creation endpoints.

Requests without a valid JWT cannot create posts, comments, or replies.

**Expected Status:** `401 Unauthorized`

### Ownership

The backend continues to store the real `authorId` for every post, comment, and reply.

When a user attempts to update or delete content, the service compares the authenticated user's ID against the stored author ID.

If they do not match, the operation is rejected.

**Expected Status:** `403 Forbidden`


