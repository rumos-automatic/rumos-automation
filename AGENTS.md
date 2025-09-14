# Repository Guidelines

## Project Structure & Module Organization
- Primary app lives in `WEBSite/` (Next.js 15 + TypeScript + Tailwind).
- Key folders: `app/` (App Router pages like `app/[locale]/page.tsx`, API routes in `app/api/*`), `components/` (UI in PascalCase, e.g., `HeaderIntl.tsx`), `messages/` (i18n JSON: `ja.json`, `en.json`), `public/protected-images/` (PII images), `styles/` (global CSS), `next.config.js`, `i18n.config.ts`.
- Root contains reference docs (e.g., `dns-explanation.html`, `check-email-dns.md`) and is not part of the web build.

## Build, Test, and Development Commands
- Always run from `WEBSite/`:
  - `npm install` — install dependencies.
  - `npm run dev` — start local dev server on `http://localhost:3000`.
  - `npm run build` — production build; type-checks and fails on errors.
  - `npm start` — run the built app.
  - `npm run lint` — Next.js ESLint rules.
  - `node generate-images.js` — generate masked PII images in `public/protected-images/`.

## Coding Style & Naming Conventions
- TypeScript strict; 2-space indentation; prefer small, pure React function components.
- Components: PascalCase filenames and default exports (e.g., `components/LanguageSwitcher.tsx`).
- Routing: App Router with `page.tsx` and `layout.tsx` per segment; keep route folder names kebab-case.
- i18n: Use `next-intl` (`useTranslations`, `useLocale`). Add keys to both `messages/ja.json` and `messages/en.json`; avoid hard-coded strings.
- Imports: Use the alias `@/*` for project-root paths.
- Styling: Tailwind utility-first; shared utilities live in `styles/globals.css`.

## Testing Guidelines
- No formal test framework yet. Use:
  - `npm run lint` and `npm run build` to catch issues early.
  - Manual QA: verify `/{ja|en}` routes, language switching, and `/protected-images/*` assets.
- If adding tests, prefer Playwright for e2e (`WEBSite/tests/e2e`) and Vitest/Jest for unit tests (`*.test.tsx`). Keep CI fast and isolated.

## Commit & Pull Request Guidelines
- Commits: concise, imperative mood; scope optional.
  - Examples: `Add multi-language support`, `Fix TypeScript error in i18n config`.
- PRs: include summary, motivation, linked issues, and UI screenshots if applicable. Note any i18n additions. Ensure `npm run lint && npm run build` pass.

## Security & Configuration Tips
- Never commit secrets. Use `.env.local` (gitignored) for environment values when introduced.
- Do not place personal data as text. Use `generate-images.js` to render PII as images.
- Vercel deploys from the default branch; only merge builds that pass locally.

