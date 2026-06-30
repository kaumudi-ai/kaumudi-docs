# Kaumudi AI

> Kerala's first AI copilot for Malayalam language, culture, and heritage.

Kaumudi AI is built on an open Malayalam language model and curated Kerala datasets to make Kerala's knowledge — its language, literature, history, art, cuisine, and traditions — accessible to users around the world. This repository hosts the web frontend.

- **Primary site:** [kaumudi.online](https://kaumudi.online)
- **Secondary site:** [kaumudi.site](https://kaumudi.site)
- **Repository:** [github.com/kaumudi-ai/kaumudi-frontend](https://github.com/kaumudi-ai/kaumudi-frontend)

## Features

- **Malayalam-first** conversational assistant powered by an open Malayalam model
- **Culture & heritage aware** responses grounded in curated Kerala datasets
- **Bilingual** interactions across Malayalam and English
- **Modern web stack** with fast, accessible UI components

## Tech Stack

- [Next.js 16](https://nextjs.org) (App Router)
- [React 19](https://react.dev)
- [Tailwind CSS v4](https://tailwindcss.com)
- [shadcn/ui](https://ui.shadcn.com) components
- [lucide-react](https://lucide.dev) icons
- TypeScript

## Getting Started

### Prerequisites

- Node.js 20+ and npm

### Installation

```bash
# clone the repository
git clone https://github.com/kaumudi-ai/kaumudi-frontend.git
cd kaumudi-frontend

# install dependencies
npm install

# copy environment variables and fill in values
cp .env.example .env.local

# run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

### Available Scripts

| Script          | Description                          |
| --------------- | ------------------------------------ |
| `npm run dev`   | Start the development server         |
| `npm run build` | Build the application for production |
| `npm run start` | Start the production server          |
| `npm run lint`  | Run ESLint                           |

## Project Structure

```
kaumudi-frontend/
├── app/              # Next.js App Router pages, layouts, and styles
├── components/       # UI components (including shadcn/ui in components/ui)
├── lib/              # Utilities and shared helpers
├── public/           # Static assets
└── components.json   # shadcn/ui configuration
```

## Environment Variables

See [`.env.example`](./.env.example) for the full list of supported variables. Copy it to `.env.local` and provide your own values. Never commit real secrets.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](./CONTRIBUTING.md) and our [Code of Conduct](./CODE_OF_CONDUCT.md) before getting started. See the [ROADMAP](./ROADMAP.md) for where the project is headed.

## Security

To report a vulnerability, please follow the process described in [SECURITY.md](./SECURITY.md).

## License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.

---

Made with ❤️ in Kerala.
