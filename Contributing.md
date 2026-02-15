# Contributing

Development setup and guidelines for contributing to marktoflow.

---

## Development Setup

```bash
# Clone repository
git clone https://github.com/marktoflow/marktoflow.git
cd marktoflow

# Install dependencies (requires pnpm)
npm install -g pnpm
pnpm install

# Build all packages
pnpm build

# Run tests
pnpm test
```

## Project Structure

```
marktoflow/
├── packages/
│   ├── core/           # Parser, engine, state, security, costs
│   ├── cli/            # CLI commands, OAuth flows
│   ├── gui/            # Visual workflow designer
│   └── integrations/   # Service integrations + AI adapters
├── examples/           # Production workflow templates
├── docs/               # Documentation
└── scripts/            # Build and publish scripts
```

## Common Commands

```bash
# Build & Test
pnpm build                                    # Build all
pnpm test                                     # All tests
pnpm test:smoke                               # Smoke tests
pnpm test:unit                                # Unit tests only
pnpm test:integration                         # Integration tests only
pnpm test --filter=@marktoflow/core           # Core only
pnpm test --filter=@marktoflow/integrations   # Integrations only

# Run specific tests
cd packages/core
pnpm test:integration -t "transform"
```

## Code Style

- TypeScript strict mode
- pnpm for package management
- Vitest for testing
- ESLint + Prettier for formatting

## SDK Integration Pattern

When adding a new integration:

```typescript
import { WebClient } from '@slack/web-api';
import type { SDKInitializer } from '@marktoflow/core';

export const SlackInitializer: SDKInitializer = {
  name: 'slack',
  async initialize(config) {
    return new WebClient(config.auth.token);
  },
  actions: {
    'chat.postMessage': async (sdk, inputs) => sdk.chat.postMessage(inputs),
  },
};
```

## Publishing

marktoflow uses an automated publishing system:

```bash
pnpm publish:dry-run    # Test (safe)
pnpm publish            # Publish for real
```

The system handles:
- workspace:* replacement with actual versions
- Building and testing
- Publishing in dependency order
- Automatic rollback on errors
- Post-publish verification

See [Publishing Guide](https://github.com/marktoflow/marktoflow/blob/main/docs/PUBLISHING.md) for details.

## Pull Requests

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Ensure tests pass: `pnpm test`
5. Submit a pull request

## License

[AGPL-3.0](https://github.com/marktoflow/marktoflow/blob/main/LICENSE)
