# env-twin Developer Wiki

Welcome to the env-twin developer documentation. This wiki provides comprehensive guides for understanding, contributing to, and extending the env-twin project.

## Quick Navigation

- **[Getting Started](Getting-Started)** - Set up your development environment
- **[Architecture](Architecture)** - Understand the codebase structure and design
- **[API Reference](API-Reference)** - Core modules and their interfaces
- **[Testing Guide](Testing-Guide)** - Running and writing tests
- **[Contributing](Contributing)** - Guidelines for contributing code

## Project Overview

**env-twin** is a CLI tool that synchronizes environment variable configurations across `.env*` files in Node.js projects. It ensures your environment variable templates (`.env.example`) and actual configurations stay in sync.

### Key Features

- ✅ Automatically sync environment variable keys across `.env*` files
- 🔐 Secure sensitive data by sanitizing values in `.env.example`
- 🔄 Preserve comments, formatting, and file structure
- ⚙️ Customizable input and output paths
- 💻 Written in TypeScript with strong type safety
- 📦 CLI commands for syncing, restoring, and cleanup
- 🔄 Smart backup and rollback management
- 🌏 Cross-platform support (Windows, macOS, Linux)

## Tech Stack

- **Language**: TypeScript
- **Runtime**: Bun (with Node.js compatibility)
- **Testing**: Jest
- **Package Manager**: Bun
- **Code Quality**: Prettier, ESLint
- **Release Management**: Changesets

## Repository Structure

```
env-twin/
├── src/
│   ├── commands/          # CLI command implementations
│   │   ├── sync/          # Sync command logic
│   │   ├── clean-backups/ # Cleanup command
│   │   └── restore/       # Restore command
│   ├── modules/           # Core business logic
│   │   ├── sync-logic.ts  # Main synchronization algorithm
│   │   ├── file-restoration.ts # File recovery utilities
│   │   ├── backup-discovery.ts # Backup management
│   │   └── logger.ts      # Logging utilities
│   ├── utils/             # Helper functions
│   └── index.ts           # CLI entry point
├── tests/                 # Test suite
├── stress-tests/          # Performance testing
├── docs/                  # Documentation
└── plans/                 # Development plans
```

## Contributing

Before diving into development, please:

1. Read the [Architecture](Architecture) guide to understand the codebase
2. Follow [Getting Started](Getting-Started) for environment setup
3. Review existing [Issues](https://github.com/atssj/env-twin/issues) and [PRs](https://github.com/atssj/env-twin/pulls)
4. Check out the [Testing Guide](Testing-Guide) before submitting code

## Resources

- **GitHub Repository**: [atssj/env-twin](https://github.com/atssj/env-twin)
- **NPM Package**: [env-twin](https://www.npmjs.com/package/env-twin)
- **Issues**: [Report bugs or request features](https://github.com/atssj/env-twin/issues)
- **License**: MIT

## Getting Help

- Check existing [Issues](https://github.com/atssj/env-twin/issues) for similar problems
- Review the [API Reference](API-Reference) for module documentation
- Check the [Testing Guide](Testing-Guide) for understanding test patterns
