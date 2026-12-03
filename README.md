# Form / Lab

A calm, animated sign-in and registration experience backed by an Express API. The browser communicates with the server through same-origin API routes; passwords are hashed on the server and login state is kept in an HTTP-only session cookie. Local development uses SQLite; production uses PostgreSQL when `DATABASE_URL` is configured.

Maintained by [teobodev](https://github.com/teobodev).

## Features

- Sign in, create an account, and sign out.
- Password hashing with `bcryptjs`; plaintext passwords are not stored.
- Local SQLite storage for development, with PostgreSQL account and session storage for cloud deployment.
- Session restoration when the page is reopened or refreshed.
- Responsive Vue interface with keyboard focus styles, loading/error feedback, and motion that respects reduced-motion settings.
- Vite development server with an `/api` proxy to Express.

## Requirements

- Node.js 22.18+ or 24.12+ (the project uses `node:sqlite`).
- npm.

## Run locally

```sh
npm ci
```

Copy `.env.example` to `.env`, then replace `SESSION_SECRET` with a random value of at least 32 characters. For example:

```sh
node -e "console.log(require('node:crypto').randomBytes(48).toString('hex'))"
```

Start the frontend and API together:

```sh
npm run dev
```

Open the local URL printed by Vite. The server creates `data/accounts.sqlite` and `data/sessions.sqlite` when first used. Those files are local user data and are ignored by Git.

## Configuration

| Variable | Purpose |
| --- | --- |
| `SESSION_SECRET` | Secret used to sign session cookies. Required in production; use a unique random value of 32+ characters. |
| `DATABASE_URL` | PostgreSQL connection URL. Optional locally; required in production. Keep it secret. |
| `PORT` | HTTP port. Defaults to `3000`; hosting providers usually set this automatically. |
| `NODE_ENV` | Set to `production` in production. Enables secure session cookies and production static-file caching. |
| `DATA_DIR` | Local SQLite directory used only when `DATABASE_URL` is empty. |
| `TRUST_PROXY` | Set to `true` only when HTTPS ends at the hosting provider's trusted reverse proxy. |

Never commit `.env`, credentials, or SQLite database files. `.env.example` contains placeholders only.

## Build and run in production

```sh
npm ci
npm run build
npm start
```

The Express server serves the compiled `dist/` frontend and the `/api` endpoints from one origin. This application needs a Node.js host; GitHub Pages or another static-only host cannot run the Express authentication API.

For deployment, configure `NODE_ENV=production`, a private `SESSION_SECRET`, `DATABASE_URL` for PostgreSQL, and `TRUST_PROXY=true` when HTTPS terminates at the hosting provider. The server creates the account and session tables if they do not exist. Existing local SQLite accounts are not copied to PostgreSQL automatically.

### Free Render + Neon deployment

The included [`render.yaml`](render.yaml) describes a free Node web service. Neon stores accounts and sessions in PostgreSQL, so they persist independently of Render's temporary filesystem.

1. Create a Neon project and copy its PostgreSQL connection URL. Keep the URL private; it contains database credentials.
2. In Render, create a Blueprint from this public GitHub repository and use the included `render.yaml`.
3. When prompted for `DATABASE_URL`, paste the Neon connection URL. Render generates `SESSION_SECRET` from the blueprint.
4. Deploy and open the `onrender.com` URL shown by Render.

Free services can sleep when idle and take time to wake. Free-plan quotas and limits can change; check [Render's free-service limits](https://render.com/docs/free) and [Neon's plans](https://neon.tech/pricing). The PostgreSQL database remains separate from Render's ephemeral application filesystem. The app is configured for one web-service instance and a small PostgreSQL connection pool.

## Validation

Run `npm test` for the isolated API smoke test and `npm run build` for the production frontend build. The smoke test covers registration validation, bcrypt storage, duplicate email rejection, login, refresh/session lookup, logout, and session/account persistence across an app restart. It uses disposable data in the operating system's temporary directory and does not touch the local `data/` database.

## Project structure

```text
.
├── src/
│   ├── App.vue       # Sign-in, registration, and signed-in interface
│   ├── base.css      # Layout and visual styles
│   ├── main.js       # Vue app entry point
│   ├── motion.css    # Animation checkpoints 01–06
│   └── storage.js    # Same-origin API client and safe preference helpers (07–09)
├── scripts/
│   ├── manage-users.js  # Local account administration utility
│   └── smoke-test.js    # Isolated auth API integration test
├── data/             # Local SQLite data; ignored by Git
├── server.js         # Express API, password hashing, sessions, and static hosting
├── vite.config.js    # Vue plugin and development API proxy
├── index.html
├── package.json
├── render.yaml         # Render free Node service blueprint
└── .env.example
```

## Account administration

To manage local accounts, stop the server and run:

```sh
npm run users
```

This utility operates on the local SQLite database selected by `DATA_DIR` (or `./data` by default). It does not manage the hosted PostgreSQL database. Use it only on a trusted machine. Never share database files or password hashes.

## License

This project is released under the MIT License. See [LICENSE](LICENSE).

© 2026 [teobodev](https://github.com/teobodev)
