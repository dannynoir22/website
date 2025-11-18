# Repository Guidelines

## Project Structure & Module Organization
- Current layout is minimal: root contains `package.json`, `pnpm-lock.yaml`, `README.md`, and the generated `node_modules/` (ignored). Add source folders as you build.
- Suggested Astro layout: `src/pages/` for routes (kebab-case), `src/components/` for shared UI (PascalCase), `src/layouts/` for shells, `public/` for static assets, and `src/styles/` (or `styles/`) for global theme files such as `@webtui/css`.
- Keep project config files (`astro.config.*`, `tsconfig.json`, linters) at the repo root. Avoid committing local environment files; prefer `.env.example` to document required keys.

## Build, Test, and Development Commands
- Install: `pnpm install` (uses `pnpm@10.21.0` from `packageManager`).
- Local dev server: `pnpm astro dev` (add `"dev": "astro dev"` in `package.json` for convenience).
- Build: `pnpm astro build`; preview the built site: `pnpm astro preview`.
- Static/type checks: `pnpm astro check` to catch build blockers before committing. If you add npm scripts, mirror these commands so CI can call them consistently.

## Coding Style & Naming Conventions
- Use 2-space indentation for Astro/JS/TS/JSON; keep lines readable (~100 chars). Prefer single quotes in JS/TS unless a tool enforces otherwise.
- Filenames: components/layouts in PascalCase (`Header.astro`), pages in kebab-case (`about-us.astro`), assets in lowercase with hyphens.
- Keep components small and composable; co-locate styles with components when possible, and import shared tokens from `src/styles/`.
- Run formatters/linters before pushing once configured (e.g., Prettier + ESLint with the Astro plugin).

## Testing Guidelines
- Automated tests are not configured yet (`npm test` is a placeholder). Add tests alongside features as you introduce a framework.
- Prefer Vitest plus Astro’s testing helpers if adopted; mirror folder names (`src/components/Button.test.tsx`) and focus on rendering/behavior over implementation.
- Use descriptive test names and include coverage for new routes and layouts. Run `pnpm astro check` and any added test suite locally before opening a PR.

## Commit & Pull Request Guidelines
- Commits: imperative, concise subjects (e.g., `Add landing page hero`), with focused diffs and intentional lockfile changes.
- PRs: include a short summary of user-facing changes, linked issues/tickets, screenshots for UI updates, and manual test steps (`pnpm astro dev` / `pnpm astro build` / `pnpm astro preview` results).
- Keep PRs small and scoped; prefer follow-up PRs over bundling unrelated work.
