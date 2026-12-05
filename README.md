# Murmur

A private, one-to-one messaging app with profiles, online presence, and image attachments. It's a full-stack project built with React, Express, PostgreSQL, and Prisma, and tested with Vitest and Supertest.

**[Live Demo](https://murmur-sable.vercel.app/)** · Use the guest login on the sign-in page to explore without creating an account.

> The API is hosted on Render, so if the app has been idle the first request can take up to a minute to wake up. After that it runs normally.

![Murmur messaging interface](docs/screenshots/home-messaging.png)

| Profile | Edit profile | Mobile |
| --- | --- | --- |
| ![Murmur profile](docs/screenshots/profile.png) | ![Murmur edit profile](docs/screenshots/edit-profile.png) | ![Murmur mobile interface](docs/screenshots/mobile-responsive.png) |

<details>
<summary>More screenshots</summary>

**Login**

![Murmur login page](docs/screenshots/login-page.png)

**Discovering users**

![Murmur people list and user profile](docs/screenshots/people-and-userprofile.png)

</details>

> **Murmur was my first full-stack messaging project.** Its follow-up, [Cryptid Corner](https://github.com/PapaPlagues/Cryptid-Corner), builds on these ideas with real-time Socket.IO messaging, a social feed, and group chat.

## Features

- **Authentication:** register, log in, log out, restore sessions, or use the guest/demo account.
- **Direct messaging:** start one-to-one conversations from the people list or a user's profile, and send text and image messages.
- **Profiles:** edit your username, display name, bio, avatar, and profile banner.
- **Presence:** online status and last-seen timestamps, driven by periodic heartbeats.
- **Conversation list:** the most recently active conversation always sits at the top.
- **Responsive UI:** layouts adapt for desktop and mobile.
- **Protected routes:** authenticated areas are restricted, while the login and registration pages stay public.

## Technical highlights

- **Cookie-based JWT authentication:** tokens live in HttpOnly cookies, so they can't be read by client-side JavaScript. Protected API routes identify the current user from the cookie, and CORS is configured to allow credentialed requests between the separately hosted client and API.
- **API hardening:** the Express API uses Helmet, rate limiting, and bcrypt password hashing.
- **Safe image uploads:** files are received in memory with `multer`, checked for their real file type with `file-type` rather than trusting the extension, and then uploaded to Cloudinary. Only the resulting URL is stored in the database.
- **Relational data model:** users, conversations, messages, and profile data are modeled in Prisma, with changes tracked as migrations.
- **Automated tests:** the backend has API integration tests written with Vitest and Supertest. They run against a separate PostgreSQL test database, and the test setup applies the Prisma migrations first.

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React 19, Vite, React Router, Tailwind CSS 4, Zustand |
| UI | Base UI, shadcn component tooling, Lucide icons, Geist Variable font |
| Backend | Node.js, Express 5, Prisma, PostgreSQL |
| Security | `helmet`, `express-rate-limit`, `jsonwebtoken`, `bcryptjs`, `cors`, `cookie-parser` |
| Uploads | `multer`, `file-type`, Cloudinary |
| Testing and tooling | Vitest, Supertest, ESLint, Prettier, Nodemon |
| Hosting | Vercel (client), Render (API), Neon (database), Cloudinary (images) |

## Architecture

```text
┌─────────────────────┐
│    React / Vite     │
│      Frontend       │
│       Vercel        │
└──────────┬──────────┘
           │
           │ HTTP
           │ HttpOnly JWT cookie
           ▼
┌─────────────────────┐
│     Express API     │
│       Render        │
└───────┬───────┬─────┘
        │       │
        ▼       ▼
┌───────────┐ ┌────────────┐
│ PostgreSQL│ │ Cloudinary │
│   Neon    │ │   Images   │
└───────────┘ └────────────┘
```

- The React client talks to the Express API over HTTP. Authentication relies on the HttpOnly JWT cookie.
- Prisma handles database access and migrations. PostgreSQL stores users, conversations, messages, profile information, and image URLs.
- Presence uses periodic HTTP heartbeats and last-seen timestamps. Messaging currently goes through the REST API rather than a WebSocket connection (see [next steps](#known-limitations-and-next-steps)).

## Run it locally

**Requirements:** Node.js and npm, a PostgreSQL database for development, and a Cloudinary account for image uploads.

```sh
# 1. Install dependencies
cd client && npm install
cd ../server && npm install
```

```sh
# 2. Create the env files
cp server/.env.example server/.env
cp client/.env.example client/.env
```

Fill in `server/.env`:

```env
DATABASE_URL=your_postgresql_connection_string
JWT_SECRET=your_secret
DEV_FRONTEND_URL=http://localhost:5173

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

`PORT` can be set to `3000` or omitted to use the server default. Then set the API URL in `client/.env`:

```env
VITE_API_URL=http://localhost:3000
```

```sh
# 3. Apply the development migrations (from server/)
npm run prisma:migrate
```

```sh
# 4. Start both apps, each in its own terminal
cd server && npm run dev    # http://localhost:3000
cd client && npm run dev    # http://localhost:5173
```

On Windows PowerShell, copy the env files with `Copy-Item .env.example .env` from inside each folder.

### Running the tests

Set `TEST_DATABASE_URL` in `server/.env` to a separate PostgreSQL database, then:

```sh
cd server
npm test
```

The test setup applies the existing Prisma migrations to the test database before running the tests. To create a production client build, run `npm run build` from `client/`.

## Deployment

| Service | Purpose |
| --- | --- |
| **Vercel** | React frontend |
| **Render** | Express API |
| **Neon** | Production PostgreSQL |
| **Cloudinary** | Image storage |

- The Vercel frontend uses `VITE_API_URL` to reach the deployed API. The API connects to Neon through `DATABASE_URL` and uses Cloudinary for images.
- The client includes a Vercel rewrite so React Router paths resolve on direct navigation and refresh.
- Production migrations are applied with `npm run prisma:migrate:deploy`.
- Secrets and credentials are stored in the hosting providers' environment variables and are never committed.

## What I learned

- Building a React app with reusable components, client-side routing, and shared state in Zustand.
- Designing REST endpoints in Express and protecting them with cookie-based JWT authentication.
- Modeling relational data and applying migrations with Prisma and PostgreSQL.
- Validating multipart image uploads and integrating external media storage.
- Handling CORS and credentialed requests between a separately hosted client and API.
- Writing API integration tests with Vitest and Supertest.
- Deploying and connecting a frontend, backend, database, and storage service in production.

## Known limitations and next steps

- **No real-time delivery yet:** messages and presence use HTTP requests, not WebSockets. Real-time delivery is the main upgrade, and I've since built it in Cryptid Corner with Socket.IO.
- **Messaging features:** read receipts, typing indicators, and delivery state.
- **Scale:** message pagination and conversation history search.
- **Group conversations:** group chats and membership controls.

## License

Released under the [MIT License](LICENSE).
**Murmur** is a project focused on learning by building—taking a feature from the UI all the way through the API, database, external services, and production deployment.
