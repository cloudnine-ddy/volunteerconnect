# VolunteerConnect

> A work-in-progress volunteer opportunity platform connecting volunteers, community organisations, and platform administrators.

**Project status:** Active large-team software engineering project, 2026

**Public repository status:** Sanitised portfolio snapshot of the integrated development baseline

> This repository is derived from `origin/develop@3312492` in the team's private Monash GitLab project. The original history remains private to protect contributor emails, student information, internal documents, and active coursework. This snapshot does not represent individual authorship of the full codebase.

## Overview

VolunteerConnect is a MERN platform designed to bring volunteer discovery, organisation management, applications, communication, and administration into one role-aware system. The project is being developed by a large student team using a simplified SAFe/Agile workflow.

The current snapshot demonstrates a substantial integrated baseline while intentionally preserving unfinished Application, Reporting, Analytics, Notification, and Volunteer Hours work as work in progress.

## Current product scope

| Area | Current snapshot |
| --- | --- |
| Authentication | Volunteer/Organisation signup, approval states, JWT cookie authentication, protected routes, and role-aware dashboards |
| Volunteer experience | Profile and availability management, opportunity discovery/filtering, followed organisations, public organisation profiles, and messaging |
| Organisation experience | Profile management, opportunity creation/management, public volunteer profiles, and messaging |
| Admin experience | Volunteer/Organisation approval, user and opportunity management, previews, and dashboard data |
| Follow | Follow/unfollow/status APIs, followed-organisation discovery, and public profile navigation |
| Messaging | Volunteer-to-Organisation conversations, REST persistence, Socket.IO updates, attachments, unread state, response deadlines, and Organisation-controlled conversation closure |
| Applications | Models, routes, UI components, and partial controllers exist; several authenticated workflows still contain explicit `501/TODO` boundaries |
| Reporting and analytics | Models/pages/scaffolds exist but are not presented as completed workflows |

## Architecture

```mermaid
flowchart LR
    A[React 19 UI] --> B[Zustand stores]
    B -->|REST / Axios| C[Express 5 API]
    B <-->|Socket.IO| D[Node HTTP server]
    D --> C
    C --> E[Authentication and role middleware]
    E --> F[Controllers and services]
    F --> G[(MongoDB / Mongoose)]
    F --> H[Cloudinary attachments]
```

The production container uses a multi-stage Docker build: Vite compiles the React frontend, backend production dependencies are installed separately, and the final non-root Node.js runtime serves both the SPA and `/api` from one origin.

## My role and contributions

I served as a **System Architect and Full-Stack Developer**. My contributions in the original private GitLab history include:

- leading substantial Volunteer and Organisation feature development across React, Zustand, Express, and Mongoose;
- aligning frontend/backend contracts for authenticated identity, profiles, availability, applications, and shared response shapes;
- contributing to the project’s user, opportunity, application, and follow data modelling and validation;
- designing the team’s feature-to-integration Git workflow and release path from `develop` through `release/*` to `main`;
- establishing the backend testing strategy and contributing unit/integration test foundations; and
- implementing GitLab CI quality gates, the production Docker baseline, and manually controlled staging/production deployment workflows.

This was my first large software-team project. A major part of my growth was learning to recognise and resolve frontend/backend contract mismatches rather than treating the two layers as separate projects.

## Engineering and delivery

### Quality pipeline

The original project uses GitLab CI for:

- backend ESLint;
- frontend ESLint;
- backend unit tests;
- backend integration tests;
- frontend production build; and
- manually controlled Railway staging/production lifecycle jobs.

This public snapshot also includes a minimal GitHub Actions workflow that runs backend lint/tests and frontend lint/build without deployment credentials.

### Release flow

```text
short-lived feature/fix branches
            ↓
         team/*
            ↓
          develop
            ↓
         release/*
            ↓
            main
```

Daily integration remains flexible on feature/team branches, while release and production changes pass through explicit merge and manual deployment boundaries.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, React Router, Zustand, Axios, Vite, Tailwind CSS dependencies, CSS |
| Backend | Node.js 22, Express 5, JWT, Socket.IO, Multer, Cloudinary |
| Database | MongoDB, Mongoose |
| Testing | Vitest, Supertest, ESLint |
| Delivery | GitLab CI, GitHub Actions, Docker, Railway configuration |

## Getting started

### Prerequisites

- Node.js 22
- npm
- MongoDB running locally or an isolated development database
- Cloudinary development credentials only when testing uploads/attachments

### Backend

```bash
cd backend
cp .env.example .env
npm ci
npm run dev
```

Replace the placeholder secrets in `backend/.env`. Never commit that file or reuse production credentials for local development.

### Frontend

In a second terminal:

```bash
cd frontend
npm ci
npm run dev
```

The development frontend expects the API at `http://localhost:5001/api`.

## Verification

The sanitised snapshot was checked on 25 August 2026:

| Check | Result |
| --- | --- |
| Backend lint | Passed with 0 errors and 1 existing unused-code warning |
| Backend tests | 10 files, 43/43 tests passed |
| Frontend lint | Passed with 0 errors and 2 existing React Hook warnings |
| Frontend production build | Passed; 1,913 modules transformed |
| Bundle | 577.80 kB main JS chunk; existing code-splitting warning |

## Current limitations

- This is an active development snapshot, not a finished or production-ready service.
- Application still contains explicit `501/TODO` paths; Reporting, Analytics, Notifications, and Volunteer Hours remain partial, scaffolded, deferred, or awaiting product decisions.
- Current automated tests do not represent complete business-flow, browser, external MongoDB, Cloudinary, or realtime end-to-end coverage.
- Railway deployment configuration is retained as engineering evidence, but the portfolio snapshot has no permanent live demo and does not publish deployment credentials.
- A read-only audit of the locked dependencies reported no critical advisories, but did report existing production dependency debt in both backend and frontend packages. Dependency remediation remains part of the active team project rather than an unreviewed snapshot-only upgrade.
- The frontend production bundle currently exceeds the configured 500 kB warning threshold.

## Snapshot and privacy boundaries

- Source baseline: private GitLab `origin/develop@3312492` (13 August 2026).
- Public snapshot prepared: 25 August 2026.
- Original Git history, contributor emails, student identifiers, internal instructions/screenshots, and local environment files are intentionally excluded.
- Seed email addresses in this snapshot use reserved `example.com` test data.
- The private Monash GitLab repository remains the authoritative collaboration and assessment source.

## Licence and disclaimer

No open-source licence is granted for the project source in this portfolio snapshot. All rights are reserved by the project contributors.

VolunteerConnect is a student team project developed in an academic setting. It is not an official Monash University service, and this public snapshot must not be treated as a production system or as permission to reuse the source for coursework.
