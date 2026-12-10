# UTME Master

LAN-based exam-preparation desktop application for Nigerian schools, covering **UTME/JAMB**, **WAEC** and **NECO** exams. Ships as a self-contained Windows installer with an embedded PostgreSQL database — end users need **no Node.js, no npm, no separate database install**.

Current version: **v1.2.0**

---

## Features

- 📝 Exam creation, question banking, and structured exam flow for JAMB, WAEC and NECO
- 📊 Student progress tracking, goals, analytics and result export (PDF/Excel)
- 🏫 LAN deployment — one admin machine serves all students on the school network
- 🔒 Tiered licensing (TRIAL / PRO / ENTERPRISE) with hardware fingerprinting
- 🗄️ Embedded PostgreSQL — the installer bundles the database; nothing external to install
- 🔄 Automated updates via `electron-updater` (GitHub release publishing)
- 🖥️ Windows desktop app (Electron + NSIS installer) with a Linux build in progress

---

## Architecture

The repo is a monorepo of three sibling packages:

```
utme-master-backend/    Express + TypeScript API (Prisma + PostgreSQL)
utme-master-frontend/   React + Vite + Tailwind UI
utme-master-electron/   Desktop shell (Electron), packaging, updater, licensing
build-app.bat           Windows build orchestrator (run from the repo root)
```

### How the pieces fit together

```
┌──────────────────────────────────────────────────────────┐
│  Electron main process (utme-master-electron/main.js)    │
│  - launches the app window (serves built frontend)       │
│  - spawns backend (dist/server.js) on a dynamic port     │
│  - manages embedded PostgreSQL lifecycle                  │
│  - firewall rules for LAN access                          │
│  - licence screen + phone-home service                    │
│  - electron-updater (checks GitHub releases)             │
└──────────────┬───────────────────────────┬───────────────┘
               │ spawns & serves           │
┌──────────────▼──────────────┐ ┌──────────▼───────────────┐
│  Express API (backend)      │ │  React frontend           │
│  Prisma → embedded PostgreSQL│ │  (served inside Electron, │
│  REST + Socket.IO           │ │   talks to API via /api)  │
└─────────────────────────────┘ └───────────────────────────┘
```

Key facts:

- **API layering:** `src/routes/<domain>.routes.ts` → `src/services/<domain>.service.ts` → Prisma. 26 route files, mirroring services. Auth/roles via `middleware/auth.middleware.ts` (`authorizeRole(...)`; include `'SUPER_ADMIN'` where needed).
- **Database:** Prisma schema with **19 models** (User, Exam, ExamQuestion, StudentExam, StudentAnswer, Question, Subject, Topic, StudentProgress, License, LicenseActivation, SystemSettings, Notification, QuestionImport, FlaggedQuestion, AuditLog, StudentGoal, UserSettings, Payment). Uses the `@prisma/adapter-pg` driver adapter — no SQLite branch.
- **Frontend API client:** `src/api/client.ts` is a single Axios instance with smart base-URL detection (localhost vs LAN). In the packaged app it uses **relative `/api` paths** so it always hits the backend the Electron shell spawned — this is what makes Student Access work on the LAN without hard-coded ports.
- **Licensing:** tiered license state is enforced server-side (`license.service.ts`); the Electron shell additionally shows a licence screen and phones home to activate.

---

## Prerequisites (for developers only)

| Tool | Version | Needed for |
|---|---|---|
| Node.js | 18+ (LTS recommended) | All build/dev work |
| npm | bundled with Node | All build/dev work |
| PostgreSQL | **not required** | Bundled in the installer; dev work needs a reachable DB (local PG or Neon) |
| GitHub token | — | Only when publishing releases to `Ayokule/UTME-MASTER-RELEASES` |

> End users installing the app need **none** of the above.

---

## Development mode

Run each part live with hot reload. Open one terminal per package.

### 1. Backend (API)

```bash
cd utme-master-backend
npm install
npm run prisma:generate
npm run dev            # nodemon + tsc watch
```

Listens on port **3000** by default (override with `PORT`). Health check: `GET /health`.

### 2. Frontend (UI)

```bash
cd utme-master-frontend
npm install
npm run dev            # Vite dev server on http://localhost:9000
```

The Vite dev server proxies `/api` to the backend.

### 3. Electron shell (without dev servers)

```bash
cd utme-master-electron
npm install
npm run prebuild       # compiles backend + prisma generate
npm start              # launches Electron with the built frontend/backend
```

### Useful backend commands

```bash
npm run prisma:migrate   # apply schema changes (dev)
npm run prisma:seed      # seed admin + student accounts
npm test                 # Jest (unit + integration)
npm run test:unit        # *.unit.ts only
npx prisma studio        # browse the database
```

---

## Building the Windows installer

### Option A — interactive script (recommended)

From the **repo root** in an **Administrator** Command Prompt:

```bat
build-app.bat
```

It runs pre-flight checks (Node, npm, locked files), offers a menu (full rebuild, quick pack, backend only, frontend only, auto-detect), and produces the installer in:

```
utme-master-electron\dist\UTME-Master-Setup-<version>.exe
```

Run in admin because NSIS writing and firewall-rule setup can fail silently otherwise.

### Option B — npm scripts directly

```bash
cd utme-master-electron
npm run prebuild              # backend tsc + prisma generate + clean dist
npm run build:installer       # electron-builder NSIS (publishes to GitHub)
```

Other useful scripts:

| Script | What it does |
|---|---|
| `npm run build` | electron-builder, win x64, publishes |
| `npm run build:fast` | asar disabled (faster, larger) |
| `npm run build:clean` | wipes dist then builds installer |
| `npm run build:linux` | Linux AppImage + deb (in progress) |
| `npx electron-builder --win nsis --x64 --publish never` | build locally, **skip GitHub publishing** |

### Publishing to GitHub

`--publish always` uploads the installer and creates a release in `Ayokule/UTME-MASTER-RELEASES`. Two requirements:

1. **The release repo must not be empty.** GitHub rejects release creation on a zero-commit repo with `422 "Repository is empty."` — add a `README.md` commit first.
2. A valid **`GITHUB_TOKEN`** must be set in the environment of the build session.

The build of the `.exe` itself is not affected by publish failures — the installer is produced in `dist\` regardless.

---

## Releasing a new version

1. Bump `"version"` in `utme-master-electron/package.json` (e.g. `1.2.0` → `1.2.1`).
2. Rebuild: `build-app.bat` (or `npm run build:installer`).
3. The installer is created and published; existing installed apps update via `electron-updater` on next launch (differential packages are enabled).
4. Distribute the `.exe` (USB / shared folder / GitHub release) — installing over an existing version replaces it automatically.

---

## LAN deployment at schools

- The admin machine runs the app; it serves the API to all student machines on the LAN.
- The **Setup Wizard** network step supports **Auto** (detects the LAN IP) or **Manual** IP entry.
- Firewall rules for the API port are created/adjusted automatically by the Electron shell; the port is dynamically bound and exposed to the UI (`getBackendPort()` is used consistently across backend spawn, health checks, and firewall rules).
- Student machines reach the app via the displayed IP — the frontend uses relative `/api` paths so no port hard-coding is involved.

---

## Database lifecycle

- The installer bundles `pgsql-minimal` (embedded PostgreSQL binaries) under `resources\` and as an asar-unpacked extra resource.
- On first launch the shell initializes the data directory and runs migrations; **no system PostgreSQL is required**.
- Dev environments use a real PostgreSQL (local or Neon) via `DATABASE_URL` in `utme-master-backend/.env`.

---

## Project layout (quick reference)

```
UTME-MASTER/
├── utme-master-backend/
│   ├── src/
│   │   ├── routes/          # 26 domain route files
│   │   ├── services/        # business logic, mirrored per domain
│   │   ├── controllers/     # request handlers
│   │   ├── validation/      # zod schemas
│   │   ├── middleware/      # auth (authorizeRole, SUPER_ADMIN aware)
│   │   └── config/          # database adapter (PrismaPg)
│   ├── prisma/              # schema.prisma, migrations, seed.ts
│   └── dist/               # compiled server (server.js)
├── utme-master-frontend/
│   ├── src/
│   │   ├── api/            # client.ts (smart baseURL), domain modules
│   │   ├── components/     # React UI (includes ServerSetupWizard)
│   │   └── config/         # serverConfig.ts
│   └── dist/               # built Vite app (served by Electron)
├── utme-master-electron/
│   ├── main.js             # main process: window, backend spawn, firewall, updater
│   ├── preload.js          # context bridge
│   ├── licence.js          # hardware fingerprint + licence screen logic
│   ├── phone-home.service.js
│   ├── setup-wizard.html   # 3-step onboarding (no DB-install prompts)
│   ├── control-panel.html
│   ├── installer.nsh       # NSIS customization (no "PostgreSQL required" prompts)
│   ├── pgsql-minimal/      # embedded PostgreSQL binaries
│   └── dist/              # build output (installer .exe + win-unpacked)
└── build-app.bat            # build orchestrator (repo root)
```

---

## Testing

| Package | Command | Framework |
|---|---|---|
| backend | `npm test`, `npm run test:unit`, `npm run test:integration` | Jest (unit = `*.unit.ts`, integration = `*.integration.ts`) |
| frontend | `npm test` / `npm run test:ui` | Vitest |
| frontend e2e | `npm run test:e2e` / `test:e2e:headless` | Playwright |

Known quirk: the frontend dev server can OOM on low-memory machines — verify backend behaviour via API/curl before assuming a UI bug.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Build fails with file-lock errors | Close any running "UTME Master" process, re-run |
| `422 Repository is empty` on publish | Add at least one commit (e.g. a README) to `Ayokule/UTME-MASTER-RELEASES` |
| GitHub download failures during build | electron-builder caches tooling; if a download is blocked, seed `node_modules`/builder cache from a mirror and retry |
| Startup crash: missing `licence` module | Ensure `licence.js` is in the Electron package (`files[]` in package.json includes it) |
| Startup crash: `autoUpdater` undefined | The main process guards the import; don't call it before the guard initializes it |
| "Student Access" cannot connect | Frontend must use relative `/api` (same origin). Any hard-coded port (e.g. 3002) breaks LAN clients |
| Antivirus blocking NSIS | Allow-list the build folder or disable real-time protection while packaging |
| Dev DB errors | Point `utme-master-backend/.env` `DATABASE_URL` at a live PostgreSQL/Neon; the embedded DB is only in the packaged app |

---

## Known conventions & landmines

- Route/service naming is mirrored per domain (`X.routes.ts` ↔ `X.service.ts`) — follow it when adding endpoints.
- `authorizeRole(...)` calls must include `'SUPER_ADMIN'` where the role should apply (this caused a real 403 bug in `exam.routes.ts`).
- `import.service.ts` returns summary fields typed as `string[]` but actually `number` — known cosmetic mismatch; don't "fix" the types without checking callers.
- Seed credentials live in `prisma/seed.ts` / `seed-simple.ts` (admin + student).
- Older docs mentioning "9 models" are stale — the schema has 19.

## Security notes

- Never commit or log `DATABASE_URL`, passwords, tokens or API keys.
- The GitHub token used for release publishing must live in the build environment, not in the repo.
