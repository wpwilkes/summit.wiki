The backend of summit aims to serve responses to requests received from the frontend of summit. The main components of the backend's infrastructure are listed below. The main files are listed below as well.

## Overview 

### Technology Stack

* Docker
* PostgreSQL
* Node.js + Express.js
* Prisma ORM
* zod

### Key Files
* package.json — Project dependencies and scripts
* app.ts — Express application configuration
* server.ts — Server initialization and startup

## Components

### Docker 

Docker provides a consistent development environment for all. With this, we avoid the issue of 'it works on my machine'. The main components are two containers: one for the Node.js server, and one for the PostgreSQL database. The network configuration for these can be found in the repository's `compose.yaml` file. In addition, several environment variables are required for a successful execution. Please ensure a `.env` file is present in your root directory; the simplest approach is to copy the `.env.example` in the repository root. To run the containerized backend, please execute `docker compose up --build -d`. To tear down the backend please run `docker compose down -v`.

### PostgreSQL

Given the relational nature of our data, we have chosen to utilize PostgreSQL for our database. The database schema is simple and contains only a few tables.

#### Database Schema

| Model | Table | Description |
|---|---|---|
| `User` | `users` | Stores user credentials and account information. |
| `Post` | `posts` | Stores user-created posts and their vote counts. |
| `Comment` | `comments` | Stores comments associated with posts and users. |
| `Summary` | `summaries` | Stores generated post summaries and the number of comments summarized. |

#### Fields

| Model | Field | Type | Constraints / Description |
|---|---|---|---|
| User | `id` | Int | Primary key, auto-increment |
| | `username` | String | Unique |
| | `email` | String | Unique |
| | `passwordHash` | String | Hashed password |
| | `createdAt` | DateTime | Defaults to current timestamp |
| Post | `id` | Int | Primary key, auto-increment |
| | `authorId` | Int | Foreign key → User |
| | `title` | String | Post title |
| | `body` | String | Post content |
| | `vote` | Int | Defaults to 0 |
| | `createdAt` | DateTime | Defaults to current timestamp |
| Comment | `id` | Int | Primary key, auto-increment |
| | `postId` | Int | Foreign key → Post |
| | `authorId` | Int | Foreign key → User |
| | `body` | String | Comment content |
| | `vote` | Int | Defaults to 0 |
| | `createdAt` | DateTime | Defaults to current timestamp |
| Summary | `id` | Int | Primary key, auto-increment |
| | `postId` | Int | Foreign key → Post |
| | `commentCount` | Int | Number of comments summarized |
| | `summary` | String | Summary text |
| | `createdAt` | DateTime | Defaults to current timestamp |

### Prisma ORM

The backend uses Prisma ORM to manage interactions between the server application and the PostgreSQL database. Prisma provides an interface for performing database operations without requiring developers to write SQL queries directly.

<img width="1474" height="564" alt="image" src="https://github.com/user-attachments/assets/ff536241-b1d8-4e56-b63f-eef4e96f18bd" />

#### Prisma Schema

| Model | Field | Type | Description |
|---|---|---|---|
| User | `id` | Int | Primary key; auto-increment |
| User | `username` | String | Unique username |
| User | `email` | String | Unique email address |
| User | `passwordHash` | String | Hashed password |
| User | `createdAt` | DateTime | Creation timestamp; defaults to now |
| Post | `id` | Int | Primary key; auto-increment |
| Post | `authorId` | Int | Foreign key referencing User |
| Post | `title` | String | Post title |
| Post | `body` | String | Post content |
| Post | `vote` | Int | Vote count; defaults to 0 |
| Post | `createdAt` | DateTime | Creation timestamp; defaults to now |
| Comment | `id` | Int | Primary key; auto-increment |
| Comment | `postId` | Int | Foreign key referencing Post |
| Comment | `authorId` | Int | Foreign key referencing User |
| Comment | `body` | String | Comment content |
| Comment | `vote` | Int | Vote count; defaults to 0 |
| Comment | `createdAt` | DateTime | Creation timestamp; defaults to now |
| Summary | `id` | Int | Primary key; auto-increment |
| Summary | `postId` | Int | Foreign key referencing Post |
| Summary | `commentCount` | Int | Number of comments summarized |
| Summary | `summary` | String | Generated summary text |
| Summary | `createdAt` | DateTime | Creation timestamp; defaults to now |

#### Sample Prisma Operation
```
const post = await prisma.post.create({
  data: {
    title: "Example Post",
    body: "This is a sample post.",
    author: {
      connect: { id: 1 },
    },
  },
});
```

### zod

The backend uses Zod to validate HTTP request data before passing it to application controllers and services. This provides runtime type safety and prevents malformed or unexpected data from reaching the application's business logic.


<img width="1500" height="580" alt="image" src="https://github.com/user-attachments/assets/01ec1e3c-f62d-4c3a-9b3e-e940fceba429" />

# Visualizing The Backend Infrastructure 

<img width="1289" height="2228" alt="image" src="https://github.com/user-attachments/assets/3c37e676-bb31-4f5a-8c47-83f63f73fa5d" />