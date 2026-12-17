# Memory Capsule

Memory Capsule is a small Express web app for writing a private note to someone. You choose a recipient and an occasion, write a message, and optionally attach photographs. The capsule stays in this browser. The server only delivers the pages and a health check. It does not store or upload capsule contents.

Saved capsules live in `localStorage` under the key `memoryCapsule`. They are not synced between browsers or devices. Clearing this site's data in the browser removes them.

## What you can do

- Start from the home page and open the create form.
- Save a recipient, an occasion (Birthday, Mother's Day, Father's Day, Anniversary, or Just Because), and a note.
- Attach up to 6 images. Each image must be smaller than 1.5 MB.
- Open the saved capsule, start another one, or clear the one stored in this browser.

## Requirements

- Node.js 20 or 22 (the versions checked in CI)
- npm, which ships with Node.js

## Setup

```bash
npm install
```

This installs Express from `package-lock.json`. Dependencies are not committed.

## Run

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000). Set `PORT` if you need a different port.

`GET /health` returns `{ "status": "ok" }` for a process check.

## Checks

```bash
npm test
```

`npm test` runs `node --check` on `server.js` and the browser scripts in `public/` (`script.js`, `create.js`, and `capsule.js`). It checks syntax only. There is no browser or end-to-end test suite yet.
