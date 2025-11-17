# Supabase MCP Server - AI Assistant Development Guide

**Purpose:** This document provides AI assistants (Claude, GPT-4, etc.) with comprehensive guidance for understanding and contributing to the Supabase MCP Server codebase.

**Last Updated:** November 17, 2025
**Target Audience:** AI assistants, LLM-based developers, AI pair programmers

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Codebase Architecture](#codebase-architecture)
3. [Development Workflows](#development-workflows)
4. [Key Conventions](#key-conventions)
5. [Tool Implementation Patterns](#tool-implementation-patterns)
6. [Testing Guidelines](#testing-guidelines)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)
9. [Best Practices](#best-practices)
10. [Anti-Patterns](#anti-patterns)

---

## Quick Start

### First Time Setup

```bash
# Clone and setup
git clone <repo-url>
cd supabase-mcp

# Install dependencies (note the --ignore-scripts flag for MacOS)
npm install --ignore-scripts

# Build all packages
npm run build

# Run tests
npm run test
```

### Project Structure Overview

```
supabase-mcp/
├── packages/
│   ├── mcp-server-supabase/    # Main management API server
│   ├── mcp-server-postgrest/   # PostgREST API server
│   └── mcp-utils/              # Shared utilities
├── docs/                       # Documentation
├── supabase/                   # Supabase config for testing
└── package.json                # Root workspace config
```

### Key Files to Understand First

1. **packages/mcp-server-supabase/src/server.ts** - Main server implementation
2. **packages/mcp-server-supabase/src/tools/** - All tool implementations
3. **packages/mcp-utils/src/server.ts** - Core MCP server logic
4. **packages/mcp-utils/src/types.ts** - Shared type definitions

---

## Codebase Architecture

### Package Relationships

```
┌─────────────────────────────────────┐
│   @supabase/mcp-server-supabase     │
│   (Main Management API Server)      │
│   - Depends on: mcp-utils           │
│   - Exports: createSupabaseMcpServer│
└─────────────────────────────────────┘
                 │
                 ├── uses
                 ▼
┌─────────────────────────────────────┐
│     @supabase/mcp-utils             │
│     (Shared Utilities)              │
│     - Exports: createMcpServer      │
│     - Exports: StreamTransport      │
└─────────────────────────────────────┘
                 ▲
                 ├── uses
                 │
┌─────────────────────────────────────┐
│   @supabase/mcp-server-postgrest    │
│   (PostgREST API Server)            │
│   - Depends on: mcp-utils           │
│   - Exports: createPostgrestMcpServer│
└─────────────────────────────────────┘
```

### Layer Architecture

```
┌─────────────────────────────────────┐
│         CLI Layer (stdio.ts)        │  ← Entry point for npx
├─────────────────────────────────────┤
│      Server Layer (server.ts)       │  ← MCP protocol handling
├─────────────────────────────────────┤
│    Tools Layer (tools/*.ts)         │  ← Business logic
├─────────────────────────────────────┤
│   API Client Layer (management-api) │  ← HTTP requests
├─────────────────────────────────────┤
│    Supabase Management API          │  ← External service
└─────────────────────────────────────┘
```

### Core Components

#### 1. MCP Server (`mcp-utils/src/server.ts`)

**Location:** `packages/mcp-utils/src/server.ts`

**Purpose:** Provides core MCP server functionality with protocol handling.

**Key Function:**
```typescript
createMcpServer(options: McpServerOptions): Server
```

**Options:**
- `name`: Server identifier
- `version`: Server version
- `onInitialize`: Callback for client connection
- `tools`: Function returning tool definitions

**Pattern:**
```typescript
const server = createMcpServer({
  name: 'supabase',
  version: '0.4.1',
  onInitialize({ clientInfo }) {
    // Initialize API clients, set up resources
  },
  tools: () => {
    // Return object of tool definitions
    return {
      tool_name: tool({
        description: '...',
        parameters: z.object({...}),
        execute: async (params) => { ... }
      })
    }
  }
});
```

#### 2. Tool Definition (`mcp-utils/src/types.ts`)

**Purpose:** Standardizes tool interface for MCP protocol.

**Type Signature:**
```typescript
export type Tool = {
  description: string;
  parameters: ZodObject<any>;
  execute: (params: any) => Promise<any>;
};
```

**Helper Function:**
```typescript
export function tool<T extends ZodObject<any>>(definition: {
  description: string;
  parameters: T;
  execute: (params: z.infer<T>) => Promise<any>;
}): Tool;
```

#### 3. Management API Client (`management-api/index.ts`)

**Location:** `packages/mcp-server-supabase/src/management-api/index.ts`

**Purpose:** Typed HTTP client for Supabase Management API.

**Key Function:**
```typescript
createManagementApiClient(
  baseUrl: string,
  accessToken: string,
  headers?: Record<string, string>
): ManagementApiClient
```

**Usage Pattern:**
```typescript
const response = await managementApiClient.GET('/v1/projects');
assertSuccess(response, 'Failed to fetch projects');
return response.data;
```

**Types:** Auto-generated from OpenAPI spec using `openapi-typescript`.

#### 4. Transport Layer

**stdio Transport** (`stdio.ts`):
- Used by CLI via npx
- Communicates over stdin/stdout
- Handles command-line arguments

**StreamTransport** (`stream-transport.ts`):
- Used for programmatic/in-memory connections
- Pipes directly between client and server
- Useful for testing and embedded scenarios

---

## Development Workflows

### Adding a New Tool

**File:** `packages/mcp-server-supabase/src/tools/[category]-tools.ts`

**Steps:**

1. **Define the tool in appropriate category file:**

```typescript
// packages/mcp-server-supabase/src/tools/database-operation-tools.ts

export function getDatabaseOperationTools(options: DatabaseOperationToolsOptions) {
  return {
    // ... existing tools ...

    new_tool_name: tool({
      description: 'Clear description of what this tool does',
      parameters: z.object({
        projectId: z.string().describe('The project ID'),
        // Add more parameters with descriptions
        optionalParam: z.string().optional().describe('Optional parameter'),
      }),
      execute: async ({ projectId, optionalParam }) => {
        // 1. Validate inputs
        const actualProjectId = projectId ?? options.projectId;
        if (!actualProjectId) {
          throw new Error('Project ID is required');
        }

        // 2. Make API call
        const response = await options.managementApiClient.GET(
          '/v1/projects/{ref}/endpoint',
          {
            params: {
              path: { ref: actualProjectId },
              query: { /* query params */ },
            },
          }
        );

        // 3. Handle errors
        assertSuccess(response, 'Failed to do operation');

        // 4. Return result
        return response.data;
      },
    }),
  };
}
```

2. **Update server.ts if needed:**

If adding a new category of tools, import and register them in `server.ts`:

```typescript
// packages/mcp-server-supabase/src/server.ts
import { getNewCategoryTools } from './tools/new-category-tools.js';

// In tools() function:
Object.assign(
  tools,
  getNewCategoryTools({
    managementApiClient,
    projectId,
    // ... other options
  })
);
```

3. **Write tests:**

```typescript
// packages/mcp-server-supabase/src/tools/database-operation-tools.test.ts

describe('new_tool_name', () => {
  it('should successfully perform operation', async () => {
    // Arrange
    const server = createSupabaseMcpServer({...});

    // Act
    const result = await callTool(server, 'new_tool_name', {
      projectId: 'test-project',
    });

    // Assert
    expect(result).toMatchObject({...});
  });

  it('should handle errors gracefully', async () => {
    // Test error scenarios
  });
});
```

4. **Update documentation:**
   - Add tool to README.md tools list
   - Document parameters and return values
   - Add usage examples if complex

### Running Tests

```bash
# Run all tests
npm run test

# Run tests for specific package
npm run test --workspace @supabase/mcp-server-supabase

# Run specific test type
npm run test:unit
npm run test:integration
npm run test:e2e

# Run with coverage
npm run test:coverage
```

### Building and Publishing

```bash
# Build all packages
npm run build

# Build specific package
npm run build --workspace @supabase/mcp-server-supabase

# Test locally before publishing
npm link

# In another project:
npx /path/to/local/dist/stdio.js --access-token=xxx
```

### Debugging

**Local Development:**

```typescript
// Add debug logging
console.error('Debug info:', { variable }); // stderr in stdio transport

// Use debugger
debugger; // Works with Node.js --inspect flag
```

**Testing MCP Tools:**

```typescript
// Create test client
import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StreamTransport } from '@supabase/mcp-utils';

const clientTransport = new StreamTransport();
const serverTransport = new StreamTransport();

clientTransport.readable.pipeTo(serverTransport.writable);
serverTransport.readable.pipeTo(clientTransport.writable);

const client = new Client({ name: 'test', version: '1.0' }, { capabilities: {} });
const server = createSupabaseMcpServer({ /* options */ });

await server.connect(serverTransport);
await client.connect(clientTransport);

// Call tools
const result = await client.callTool({
  name: 'list_projects',
  arguments: {},
});
```

---

## Key Conventions

### File Naming

- **Source files:** `kebab-case.ts` (e.g., `database-operation-tools.ts`)
- **Test files:** `kebab-case.test.ts` (e.g., `server.test.ts`)
- **Type files:** `types.ts`, `types.d.ts`
- **Config files:** `kebab-case.config.ts` (e.g., `vitest.config.ts`)

### Code Style

**TypeScript:**
- Use explicit return types for public functions
- Prefer `const` over `let`
- Use `async/await` over promises
- Destructure parameters when possible

**Example:**
```typescript
// Good
export async function fetchProject(options: {
  projectId: string;
  client: ApiClient;
}): Promise<Project> {
  const { projectId, client } = options;
  const response = await client.GET('/projects/{id}', {
    params: { path: { id: projectId } }
  });
  return response.data;
}

// Avoid
export function fetchProject(projectId, client) {
  return client.GET('/projects/' + projectId).then(r => r.data);
}
```

### Error Handling

**Pattern:**
```typescript
// For API calls, use assertSuccess helper
const response = await apiClient.GET('/endpoint');
assertSuccess(response, 'User-friendly error message');
// response.data is now typed correctly

// For parameter validation
if (!requiredParam) {
  throw new Error('requiredParam is required when in X mode');
}

// For user-facing errors
throw new Error('Clear description of what went wrong and how to fix it');

// For internal errors
throw new Error(`Internal error: ${details}`);
```

### Zod Schema Patterns

```typescript
// Simple parameter
z.string().describe('The project ID')

// Optional parameter
z.string().optional().describe('Optional description')

// Parameter with default
z.string().default('default-value').describe('Description')

// Enum parameter
z.enum(['option1', 'option2']).describe('Choose one option')

// Array parameter
z.array(z.string()).describe('List of items')

// Nested object
z.object({
  name: z.string(),
  nested: z.object({
    value: z.number()
  })
}).describe('Complex object')

// Union types
z.union([z.string(), z.number()]).describe('String or number')
```

### Tool Descriptions

**Format:** Clear, concise, LLM-friendly descriptions.

**Good:**
```typescript
description: 'Lists all Supabase projects for the user. Use this to help discover the project ID of the project that the user is working on.'
```

**Bad:**
```typescript
description: 'Lists projects' // Too vague
description: 'This tool will list all of the Supabase projects...' // Too verbose
```

**Guidelines:**
- Start with action verb (Lists, Gets, Creates, Executes, etc.)
- Include what it operates on
- Add context for when to use it
- Mention key constraints or requirements

---

## Tool Implementation Patterns

### Pattern 1: Simple Query Tool

**Use Case:** Fetch data from API, no complex logic.

```typescript
list_projects: tool({
  description: 'Lists all Supabase projects for the user.',
  parameters: z.object({}),
  execute: async () => {
    const response = await managementApiClient.GET('/v1/projects');
    assertSuccess(response, 'Failed to fetch projects');
    return response.data;
  },
}),
```

### Pattern 2: Tool with Required Project Scope

**Use Case:** Operation on specific project, handle both scoped and unscoped modes.

```typescript
execute_sql: tool({
  description: 'Executes raw SQL in the database.',
  parameters: z.object({
    projectId: z.string().optional().describe('The project ID'),
    sql: z.string().describe('The SQL to execute'),
  }),
  execute: async ({ projectId, sql }) => {
    // Handle project scoping
    const actualProjectId = projectId ?? options.projectId;
    if (!actualProjectId) {
      throw new Error('projectId is required when server is not scoped to a project');
    }

    // Execute operation
    const response = await managementApiClient.POST(
      '/v1/projects/{ref}/database/query',
      {
        params: { path: { ref: actualProjectId } },
        body: { query: sql },
      }
    );

    assertSuccess(response, 'Failed to execute SQL');
    return response.data;
  },
}),
```

### Pattern 3: Tool with Conditional Logic

**Use Case:** Different behavior based on options or modes.

```typescript
execute_sql: tool({
  description: 'Executes raw SQL in the database.',
  parameters: z.object({
    projectId: z.string().optional(),
    sql: z.string(),
  }),
  execute: async ({ projectId, sql }) => {
    const actualProjectId = projectId ?? options.projectId;
    if (!actualProjectId) {
      throw new Error('projectId is required');
    }

    // Handle read-only mode
    const queryRole = options.readOnly ? 'readonly' : 'admin';

    const response = await managementApiClient.POST(
      '/v1/projects/{ref}/database/query',
      {
        params: { path: { ref: actualProjectId } },
        body: { query: sql, role: queryRole },
      }
    );

    assertSuccess(response, 'Failed to execute SQL');
    return response.data;
  },
}),
```

### Pattern 4: Tool with Multiple API Calls

**Use Case:** Complex operation requiring multiple API interactions.

```typescript
create_project: tool({
  description: 'Creates a new Supabase project.',
  parameters: z.object({
    organizationId: z.string(),
    name: z.string(),
    region: z.string().optional(),
  }),
  execute: async ({ organizationId, name, region }) => {
    // 1. Determine region if not provided
    const projectRegion = region ?? await getClosestRegion();

    // 2. Generate secure password
    const dbPassword = generatePassword();

    // 3. Create project
    const response = await managementApiClient.POST('/v1/projects', {
      body: {
        organization_id: organizationId,
        name,
        region: projectRegion,
        db_pass: dbPassword,
      },
    });

    assertSuccess(response, 'Failed to create project');

    // 4. Return result with additional info
    return {
      ...response.data,
      database_password: dbPassword,
    };
  },
}),
```

### Pattern 5: Tool with File Operations

**Use Case:** Tools that work with local files (Edge Functions).

```typescript
deploy_edge_function: tool({
  description: 'Deploys a new Edge Function to a Supabase project.',
  parameters: z.object({
    projectId: z.string().optional(),
    name: z.string(),
    code: z.string().describe('The Deno/TypeScript code'),
  }),
  execute: async ({ projectId, name, code }) => {
    const actualProjectId = projectId ?? options.projectId;
    if (!actualProjectId) {
      throw new Error('projectId is required');
    }

    // 1. Bundle code using eszip
    const bundle = await bundleEdgeFunction(code);

    // 2. Upload to Supabase
    const response = await managementApiClient.POST(
      '/v1/projects/{ref}/functions/{name}',
      {
        params: {
          path: { ref: actualProjectId, name },
        },
        body: {
          bundle,
        },
      }
    );

    assertSuccess(response, 'Failed to deploy Edge Function');
    return response.data;
  },
}),
```

---

## Testing Guidelines

### Test Structure

**Location:** Co-located with source files (`*.test.ts`)

**Framework:** Vitest with three project types:
- **unit**: Fast, isolated tests with mocks
- **integration**: Tests with real database (PGlite)
- **e2e**: End-to-end tests with real APIs

### Unit Test Example

```typescript
// src/util.test.ts
import { describe, it, expect } from 'vitest';
import { hashObject } from './util.js';

describe('hashObject', () => {
  it('should generate consistent hashes for same input', () => {
    const obj = { key: 'value' };
    expect(hashObject(obj)).toBe(hashObject(obj));
  });

  it('should generate different hashes for different inputs', () => {
    expect(hashObject({ a: 1 })).not.toBe(hashObject({ a: 2 }));
  });
});
```

### Integration Test Example

```typescript
// src/server.test.ts
import { describe, it, expect, beforeAll, afterAll } from 'vitest';
import { PGlite } from '@electric-sql/pglite';
import { createSupabaseMcpServer } from './server.js';

describe('database operations', () => {
  let db: PGlite;

  beforeAll(async () => {
    db = new PGlite();
    await db.query('CREATE TABLE users (id SERIAL PRIMARY KEY, name TEXT)');
  });

  afterAll(async () => {
    await db.close();
  });

  it('should list tables', async () => {
    const server = createSupabaseMcpServer({...});
    const result = await callTool(server, 'list_tables', {
      projectId: 'test',
      schemas: ['public'],
    });

    expect(result).toContainEqual(
      expect.objectContaining({ name: 'users' })
    );
  });
});
```

### E2E Test Example

```typescript
// src/tools/project-management-tools.test.ts
import { describe, it, expect } from 'vitest';
import { createSupabaseMcpServer } from '../server.js';

describe('project management e2e', () => {
  it('should list real projects', async () => {
    const server = createSupabaseMcpServer({
      platform: {
        accessToken: process.env.SUPABASE_ACCESS_TOKEN!,
      },
    });

    const result = await callTool(server, 'list_projects', {});

    expect(Array.isArray(result)).toBe(true);
    expect(result.length).toBeGreaterThan(0);
  });
});
```

### Mocking API Calls

```typescript
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  http.get('https://api.supabase.com/v1/projects', () => {
    return HttpResponse.json([
      { id: 'proj-1', name: 'Test Project' },
    ]);
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

### Test Naming Conventions

```typescript
describe('ComponentName', () => {
  describe('methodName', () => {
    it('should [expected behavior] when [condition]', () => {
      // Test implementation
    });

    it('should throw error when [invalid condition]', () => {
      // Test error handling
    });
  });
});
```

---

## Common Tasks

### Task 1: Update Management API Types

When Supabase Management API changes:

```bash
cd packages/mcp-server-supabase
npm run generate:management-api-types
```

This fetches the latest OpenAPI spec and regenerates TypeScript types.

**Files Modified:**
- `src/management-api/types.ts` (auto-generated)

**Review:** Check the diff to understand API changes.

### Task 2: Add New Region

**File:** `packages/mcp-server-supabase/src/regions.ts`

```typescript
export const AWS_REGION_CODES = [
  // ... existing regions
  'eu-north-2', // Add new region code
] as const;
```

### Task 3: Update Pricing

**File:** `packages/mcp-server-supabase/src/pricing.ts`

```typescript
export type Cost = {
  hourly: number;
  daily: number;
  monthly: number;
};

// Update pricing constants
const BRANCH_HOURLY_COST = 0.01344;
```

### Task 4: Add Custom Error Type

```typescript
// src/errors.ts (create if needed)
export class ProjectNotFoundError extends Error {
  constructor(projectId: string) {
    super(`Project ${projectId} not found`);
    this.name = 'ProjectNotFoundError';
  }
}

// Usage in tools
import { ProjectNotFoundError } from '../errors.js';

if (!project) {
  throw new ProjectNotFoundError(projectId);
}
```

### Task 5: Add CLI Flag

**File:** `packages/mcp-server-supabase/src/stdio.ts`

```typescript
// Parse arguments
const args = process.argv.slice(2);
const accessToken = getArg(args, '--access-token')
  ?? process.env.SUPABASE_ACCESS_TOKEN;
const projectRef = getArg(args, '--project-ref');
const readOnly = args.includes('--read-only');
const newFlag = args.includes('--new-flag'); // Add new flag

// Pass to server
const server = createSupabaseMcpServer({
  platform: { accessToken },
  projectId: projectRef,
  readOnly,
  newOption: newFlag, // Add to options
});
```

### Task 6: Debug Tool Execution

Add logging to understand tool behavior:

```typescript
execute: async (params) => {
  console.error('[DEBUG] Tool params:', JSON.stringify(params, null, 2));

  const result = await someOperation(params);

  console.error('[DEBUG] Tool result:', JSON.stringify(result, null, 2));

  return result;
}
```

---

## Troubleshooting

### Issue: "vitest: not found"

**Cause:** Dependencies not installed or not in PATH.

**Solution:**
```bash
npm install --ignore-scripts
```

### Issue: "libpg-query" installation fails on MacOS

**Cause:** Native dependency compilation issue on recent MacOS.

**Solution:**
```bash
npm install --ignore-scripts
```

This skips post-install scripts for problematic dependencies.

### Issue: Tests timeout

**Cause:** PGlite initialization can be slow.

**Solution:** Increase timeout in `vitest.config.ts`:
```typescript
export default defineConfig({
  test: {
    testTimeout: 60_000, // Increase from 30s to 60s
  },
});
```

### Issue: "Project ID is required" error

**Cause:** Tool called without project ID in non-scoped mode.

**Solution:** Either:
1. Pass `projectId` parameter to the tool
2. Start server with `--project-ref` flag
3. Update tool to handle this case better

### Issue: API rate limiting

**Cause:** Too many requests to Supabase Management API.

**Solution:**
- Use mocks in tests instead of real API
- Implement request caching
- Add retry logic with exponential backoff

### Issue: Type errors after API update

**Cause:** OpenAPI types out of sync with implementation.

**Solution:**
```bash
npm run generate:management-api-types
```

Then update code to match new types.

### Issue: Edge function deployment fails on Windows

**Cause:** Path separator differences (`\` vs `/`).

**Solution:** Use `path.posix.join()` for URL paths:
```typescript
import path from 'path';
const urlPath = path.posix.join('functions', functionName);
```

---

## Best Practices

### 1. Always Use Zod for Parameter Validation

**Why:** Type safety, automatic validation, great error messages.

```typescript
// Good
parameters: z.object({
  id: z.string().min(1).describe('Project ID'),
  count: z.number().int().positive().optional(),
})

// Bad - runtime validation is error-prone
execute: async ({ id, count }) => {
  if (typeof id !== 'string' || !id) {
    throw new Error('Invalid id');
  }
  // ... more manual validation
}
```

### 2. Write Descriptive Tool Descriptions

**Why:** LLMs use these to decide when to call tools.

```typescript
// Good - specific and informative
description: 'Lists all tables within the specified schemas. Returns table names, schema names, and row counts. Use this to explore the database structure before querying.'

// Bad - too vague
description: 'Lists tables'
```

### 3. Handle Both Scoped and Unscoped Modes

**Why:** Server can run in project-scoped or account-wide mode.

```typescript
// Good - handles both modes
execute: async ({ projectId }) => {
  const actualProjectId = projectId ?? options.projectId;
  if (!actualProjectId) {
    throw new Error('projectId is required when server is not scoped to a project. Use --project-ref flag or pass projectId parameter.');
  }
  // ...
}
```

### 4. Use assertSuccess for API Calls

**Why:** Consistent error handling and type narrowing.

```typescript
// Good
const response = await apiClient.GET('/endpoint');
assertSuccess(response, 'Failed to fetch data');
// response.data is correctly typed here

// Bad - manual error handling
if (response.error) {
  throw new Error('Failed');
}
```

### 5. Test Error Cases

**Why:** Tools should fail gracefully with helpful messages.

```typescript
it('should throw clear error when project not found', async () => {
  await expect(
    callTool(server, 'get_project', { id: 'nonexistent' })
  ).rejects.toThrow('Project nonexistent not found');
});
```

### 6. Keep Tools Focused

**Why:** Single responsibility makes tools predictable and testable.

```typescript
// Good - focused tools
list_tables: tool({ ... })  // Just lists tables
execute_sql: tool({ ... })  // Just executes SQL

// Bad - doing too much
manage_database: tool({ ... })  // Lists, creates, updates, deletes?
```

### 7. Document Complex Logic

**Why:** Future maintainers (AI and human) need context.

```typescript
// Good
// Edge functions must be bundled with eszip format for Supabase.
// We use @deno/eszip to create a bundle compatible with Deno Deploy.
// The bundle includes all imports and is self-contained.
const bundle = await createEszip(code);

// Bad
const bundle = await createEszip(code); // No context
```

### 8. Use TypeScript Strictly

**Why:** Catch errors at compile time, not runtime.

```typescript
// Good
function processProject(project: Project): string {
  return project.name;
}

// Bad
function processProject(project: any) {
  return project.name; // What if name doesn't exist?
}
```

### 9. Prefer Async/Await

**Why:** Cleaner error handling and more readable code.

```typescript
// Good
try {
  const result = await operation();
  return result;
} catch (error) {
  throw new Error(`Operation failed: ${error.message}`);
}

// Avoid
return operation()
  .then(result => result)
  .catch(error => { throw new Error(...) });
```

### 10. Version Control Tool Changes Carefully

**Why:** Pre-1.0, but should minimize breaking changes.

**When adding parameters:**
- Make them optional if possible
- Provide sensible defaults
- Document in changelog

**When removing parameters:**
- Deprecate first with warnings
- Remove in next version
- Update documentation

---

## Anti-Patterns

### ❌ Don't Ignore Errors

```typescript
// Bad
try {
  await operation();
} catch (error) {
  // Silent failure - user has no idea what went wrong
}

// Good
try {
  await operation();
} catch (error) {
  throw new Error(`Failed to perform operation: ${error.message}`);
}
```

### ❌ Don't Use Generic Error Messages

```typescript
// Bad
throw new Error('Something went wrong');

// Good
throw new Error('Failed to create project: organization not found');
```

### ❌ Don't Hardcode Values

```typescript
// Bad
const apiUrl = 'https://api.supabase.com';

// Good
const apiUrl = options.platform.apiUrl ?? 'https://api.supabase.com';
```

### ❌ Don't Mix Concerns

```typescript
// Bad - tool does validation, business logic, AND formatting
execute: async (params) => {
  if (!params.id) throw new Error('Invalid');
  const data = await api.get(params.id);
  return formatAsMarkdown(data);
}

// Good - separate concerns
execute: async ({ id }) => {  // Validation by Zod
  const data = await fetchProject(id);  // Business logic in function
  return data;  // Let caller format if needed
}
```

### ❌ Don't Skip Tests

```typescript
// Bad - "I'll add tests later"
export function complexLogic(params) {
  // 100 lines of untested code
}

// Good - test as you go
describe('complexLogic', () => {
  it('should handle basic case', () => { ... });
  it('should handle edge cases', () => { ... });
  it('should throw on invalid input', () => { ... });
});
```

### ❌ Don't Couple to Implementation Details

```typescript
// Bad - tightly coupled to API response structure
const projectName = response.data.result.items[0].attributes.name;

// Good - use typed interfaces
interface Project {
  name: string;
}
const project: Project = response.data;
const projectName = project.name;
```

### ❌ Don't Leak Sensitive Information

```typescript
// Bad - logs access token
console.error('Using token:', accessToken);

// Bad - returns password in error
throw new Error(`Failed to connect with password ${dbPassword}`);

// Good - sanitize logs
console.error('Using token:', accessToken.substring(0, 10) + '...');
throw new Error('Failed to connect: authentication error');
```

### ❌ Don't Assume Environment

```typescript
// Bad - assumes Node.js environment
const fs = require('fs');

// Bad - assumes specific OS
const path = 'C:\\Users\\data';

// Good - check environment or use abstractions
import { readFile } from 'fs/promises'; // Works in Node
import path from 'path'; // Cross-platform paths
```

---

## Working with This Codebase as an AI

### Understanding Context

When asked to work on this codebase:

1. **Read UPDATES.md first** - Understand current state
2. **Check recent commits** - See what's changed recently
3. **Review relevant tool files** - Understand existing patterns
4. **Check tests** - See how features are tested

### Making Changes

When modifying code:

1. **Follow existing patterns** - Don't reinvent the wheel
2. **Update tests** - Keep test coverage high
3. **Update documentation** - README, this file, inline comments
4. **Check TypeScript** - Ensure no type errors
5. **Run tests locally** - Verify nothing broke

### Suggesting Improvements

When proposing changes:

1. **Explain rationale** - Why is this better?
2. **Consider impact** - Breaking changes? Migration path?
3. **Provide examples** - Show before/after code
4. **Think about users** - How does this affect LLMs using the tools?

### Asking for Clarification

If something is unclear:

1. **Check this guide** - Answer might be here
2. **Review existing code** - See how it's done elsewhere
3. **Ask specific questions** - "How should X handle Y scenario?"
4. **Propose options** - "Should we do A or B? Here are tradeoffs..."

---

## Quick Reference

### Key Commands

```bash
# Setup
npm install --ignore-scripts
npm run build

# Testing
npm run test
npm run test:coverage
npm run test:unit
npm run test:e2e

# Development
npm run build --workspace @supabase/mcp-server-supabase
npm run test --workspace @supabase/mcp-server-supabase

# Update API types
cd packages/mcp-server-supabase
npm run generate:management-api-types
```

### Important Files

| File | Purpose |
|------|---------|
| `packages/mcp-server-supabase/src/server.ts` | Main server setup |
| `packages/mcp-server-supabase/src/tools/*.ts` | Tool implementations |
| `packages/mcp-utils/src/server.ts` | Core MCP server logic |
| `packages/mcp-utils/src/types.ts` | Shared type definitions |
| `packages/mcp-server-supabase/src/management-api/` | API client |
| `packages/mcp-server-supabase/vitest.config.ts` | Test configuration |

### Tool Categories

| Category | File | Examples |
|----------|------|----------|
| Project Management | `project-management-tools.ts` | list_projects, create_project |
| Database Operations | `database-operation-tools.ts` | execute_sql, list_tables |
| Edge Functions | `edge-function-tools.ts` | deploy_edge_function |
| Branching | `branching-tools.ts` | create_branch, merge_branch |
| Development | `development-tools.ts` | generate_typescript_types |
| Debugging | `debugging-tools.ts` | get_logs |

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-11-17 | Initial CLAUDE.md creation |

---

## Questions?

If this guide doesn't answer your question:

1. Check the [UPDATES.md](./UPDATES.md) for current status
2. Review the [README.md](./README.md) for user-facing docs
3. Look at recent commits for context
4. Open an issue on GitHub with specific questions

---

**Remember:** This codebase is pre-1.0, so expect some rough edges. When in doubt, follow existing patterns and ask for clarification. Good luck! 🚀
