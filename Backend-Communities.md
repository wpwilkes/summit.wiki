# Backend Communities

## Community Management

The Communities feature enables users to create and participate in topic-based communities.

### Components

| File | Responsibility |
|---|---|
| [communities.routes.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/communities/communities.routes.ts) | Registers community endpoints and authentication middleware. |
| [communities.controllers.ts](https://github.com/wpwilkes/summit/blob/wdevelop/app/server/src/communities/communities.controllers.ts) | Validates requests and generates HTTP responses. |
| [communities.services.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/communities/communities.services.ts) | Implements community creation, updates, retrieval, and membership logic. |
| [communities.repositories.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/communities/communities.repositories.ts) | Performs Prisma community, membership, and post queries. |
| [communities.mappers.ts](https://github.com/wpwilkes/summit/blob/develop/app/server/src/communities/communities.mappers.ts) | Maps database records to public response objects. |
| [schema.prisma](https://github.com/wpwilkes/summit/blob/develop/app/server/prisma/schema.prisma) | Defines `Community`, `CommunityMembership`, and their relations. |

### API Endpoints

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| POST | `/api/communities` | Required | Creates a community. |
| GET | `/api/communities` | Public |  Lists communities. |
| GET | `/api/communities/joined` | Required | Retrieves communities joined by the current user. |
| GET | `/api/communities/:name` | Public |  Retrieves a specific community. |
| GET | `/api/communities/:name/posts` | Public | Retrieves posts belonging to a community. |
| PATCH | `/api/communities/:name` | Creator | Updates a community description. |
| POST | `/api/communities/:name/join` | Required | Joins a community. |
| DELETE | `/api/communities/:name/join` | Required | Leaves a community. |

### Creating a Community

Authenticated users can create communities.

```http
POST /api/communities
Authorization: Bearer <JWT>
Content-Type: application/json

{
  "name": "computing",
  "description": "Computing discussions",
  "topic": "Technology",
  "subtopic": "Software"
}
```

The service:

1. Validates the submitted fields.
3. Associates the authenticated user with `creatorId`.
4. Creates the community in the database.
5. Returns the created community.

Community names are unique.

### Retrieving Communities

Communities can be retrieved individually or as a collection.

`GET /api/communities` returns the available communities.

`GET /api/communities/:name` retrieves a community using its name.

Both endpoints are public.

### Updating Communities

Only the user who created a community can modify its description.

```http
PATCH /api/communities/computing
Authorization: Bearer <JWT>
Content-Type: application/json

{
  "description": "A community for computing discussions."
}
```

The service checks the authenticated user's ID against the community's `creatorId`.

### Community Membership

Authenticated users can join or leave communities.

#### Joining a Community

```http
POST /api/communities/computing/join
Authorization: Bearer <JWT>
```

Joining creates a `CommunityMembership` record associating the user with the community.

#### Leaving a Community

```http
DELETE /api/communities/computing/join
Authorization: Bearer <JWT>
```

Leaving removes the corresponding membership record.

### Retrieving Joined Communities

Authenticated users can retrieve their community memberships using:

```http
GET /api/communities/joined
Authorization: Bearer <JWT>
```

This endpoint returns communities associated with the requesting user.

### Community Posts

Each post belongs to a community through its `communityId`.

Community posts are retrieved using:

```http
GET /api/communities/computing/posts
```

The service:

1. Retrieves the requested community.
2. Determines the community's database ID.
3. Queries posts associated with that ID.
4. Returns the community's posts.

This endpoint is public.

### Database Relationships

The `Community` model is associated with:

- A creator through `creatorId`.
- Multiple posts through the post-community relationship.
- Multiple memberships through `CommunityMembership`.

The `CommunityMembership` model associates users and communities.

| Field | Description |
|---|---|
| `userId` | User associated with the membership. |
| `communityId` | Community associated with the membership. |

## Data Model

The feature uses the `Community` and `CommunityMembership` models and the `communityId` relationship on posts.

See [schema.prisma](https://github.com/wpwilkes/summit/blob/develop/app/server/prisma/schema.prisma).
