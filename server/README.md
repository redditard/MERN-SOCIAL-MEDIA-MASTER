Server README
===============

This folder contains the Express backend for the MERN social media app.

Quick setup
-----------

1. Install dependencies

```bash
cd server
npm install
```

2. Create a `.env` file

You can copy the example to get started:

```bash
cp .env.example .env
```

Edit `.env` and set the following values:

- `MONGO_URL` — MongoDB connection string (MongoDB Atlas URI recommended)
- `JWT_SECRET` — a secret string used to sign JWT tokens
- `PORT` — optional port for the server (defaults to 6001 in code if not provided)

3. Start the server

```bash
npm run start
```

By default the server serves static assets from `/assets` (maps to `server/public/assets`).

Notes
-----
- `server/.gitignore` already ignores `.env` so your real credentials won't be committed.
- The client expects the server to be reachable at the port you set in `.env` (common value in the client is 3001). If the client uses a different port, either update the client's fetch URLs or set `PORT` to match the client's expected backend port.
