# Memory Capsule

A small Express-powered web app for creating a personal capsule with a recipient, occasion, message, and optional photographs.

**Privacy and storage:** capsule data is saved in the browser's `localStorage`. It is not uploaded to an application server or synced between devices. Clearing browser site data can permanently remove saved capsules, so this app is not a backup service.

## Requirements

- Node.js 22 or 24
- npm (included with Node.js)

## Run locally

```bash
npm ci
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## Photo limits

- Up to 6 images per capsule.
- Each image must be smaller than 1.5 MB.
- Combined image size must not exceed 3 MB to reduce the risk of exceeding browser storage limits.

## Checks

```bash
npm test
```

The current test script checks JavaScript syntax for the server and browser scripts. It does not yet provide automated browser or end-to-end coverage.
