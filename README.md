# octane

A TypeScript monorepo powered by [Laravel Octane](https://laravel.com/docs/10.x/octane), designed for building scalable, high-performance applications.

## Features

- **Monorepo Structure:** Manage multiple packages and services in one repository.
- **TypeScript First:** All packages and apps are written in TypeScript for type safety and modern development experience.
- **Fast Development:** Leverages Laravel Octane for blazing-fast backend performance.
- **Easy Tooling:** Yarn/NPM workspace support, shared configuration, and unified scripts.
- **Testing Ready:** Out-of-the-box support for Jest, Vitest, or your preferred testing framework.

## Getting Started

### Prerequisites

- Node.js (>= 18.x)
- Yarn (recommended) or npm
- PHP (if using Laravel Octane directly)
- Composer (for PHP package management)

### Install Dependencies

```bash
yarn install
# or
npm install
```

### Monorepo Structure

```
octane/
├── packages/
│   ├── core/
│   └── utils/
├── apps/
│   ├── api/
│   └── web/
├── node_modules/
├── package.json
├── tsconfig.json
├── yarn.lock
└── README.md
```

- `packages/`: Shared libraries and utilities.
- `apps/`: Application entry points (e.g., API, Web).
- `tsconfig.json`: Monorepo-wide TypeScript configuration.

### Scripts

- `yarn build` - Build all packages and apps.
- `yarn dev` - Start development mode for all apps.
- `yarn test` - Run tests across the monorepo.

### Development

- Each package/app has its own `package.json` and can specify dependencies.
- Use TypeScript path aliases for cross-package imports.

### Contributing

1. Fork the repo.
2. Create a new branch (`git checkout -b feature/your-feature`).
3. Commit your changes.
4. Open a pull request.

---

For more details, see [Laravel Octane documentation](https://laravel.com/docs/10.x/octane) and [TypeScript Monorepo Patterns](https://turborepo.org/docs).
