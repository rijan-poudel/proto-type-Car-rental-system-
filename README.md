# Car rental system — early prototype

An early full-stack learning project using Express, Mongoose and a browser interface.

## Local setup

Use Node.js, npm and a local MongoDB development database.

```bash
npm ci
cp .env.example .env
node src/server.js
```

The server defaults to port 3000. Open http://localhost:3000.

## Structure

- [public/](public/) — browser interface
- [src/routes/](src/routes/) — HTTP routing
- [src/controllers/](src/controllers/) — request handling
- [src/models/](src/models/) — Mongoose models

## Status

This is an early prototype, not a production rental management system. The existing npm test script is a placeholder and does not represent a passing test suite. The tracked dependency directory is historical and should be removed only after the repository owner approves; install clean dependencies using the lockfile instead.

Never use real customer records or production credentials in the prototype.
