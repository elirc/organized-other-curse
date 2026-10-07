# Jeopardy Game System Architecture

*Checked against the code on 2026-10-06. Where earlier versions of this file described plans (PostgreSQL in production, rate limiting, refresh tokens, polling, Redis), those have been moved to "Not implemented" at the end.*

## Overview

A full-stack app for building Jeopardy boards, sharing them with friends, and playing them on one shared screen. A React SPA talks to an Express JSON API, which uses Prisma to read and write a SQLite file.

```
┌──────────────────┐  /api/* (Vite proxy)  ┌──────────────────┐   Prisma   ┌──────────────────┐
│ Frontend         │ ───────────────────►  │ Backend          │ ─────────► │ SQLite           │
│ React 18 + Vite  │ ◄───────────────────  │ Express 4        │ ◄───────── │ prisma/dev.db    │
│ localhost:5173   │   JSON + Bearer JWT   │ localhost:3001   │            │                  │
└──────────────────┘                       └──────────────────┘            └──────────────────┘
```

`frontend/vite.config.js` proxies `/api` to `http://localhost:3001`, and `frontend/src/api/client.js` uses `baseURL: '/api'`, so in development the browser only ever talks to port 5173.

## Frontend (React + Vite)

- **Routing:** `src/App.jsx` — one `<Layout>` route wrapping every page; `ProtectedRoute` guards pages that need a login.
- **State:** two contexts. `context/AuthContext.jsx` holds the user and JWT (persisted in `localStorage`); `context/GameContext.jsx` holds play state for `GameSetupPage` and `GameBoardPage`.
- **API layer:** `src/api/*.js` — one module per resource on top of the Axios instance in `client.js`. The request interceptor adds `Authorization: Bearer <token>`; the response interceptor unwraps `response.data`, and on a 401 clears storage and redirects to `/login`.
- **Editor:** `pages/GameEditorPage.jsx` — grid editor with a debounced auto-save (`AUTO_SAVE_DELAY = 1500` ms, timer in a `useRef`).
- **Play:** `pages/GameSetupPage.jsx` (create session, add players, start) → `pages/GameBoardPage.jsx` (board, `QuestionModal`, `ScorePanel`, `HostControlPanel`).
- `pages/GameManagementPage.jsx` is not routed and calls a `gameApi.getAll` that does not exist — dead code.

## Backend (Node + Express)

Request path: `app.js` → `cors` → `morgan('dev')` → body parsers → route file → (`requireAuth` / `optionalAuth`) → controller → service → Prisma. Unmatched URLs hit `notFoundHandler`; thrown errors reach `errorHandler`.

| Layer | Folder | Responsibility | Example |
|---|---|---|---|
| Routes | `src/routes/` | URL + method → controller, attach auth middleware | `gameRoutes.js` |
| Controllers | `src/controllers/` | Read `req`, call a service, pick a status code | `gameController.deleteGame` |
| Services | `src/services/` | Business rules and Prisma queries | `gameService.deleteGame` |
| Middleware | `src/middleware/` | `auth.js` (JWT → `req.user`), `errorHandler.js`, `notFoundHandler.js`, `validate.js` | |
| Utils | `src/utils/` | `jwt.js`, `password.js` (bcryptjs), `validationSchemas.js` (Joi) | |

Mounted route groups: `/api/auth`, `/api/users`, `/api/friends`, `/api/games` (with `/api/games/:gameId/shares` nested via `mergeParams`), `/api/sessions`, plus `GET /api/health`. `categoryRoutes.js`, `questionRoutes.js` and `playerRoutes.js` are never mounted.

**How errors become status codes.** `errorHandler.js` maps Prisma codes (`P2002` → 409, `P2025` → 404, `P2003` → 400), Joi errors → 400, and any error with a `statusCode` property → that code; everything else is a 500. Services throw plain `new Error('...')`, so controllers translate them by *matching the message text* — e.g. `gameController.deleteGame` returns 403 when `error.message.includes('owner')`.

**Authorization** lives in `shareService.checkAccess(gameId, userId)`, which returns flags such as `isOwner` and `canEdit`. Game settings and deletion are owner-only; categories and questions need `canEdit` (owner or a share with `canEdit = true`). Sharing requires friendship (`friendService.areFriends`), and removing a friend deletes shares in both directions.

## Data model (`backend/prisma/schema.prisma`)

All IDs are `cuid()` strings. Status fields are plain strings because the SQLite provider has no enums.

| Model | Key fields | Notes |
|---|---|---|
| `User` | email, username (both unique), `passwordHash?`, `googleId?` | `passwordHash` is null for "Google" users |
| `PasswordReset` | token (unique), expiresAt, usedAt | |
| `FriendRequest` | senderId, receiverId, status `"PENDING"`… | unique per (sender, receiver) |
| `Friendship` | userId, friendId | stored as **two rows**, one per direction |
| `Game` | title, ownerId, isPublic, isActive | delete = `isActive = false` |
| `GameShare` | gameId, userId, canEdit | unique per (game, user) |
| `Category` | gameId, name, displayOrder | new games get "Category 1"–"Category 6" |
| `Question` | categoryId, clueText, answer, pointValue, isDailyDouble | unique per (category, pointValue) — one clue per cell |
| `GameSession` | gameId, hostId?, status `"WAITING"`… | |
| `Player` | sessionId, name, score, color | players are names, not user accounts |
| `AnswerAttempt` | sessionId, playerId, questionId, isCorrect, pointsAwarded | |

## Data flows

**Login.** `POST /api/auth/login` → `authService.login` checks the bcrypt hash → `utils/jwt.generateToken` signs `{ id, email, username }` for 7 days → the frontend stores it in `localStorage` → `requireAuth` verifies it and reloads the user on every protected request.

**Editing a game.** `POST /api/games` creates the game and six categories → the editor renames categories with `PUT /api/games/:gameId/categories/:categoryId` and fills cells with `POST /api/games/:gameId/categories/:categoryId/questions` (an upsert keyed by the cell) → settings changes are auto-saved through `PUT /api/games/:id`.

**Sharing.** `POST /api/friends/request/:userId` → the receiver calls `POST /api/friends/accept/:requestId`, which creates both `Friendship` rows → the owner calls `POST /api/games/:gameId/shares` → the friend sees the game via `GET /api/games/shared`.

**Playing.** `POST /api/sessions` → `POST /api/sessions/:id/players` per player → `PUT /api/sessions/:id/start` → for each clue the host marks right or wrong with `POST /api/sessions/:id/answer` (or `/skip`) → `PUT /api/sessions/:id/end`. `submitAnswer` writes an `AnswerAttempt` and increments the player's score in one `prisma.$transaction`. Everything happens on one screen, so there is no polling or WebSocket.

## Security: what the code actually does

In place:
- Passwords hashed with bcryptjs; `passwordHash` is never returned by `requireAuth`.
- Prisma parameterizes every query, so there is no SQL string building.
- CORS limited to `CORS_ORIGIN` (default `http://localhost:5173`).
- Owner/editor checks on game, category and question writes (`shareService.checkAccess`).

Gaps (each one verified in the source):
- `POST /api/auth/google` trusts `googleId` and `email` from the request body and will link and log into an existing account with that email.
- `POST /api/auth/forgot-password` returns the reset token in the response.
- `utils/jwt.js` falls back to a hard-coded secret when `JWT_SECRET` is unset, and nothing in this snapshot sets it (there is no committed `.env.example`).
- Session routes use `optionalAuth` with no host or access check: anyone can create a session for any active game ID (receiving every answer), and change scores or end any session whose ID they know.
- `sessionService.submitAnswer` checks for an existing answer with `findFirst` and then inserts. There is no unique constraint on `(sessionId, questionId)`, so two simultaneous submissions can both pass the check. It also never verifies that the question or player belongs to this session.
- Joi schemas exist but are only applied in the unmounted `categoryRoutes.js`.

## Not implemented (mentioned in earlier docs)

PostgreSQL deployment, rate limiting, refresh tokens, httpOnly-cookie tokens, real Google OAuth (Passport), email sending, route-based code splitting, virtual scrolling, pagination (the public-games query is simply capped with `take: 50`), Redis, WebSockets, CI/CD, and automated tests (`jest`/`supertest` are installed, but there are no test files).

## Why these technologies

- **Express + Prisma + SQLite:** zero-setup local development — no database server, and `prisma db push` creates the tables. Moving to PostgreSQL means changing `provider`/`url` in `schema.prisma`, adding real enums if you want them, and generating fresh migrations.
- **JWT in an `Authorization` header:** keeps the API stateless and simple for a SPA. The trade-off is that a token in `localStorage` is readable by any script on the page, which is why the original plan wanted an httpOnly cookie.
- **React Context instead of a state library:** only two pieces of shared state (auth and the current game), so Redux-style tooling would be overhead.

## Walkthrough with line numbers

Line numbers refer to this snapshot. All paths are relative to `Jeopardy-Game/`.

### 1. Boot and middleware order — `backend/src/app.js`

- `:30` loads `.env` before anything else reads `process.env`.
- `:131-134` CORS: `origin` from `CORS_ORIGIN`, default `http://localhost:5173`, `credentials: true` (no cookies are actually used — the token travels in a header).
- `:148` `morgan('dev')`; `:160-161` JSON and URL-encoded body parsers.
- `:187-193` `GET /api/health`.
- `:207-219` mounts the five route groups. Note what is *not* here: no `require` of `categoryRoutes`, `questionRoutes` or `playerRoutes`.
- `:242` `notFoundHandler`, `:253` `errorHandler` — registered last, so they only see what the routes did not handle.
- `:272-275` `app.listen(...)` runs at module load, and `:287` exports `app` afterwards. Any test that does `require('../src/app')` opens port 3001 as a side effect.

### 2. Tokens — `backend/src/utils/jwt.js` and `backend/src/middleware/auth.js`

- `jwt.js:52` `JWT_SECRET = process.env.JWT_SECRET || 'your-super-secret-jwt-key-change-in-production'`. If you forget the `.env`, every token is signed with a string that is in the repository.
- `jwt.js:64` default lifetime `'7d'`; `:94-98` the payload is `{ id, email, username }`.
- `jwt.js:117-123` `verifyToken` swallows every error and returns `null`, so "expired" and "forged" look the same to callers.
- `auth.js:12-54` `requireAuth`: no header → 401, bad token → 401, then **a database read on every request** (`:32-40`) so a deleted user's token stops working immediately. The selected fields exclude `passwordHash`.
- `auth.js:59-83` `optionalAuth`: same lookup, but never rejects. Sessions (`sessionRoutes.js:12`) and `GET /api/games/:id` (`gameRoutes.js:21`) use it.

### 3. Errors — `backend/src/middleware/errorHandler.js`

- `:10-29` Prisma codes first: `P2002` → 409, `P2025` → 404, `P2003` → 400. Any other error that happens to have a `code` property falls through.
- `:32-38` Joi errors → 400 (only reachable from the unmounted `categoryRoutes.js`).
- `:41-46` anything with `statusCode` → that status.
- `:49-54` otherwise 500, with the raw message unless `NODE_ENV === 'production'`.

Controllers mostly bypass this by matching message text, for example `gameController.js:102` and `:119` (`includes('owner')` → 403) and `:136`, `:167`, `:184` (`includes('Cannot') || includes('not found')` → 403 — so a missing category or question is reported as *forbidden*, not *not found*).

### 4. Authorization — `backend/src/services/shareService.js:96-127`

`checkAccess(gameId, userId)` is the single gate:

1. Missing or soft-deleted game → no access (`:99-101`).
2. Owner → everything (`:104-106`).
3. Public game → can view; `canEdit` only if there is a share with `canEdit` (`:109-115`).
4. Private game with a share → view, plus `canEdit` from the share (`:118-124`).
5. Otherwise nothing (`:126`).

Callers: `gameService.getGameById` (needs `hasAccess`), `updateGame` and `deleteGame` (`gameService.js:150`, `:171`, need `isOwner`), `updateCategory`, `upsertQuestion`, `deleteQuestion` (`:195`, `:219`, `:264`, need `canEdit`). The category/question routes take a `:gameId` in the URL (`gameRoutes.js:26-30`), but the services ignore it and check `category.gameId` instead — safe, but the URL parameter is decorative.

### 5. Friends — `backend/src/services/friendService.js`

- `sendRequest` (`:75-114`) rejects self-requests, existing friendships, and a **pending** request in either direction, then inserts.
- `acceptRequest` (`:119-153`) runs one `$transaction` that marks the request `ACCEPTED` and creates both `Friendship` rows.
- `removeFriend` (`:182-210`) deletes both friendship rows and every share between the two users in one transaction. It does not touch `FriendRequest` rows — see finding F3 below.

### 6. Playing a game — frontend to database

1. `pages/GameSetupPage.jsx:48` `sessionApi.create(gameId)` → `sessionController.createSession` (`:12`, `hostId = req.user?.id || null` at `:15`) → `sessionService.createSession` (`:14-42`), which returns the session **with the whole game including answers** (`:30-38`).
2. `GameSetupPage.jsx:51/57` adds players; `:92` starts; `:100` navigates to `/play/:sessionId`.
3. `pages/GameBoardPage.jsx:32` loads the session; `:64` `handleCorrectAnswer` and `:82` `handleIncorrectAnswer` both call `sessionApi.submitAnswer`; `:99` skip; `:111` end.
4. `sessionService.submitAnswer` (`:144-192`): load question (`:146`), `findFirst` for an earlier attempt (`:155-161`), compute `±pointValue` (`:163`), then a two-statement `$transaction` (`:166-185`).

## Further review findings

All verified by reading this snapshot; none were run.

- **F1 — Rebounds are impossible.** `GameBoardPage.jsx:82-97` deliberately leaves the clue open after a wrong answer (it never calls `handleCloseQuestion`) so another player can try. But `sessionService.submitAnswer` refuses *any* second attempt for the same `(sessionId, questionId)` (`:155-161`), and the controller turns that into a 400 (`sessionController.js:138-140`). So the second player's answer — right or wrong — always fails with "Question already answered". The UI and the API disagree about the rules of Jeopardy.
- **F2 — Skip has no duplicate check.** `skipQuestion` (`sessionService.js:197-218`) inserts an `AnswerAttempt` without looking for an existing one, attributes it to the first player, and never checks that the question belongs to the session's game. Skipping an already-answered clue creates a second row for it.
- **F3 — A declined (or unfriended) request can never be re-sent by the same person.** `FriendRequest` has `@@unique([senderId, receiverId])` (`schema.prisma`, `@@unique` on `FriendRequest`). `declineRequest` (`friendService.js:171-174`) only sets `status: 'DECLINED'`, and `removeFriend` leaves the old `ACCEPTED` row. `sendRequest`'s duplicate check only looks at `PENDING` rows (`:91-98`), so the insert at `:103` hits the unique index → `P2002` → the client sees `409 A record with this value already exists`. The other user can still send in the opposite direction.
- **F4 — Session state is not checked.** `submitAnswer` and `adjustScore` never read `GameSession.status`, so answers and score changes are accepted while the session is `WAITING` or after it is `COMPLETED`. `endSession` (`:243-256`) has no guard either and will re-end a finished session.
- **F5 — Types are trusted.** `upsertQuestion` checks `!pointValue` (`gameController.js:152`) but not that it is an integer; `updateGame` passes `isPublic` straight to Prisma (`gameService.js:158-163`). A string such as `"200"` or `"false"` reaches Prisma, which rejects it, and the error has no Prisma `code`, so it surfaces as a 500. This is exactly what the unused Joi schemas in `utils/validationSchemas.js` were for.
- **F6 — Anonymous `GET /api/games/:id` is worth testing.** `gameController.getGameById` passes `userId = null` (`:54`) into `checkAccess`, which for a non-owned game runs `gameShare.findUnique({ where: { gameId_userId: { gameId, userId: null } } })` (`shareService.js:111-113`, `:118-120`). Whether Prisma accepts `null` for a required field inside a compound-unique selector, or throws a validation error (a 500), is something to confirm by running it — see exercise E3.
- **F7 — Dead frontend calls.** `api/gameApi.js:51` calls `GET /questions/:id`, a route that is never mounted, and `GameManagementPage.jsx:23` calls `gameApi.getAll()`, which does not exist; that page is not routed in `App.jsx`, so neither is reachable today.
- **Test blind spots.** With no tests, nothing pins down the authorization matrix in `checkAccess`, the 403-vs-404 mapping, F1-F4, or the session gaps listed under "Security". The cheapest first test is a supertest suite against an app that does not call `listen` on import.

## Exercises

Each exercise has a **Goal** and a **Check** that you can observe. Commands that start the app assume the README "Getting Started" steps (`npm run db:push`, `npm run db:seed`, both servers running).

**E1. Make `app.js` testable.**
*Goal:* move the `app.listen(...)` call (`app.js:272-275`) into a new `backend/src/server.js`, point `"start"` and `"dev"` in `package.json` at it, and write one supertest file for `GET /api/health`.
*Check:* `npm test` in `backend/` reports one passing test, and no "server running" line is printed during the test run.

**E2. Fix rebounds (F1) without reopening the double-award race.**
*Goal:* allow several *incorrect* attempts per clue but at most one *correct* one, and close the clue after a correct answer or a skip. Decide which rule the database should enforce (for example a unique index on `(sessionId, questionId)` that only counts the final outcome, or a separate "clue resolved" table).
*Check:* in the browser, with two players, mark player 1 wrong and then player 2 right on the same clue: player 1's score drops by the clue value, player 2's rises by it, and no error banner appears. Clicking "right" twice quickly for the same clue still awards the points once (watch the score in `GET /api/sessions/:id`).

**E3. Pin down F6.**
*Goal:* log out (clear `localStorage`) and request Bob's public game and Alice's private game anonymously.
*Check:* record the status codes for `GET /api/games/<public id>` and `GET /api/games/<private id>` with no `Authorization` header. If either is a 500, change `checkAccess` to return early when `userId` is falsy (`{ hasAccess: game.isPublic, canEdit: false, isOwner: false }`) and confirm you now get 200 and 404 respectively.

**E4. Let users re-send friend requests (F3).**
*Goal:* in `sendRequest`, reuse an existing non-pending row (set it back to `PENDING`) instead of inserting a new one, or delete old rows in `declineRequest`/`removeFriend`.
*Check:* log in as Alice, send a request to Charlie, log in as Charlie and decline it, log back in as Alice and send again: the second send returns 201, not 409, and Charlie sees one pending request.

**E5. Give sessions an owner.**
*Goal:* make `POST /api/sessions` require login and the same `hasAccess` as viewing the game, store `hostId`, and make every mutating session route check `req.user.id === session.hostId`.
*Check:* as Charlie (who is not a friend of Alice's in the seed), `POST /api/sessions` with the ID of "World History Challenge" returns 403 or 404, and `PUT /api/sessions/<Alice's session>/score` with Charlie's token returns 403.
