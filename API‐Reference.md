# API Reference

This document provides detailed API documentation for env-twin's core modules.

## Overview

env-twin exposes several core modules that handle different aspects of environment file management. Each module is designed to be independently testable and reusable.

## Modules

### sync-logic.ts

**Purpose**: Core synchronization algorithm for merging environment variable keys.

#### Main Functions

##### `parseDotEnvFile(content: string): Map<string, string>`

Parses `.env` file content and returns a map of keys to values.

**Parameters**:
- `content` (string): Raw `.env` file content

**Returns**: `Map<string, string>` - Key-value pairs

**Example**:
```typescript
const content = 'DATABASE_URL=postgres://localhost\nAPI_KEY=secret';
const envMap = parseDotEnvFile(content);
// envMap.get('DATABASE_URL') => 'postgres://localhost'
```

##### `mergeEnvKeys(source: Map<string, string>, target: Map<string, string>): Map<string, string>`

Merges keys from source to target using union approach (preserves existing values).

**Parameters**:
- `source` (Map<string, string>): Source environment map
- `target` (Map<string, string>): Target environment map

**Returns**: `Map<string, string>` - Merged environment map

**Behavior**:
- New keys from source are added to target
- Existing keys in target are preserved
- Never removes or overwrites keys

**Example**:
```typescript
const source = new Map([['NEW_VAR', 'value']]);
const target = new Map([['EXISTING_VAR', 'old']]);
const merged = mergeEnvKeys(source, target);
// merged has both NEW_VAR and EXISTING_VAR
```

##### `sanitizeEnvValue(key: string, value: string): string`

Sanitizes environment variable values for `.env.example` files.

**Parameters**:
- `key` (string): Environment variable name
- `value` (string): Original value

**Returns**: `string` - Sanitized placeholder value

**Behavior**:
- Replaces actual value with `input_` prefix placeholder
- Maintains semantic meaning (e.g., URLs become `input_url`)
- Example: `DATABASE_PASSWORD=secret123` becomes `input_database_password`

### file-restoration.ts

**Purpose**: Safe file write operations and backup restoration.

#### Main Functions

##### `writeFileAtomic(filePath: string, content: string, options?: WriteOptions): Promise<void>`

Writes file content atomically to prevent corruption.

**Parameters**:
- `filePath` (string): Absolute path to target file
- `content` (string): New file content
- `options` (WriteOptions, optional):
  - `preservePermissions`: boolean - Preserve original file permissions
  - `preserveMode`: number - Set specific file mode

**Returns**: `Promise<void>`

**Throws**:
- `PathTraversalError`: If path contains traversal attempts
- `PermissionError`: If insufficient write permissions
- `IOException`: If file operation fails

**Example**:
```typescript
await writeFileAtomic('./.env.development', content, {
  preservePermissions: true
});
```

##### `restoreFromBackup(backupPath: string, targetPath: string): Promise<void>`

Restores files from a backup directory to target location.

**Parameters**:
- `backupPath` (string): Path to backup directory
- `targetPath` (string): Target directory for restoration

**Returns**: `Promise<void>`

**Behavior**:
- Restores all files from backup timestamp directory
- Preserves original file paths and permissions
- Creates rollback on failure

### backup-discovery.ts

**Purpose**: Backup management and discovery.

#### Main Functions

##### `discoverBackups(backupDir: string): Promise<BackupInfo[]>`

Scans backup directory and returns list of available backups.

**Parameters**:
- `backupDir` (string): Path to backups directory

**Returns**: `Promise<BackupInfo[]>` - Array of backup metadata

**BackupInfo Interface**:
```typescript
interface BackupInfo {
  timestamp: string;           // ISO-8601 format
  path: string;               // Full backup path
  files: string[];            // List of backed up files
  createdAt: Date;            // Backup creation time
}
```

**Example**:
```typescript
const backups = await discoverBackups('./backups');
backups.forEach(backup => {
  console.log(`${backup.timestamp}: ${backup.files.length} files`);
});
```

##### `getBackupByTimestamp(backupDir: string, timestamp: string): Promise<BackupInfo>`

Retrieves specific backup by timestamp.

**Parameters**:
- `backupDir` (string): Path to backups directory
- `timestamp` (string): Backup timestamp (ISO-8601 format)

**Returns**: `Promise<BackupInfo>` - Backup metadata

**Throws**:
- `BackupNotFoundError`: If timestamp doesn't exist

### logger.ts

**Purpose**: Consistent logging across the application.

#### Logger Interface

```typescript
interface Logger {
  info(message: string, data?: Record<string, any>): void;
  warn(message: string, data?: Record<string, any>): void;
  error(message: string, error?: Error | string): void;
  debug(message: string, data?: Record<string, any>): void;
  setLevel(level: 'debug' | 'info' | 'warn' | 'error'): void;
}
```

#### Main Functions

##### `logger.info(message: string, data?: Record<string, any>): void`

Logs informational message.

**Example**:
```typescript
logger.info('Sync completed', { files: 5, duration: '2.3s' });
// Output: [INFO] Sync completed { files: 5, duration: '2.3s' }
```

##### `logger.error(message: string, error?: Error | string): void`

Logs error with optional error object.

**Example**:
```typescript
try {
  // operation
} catch (err) {
  logger.error('Operation failed', err);
}
```

### rollback-manager.ts

**Purpose**: Transaction management and rollback handling.

#### Main Functions

##### `createTransaction(): Transaction`

Creates a new transaction for file operations.

**Returns**: `Transaction` - Transaction object

**Transaction Interface**:
```typescript
interface Transaction {
  addOperation(operation: Operation): void;
  commit(): Promise<void>;
  rollback(): Promise<void>;
  isActive(): boolean;
}
```

**Example**:
```typescript
const transaction = createTransaction();
transaction.addOperation({
  type: 'write',
  path: './.env.development',
  content: newContent
});
try {
  await transaction.commit();
} catch (err) {
  await transaction.rollback();
}
```

## Utility Functions

### Path Utilities

#### `normalizePath(path: string): string`

Normalizes and validates file paths.

- Resolves relative paths to absolute
- Prevents path traversal attacks
- Normalizes separators for cross-platform compatibility

#### `isValidPath(path: string): boolean`

Validates if path is safe for operations.

**Returns**: boolean - True if path is safe

### Timestamp Utilities

#### `getCurrentTimestamp(): string`

Returns current timestamp in ISO-8601 format.

**Returns**: string - Formatted timestamp (e.g., '2025-01-15-14-30-45')

#### `parseTimestamp(timestamp: string): Date`

Parses backup timestamp to Date object.

**Parameters**:
- `timestamp` (string): Timestamp string

**Returns**: Date - Parsed date object

## Error Types

### Custom Errors

```typescript
class PathTraversalError extends Error { }
class BackupNotFoundError extends Error { }
class PermissionError extends Error { }
class IOException extends Error { }
class InvalidFormatError extends Error { }
```

## Type Definitions

### Core Interfaces

```typescript
interface WriteOptions {
  preservePermissions?: boolean;
  preserveMode?: number;
  atomic?: boolean;
}

interface Operation {
  type: 'write' | 'delete' | 'backup';
  path: string;
  content?: string;
  metadata?: Record<string, any>;
}

interface SyncOptions {
  source: string;
  destination: string;
  backup?: boolean;
  noBackup?: boolean;
}
```

## Usage Examples

### Basic Sync

```typescript
import { parseDotEnvFile, mergeEnvKeys, writeFileAtomic } from './modules';

const sourceContent = readFileSync('.env', 'utf-8');
const targetContent = readFileSync('.env.example', 'utf-8');

const sourceMap = parseDotEnvFile(sourceContent);
const targetMap = parseDotEnvFile(targetContent);

const merged = mergeEnvKeys(sourceMap, targetMap);

// Convert map back to file format
const updatedContent = Array.from(merged.entries())
  .map(([key, value]) => `${key}=${value}`)
  .join('\n');

await writeFileAtomic('.env.example', updatedContent);
```

### Backup and Restore

```typescript
import { discoverBackups, restoreFromBackup } from './modules';

// List available backups
const backups = await discoverBackups('./backups');
console.log('Available backups:', backups.map(b => b.timestamp));

// Restore from specific backup
const backup = backups[0];
await restoreFromBackup(backup.path, '.');
```

## Best Practices

1. **Always use `writeFileAtomic`** for file operations to ensure data integrity
2. **Use transactions** for multi-file operations
3. **Check paths with `isValidPath`** before processing
4. **Use logger** for all console output
5. **Handle errors gracefully** with try-catch and rollback

## Related Documentation

- [Architecture](Architecture) - System design overview
- [Getting Started](Getting-Started) - Development setup
- [Testing Guide](Testing-Guide) - Testing patterns
