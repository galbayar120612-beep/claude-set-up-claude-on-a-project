# CLAUDE.md

A small Express 4 REST API for listing, fetching and creating users, with in-memory data.

## Commands

```bash
npm install     # first time only; test and lint fail without it
npm run dev     # http://localhost:3000, restarts on file changes
npm test        # node --test
npm run lint    # eslint .

node --test tests/users.test.js    # one test file
node --test --test-name-pattern="404" tests/users.test.js    # one test by name
```

CI runs lint, then tests. Run both before calling a change done.

## Conventions

- Use CommonJS (`require` / `module.exports`), not ES modules.
- Use `node:test`, `node:assert` and `supertest` for tests, not Jest.
- Put data access in a `db/store.js` function, not in a route file.
- Return errors as `{ error: "message" }` with a status code (400 missing input, 404 not found), not as plain text.
- Set `PORT` in the shell (`PORT=4000 npm run dev`), not in `.env`: nothing loads `.env`.

## Architecture

- `server.js` is the entry point. It mounts one router per resource from `routes/`, and listens only when run directly, so tests import `app` without opening a port.
- `db/store.js` holds all data in memory. It resets on restart, and tests in the same file share its state.
