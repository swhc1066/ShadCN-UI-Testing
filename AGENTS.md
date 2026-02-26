# AGENTS.md

## Cursor Cloud specific instructions

### Overview

Single-page Next.js 16 frontend app (no backend, no database, no auth). It's a Wise (TransferWise) dashboard UI template built with ShadCN UI + Tailwind CSS 4.

### Running the app

- `npm run dev` starts the dev server on port 3000.
- `npm run build` produces a production build.
- `npm run lint` runs ESLint. Note: there is a pre-existing lint error in `src/components/ui/sidebar.tsx` (Math.random in render) that is part of the ShadCN scaffold and should not block work.

### Gotchas

- This project uses **npm** (not pnpm/yarn). A `package-lock.json` is present.
- Next.js 16 with Turbopack is the default bundler. No additional config is needed.
- All data is hardcoded/static in `src/app/page.tsx`. There are no API calls, no `.env` files, and no environment variables required.
- The app is a single-page dashboard (only `/` route exists). Sidebar nav items don't route to separate pages.
