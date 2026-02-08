# Node.js TypeScript Backend Monorepo Template

A minimal monorepo template for TypeScript-based Node.js backends with Prettier, ESLint, and cspell.

## Structure

```
├── packages/
│   ├── api/          # Main backend application
│   └── shared/       # Shared code (utils, types)
├── .prettierrc
├── .prettierignore
├── eslint.config.js
├── cspell.json
├── tsconfig.base.json
└── package.json      # Workspace root
```

## Prerequisites

- Node.js >= 20
- npm >= 10 (for workspaces)

## Setup

```bash
npm install
```

## Scripts (root)

| Script        | Description                    |
|---------------|--------------------------------|
| `npm run build` | Build all packages             |
| `npm run dev`   | Run API in watch mode          |
| `npm run start` | Run built API                  |
| `npm run lint`  | Run ESLint                     |
| `npm run lint:fix` | ESLint with auto-fix       |
| `npm run format`   | Format with Prettier        |
| `npm run format:check` | Check Prettier           |
| `npm run spell`    | Run cspell                 |

## Tooling

- **Prettier** – Code formatting (`.prettierrc`, `.prettierignore`)
- **ESLint** – Linting with TypeScript and Prettier integration (`eslint.config.js`)
- **cspell** – Spell checking (`cspell.json`)

## Adding packages

Create a new folder under `packages/` with its own `package.json` and `tsconfig.json`. Reference other workspace packages by name with version `"*"` in dependencies (npm resolves them to the local workspace).

## License

MIT
