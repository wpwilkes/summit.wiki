
# Backend Posts

## Post Management

The Posts feature supports creating, retrieving, updating, and deleting posts. It also provides post voting. Each post belongs to an author and a community. Authentication and ownership checks are enforced for protected operations.

### Components

| File | Responsibility |
|---|---|
| [posts.routes.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/posts/posts.routes.ts) | Registers post CRUD and voting endpoints. |
| [posts.controllers.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/posts/posts.controllers.ts) | Validates requests and produces HTTP responses. |
| [posts.service.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/posts/posts.service.ts) | Implements post business logic, ownership checks, and voting. |
| [posts.repositories.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/posts/posts.repositories.ts) | Performs Prisma database queries and transactions. |
| [posts.mapper.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/posts/posts.mapper.ts) | Maps database records to public API response objects. |

### API Endpoints

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| POST | `/api/posts` | Required | Creates a post. |
| GET | `/api/posts` | Public | Retrieves posts. |
| GET | `/api/posts/:postId` | Public |  Retrieves a specific post. |
| PATCH | `/api/posts/:postId` | Author |  Updates a post. |
| DELETE | `/api/posts/:postId` | Author |  Deletes a post. |
| PUT | `/api/posts/:postId/vote` | Required |  Creates, modifies, or removes a vote. |
| GET | `/api/posts/:postId/vote` | Required | Retrieves vote information. |

### Creating a Post

Authenticated users can create posts in existing communities.

```http
POST /api/posts
Authorization: Bearer <JWT>
Content-Type: application/json

{
  "communityId": 12,
  "title": "First Post",
  "body": "Hello Summit"
}
```

The post service:

1. Validates the submitted request.
2. Confirms that the specified community exists.
3. Creates a post associated with the user and community.
4. Returns the created post.

### Retrieving Posts

Posts may be retrieved individually or as a collection.

- `GET /api/posts` retrieves posts.
- `GET /api/posts/:postId` retrieves a post by its ID.

These operations do not require authentication.

### Updating and Deleting Posts

Post modification requires authentication.

The service compares the authenticated user's ID with the post's `authorId`.

Only the author may update or delete the post. 

### Post Voting

Authenticated users may upvote, downvote, or remove their votes.

```http
PUT /api/posts/25/vote
Authorization: Bearer <JWT>
Content-Type: application/json

{
  "value": 1
}
```

Supported vote values:

| Value | Action |
|---|---|
| `1` | Upvote |
| `-1` | Downvote |
| `0` | Remove vote |

Votes are stored using the `PostVote` model.

## Data Model

The feature uses the `Post` and `PostVote` Prisma models.

A post references its author and community, while post votes associate users with posts.

See [schema.prisma](https://github.com/wpwilkes/summit/blob/wip-communities-backend/app/server/prisma/schema.prisma).
