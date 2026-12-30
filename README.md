# WeShare

A historical full-stack social networking learning project built with React, Redux, Express and Firebase. It includes a browser client and backend Cloud Functions.

## Layout

- `socialape-client/` — React frontend
- `socialape-functions/functions/` — Express and Firebase Functions backend

## Status

This is an older learning project, not a supported production service. The dependency manifests date from the React 16 and Firebase Functions 3 generations. The existing configuration and historical deployment have not been validated.

## Before running

- Review and update dependencies and follow current Firebase SDK migration guidance.
- Review client-side and server-side configuration, API key restrictions and database access rules.
- Use a disposable project or local emulators with synthetic data only; do not use existing production configuration.
- Do not deploy or create cloud resources until you understand their billing settings.

## Modernization roadmap

Document and test the API; update authentication and authorization; introduce a reproducible local development environment; add linting, tests and security checks before publishing. Deployment is intentionally not part of this change.
