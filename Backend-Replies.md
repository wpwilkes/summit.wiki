
# Backend Replies

## Comments and Replies

The Replies feature enables users to comment on posts and reply to existing comments. Both top-level comments and nested replies use the same `Comment` model. A self-referencing parent relationship represents the discussion hierarchy.

### Components

| File | Responsibility |
|---|---|
| [comments.routes.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/comments/comments.routes.ts) | Registers comment, reply, and voting endpoints. |
| [comments.controllers.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/comments/comments.controllers.ts) | Validates requests and sends HTTP responses. |
| [comments.services.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/comments/comments.services.ts) | Handles comment creation, reply relationships, ownership, deletion, and voting. |
| [comments.repositories.ts](https://github.com/wpwilkes/summit/blob/wip-communities-backend/app/server/src/comments/comments.repositories.ts) | Performs Prisma comment and vote operations. |
| [comments.mapper.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/comments/comments.mapper.ts) | Converts database comments into API response objects. |
| [schema.prisma](https://github.com/wpwilkes/summit/blob/develop/app/server/prisma/schema.prisma) | Defines `Comment`, its parent relationship, and `CommentVote`. |

### API Endpoints

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| POST | `/api/posts/:postId/comments` | Required | Creates a top-level comment. |
| GET | `/api/posts/:postId/comments` | Public | Retrieves comments on a post. |
| POST | `/api/comments/:commentId/replies` | Required | Creates a reply to an existing comment. |
| PATCH | `/api/comments/:commentId` | Author | Updates a comment or reply. |
| DELETE | `/api/comments/:commentId` | Author | Soft-deletes a comment or reply. |
| PUT | `/api/comments/:commentId/vote` | Required | Creates, modifies, or removes a vote. |
| GET | `/api/comments/:commentId/vote` | Required | Retrieves comment vote information. |

### Creating a Comment

Authenticated users can create a top-level comment under a post.

```http
POST /api/posts/25/comments
Authorization: Bearer <JWT>
Content-Type: application/json

{
  "body": "This is my comment."
}
```

The service checks that the target post exists and creates a comment associated with that post and the authenticated author.

Top-level comments have:

`parentId = null`

### Creating a Reply

Replies are created by referencing an existing comment.

```http
POST /api/comments/42/replies
Authorization: Bearer <JWT>
Content-Type: application/json

{
  "body": "I agree with this comment."
}
```

The reply service:

1. Retrieves the parent comment.
2. Verifies that the parent exists.
3. Inherits the parent's `postId`.
4. Stores the parent comment's ID as `parentId`.
5. Associates the reply with the authenticated author.
6. Persists the reply in the database.

A reply can itself be the parent of additional replies, supporting nested discussion threads.

### Editing Comments and Replies

Users can edit comments and replies they authored.

The service checks:

1. The comment exists.
2. The authenticated user is its author.
3. The comment has not been deleted.

### Soft Deletion

Deleting a comment does not physically remove its database record.
Instead, the service sets the `deletedAt` field.
The response mapper substitutes:

`[deleted]`

for the removed comment's body.

This preserves the comment's position within the discussion hierarchy, preventing replies from losing their parent relationships.

### Comment Voting

Comment voting uses the `CommentVote` model.

```http
PUT /api/comments/42/vote
Authorization: Bearer <JWT>
Content-Type: application/json

{
  "value": -1
}
```

Supported values:

| Value | Action |
|---|---|
| `1` | Upvote |
| `-1` | Downvote |
| `0` | Remove vote |

## Data Model

The feature uses the `Comment` and `CommentVote` models.

The self-referencing relationship in `Comment` represents nested replies.

See [schema.prisma](https://github.com/wpwilkes/summit/blob/wip-communities-backend/app/server/prisma/schema.prisma).
