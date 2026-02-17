# env-twin Architecture

This document explains the architecture and design decisions of the env-twin project.

## Overview

env-twin is a CLI application built with TypeScript that synchronizes environment variable configurations across multiple `.env*` files. The architecture is designed around modularity, testability, and maintainability.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    CLI Entry Point (index.ts)               │
└──────────────────────┬──────────────────────────────────────┘
                       │
       ┌───────────────┼───────────────┐
       │               │               │
  ┌────▼─────┐  ┌─────▼────┐  ┌──────▼──────┐
  │   sync   │  │ restore  │  │clean-backups│
  │ command  │  │ command  │  │   command   │
  └────┬─────┘  └─────┬────┘  └──────┬──────┘
       │               │             │
       └───────────────┼─────────────┘
                       │
       ┌───────────────▼───────────────┐
       │                               │
  ┌────▼──────────┐  ┌────────────────▼──┐
  │  Sync Logic   │  │ Backup Discovery   │
  │  & File Ops   │  │ & Management       │
  └────┬──────────┘  └────────────────┬──┘
       │                               │
       └───────────────┬───────────────┘
                       │
       ┌───────────────┼───────────────┐
       │               │               │
  ┌────▼───────┐ ┌────▼─────┐ ┌──────▼────┐
  │   Logger   │ │ Timestamp│ │Rollback   │
  │  Utilities │ │ Parser   │ │ Manager   │
  └────────────┘ └──────────┘ └───────────┘
```

## Directory Structure

### `/src`
Main source code directory containing:

#### `/src/commands`
CLI command implementations, each command has its own subdirectory:

- **sync/**: Main synchronization command
  - `sync.ts` - Command handler and logic
  - Tests for sync functionality

- **restore/**: Backup restoration command
  - `restore.ts` - Restore logic implementation
  - File restoration utilities

- **clean-backups/**: Cleanup command
  - `clean-backups.ts` - Cleanup logic

#### `/src/modules`
Core business logic and shared utilities:

- **sync-logic.ts**
  - Core synchronization algorithm
  - File key detection and merging
  - Value placeholder generation for `.env.example`
  - Handles the union approach for conflicting values

- **file-restoration.ts**
  - Atomic file write operations
  - Backup restoration from timestamps
  - Security: Path traversal prevention
  - Permissions preservation

- **backup-discovery.ts**
  - Backup directory scanning
  - Timestamp parsing and extraction
  - Backup metadata retrieval

- **logger.ts**
  - Consistent logging across the application
  - Different log levels (info, warn, error, debug)
  - Colored output for CLI

- **rollback-manager.ts**
  - Rollback coordination
  - Transaction management for file operations
  - Error recovery

#### `/src/utils`
Utility and helper functions:

- File system operations
- Path validation and normalization
- Environment variable parsing
- Timestamp utilities

#### `/src/index.ts`
CLI entry point that:
- Parses command-line arguments
- Routes to appropriate command handler
- Handles global error handling
- Manages CLI output and formatting

### `/tests`
Comprehensive test suite with multiple test types:

- **Unit tests**: Individual module functionality
- **Integration tests**: Multiple modules working together
- **E2E tests**: Full CLI workflows

### `/stress-tests`
Performance and stress testing:
- Large file handling
- Many file synchronization
- Performance benchmarks

## Core Data Flow

### Sync Operation Flow

```
1. User runs: npx env-twin sync [options]
   ↓
2. CLI Parser validates and normalizes arguments
   ↓
3. Create backup of source files (if not --no-backup)
   ↓
4. Read source .env file
   ↓
5. Extract all keys from source file
   ↓
6. For each .env* file:
   - Read file
   - Merge keys (union approach)
   - For .env.example: sanitize values
   - Write updated file
   ↓
7. Log operation summary
   ↓
8. Exit with status code
```

### Backup Management Flow

```
Backup Directory Structure:
├── 20250101-120000/
│   ├── .env.backup
│   ├── .env.development.backup
│   └── metadata.json
├── 20250102-150000/
│   ├── .env.backup
│   └── metadata.json
└── ...
```

## Key Design Patterns

### 1. Command Pattern
- Each CLI command is a self-contained module
- Commands implement consistent interface
- Easy to add new commands

### 2. Modular Architecture
- Separation of concerns:
  - Commands handle CLI interaction
  - Modules handle business logic
  - Utils provide shared functionality
- Modules are independently testable

### 3. Factory Pattern
- Logger is a singleton instance
- Consistent logging across application

### 4. Strategy Pattern
- Different file handling strategies
- Atomic writes vs. regular writes
- Backup vs. no-backup modes

### 5. Error Handling
- Graceful error messages
- Rollback on failure
- Safe state preservation

## Important Design Decisions

### Union Approach for Key Merging
- **Decision**: Never overwrite or remove existing keys
- **Rationale**: Prevents accidental data loss
- **Implementation**: Merge missing keys only, preserve existing values

### Atomic File Writes
- **Decision**: Use atomic write operations for file safety
- **Rationale**: Prevents partial writes and data corruption
- **Implementation**: Write to temp file, then atomic rename

### Backup Strategy
- **Decision**: Timestamp-based backup directories
- **Rationale**: Clear organization and easy cleanup
- **Implementation**: ISO-8601 timestamps, metadata files

### Value Sanitization
- **Decision**: Only sanitize in `.env.example` files
- **Rationale**: Protect secrets in example templates
- **Implementation**: Replace values with `input_*` placeholders

## Module Dependencies

```
index.ts
  ├── commands/sync/*.ts
  │   ├── sync-logic.ts
  │   ├── file-restoration.ts
  │   ├── backup-discovery.ts
  │   ├── rollback-manager.ts
  │   └── logger.ts
  ├── commands/restore/*.ts
  │   ├── file-restoration.ts
  │   ├── backup-discovery.ts
  │   └── logger.ts
  └── commands/clean-backups/*.ts
      ├── backup-discovery.ts
      └── logger.ts
```

## Type System

The project uses TypeScript for type safety:

- Strict mode enabled
- No implicit any
- Comprehensive interface definitions
- Type guards for runtime safety

## Testing Architecture

### Test Structure

```
tests/
├── unit/
│   ├── sync-logic.test.ts
│   ├── file-restoration.test.ts
│   └── logger.test.ts
├── integration/
│   ├── sync-workflow.test.ts
│   └── backup-restore.test.ts
└── e2e/
    └── cli.test.ts
```

### Test Patterns

- Each module has corresponding test file
- Mock file system operations
- Test both success and failure cases
- Integration tests use real file operations on temp directories

## Performance Considerations

1. **File I/O**: Minimize reads/writes, use streaming for large files
2. **Memory**: Load entire files into memory (acceptable for .env files which are typically small)
3. **Backup Size**: Implement cleanup strategy to manage disk space

## Security Considerations

1. **Path Traversal**: Validate and normalize all file paths
2. **File Permissions**: Preserve original file permissions on write
3. **Secret Handling**: Sanitize sensitive values in `.env.example`
4. **Input Validation**: Validate all CLI arguments

## Future Extensibility

The architecture supports:

- **New Commands**: Add to `src/commands/` directory
- **New Modules**: Add to `src/modules/` directory
- **Additional Formats**: .env.json, .env.yaml support
- **Plugins**: Plugin system for custom handlers
