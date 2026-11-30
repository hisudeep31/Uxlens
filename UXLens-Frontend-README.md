# UXLens – Frontend

The UXLens frontend is a responsive React and TypeScript interface for the **Intelligent Website UX & Accessibility Analyzer**. It lets users submit website audits, explore findings, compare audit history, run website-wide crawls, compare a live page with a design reference, and collaborate on fixes through project workspaces.

## Features

- **Landing page and demo:** Introduces UXLens and displays clearly labelled illustrative demo data.
- **Authentication:** Sign up, sign in and access token-based protected features.
- **Dashboard:** Submit website URLs, view websites and monitor recent audits.
- **Audit reports:** Explore the overall score, category breakdowns, issues, recommended fixes and screenshots.
- **Audit history and comparison:** Review previous scans and compare score changes and issues between scans.
- **Website-wide crawling:** Start and review multi-page website crawls and download crawl reports.
- **Design comparison studio:** Upload a reference image and compare it with a browser capture of the target page.
- **AI explanations:** Request explanations and suggested code for supported findings when the backend AI assistant is enabled.
- **Team workspaces:** Create projects, invite collaborators, assign issues, comment and track fix verification.
- **Responsive interface:** Includes layouts intended for desktop and mobile screens, with light/dark theme support based on the system preference and an in-app override.

> **Note:** The demo report is example data, not the result of scanning a live website. UXLens scores are custom heuristic assessments, not certified WCAG compliance scores.

## Technology

- React 18
- TypeScript
- Vite
- CSS (project styles in `src/styles.css`)
- FastAPI backend (separate service)

## Requirements

For frontend-only development:

- Node.js 20 or later recommended
- npm (included with Node.js)

To use the complete application, also run the UXLens backend and its database. The backend uses Python, FastAPI, Playwright/Chromium and either SQLite for local development or PostgreSQL with Docker Compose.

## Run the frontend locally

1. Open a terminal in the `frontend` directory:

   ```bash
   cd frontend
   ```

2. Install the frontend dependencies:

   ```bash
   npm install
   ```

3. Start the Vite development server:

   ```bash
   npm run dev
   ```

4. Open the address printed by Vite. The default development address is:

   ```text
   http://localhost:5173
   ```

During development, Vite proxies requests beginning with `/api` to the backend at `http://localhost:8000`. Start the backend for login, scans, reports and other API-backed features to work.

## Run the complete application with Docker Compose

The recommended full-stack setup is started from the project root (the directory containing `docker-compose.yml`):

1. Create your local environment file:

   ```bash
   cp .env.example .env
   ```

   On Windows PowerShell, use:

   ```powershell
   Copy-Item .env.example .env
   ```

2. Edit `.env` and set a strong `POSTGRES_PASSWORD` and a random `JWT_SECRET` of at least 32 characters. Keep `.env` private and do not commit it to Git.

3. Build and start the services:

   ```bash
   docker compose up --build
   ```

4. Open UXLens:

   ```text
   http://localhost:8080
   ```

Docker Compose starts the PostgreSQL database, FastAPI backend, background scanning worker and frontend. For operational details, backup/restore guidance and network-isolation notes, see [`docs/deployment.md`](docs/deployment.md).

## Useful frontend commands

Run these from the `frontend` directory:

| Command | Description |
|---|---|
| `npm install` | Install dependencies |
| `npm run dev` | Start the Vite development server |
| `npm run typecheck` | Run the TypeScript type check |
| `npm run build` | Type-check and create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |

## API configuration

The frontend sends API requests to the same origin by default. In development, Vite proxies `/api` to `http://localhost:8000` as configured in `vite.config.ts`.

To use a different API base URL, define `VITE_API_BASE` in a frontend environment file, for example:

```env
VITE_API_BASE=https://your-api.example.com
```

Use the correct URL for your environment. Do not put secret keys in frontend environment variables; frontend variables are exposed to the browser bundle.

## Project structure

```text
frontend/
├── src/
│   ├── components/       # Reusable UI components and charts
│   ├── pages/            # Landing, dashboard, audit, design, crawl and project screens
│   ├── api.ts            # API client and authenticated requests
│   ├── auth.tsx          # Authentication state
│   ├── lib.ts            # Shared helpers and presentation logic
│   ├── router.ts         # Client-side routing
│   ├── styles.css        # Application styles and design tokens
│   ├── types.ts          # TypeScript data types
│   └── main.tsx          # Frontend entry point
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── Dockerfile
└── nginx.conf
```

## Important limitations

- The frontend depends on the backend for authentication, real website scans, crawl results, reports, design comparisons, AI explanations and team features.
- The optional AI assistant is disabled unless the backend is configured with a supported provider and API key. Standard deterministic guidance remains available without an AI key.
- Automated accessibility checks cannot identify every accessibility problem and do not certify WCAG conformance. Human review is still necessary.
- Design comparison is image-based; visual similarity alone does not prove that a page is usable or accessible.

## License

No license is specified in this project archive. Add a `LICENSE` file before distributing the project as open source.
