# Intercept TypeScript / JavaScript SDK

TypeScript-first SDK for [Intercept AI](https://github.com/InterceptIt) — isomorphic instrumentation for Node.js and browsers with tree-shakable ESM APIs.

> **Status:** Early stage. APIs and package layout are defined in [sdk-plan.md](sdk-plan.md). Implementation is in progress.  
> **GitHub repo:** [InterceptIt/ts-sdk](https://github.com/InterceptIt/ts-sdk)

## Planned package

```text
@intercept-ai/sdk
```

- Node.js 18+ and modern browsers (ES2020+)
- Full TypeScript types
- Promise-based async APIs
- Optional framework integrations

## Goals

| Goal | Description |
|------|-------------|
| TypeScript first | Strict types and strong DX |
| Isomorphic | Works in Node and browsers |
| Tree-shakable | Import only what you need |
| Fail silent | Never crash host applications |
| Framework agnostic | Core works everywhere; plugins optional |

## Getting started (once published)

```bash
npm install @intercept-ai/sdk
```

Example shape (subject to change — see the plan):

```ts
import { init, intercept } from "@intercept-ai/sdk";

init({ apiKey: "int_..." });

const result = await intercept(async () => {
  return await callModel(prompt);
});
```

## Development

```bash
git clone https://github.com/InterceptIt/ts-sdk.git
cd ts-sdk
```

When packaging lands:

```bash
npm install
npm run build
npm test
npm run lint
```

Design details, structure, and release plan: [sdk-plan.md](sdk-plan.md).

## Related repositories

| Repo | Role |
|------|------|
| [server](https://github.com/InterceptIt/server) | Backend API |
| [python-sdk](https://github.com/InterceptIt/python-sdk) | Python SDK |
| [go-sdk](https://github.com/InterceptIt/go-sdk) | Go SDK |
| [dashboard](https://github.com/InterceptIt/dashboard) | Web UI |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[Apache License 2.0](LICENSE)
