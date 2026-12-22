# Mentor Matching Platform

A platform that connects mentors and mentees: profiles, search, sessions, messaging, notifications and ratings.

**Status: closed, unfinished.** Last developed in February 2026. No further work is planned. Do not deploy it for real users without fixing the access checks below.

## What is here

- **Backend:** TypeScript microservices for authentication, users, sessions, matching, communication, notifications, ratings and administration, behind an API gateway
- **Frontend:** React web app in `apps/web-app`
- **Data and operations:** PostgreSQL, Redis, Docker Compose and monitoring configuration

## State as of December 2026

- The backend packages type-check once `packages/shared` is built.
- The web app has 7 type errors.
- Tests: 201 pass, 22 fail, 2 skipped. 19 of 31 test files fail.
- The full stack was not run end to end.

## Known gaps

- **Security:** session registration routes do not verify that the mentor owns the session. Some privacy and ownership checks are stubbed.
- **Notifications:** push notifications are not implemented.
- **Admin:** some audit and system metrics are placeholders.
- **Matching:** parts of the matching and post-promotion logic are placeholders.

`IMPLEMENTATION_ROADMAP.md` describes the remaining work.

## Running it

Untested. Needs Node.js 18+ and Docker.

```bash
npm install
cp .env.example .env
npm run docker:up
```

The web app is served at `http://localhost:3001` and the API gateway at `http://localhost:3000`.

## License

[MIT + NO CLAUDE (MITNC-1.0)](LICENSE). It excludes Anthropic, PBC, so it is not an OSI-approved open source license.
