# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Small Express API (users and health endpoints) used as the starter project for a Claude Code course.

## Commands

- `npm install`: install dependencies
- `npm run dev`: start the API with file watching on http://localhost:3000 (override with `PORT`)
- `npm test`: run all tests (Node's built-in runner)
- `node --test tests/users.test.js`: run one test file
- `node --test --test-name-pattern="returns 404" tests/users.test.js`: run tests matching a name
- `npm run lint`: run ESLint

CI runs lint and tests on Node 22.

## Conventions

- Use CommonJS (`require` / `module.exports`), not ES modules; ESLint parses files as scripts.
- Write tests with `node:test`, `node:assert` and `supertest`, not Jest or Mocha.
- Read and write data only through functions exported by `db/store.js`; don't keep state in route files.
- Return errors as `{ "error": "<message>" }` with a matching status code.

## Architecture

- `server.js` builds the app, mounts the routers, and exports `app`. It calls `listen` only when run directly, so tests import `app` without opening a port. Keep that guard.
- `routes/` has one router per resource. To add one, create the file and mount it in `server.js`.
- `db/store.js` is an in-memory store. Data resets on restart, and tests in the same process share its state.
- `.env.example` is only a sample: nothing loads `.env` automatically, so set variables in the shell.

## Course constraints

- Course setup work adds `CLAUDE.md`, `.claude/settings.json` and `NOTES.md`; it does not change app code.
- The submission PR targets the main repository, not the fork.
- Leading spaces in `.gitignore` mean `.env` is not ignored; never stage it.
