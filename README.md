# LIFLO — GitHub Pages Edition

A static, browser-based prototype of the LIFLO Adaptive Life Planner.

## Deploy to GitHub Pages

1. Create a new GitHub repository (for example, `liflo`).
2. Extract this ZIP and upload **the contents** of this folder to the repository root.
3. Commit to the `main` branch.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then Save.
7. Wait for GitHub Pages to publish. Your site URL will look like:
   `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`

`index.html` is the entry point. No build step, npm, backend, or environment variables are required.

## Features in this edition

- Responsive dashboard and navigation
- Life Areas, Goals, Projects, Tasks (create, edit, complete, delete)
- Task priority, due dates, duration, area/goal/project links and prerequisite task selection
- Fixed calendar events with overlap checks
- Rule-based daily schedule draft generation
- Draft review, block editing/removal, conflict validation and explicit confirmation
- Protected fixed events and locked confirmed schedule blocks
- Focus timer and break activity logging
- Habit check-ins
- Daily review and basic progress insights
- Browser localStorage persistence
- JSON export/import and reset

## Important product and technical boundaries

This is a **static frontend prototype**, not a production multi-user application.

- Data is stored in the current browser's `localStorage`. It does not sync between devices or browsers.
- There is no authentication, server database, cloud backup, shared workspace, server-side reminder delivery, or external calendar integration.
- GitHub Pages serves static files; it does not run backend APIs.
- Scheduling is deterministic heuristic logic, not an AI model. Review suggestions before confirming.
- Keep regular JSON backups. Clearing site data can erase local data.

## Product principles

- System recommends. User decides.
- Drafts are not committed until explicitly confirmed.
- Fixed events and locked schedule blocks are protected.
- LIFLO proposes schedule changes; it should not silently rearrange confirmed plans.

## Local preview

Open `index.html` directly in a modern browser, or serve this folder with any static file server.
