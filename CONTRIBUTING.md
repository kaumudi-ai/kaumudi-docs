# Contributing to Kaumudi AI

Thank you for your interest in contributing to Kaumudi AI — Kerala's first AI copilot for Malayalam language, culture, and heritage. Contributions of all kinds are welcome: code, documentation, datasets, translations, bug reports, and ideas.

By participating, you agree to abide by our [Code of Conduct](./CODE_OF_CONDUCT.md).

## Getting Started

1. **Fork** the repository and clone your fork.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Copy environment variables:
   ```bash
   cp .env.example .env.local
   ```
4. Start the dev server:
   ```bash
   npm run dev
   ```

## Development Workflow

1. Create a feature branch from `main`:
   ```bash
   git checkout -b feat/short-description
   ```
2. Make your changes following the coding standards below.
3. Run lint and build before committing:
   ```bash
   npm run lint
   npm run build
   ```
4. Commit using [Conventional Commits](https://www.conventionalcommits.org/) (e.g. `feat:`, `fix:`, `docs:`, `chore:`).
5. Push your branch and open a Pull Request against `main`.

## Coding Standards

- **TypeScript** for all source files.
- **Next.js 16 (App Router)** conventions — this project uses a newer Next.js with breaking changes, so consult the bundled docs in `node_modules/next/dist/docs/` when unsure.
- **Tailwind CSS v4** for styling; prefer shadcn/ui components in `components/ui`.
- **lucide-react** for icons.
- Keep components accessible (semantic HTML, ARIA where needed, keyboard support).
- Match existing formatting and naming conventions.

## Pull Request Guidelines

- Keep PRs focused and reasonably small.
- Describe **what** changed and **why**.
- Reference related issues (e.g. `Closes #123`).
- Ensure `npm run lint` and `npm run build` pass.
- Update documentation when behavior changes.

## Reporting Bugs

[Open an issue](https://github.com/kaumudi-ai/kaumudi-frontend/issues/new) with clear reproduction steps, expected vs. actual behavior, and your environment (OS, Node version, browser).

## Cultural & Language Contributions

Given the project's focus, contributions that improve Malayalam language quality, cultural accuracy, and dataset curation are highly valued. Please cite sources for cultural and historical content where possible.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](./LICENSE).
