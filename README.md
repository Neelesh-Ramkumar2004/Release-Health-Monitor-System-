# Release Health Monitor with Sentry Integration

A full-stack note-taking CRUD application built for the Partnr Release Health Monitor assignment. It includes a React frontend, Express backend, Sentry instrumentation, SemVer release configuration, source-map upload scripts, simulated errors, and a verification artifact directory.

> **Important:** Sentry dashboard screenshots cannot honestly be pre-generated without access to your Sentry account. The `verification/` directory contains clearly labeled placeholders for the required artifacts. Replace them with real screenshots after configuring Sentry.

## Project Structure

```text
release-health-monitor/
├── frontend/          # React + Vite
├── backend/           # Node.js + Express
├── verification/      # Required Sentry evidence screenshots
├── .gitignore
└── README.md
```

## Prerequisites

- Node.js 20+
- npm
- A Sentry account/project for frontend and backend
- Git

## Setup and Running Instructions

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

Backend runs at `http://localhost:5000`.

### 2. Frontend

In another terminal:

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

Frontend runs at `http://localhost:5173`.

### 3. Sentry configuration

Create separate Sentry projects for frontend and backend.

Set the following environment variables.

Frontend `.env`:

```env
VITE_API_URL=http://localhost:5000
VITE_SENTRY_DSN=YOUR_FRONTEND_SENTRY_DSN
VITE_SENTRY_RELEASE=release-health-monitor@1.0.0
```

Backend `.env`:

```env
PORT=5000
FRONTEND_URL=http://localhost:5173
SENTRY_DSN=YOUR_BACKEND_SENTRY_DSN
SENTRY_RELEASE=release-health-monitor@1.0.0
```

For source-map upload, configure:

```env
SENTRY_AUTH_TOKEN=YOUR_SENTRY_AUTH_TOKEN
SENTRY_ORG=YOUR_SENTRY_ORG
SENTRY_PROJECT=YOUR_SENTRY_PROJECT
```

Do not commit `.env` files or Sentry auth tokens.

## Release Workflow

The assignment requires releases:

- `v1.0.0`: unhandled frontend exception + unhandled backend async rejection
- `v1.1.0`: handled frontend error reported with `Sentry.captureException`
- `v1.1.1`: bug-fixed release with improved release health

For each release:

```bash
cd frontend
npm run build:sentry
```

The script builds the production bundle and uploads source maps through Sentry.

Use Git tags:

```bash
git tag v1.0.0
git tag v1.1.0
git tag v1.1.1
```

## Triggering Simulated Errors

### Release v1.0.0 — Unhandled frontend exception

Open the application and click **Trigger Unhandled Frontend Error**.

It throws:

```text
Intentional Unhandled Exception!
```

Sentry should associate the event with the configured `1.0.0` release.

### Release v1.0.0 — Unhandled backend async rejection

Click **Trigger Backend Async Rejection**.

The frontend calls:

```text
POST /api/errors/async-rejection
```

The backend intentionally creates an unhandled rejected promise.

### Release v1.1.0 — Handled exception

Click **Trigger Handled Frontend Error**.

The error is caught and sent manually using:

```js
Sentry.captureException(error)
```

### Release v1.1.1 — Fixed release

Remove/fix the intentional frontend crash, release as `1.1.1`, rebuild, and generate normal user sessions. Sentry Release Health should show the improved crash-free rate.

## CRUD API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/items` | Fetch all notes |
| GET | `/api/items/:id` | Fetch one note |
| POST | `/api/items` | Create note |
| PUT | `/api/items/:id` | Update note |
| DELETE | `/api/items/:id` | Delete note |

Data is stored in memory for simplicity, as allowed by the assignment.

## Required Verification Screenshots

Place real screenshots in `verification/` using exactly these names:

- `release-v1.0.0-errors.png`
- `release-v1.1.0-error.png`
- `sourcemap-proof.png`
- `release-health-enabled.png`
- `release-health-comparison.png`
- `alert-rule-config.png`
- `alert-triggered.png`

The assignment requires these artifacts as evidence of the Sentry configuration.

## Alert

Configure a Sentry alert such as:

> More than 5 errors in 1 hour for a release.

Then trigger the simulated error repeatedly and capture evidence in `verification/alert-triggered.png`.

## Verification Checklist

- [ ] CRUD API works
- [ ] Frontend can create, edit and delete notes
- [ ] Frontend Sentry initialized
- [ ] Backend Sentry initialized
- [ ] Release environment variable configured
- [ ] Source maps uploaded
- [ ] v1.0.0 errors visible in Sentry
- [ ] v1.1.0 handled error visible
- [ ] v1.1.1 bug fix released
- [ ] Release Health populated
- [ ] Alert configured
- [ ] Alert triggered
- [ ] All seven screenshots placed in `verification/`
