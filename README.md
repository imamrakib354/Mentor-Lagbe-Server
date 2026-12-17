# MentorLagbe — API Server

REST API for **MentorLagbe**, a tuition marketplace where students find and apply to tuition batches, tutors manage listings and applicants, and administrators moderate the platform. Built with Express 5 and MongoDB.

This server works together with the [MentorLagbe client](https://github.com/imamrakib354/Mentor-Lagbe-Client), a Next.js app that handles sign-in (Better Auth), image uploads and Stripe Checkout. **You need both repositories to run the application.**

| Resource | Link |
| --- | --- |
| Live application | <https://mentor-lagbe-client-one.vercel.app> |
| Deployed API | <https://mentor-lagbe-server-delta.vercel.app> |
| Client repository | <https://github.com/imamrakib354/Mentor-Lagbe-Client> |
| Server repository | <https://github.com/imamrakib354/Mentor-Lagbe-Server> |

## Contents

- [Tech Stack](#tech-stack)
- [How It Works](#how-it-works)
- [Prerequisites](#prerequisites)
- [Local Installation](#local-installation)
- [Environment Variables](#environment-variables)
- [API Endpoints](#api-endpoints)
- [Database](#database)
- [Troubleshooting](#troubleshooting)
- [Deployment](#deployment)
- [Author and License](#author-and-license)

## Tech Stack

| Area | Technology |
| --- | --- |
| Runtime | Node.js (ES modules, top-level `await`) |
| Framework | Express 5, `cors`, `dotenv` |
| Database | MongoDB (official `mongodb` driver 7) |
| Authentication | JWT verification with `jose` against the client's Better Auth JWKS |
| Payments | Stripe (verifies Checkout sessions) |
| Deployment | Vercel |
| Testing | None. `npm test` is the npm placeholder and always fails. |

## How It Works

```text
Next.js client (port 3000) ── Bearer JWT ──▶ Express API (port 5000) ──▶ MongoDB (MentorLagbeDB)
        ▲                                         │
        └──── GET /api/auth/jwks (signing keys) ──┘
```

- Users sign in through the client. For protected requests, the client sends a Better Auth JWT in the `Authorization: Bearer` header.
- The API verifies the token with the public keys from `${BETTER_AUTH_URL}/api/auth/jwks`, checking that issuer and audience equal `BETTER_AUTH_URL`. It then loads the user from the shared `user` collection.
- Requests are rejected if the user is suspended (`banned`) or has not chosen a role yet (`roleSelectionRequired`).
- Role middleware (`verifyStudent`, `verifyTutor`, `verifyAdmin`) and ownership checks (`requireOwnId`) protect each route.
- **The client must be running** for authenticated requests, because the API fetches its signing keys from it.

## Prerequisites

- **Node.js 22.13 or later** (Node 22 LTS or 24 LTS recommended). The server alone needs ≥ 20.19 (MongoDB driver), but the client needs ≥ 22.13. Use one version for both.
- **npm** (a `package-lock.json` is committed).
- **Git.**
- **A MongoDB Atlas cluster** (the free tier works). See [MongoDB connection](#mongodb-connection).
- **A Stripe account** in test mode, for payments.
- **The [client](https://github.com/imamrakib354/Mentor-Lagbe-Client)**, configured with the same database, `BETTER_AUTH_URL` and Stripe settings.

## Local Installation

These steps set up the server. Follow the [client README](https://github.com/imamrakib354/Mentor-Lagbe-Client#local-installation) for the rest; it covers both repositories in order.

### 1. Clone and install

```bash
git clone https://github.com/imamrakib354/Mentor-Lagbe-Server.git
cd Mentor-Lagbe-Server
npm install
```

### 2. Create the environment file

```bash
cp .env.example .env
```

Fill in the values (see [Environment Variables](#environment-variables)). The `.env` file is loaded from the **current working directory**, so always start the server from the project root.

### 3. Point the server at your MongoDB cluster

<a id="mongodb-connection"></a>
`config/db.js` currently builds the connection string with a **hard-coded cluster host**:

```js
`mongodb+srv://${process.env.DB_USER}:${process.env.DB_PASSWORD}@cluster0.b8dfpo9.mongodb.net/`
```

That host belongs to the original author's Atlas cluster, so `DB_USER` and `DB_PASSWORD` alone **cannot** connect to your own cluster. Until this is replaced by a configurable connection string, edit line 19 of `config/db.js` in your local copy. Replace `cluster0.b8dfpo9.mongodb.net` with your cluster's host from **Atlas → Connect → Drivers** (for example `cluster0.abcde.mongodb.net`).

The client must use the **same cluster**. Both apps use the database `MentorLagbeDB`.

### 4. Start the server

```bash
node index.js
```

Expected output:

```text
You successfully connected to MongoDB!
Server is running at http://localhost:5000
```

`GET http://localhost:5000/` returns `Hello World!`. There is no `start` or `dev` script and no auto-reload; restart the process after code or `.env` changes.

## Environment Variables

| Variable | Description | Needed for | Example | Where to get it |
| --- | --- | --- | --- | --- |
| `DB_USER` | Atlas database user | **Startup** | `mentorlagbe_user` | Atlas → Database Access |
| `DB_PASSWORD` | Password for `DB_USER` (URL-encode special characters) | **Startup** | `your_password` | Atlas → Database Access |
| `BETTER_AUTH_URL` | Client origin; JWKS location and JWT issuer/audience. Must equal the client's value. | **Startup** (crashes with `Invalid URL` if missing) | `http://localhost:3000` | Your client URL |
| `STRIPE_SECRET_KEY` | Stripe secret key | **Startup** (any non-empty value); a real key for payment verification | `sk_test_...` | Stripe Dashboard → Developers → API keys |
| `STRIPE_STUDENT_PRICE_ID` | Student Pro one-time price; must match the client | Payment verification | `price_...` | Stripe → Product catalog |
| `STRIPE_TUTOR_PRICE_ID` | Tutor Pro one-time price; must match the client | Payment verification | `price_...` | Stripe → Product catalog |
| `PORT` | Listening port | Optional (default `5000`) | `5000` | — |
| `VERCEL` | Set automatically by Vercel; skips `app.listen` | Do not set locally | — | — |

## API Endpoints

**Auth:** Public = no token. JWT = any signed-in user with a valid Bearer token. "own ID" = the `:id` in the path must be the caller's user ID.

| Method | Endpoint | Description | Access |
| --- | --- | --- | --- |
| `GET` | `/` | Health check | Public |
| `GET` | `/new-tuitions` | Featured new listings | Public (JWT optional) |
| `GET` | `/platform-stats` | Platform counts and top subjects | Public |
| `GET` | `/tuitions` | Approved, active listings; search, filters, sort, 6 per page | Public |
| `GET` | `/tuitions/:id` | Tuition details | Public |
| `GET` | `/tuitions/:id/mentor` | Tutor profile for a listing | JWT |
| `POST` | `/tuitions` | Create a listing (saved as `pending`) | Tutor |
| `GET` | `/tuitions/tutor/:tutorId` | Tutor's own listings | Tutor, own ID |
| `PATCH` | `/tuitions/:id/details` | Edit a listing | Tutor (owner) |
| `PATCH` | `/tuitions/:id/active` | Toggle active status | Tutor (owner) |
| `DELETE` | `/tuitions/:id` | Delete a listing | Tutor (owner) |
| `PATCH` | `/tuitions/:id` | Set `approvalStatus` (pending/approved/rejected) | Admin |
| `GET` | `/admin/tuitions` | All listings for moderation | Admin |
| `POST` | `/applications` | Apply to a tuition; `409` if already applied | Student |
| `GET` | `/applications/student/:applicantId` | Student's applications | Student, own ID |
| `DELETE` | `/applications/:id` | Cancel an application | Student (owner) |
| `GET` | `/applications/tutor/:tutorId` | Applicants for a tutor's listings | Tutor, own ID |
| `PATCH` | `/applications/:id/status` | Accept or reject an applicant | Tutor (listing owner) |
| `POST` | `/saved-tuitions` | Bookmark a tuition | Student |
| `GET` | `/saved-tuitions/student/:studentId` | Student's bookmarks | Student, own ID |
| `DELETE` | `/saved-tuitions/:id` | Remove a bookmark | Student (owner) |
| `GET` | `/reviews/:tuitionId` | Paginated public reviews and average rating | Public |
| `GET` | `/reviews/:tuitionId/mine` | Caller's review or `null` | Student |
| `POST` | `/reviews` | Create a review (needs an accepted application) | Student |
| `DELETE` | `/reviews/:id` | Delete own review | Student |
| `GET` | `/users` | List users | Admin |
| `GET` | `/users/:id/premium` | Pro status | JWT, own ID |
| `PATCH` | `/users/:id` | Update own profile | JWT, own ID |
| `PATCH` | `/users/:id/role` | Change a user's role | Admin |
| `POST` | `/payments/checkout-verify` | Verify a Stripe Checkout session, record it, set `premium` | JWT |
| `GET` | `/payments` | All payment records | Admin |

Common error responses: `401` missing or invalid token, `403` wrong role, not the owner, suspended, or role not chosen; `400` invalid ID.

## Database

- **Database:** `MentorLagbeDB` (hard-coded).
- **No migrations or seed data.** Collections are created on first write.
- **Unique indexes** are created on startup:

| Collection | Purpose | Unique index |
| --- | --- | --- |
| `user` | Users, created by Better Auth in the client and read by the API | — |
| `tuitions` | Tuition listings | — |
| `applications` | Student applications | `{ tuitionId, applicantId }` |
| `savedTuitions` | Bookmarks | `{ studentId, tuitionId }` |
| `payments` | Verified Stripe payments | `{ sessionId }` |
| `reviewCollection` | Ratings and reviews | `{ tuitionId, studentId }` |

**First admin:** there is no seed script. Sign up through the client, set that user's `role` to `"admin"` in the `user` collection, then sign in again.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `TypeError: Invalid URL` on startup | `BETTER_AUTH_URL` is missing. Check that `.env` exists in the directory you run `node index.js` from. |
| `Error: Neither apiKey nor config.authenticator provided` | `STRIPE_SECRET_KEY` is empty. Set your test key (or a placeholder if you are not testing payments). |
| `MongoServerError: bad auth` / `querySrv ENOTFOUND` | The cluster host in `config/db.js` isn't yours, or the credentials are wrong. See [MongoDB connection](#mongodb-connection). |
| `Cannot read properties of undefined (reading 'db')` | The MongoDB connection failed; the original error is printed just above it. Check credentials, Atlas Network Access (allow your IP), and the cluster host. |
| `401 Invalid or expired JWT`; log shows `JWT verification failed` | The client isn't running at `BETTER_AUTH_URL`, or the two apps use different `BETTER_AUTH_URL` values. |
| `401 User not found` with a valid token | The client and server use different databases. Both must use `MentorLagbeDB` on the same cluster. |
| `403 Please select your account role first` | A new Google user hasn't finished `/choose-role` in the client. |
| `EADDRINUSE: :::5000` | Another process uses port 5000. Stop it, or set `PORT` and update the client's `NEXT_PUBLIC_API_BASE_URL`. |
| CORS errors | `cors()` allows every origin, and the client mostly calls the API from the server. If you restrict CORS, allow the client origin. |

## Deployment

The API is deployed on Vercel. `index.js` exports the Express `app` and skips `app.listen` when `VERCEL` is set. The repository has no `vercel.json`, so Vercel's defaults are used.

In production, set `DB_USER`, `DB_PASSWORD`, `STRIPE_SECRET_KEY` and both Price IDs. Set `BETTER_AUTH_URL` to the deployed client origin (for example `https://mentor-lagbe-client-one.vercel.app`). In Atlas Network Access, allow connections from Vercel.

## Author and License

**Author:** [Imam Hossain Rakib](https://github.com/imamrakib354)

**License:** No license file is included. `package.json` declares `ISC`, but without a `LICENSE` file the terms are not formally granted. Contact the author before reusing the code.
