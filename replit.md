# Chatter — WhatsApp-style chat app

## Overview

Real-time one-to-one chat application built with Node.js, Express, Socket.io and MongoDB. Vanilla HTML/CSS/JS frontend served from the same Express server.

## Stack

- **Backend**: Node.js 24, Express 5, Socket.io 4
- **Database**: MongoDB (via Mongoose)
- **Auth**: JWT (jsonwebtoken + bcryptjs)
- **Frontend**: Vanilla HTML / CSS / JavaScript (Socket.io client via CDN)
- **Runtime**: tsx (TypeScript executed directly, no bundling step)
- **Logging**: pino
- **Monorepo tool**: pnpm workspaces

## Required secrets

- `MONGODB_URI` — MongoDB connection string (Atlas or self-hosted)
- `SESSION_SECRET` — used to sign JWT tokens

## Project layout

```
artifacts/api-server/
├── public/                  # static frontend (HTML/CSS/JS)
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── src/
│   ├── index.ts             # bootstraps HTTP + Socket.io
│   ├── app.ts               # Express app (api routes + static)
│   ├── socket.ts            # Socket.io setup, presence + messaging
│   ├── lib/
│   │   ├── db.ts            # mongoose connect
│   │   ├── auth.ts          # JWT sign/verify + middleware
│   │   └── logger.ts        # pino logger
│   ├── models/
│   │   ├── User.ts          # User schema
│   │   └── Message.ts       # Message schema
│   └── routes/
│       ├── index.ts
│       ├── auth.ts          # POST /api/auth/register, /login
│       ├── users.ts         # GET /api/users, /api/users/me
│       └── messages.ts      # GET /api/messages/:peerId
```

## Features

- User registration & login with JWT (token stored in localStorage)
- One-to-one real-time messaging via Socket.io
- Persistent message history in MongoDB
- Online / offline presence tracking with "last seen" timestamps
- Typing indicators
- WhatsApp-style two-pane UI with sidebar contact list and chat panel
- Day dividers in chat history (Today / Yesterday / date)
- Mobile-responsive layout

## Commands

- `pnpm --filter @workspace/api-server run dev` — run dev server (tsx watch)
- `pnpm --filter @workspace/api-server run start` — run prod server
- `pnpm --filter @workspace/api-server run typecheck` — typecheck

## Notes

- The Express server serves both `/api/*` routes and the static frontend at `/`.
- Socket.io is mounted at `/socket.io` on the same HTTP server.
- The shared lib packages (`@workspace/db`, `@workspace/api-zod`, `@workspace/api-client-react`, `@workspace/api-spec`) are unused by this app.
