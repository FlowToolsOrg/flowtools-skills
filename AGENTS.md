# Flowtools Skills - AI Agent Guidelines

## Overview

This repository provides skills and references for AI agents developing Flow Tools plugins. Use these guidelines to effectively leverage the available resources.

## Repository Structure

```text
skills/               # Reusable skill templates
  flowtools-add-cli/            # Add CLI compatibility to plugins
  flowtools-description-to-plugin/  # Convert descriptions to plugin implementations
```

## How to Use This Repository

### Step 1: Understand Flow Tool

Flow Tools is a plugin-driven utility platform with:

- **Plugin Types**: `app` (persistent UI) and `tool` (instant execution)
- **Capability System**: Permission-based access to storage, network, clipboard, etc.
- **Single React Tree**: All plugins share one React instance
- **Namespaced Isolation**: Each plugin has isolated storage and database access

### Step 2: Follow Coding Conventions

- TypeScript strict mode, avoid `any`
- Formatting: 2 spaces, single quotes, no semicolons, max width 80
- Linting: `oxlint` - fix all warnings before completion
- Plugin IDs and command IDs: kebab-case
- File names: lowercase modules, PascalCase React components

### Step 3: Use Skills for Common Tasks

Load appropriate skills based on your development task:

- **`flowtools-add-cli`**: When you need to make an existing plugin callable via CLI
- **`flowtools-description-to-plugin`**: When converting natural language requirements into plugin code

### Step 4: Follow Plugin Development Patterns

#### App Plugin (with UI + CLI)

```tsx
import { definePlugin, useCapability } from '@flowtools/sdk'
import { result } from '@flowtools/sdk/result'
import { z } from 'zod'

const inputSchema = z.object({
  initial: z.string().default('').describe('Initial value'),
})

export default definePlugin({
  type: 'app',
  meta: {
    id: 'my-plugin',
    name: 'My Plugin',
    version: '0.1.0',
    permissions: ['storage'],
  },
  inputSchema,
  async run(_ctx, input) {
    return result.json({ received: input.initial })
  },
  setup() {
    return function Panel() {
      const { storage } = useCapability()
      return <button onClick={() => storage.set('key', 'value')}>Save</button>
    }
  },
})
```

#### Tool Plugin (headless)

```ts
import { definePlugin } from '@flowtools/sdk'
import { result } from '@flowtools/sdk/result'
import { z } from 'zod'

const inputSchema = z.object({
  text: z.string().describe('Input text'),
})

export default definePlugin({
  type: 'tool',
  meta: {
    id: 'word-counter',
    name: 'Word Counter',
    version: '0.1.0',
    permissions: [],
  },
  inputSchema,
  async run(_ctx, input) {
    const words = input.text.trim().split(/\s+/).length
    return result.json({ words })
  },
})
```

## Development Workflow

### 1. Create Plugin Structure

```text
plugins/
  plugin-my-feature/
    index.tsx        # or index.ts for tool plugins
```

### 2. Implement Plugin

- Use `definePlugin()` from `@flowtools/sdk`
- Declare `inputSchema` with Zod for CLI compatibility
- Return `result.*` structured responses from `run()`
- For app plugins, use `useCapability()` to access runtime capabilities

### 3. Test Plugin

From repository root:

```bash
# Type checking
bun run check-types

# Linting
bun run lint

# CLI testing
bun run packages/cli/src/cli.ts run plugin-my-plugin --input '{"key":"value"}'
```

### 4. Validate Requirements

- [ ] Plugin ID is kebab-case and unique
- [ ] `inputSchema` declared for CLI compatibility
- [ ] `run()` returns `result.*` structured responses
- [ ] Permissions minimized to required set
- [ ] No direct access to Tauri/Node APIs
- [ ] All capabilities accessed through runtime context

## Key Concepts

### Plugin Types

- **`app`**: Persistent UI panel (`setup()` returns React component), optionally with `run()` for CLI/headless invocation
- **`tool`**: Instant execution (`run(ctx, input)`), no UI dependency

### Input Schema

Use Zod `z.object({...})` for:

- CLI auto-generated flags
- Runtime input validation
- TypeScript type inference
- JSON Schema generation

### Result Helpers

Return structured results from `run()`:

- `result.text(string)` - Plain text
- `result.json(value)` - JSON data
- `result.table(columns, rows)` - Table format
- `result.open(target)` - Open link/file
- `result.multi(items)` - Multiple results

### Capabilities

Access through runtime context or hooks:

| Permission | Capability | Web Behavior |
|------------|------------|--------------|
| `storage` | `useStorage()` | Namespaced localStorage + zustand adapter |
| `network` | `useRequest()` | Browser fetch API |
| `clipboard` | `useClipboard()` | Browser clipboard API |
| `notification` | `useNotification()` | Notification API with toast fallback |
| `fs` | `useFS()` | Simulated file read/write on localStorage |
| `db` | `useDB()` | Not supported in web runtime |
| `native` | `useNative()` | Not supported in web runtime |

## Quality Gates

Before completing a task, ensure:

1. `bun run lint` passes
2. `bun run check-types` passes
3. Plugin renders/execute correctly
4. Permissions match actual capability usage
5. CLI invocation works: `bun run packages/cli/src/cli.ts run <plugin-id> --format text`

## Common Errors

### MissingCapabilityError

**Cause**: Using a capability not declared in `meta.permissions`
**Fix**: Add required permission or remove capability usage

### MissingRuntimeContextError

**Cause**: Using SDK hooks outside Flow Tools runtime provider
**Fix**: Ensure plugin is rendered through host (e.g., `renderWebAppPlugin(plugin)`)
