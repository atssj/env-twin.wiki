# Getting Started with env-twin Development

This guide will help you set up your development environment to contribute to env-twin.

## Prerequisites

Before you start, ensure you have the following installed:

- **Node.js**: v18 or higher
- **Bun**: v1.0 or higher ([Install Bun](https://bun.sh))
- **Git**: Latest version
- **TypeScript**: Familiarity with TypeScript is helpful

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/atssj/env-twin.git
cd env-twin
```

### 2. Install Dependencies

Using Bun (recommended for development):

```bash
bun install
```

Or using npm:

```bash
npm install
```

## Project Structure Quick Reference

```
src/
├── commands/          # CLI command handlers
│   ├── sync/         # Main sync command
│   ├── restore/      # Restore from backup
│   └── clean-backups/ # Cleanup backups
├── modules/          # Core business logic
│   ├── sync-logic.ts     # Synchronization algorithm
│   ├── file-restoration.ts # Backup restoration
│   ├── backup-discovery.ts # Backup management
│   ├── logger.ts         # Logging
│   └── rollback-manager.ts # Rollback handling
├── utils/            # Utility functions
└── index.ts          # CLI entry point
```

## Development Workflow

### Building the Project

```bash
# Build TypeScript
bun run build

# Or with npm
npm run build
```

### Running Tests

```bash
# Run all tests
bun run test

# Run tests in watch mode
bun run test:watch

# Run specific test file
bun run test -- sync.test.ts
```

### Running the CLI Locally

```bash
# Build and test the CLI
bun run dev

# Or directly invoke the CLI
bun src/index.ts sync

# With arguments
bun src/index.ts sync --source .env.development --dest .env.dev.example
```

### Linting and Formatting

```bash
# Format code with Prettier
bun run format

# Check formatting
bun run format:check

# Lint code
bun run lint
```

## Key Commands

| Command | Description |
|---------|-------------|
| `bun run build` | Compile TypeScript |
| `bun run test` | Run test suite |
| `bun run test:watch` | Run tests in watch mode |
| `bun run format` | Format code with Prettier |
| `bun run dev` | Run CLI locally |
| `bun run stress-test` | Run performance tests |

## Environment Variables

For development, you may want to set:

```bash
# Enable verbose logging
DEBUG=env-twin:*

# Set custom backup directory
ENV_TWIN_BACKUP_DIR=./backups
```

## Testing Your Changes

Before submitting a PR:

1. **Run tests**: `bun run test`
2. **Check formatting**: `bun run format:check`
3. **Build the project**: `bun run build`
4. **Test CLI manually**: Try your changes with different `.env` files

## Common Development Tasks

### Adding a New Command

1. Create a new file in `src/commands/your-command/`
2. Implement the command handler
3. Add tests in `tests/`
4. Update the CLI router in `src/index.ts`
5. Document in the [API Reference](API-Reference)

### Adding a New Module

1. Create a new file in `src/modules/`
2. Implement the module with clear exports
3. Add comprehensive tests
4. Document the public API

## Debugging

### Debug with Bun

```bash
bun --inspect src/index.ts sync
```

### Using Console Logging

Use the built-in logger:

```typescript
import { logger } from '../modules/logger';
logger.info('Message');
logger.error('Error');
logger.debug('Debug info');
```

## Useful Resources

- [Architecture Guide](Architecture) - Deep dive into the codebase
- [API Reference](API-Reference) - Module documentation
- [Testing Guide](Testing-Guide) - Testing patterns and practices
- [GitHub Issues](https://github.com/atssj/env-twin/issues) - Report bugs or request features

## Next Steps

Once you have your environment set up:

1. Read the [Architecture](Architecture) guide
2. Explore the [API Reference](API-Reference)
3. Check out the [Testing Guide](Testing-Guide)
4. Find an [issue](https://github.com/atssj/env-twin/issues) to work on

## Need Help?

- Check [Issues](https://github.com/atssj/env-twin/issues) for similar questions
- Review existing [PRs](https://github.com/atssj/env-twin/pulls) for context
- Check the [API Reference](API-Reference) for module details
