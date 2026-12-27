# Contributing to Intercept TypeScript / JavaScript SDK

Thanks for contributing to the Intercept JS/TS SDK (`@intercept-ai/sdk`). This repository is early-stage; see [sdk-plan.md](sdk-plan.md) for the intended API, package layout, and release plan.

## Ways to contribute

- Report bugs or discuss design via [GitHub Issues](https://github.com/InterceptIt/javascript-sdk/issues)
- Help implement core instrumentation and framework integrations
- Improve the plan, examples, and docs
- Add tests, lint, and CI as the package takes shape

## Development setup

### Prerequisites

- Node.js 18+ (Node 20+ recommended)
- npm or pnpm

### Clone

```bash
git clone https://github.com/InterceptIt/javascript-sdk.git
cd javascript-sdk
```

When `package.json` and sources exist:

```bash
npm install
npm run build
npm test
npm run lint
```

Until packages land, treat [sdk-plan.md](sdk-plan.md) as the source of truth for structure and APIs.

## Making changes

1. Branch from `main`:
   ```bash
   git checkout -b feat/short-description
   ```
2. Prefer TypeScript-first, tree-shakable ESM APIs that work in Node and browsers.
3. Never crash host applications from SDK internals (fail soft).
4. Add tests for public behavior.
5. Open a PR against `main`.

### Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`

Example: `feat: add isomorphic transport with retry/backoff`.

## Quality checks

Once tooling exists, run the project’s standard scripts (build, test, lint, typecheck) before opening a PR.

## Pull requests

- Keep PRs small; land core client + transport before broad framework plugins.
- Reference `sdk-plan.md` when changing public API shape.
- Link issues (`Fixes #123`).
- Do not commit secrets, API keys, or lockfile churn unrelated to your change.

## Design principles (summary)

1. Full TypeScript with strict mode
2. Minimal external dependencies
3. Fail silently in production paths
4. Tree-shakable ESM
5. Framework-agnostic core with optional integrations

## Reporting security issues

Do not open a public issue for security vulnerabilities. Contact maintainers privately.

## License

By contributing, you agree that your contributions are licensed under the [Apache License 2.0](LICENSE).
