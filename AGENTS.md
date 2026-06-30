<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# Kaumudi AI — Agent Guide

Kaumudi AI is Kerala's first AI copilot for Malayalam language, culture, and heritage. It is built on an open Malayalam language model and curated Kerala datasets to make Kerala's knowledge accessible worldwide. This repository contains the web frontend.

## Tech Stack

- **Next.js 16** (App Router) — consult the bundled docs in `node_modules/next/dist/docs/` before writing code, as APIs may differ from older versions.
- **React 19**
- **Tailwind CSS v4** — configured via `app/globals.css` (CSS-first, no `tailwind.config`).
- **shadcn/ui** — components live in `components/ui`; config in `components.json`.
- **lucide-react** — icon library.
- **TypeScript** throughout.

## Project Structure

- `app/` — App Router pages, layouts, and global styles.
- `components/` — UI components; `components/ui/` holds shadcn/ui primitives.
- `lib/` — shared utilities (e.g. `lib/utils.ts` `cn` helper).
- `public/` — static assets.

## Conventions

- Use the `@/*` import alias (maps to the project root).
- Add shadcn components with `npx shadcn@latest add <component>`.
- Use `cn()` from `@/lib/utils` for conditional class names.
- Keep UI accessible: semantic HTML, ARIA where needed, keyboard support.
- Prefer Malayalam-first UX; support bilingual Malayalam/English where relevant.

## Commands

- `npm run dev` — start the dev server (do not run long-lived servers in automation).
- `npm run build` — production build; run this to verify changes.
- `npm run lint` — ESLint.

## Environment

- Copy `.env.example` to `.env.local`. Never commit real secrets.
- Public values use the `NEXT_PUBLIC_` prefix; server-only secrets (e.g. `KAUMUDI_API_KEY`) must not be exposed to the client.

## Docs

See `README.md`, `CONTRIBUTING.md`, `ROADMAP.md`, `SECURITY.md`, and `CODE_OF_CONDUCT.md` for more context.
