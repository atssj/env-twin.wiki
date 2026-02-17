# Testing Guide

This guide explains how to write, run, and maintain tests for env-twin.

## Testing Architecture

env-twin uses Jest for testing with a multi-level testing strategy:

### Test Levels

1. **Unit Tests**: Test individual functions and modules in isolation
2. **Integration Tests**: Test multiple modules working together
3. **E2E Tests**: Test complete CLI workflows
4. **Stress Tests**: Performance and large-file handling tests

## Running Tests

### Run All Tests

```bash
# Using Bun
bun run test

# Using npm
npm run test
```

### Run Tests in Watch Mode

```bash
# Rerun tests on file changes
bun run test:watch

# Or with npm
npm run test -- --watch
```

### Run Specific Test File

```bash
bun run test -- sync-logic.test.ts
```

### Run Tests Matching Pattern

```bash
bun run test -- --testNamePattern="sync"
```

### Run with Coverage

```bash
bun run test -- --coverage
```

## Test Structure

### Directory Organization

```
tests/
├── unit/
│   ├── sync-logic.test.ts
│   ├── file-restoration.test.ts
│   ├── backup-discovery.test.ts
│   ├── logger.test.ts
│   └── rollback-manager.test.ts
├── integration/
│   ├── sync-workflow.test.ts
│   ├── backup-restore.test.ts
│   └── multi-file-sync.test.ts
├── e2e/
│   ├── cli.test.ts
│   ├── fixtures/
│   └── temp/
└── setup.ts
```

## Writing Unit Tests

### Test Template

```typescript
import { describe, it, expect, beforeEach, afterEach } from '@jest/globals';
import { functionUnderTest } from '../src/modules/module-name';

describe('Module Name', () => {
  describe('functionUnderTest', () => {
    it('should do something expected', () => {
      // Arrange
      const input = 'test input';
      const expected = 'expected output';

      // Act
      const result = functionUnderTest(input);

      // Assert
      expect(result).toEqual(expected);
    });

    it('should handle edge case', () => {
      const input = '';
      expect(() => functionUnderTest(input)).toThrow();
    });
  });
});
```

### Unit Test Example: sync-logic

```typescript
import { parseDotEnvFile, mergeEnvKeys } from '../src/modules/sync-logic';

describe('sync-logic', () => {
  describe('parseDotEnvFile', () => {
    it('should parse simple key=value pairs', () => {
      const content = 'KEY1=value1\nKEY2=value2';
      const result = parseDotEnvFile(content);

      expect(result.get('KEY1')).toBe('value1');
      expect(result.get('KEY2')).toBe('value2');
    });

    it('should ignore comments', () => {
      const content = '# Comment\nKEY=value\n# Another comment';
      const result = parseDotEnvFile(content);

      expect(result.size).toBe(1);
      expect(result.get('KEY')).toBe('value');
    });

    it('should handle empty lines', () => {
      const content = 'KEY1=value1\n\n\nKEY2=value2';
      const result = parseDotEnvFile(content);

      expect(result.size).toBe(2);
    });
  });

  describe('mergeEnvKeys', () => {
    it('should merge new keys while preserving existing ones', () => {
      const source = new Map([['NEW', 'new_value']]);
      const target = new Map([['EXISTING', 'old_value']]);

      const result = mergeEnvKeys(source, target);

      expect(result.get('NEW')).toBe('new_value');
      expect(result.get('EXISTING')).toBe('old_value');
    });

    it('should not overwrite existing keys', () => {
      const source = new Map([['KEY', 'new_value']]);
      const target = new Map([['KEY', 'old_value']]);

      const result = mergeEnvKeys(source, target);

      expect(result.get('KEY')).toBe('old_value');
    });
  });
});
```

## Writing Integration Tests

### Integration Test Template

```typescript
import { writeFileSync, readFileSync, mkdtempSync, rmSync } from 'fs';
import { join } from 'path';
import { tmpdir } from 'os';
import { syncFiles } from '../src/commands/sync';

describe('Sync Workflow Integration', () => {
  let tempDir: string;

  beforeEach(() => {
    // Create temporary directory for test files
    tempDir = mkdtempSync(join(tmpdir(), 'env-twin-test-'));
  });

  afterEach(() => {
    // Clean up temporary directory
    rmSync(tempDir, { recursive: true, force: true });
  });

  it('should sync multiple .env files successfully', async () => {
    // Create test files
    writeFileSync(join(tempDir, '.env'), 'NEW_VAR=value\nEXISTING=old');
    writeFileSync(join(tempDir, '.env.example'), 'EXISTING=placeholder');

    // Run sync
    await syncFiles(tempDir);

    // Verify results
    const result = readFileSync(join(tempDir, '.env.example'), 'utf-8');
    expect(result).toContain('NEW_VAR');
    expect(result).toContain('EXISTING');
  });

  it('should create backup before syncing', async () => {
    const backupDir = join(tempDir, '.env-backups');
    writeFileSync(join(tempDir, '.env'), 'KEY=value');

    await syncFiles(tempDir, { backupDir });

    // Verify backup was created
    const backups = readdirSync(backupDir);
    expect(backups.length).toBeGreaterThan(0);
  });
});
```

## Writing E2E Tests

### E2E Test Example

```typescript
import { execSync } from 'child_process';
import { writeFileSync, readFileSync, mkdtempSync, rmSync } from 'fs';
import { join } from 'path';
import { tmpdir } from 'os';

describe('CLI E2E Tests', () => {
  let testDir: string;

  beforeEach(() => {
    testDir = mkdtempSync(join(tmpdir(), 'env-twin-e2e-'));
  });

  afterEach(() => {
    rmSync(testDir, { recursive: true, force: true });
  });

  it('should sync .env files via CLI', () => {
    // Create test files
    writeFileSync(join(testDir, '.env'), 'DATABASE_URL=postgres://localhost\nAPI_KEY=secret');
    writeFileSync(join(testDir, '.env.example'), 'API_KEY=placeholder');

    // Run CLI command
    execSync(`npx env-twin sync --source ${join(testDir, '.env')}`, {
      cwd: testDir,
      stdio: 'pipe'
    });

    // Verify results
    const result = readFileSync(join(testDir, '.env.example'), 'utf-8');
    expect(result).toContain('DATABASE_URL');
  });

  it('should display help message', () => {
    const output = execSync('npx env-twin --help', {
      encoding: 'utf-8',
      stdio: 'pipe'
    });

    expect(output).toContain('sync');
    expect(output).toContain('restore');
    expect(output).toContain('clean-backups');
  });
});
```

## Testing Best Practices

### 1. Use Descriptive Test Names

```typescript
// Good
it('should return empty map when parsing empty string', () => {});

// Bad
it('works', () => {});
```

### 2. Follow AAA Pattern

```typescript
it('should calculate total correctly', () => {
  // Arrange: Set up test data
  const items = [10, 20, 30];

  // Act: Execute the function
  const total = calculateSum(items);

  // Assert: Verify the result
  expect(total).toBe(60);
});
```

### 3. Test One Thing Per Test

```typescript
// Good: Focused test
it('should add numbers correctly', () => {
  expect(add(2, 3)).toBe(5);
});

// Bad: Multiple concerns
it('should add and subtract', () => {
  expect(add(2, 3)).toBe(5);
  expect(subtract(5, 2)).toBe(3);
});
```

### 4. Use Fixtures for Test Data

```typescript
// fixtures/env-files.ts
export const SIMPLE_ENV = 'KEY1=value1\nKEY2=value2';
export const ENV_WITH_COMMENTS = '# Comment\nKEY=value';

// In tests
import { SIMPLE_ENV } from '../fixtures/env-files';

it('should parse simple env', () => {
  const result = parseDotEnvFile(SIMPLE_ENV);
  expect(result.size).toBe(2);
});
```

### 5. Mock External Dependencies

```typescript
it('should handle file read errors gracefully', async () => {
  jest.spyOn(fs, 'readFile').mockRejectedValue(new Error('Read failed'));

  await expect(readEnvFile('.env')).rejects.toThrow();

  jest.restoreAllMocks();
});
```

### 6. Test Error Cases

```typescript
it('should throw on invalid path', () => {
  expect(() => validatePath('../../etc/passwd')).toThrow(PathTraversalError);
});

it('should handle permission errors', async () => {
  // Simulate permission denied
  jest.spyOn(fs, 'writeFile').mockRejectedValue(new Error('EACCES'));

  await expect(writeFile('.env', 'content')).rejects.toThrow();
});
```

## Test Coverage

### View Coverage Report

```bash
bun run test -- --coverage
```

### Coverage Goals

- **Statements**: >= 80%
- **Branches**: >= 75%
- **Functions**: >= 80%
- **Lines**: >= 80%

### Generate HTML Report

```bash
bun run test -- --coverage --coverageReporters=html
```

Then open `coverage/index.html` in your browser.

## Stress Tests

Located in `/stress-tests/` directory:

### Running Stress Tests

```bash
bun run stress-test
```

### Stress Test Examples

- Large file handling (100MB+ .env files)
- Many file synchronization (1000+ .env* files)
- Memory usage profiling
- Performance benchmarks

## CI/CD Integration

Tests run automatically on:

- **Push to main/develop branches**
- **Pull requests**
- **Before release**

### GitHub Actions

See `.github/workflows/test.yml` for CI configuration.

## Debugging Tests

### Debug Single Test

```bash
node --inspect-brk ./node_modules/.bin/jest --runInBand sync-logic.test.ts
```

### Add Console Logs

```typescript
it('should parse env file', () => {
  const result = parseDotEnvFile(content);
  console.log('Result:', result);
  expect(result.size).toBe(2);
});
```

### Use Jest Debug Options

```bash
bun run test -- --verbose --testTimeout=10000
```

## Continuous Improvement

- Maintain test coverage above 80%
- Write tests for bug fixes
- Refactor tests as code evolves
- Use test results to guide design decisions

## Related Documentation

- [Architecture](Architecture) - System design
- [API Reference](API-Reference) - Module documentation
- [Getting Started](Getting-Started) - Development setup
