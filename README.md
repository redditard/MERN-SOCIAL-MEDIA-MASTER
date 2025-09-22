# FullStack Social Media App

Build a COMPLETE Fullstack Responsive MERN App with Auth, Likes, Dark Mode | React, MongoDB, MUI

Video: https://www.youtube.com/watch?v=K8YELRmUb5o

For all related questions and discussions about this project, check out the discord: https://discord.gg/2FfPeEk2mX

Quick setup (connect to MongoDB Atlas)
-------------------------------------

1. Backend env

 - Copy the server env example and fill it with your credentials:

```bash
cd server
cp .env.example .env
# Edit .env and set MONGO_URL, JWT_SECRET, and PORT
```

 - `MONGO_URL` should be your MongoDB Atlas connection string. Example format:

```
mongodb+srv://<username>:<password>@cluster0.abcd.mongodb.net/myDatabase?retryWrites=true&w=majority
```

2. Start the server

```bash
cd server
npm install
# ensure .env is configured
npm run start
```

3. Start the client

```bash
cd client
npm install
npm start
```

Notes:

- The server already ignores `.env` (see `server/.gitignore`). Do not commit secrets.
- The client code in this repo uses `http://localhost:3001` for API calls; either set `PORT=3001` in your `server/.env` or update the client fetch URLs.
- If you want me to wire the client to read a common env (for example `REACT_APP_API_URL`) I can add that and update fetch calls.

