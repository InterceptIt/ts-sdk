# Intercept JavaScript/TypeScript SDK Plan
## Phase 1: Core Instrumentation & Framework Integrations

**Timeline:** Weeks 15-16 (aligned with server Phase 1)  
**Team:** 1-2 SDK Engineers  
**Package Name:** `@intercept-ai/sdk`  
**Runtime:** Node.js 18+, Browsers (ES2020+)  
**Version:** 1.0

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [Core API Design](#3-core-api-design)
4. [Framework Integrations](#5-framework-integrations)
5. [Transport & Configuration](#6-transport--configuration)
6. [Package Structure](#7-package-structure)
7. [Release Plan](#8-release-plan)

---

## 1. Overview

### 1.1 Core Objectives

| Objective | Description |
|-----------|-------------|
| **TypeScript First** | Full type safety with excellent DX |
| **Isomorphic** | Works in Node.js and browsers |
| **Tree-Shakable** | ESM with minimal bundle size |
| **Async Native** | Promise-based with async/await |
| **Framework Agnostic** | Works with any framework |

### 1.2 Design Principles

1. **Type Safety** — Full TypeScript with strict mode
2. **Zero Dependencies** — Minimal external packages
3. **Fail Silent** — Never crash user applications
4. **Tree-Shakable** — Import only what you need
5. **Auto-Instrumentation** — Framework integrations just work

---

## 2. Architecture

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              User Application                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌─────────────────┐   ┌─────────────────┐   ┌─────────────────────────┐   │
│   │   observe()     │   │   Middleware    │   │   AI SDK Wrappers       │   │
│   │   wrapper       │   │   (Express,etc) │   │   (OpenAI, Vercel AI)   │   │
│   └────────┬────────┘   └────────┬────────┘   └────────────┬────────────┘   │
│            └─────────────────────┴──────────────────────────┘                │
│                                  │                                           │
│                          AsyncLocalStorage                                   │
│                                  │                                           │
│                                  ▼                                           │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                         Intercept Client                             │   │
│   │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌───────────┐  │   │
│   │   │   Tracer    │  │   Context   │  │   Sampler   │  │  Config   │  │   │
│   │   └─────────────┘  └─────────────┘  └─────────────┘  └───────────┘  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                  │                                           │
│                                  ▼                                           │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                        Transport Layer                               │   │
│   │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌───────────┐  │   │
│   │   │   Batcher   │  │   Retry     │  │   Storage   │  │   Fetch   │  │   │
│   │   │   (Queue)   │  │   Handler   │  │   (offline) │  │   Client  │  │   │
│   │   └─────────────┘  └─────────────┘  └─────────────┘  └───────────┘  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                  │                                           │
└──────────────────────────────────┼───────────────────────────────────────────┘
                                   │
                                   ▼
                        ┌─────────────────────┐
                        │  Intercept Server   │
                        └─────────────────────┘
```

### 2.2 Context Propagation

```typescript
// Node.js: AsyncLocalStorage
import { AsyncLocalStorage } from 'async_hooks';
const storage = new AsyncLocalStorage<TraceContext>();

// Browser: Global state with zone tracking
const browserContext = new Map<string, TraceContext>();
```

---

## 3. Core API Design

### 3.1 Client Initialization

```typescript
import { Intercept } from '@intercept-ai/sdk';

// Minimal setup
const intercept = new Intercept({
  apiKey: 'int_...',
});

// Full configuration
const intercept = new Intercept({
  apiKey: 'int_...',
  projectId: 'proj_...',
  environment: 'production',
  release: 'v1.2.3',
  baseUrl: 'https://api.intercept.dev',
  sampleRate: 1.0,
  batchSize: 100,
  flushInterval: 5000,
  maxQueueSize: 10000,
  debug: false,
});

// Shutdown
await intercept.shutdown();
```

### 3.2 Trace API

```typescript
// Create trace
const trace = intercept.trace('customer-support-query', {
  userId: 'user-123',
  sessionId: 'sess-abc',
  metadata: { priority: 'high' },
  tags: ['production', 'premium-user'],
});

// Use with callback (auto-ends trace)
await intercept.trace('my-trace', async (trace) => {
  // All spans here belong to this trace
  await doSomething();
});

// Get current trace
const currentTrace = intercept.getCurrentTrace();
```

### 3.3 Span API

```typescript
// Create span within trace
await intercept.span('process-request', async (span) => {
  span.setInput({ query: '...' });
  const result = await process(query);
  span.setOutput({ response: result });
  return result;
});

// With type
await intercept.span('llm-call', { type: 'llm' }, async (span) => {
  span.setModel('gpt-4');
  span.setTokens({ prompt: 100, completion: 50 });
  span.setCost(0.0045);
  return await llm.complete();
});

// Nested spans (automatic parent linking)
await intercept.span('parent', async () => {
  await intercept.span('child', async () => {
    // child.parentSpanId === parent.spanId
  });
});
```

### 3.4 observe() Wrapper

```typescript
import { observe } from '@intercept-ai/sdk';

// Wrap async function
const tracedFunction = observe(
  async function processQuery(query: string): Promise<string> {
    return await llm.complete(query);
  },
  { name: 'process-query', type: 'llm' }
);

// With decorator (TypeScript)
class MyService {
  @observe({ type: 'llm' })
  async chat(messages: Message[]): Promise<string> {
    return await openai.chat(messages);
  }
}

// Options
interface ObserveOptions {
  name?: string;
  type?: SpanType;
  captureInput?: boolean;
  captureOutput?: boolean;
  captureError?: boolean;
  metadata?: Record<string, unknown>;
  tags?: string[];
}
```

### 3.5 Event API

```typescript
// Log event to current span
intercept.event('cache-miss', {
  type: 'metric',
  level: 'info',
  message: 'Cache miss for key',
  attributes: { key: 'user_123', cache: 'redis' },
});

// Error event
intercept.event('validation-error', {
  type: 'error',
  level: 'error',
  message: 'Invalid input format',
});
```

---

## 4. Framework Integrations

### 4.1 OpenAI Integration

```typescript
import { patchOpenAI } from '@intercept-ai/sdk/integrations/openai';

// Auto-patch OpenAI
patchOpenAI(openai);

// All calls automatically traced
const response = await openai.chat.completions.create({
  model: 'gpt-4',
  messages: [{ role: 'user', content: 'Hello' }],
});
// Creates span with model, tokens, cost
```

### 4.2 Anthropic Integration

```typescript
import { patchAnthropic } from '@intercept-ai/sdk/integrations/anthropic';

patchAnthropic(anthropic);

const response = await anthropic.messages.create({
  model: 'claude-3-opus-20240229',
  messages: [{ role: 'user', content: 'Hello' }],
});
```

### 4.3 Vercel AI SDK Integration

```typescript
import { patchVercelAI } from '@intercept-ai/sdk/integrations/vercel-ai';

patchVercelAI();

// streamText, generateText, etc. are traced
const result = await streamText({
  model: openai('gpt-4'),
  prompt: 'Hello',
});
```

### 4.4 LangChain.js Integration

```typescript
import { InterceptCallbackHandler } from '@intercept-ai/sdk/integrations/langchain';

const handler = new InterceptCallbackHandler(intercept);

await chain.invoke({ input: '...' }, { callbacks: [handler] });
// Traces: chain execution, LLM calls, tool usage
```

### 4.5 Express Middleware

```typescript
import { expressMiddleware } from '@intercept-ai/sdk/middleware/express';

const app = express();
app.use(expressMiddleware(intercept, {
  ignorePaths: ['/health', '/metrics'],
  captureBody: true,
}));
```

### 4.6 Fastify Plugin

```typescript
import { fastifyPlugin } from '@intercept-ai/sdk/middleware/fastify';

fastify.register(fastifyPlugin, { client: intercept });
```

### 4.7 Next.js Integration

```typescript
// next.config.js
const { withIntercept } = require('@intercept-ai/sdk/next');

module.exports = withIntercept({
  // Next.js config
});

// In API routes or Server Components
import { intercept } from '@intercept-ai/sdk/next';

export async function GET() {
  return intercept.trace('api-handler', async () => {
    // Traced automatically
  });
}
```

### 4.8 Integration Matrix

| Framework | Auto-Patch | Middleware | LLM | Tools | Streaming |
|-----------|------------|------------|-----|-------|-----------|
| OpenAI | ✓ | - | ✓ | ✓ | ✓ |
| Anthropic | ✓ | - | ✓ | ✓ | ✓ |
| Vercel AI | ✓ | - | ✓ | ✓ | ✓ |
| LangChain.js | ✓ | ✓ | ✓ | ✓ | ✓ |
| Express | - | ✓ | - | - | - |
| Fastify | - | ✓ | - | - | - |
| Next.js | ✓ | ✓ | - | - | - |
| Hono | - | ✓ | - | - | - |

---

## 5. Transport & Configuration

### 5.1 Batching

```typescript
// Flush when: batchSize >= 100 OR elapsed >= 5 seconds
class Batcher {
  private queue: Span[] = [];
  private timer: NodeJS.Timer | null = null;
  
  add(span: Span): void {
    this.queue.push(span);
    if (this.queue.length >= this.batchSize) {
      this.flush();
    } else {
      this.scheduleFlush();
    }
  }
}
```

### 5.2 Retry Strategy

| Attempt | Delay | Description |
|---------|-------|-------------|
| 1 | 1s | Initial retry |
| 2 | 2s | Exponential |
| 3 | 4s | Exponential |
| 4 | 8s | Exponential |
| 5 | 16s | Final attempt |

### 5.3 Environment Variables

| Variable | Description |
|----------|-------------|
| `INTERCEPT_API_KEY` | API key |
| `INTERCEPT_PROJECT_ID` | Project ID |
| `INTERCEPT_ENVIRONMENT` | Environment |
| `INTERCEPT_RELEASE` | Release version |
| `INTERCEPT_BASE_URL` | Server URL |
| `INTERCEPT_SAMPLE_RATE` | Sampling rate |
| `INTERCEPT_DEBUG` | Debug mode |
| `INTERCEPT_DISABLED` | Disable SDK |

### 5.4 Browser Support

```typescript
// Browser-specific transport
class BrowserTransport {
  send(batch: Span[]): void {
    // Use sendBeacon for page unload
    if (navigator.sendBeacon) {
      navigator.sendBeacon(this.url, JSON.stringify(batch));
    } else {
      fetch(this.url, { method: 'POST', body: JSON.stringify(batch) });
    }
  }
}

// Local storage for offline
class BrowserStorage {
  persist(batch: Span[]): void {
    localStorage.setItem('intercept_buffer', JSON.stringify(batch));
  }
}
```

---

## 6. Package Structure

```
intercept-js/
├── src/
│   ├── index.ts                 # Main exports
│   ├── client.ts                # Intercept client
│   ├── tracer.ts                # Tracer
│   ├── span.ts                  # Span
│   ├── trace.ts                 # Trace
│   ├── context.ts               # Context propagation
│   ├── sampler.ts               # Sampling
│   ├── config.ts                # Configuration
│   ├── transport.ts             # HTTP transport
│   ├── batcher.ts               # Batch queue
│   │
│   ├── integrations/
│   │   ├── openai.ts
│   │   ├── anthropic.ts
│   │   ├── vercel-ai.ts
│   │   └── langchain.ts
│   │
│   ├── middleware/
│   │   ├── express.ts
│   │   ├── fastify.ts
│   │   ├── hono.ts
│   │   └── next.ts
│   │
│   ├── browser/
│   │   ├── index.ts
│   │   ├── transport.ts
│   │   └── storage.ts
│   │
│   └── types/
│       ├── index.ts
│       ├── trace.ts
│       ├── span.ts
│       └── config.ts
│
├── examples/
│   ├── basic/
│   ├── express/
│   ├── nextjs/
│   └── openai/
│
├── package.json
├── tsconfig.json
├── README.md
└── LICENSE
```

### 6.1 Package.json Exports

```json
{
  "name": "@intercept-ai/sdk",
  "version": "1.0.0",
  "type": "module",
  "main": "./dist/index.cjs",
  "module": "./dist/index.mjs",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "import": "./dist/index.mjs",
      "require": "./dist/index.cjs",
      "types": "./dist/index.d.ts"
    },
    "./browser": {
      "import": "./dist/browser/index.mjs",
      "types": "./dist/browser/index.d.ts"
    },
    "./integrations/openai": {
      "import": "./dist/integrations/openai.mjs",
      "types": "./dist/integrations/openai.d.ts"
    },
    "./middleware/express": {
      "import": "./dist/middleware/express.mjs",
      "types": "./dist/middleware/express.d.ts"
    }
  },
  "sideEffects": false,
  "engines": {
    "node": ">=18"
  }
}
```

### 6.2 Dependencies

```json
{
  "dependencies": {},
  "peerDependencies": {
    "openai": ">=4.0.0",
    "anthropic": ">=0.18.0",
    "@langchain/core": ">=0.1.0",
    "express": ">=4.0.0",
    "fastify": ">=4.0.0",
    "next": ">=14.0.0"
  },
  "peerDependenciesMeta": {
    "openai": { "optional": true },
    "anthropic": { "optional": true },
    "@langchain/core": { "optional": true },
    "express": { "optional": true },
    "fastify": { "optional": true },
    "next": { "optional": true }
  }
}
```

---

## 7. Release Plan

### 7.1 Version Strategy

| Version | Description |
|---------|-------------|
| 0.1.0 | Alpha - Core tracing |
| 0.2.0 | Alpha - Integrations |
| 0.9.0 | Beta - Feature complete |
| 1.0.0 | Stable release |

### 7.2 Week 15-16 Deliverables

| Week | Deliverables |
|------|--------------|
| 15 | Core SDK, observe(), OpenAI/Anthropic |
| 16 | Express, Next.js, Vercel AI, npm publish |

### 7.3 Success Criteria

- [ ] `npm install @intercept-ai/sdk` works
- [ ] observe() wrapper traces functions
- [ ] OpenAI calls auto-instrumented
- [ ] Express middleware traces requests
- [ ] Next.js integration works
- [ ] Browser bundle < 10KB gzipped
- [ ] < 5 minute integration time
- [ ] < 1ms overhead per span

---

## Appendix

### A. API Reference Summary

```typescript
// Client
new Intercept(config: InterceptConfig)
intercept.trace(name: string, callback?: Function): Trace | Promise<T>
intercept.span(name: string, callback?: Function): Span | Promise<T>
intercept.event(name: string, options: EventOptions): void
intercept.getCurrentTrace(): Trace | null
intercept.getCurrentSpan(): Span | null
intercept.flush(): Promise<void>
intercept.shutdown(): Promise<void>

// observe() wrapper
observe<T extends Function>(fn: T, options?: ObserveOptions): T

// Types
type SpanType = 'llm' | 'tool' | 'retrieval' | 'embedding' | 'agent' | 'chain' | 'custom'
type EventType = 'log' | 'error' | 'metric' | 'decision' | 'thought'
type EventLevel = 'debug' | 'info' | 'warn' | 'error'
```

### B. TypeScript Types

```typescript
interface InterceptConfig {
  apiKey: string;
  projectId?: string;
  environment?: string;
  release?: string;
  baseUrl?: string;
  sampleRate?: number;
  batchSize?: number;
  flushInterval?: number;
  maxQueueSize?: number;
  debug?: boolean;
}

interface TraceOptions {
  userId?: string;
  sessionId?: string;
  metadata?: Record<string, unknown>;
  tags?: string[];
}

interface SpanOptions {
  type?: SpanType;
  metadata?: Record<string, unknown>;
  tags?: string[];
}
```

---

*Document Version: 1.0*  
*Last Updated: December 2024*  
*Related: [Server Plan](../server/server-plan.md)*


