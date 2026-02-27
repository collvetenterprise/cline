# CLAUDE.md — Cline Codebase Guide for AI Assistants

This document provides a comprehensive reference for AI assistants working in the Cline codebase. It covers project structure, development workflows, code conventions, and key patterns.

---

## Project Overview

**Cline** is an autonomous coding agent delivered as a VSCode extension (`claude-dev` package ID). It also ships as a standalone CLI (`cline` binary written in Go). The extension uses AI models (Anthropic Claude, OpenRouter, AWS Bedrock, Gemini, etc.) to create/edit files, run terminal commands, control a browser, and more — always with user approval at each step.

- **Version**: 3.34.0 (as of this document)
- **License**: Apache-2.0
- **Publisher**: saoudrizwan (VS Marketplace)
- **Homepage**: https://cline.bot
- **VSCode minimum**: ^1.84.0
- **Extension entry point**: `dist/extension.js` (compiled from `src/extension.ts`)

---

## Repository Layout

```
cline/
├── src/                    # Core extension TypeScript source
│   ├── extension.ts        # Extension activation entry point
│   ├── common.ts           # Shared initialization helpers
│   ├── registry.ts         # Extension command/config registry
│   ├── api/                # AI provider integrations
│   │   └── providers/      # Per-provider handler implementations
│   ├── core/               # Main extension logic
│   │   ├── webview/        # WebviewProvider — manages webview lifecycle
│   │   ├── controller/     # Controller — state management & message handling
│   │   ├── task/           # Task — AI request execution & tool running
│   │   ├── context/        # Context tracking utilities
│   │   ├── hooks/          # Hook system (pre/post tool execution)
│   │   ├── mentions/       # @-mention parsing
│   │   ├── prompts/        # System prompt construction
│   │   ├── storage/        # Persistent state helpers
│   │   ├── slash-commands/ # Slash command definitions
│   │   ├── ignore/         # .clineignore support
│   │   └── workspace/      # Workspace resolution
│   ├── hosts/              # Host-specific adapters
│   │   ├── vscode/         # VSCode-specific implementations
│   │   └── external/       # External host bridge (gRPC)
│   ├── integrations/       # Tool integrations
│   │   ├── terminal/       # Terminal management
│   │   ├── editor/         # Editor diff views
│   │   ├── checkpoints/    # Git-based checkpoint system
│   │   ├── browser/        # Puppeteer browser automation
│   │   ├── diagnostics/    # VSCode diagnostics integration
│   │   └── misc/           # File reading, ripgrep, etc.
│   ├── services/           # Supporting services
│   │   ├── auth/           # WorkOS authentication
│   │   ├── mcp/            # MCP server management (McpHub)
│   │   ├── telemetry/      # PostHog analytics
│   │   ├── logging/        # Logger utility
│   │   ├── browser/        # Browser session service
│   │   ├── tree-sitter/    # Code parsing
│   │   └── feature-flags/  # Remote config / feature flags
│   ├── shared/             # Types shared between extension and webview
│   │   ├── proto/          # Generated protobuf TypeScript types
│   │   ├── ExtensionMessage.ts  # Extension→Webview message types
│   │   ├── WebviewMessage.ts    # Webview→Extension message types
│   │   └── api.ts          # API configuration types
│   ├── generated/          # Auto-generated protobuf code (do not edit)
│   ├── packages/           # Internal shared packages
│   ├── dev/                # Dev tooling (Biome plugins, grit transforms)
│   └── utils/              # General utilities
├── webview-ui/             # React-based UI (Vite + TypeScript)
│   └── src/
│       ├── App.tsx          # Root React component
│       ├── context/         # ExtensionStateContext (webview state)
│       ├── components/      # UI components
│       ├── services/        # gRPC client-side services
│       └── hooks/           # Custom React hooks
├── proto/                  # Protobuf service definitions
│   ├── cline/              # Core service protos
│   └── host/               # Host bridge protos
├── cli/                    # Standalone CLI (Go)
│   ├── cmd/                # CLI command definitions
│   └── pkg/                # CLI packages
├── evals/                  # Evaluation framework
├── testing-platform/       # Internal testing infrastructure
├── scripts/                # Build and utility scripts
├── docs/                   # Documentation site
├── .clinerules/            # Cline-specific workflow rules
│   ├── cline-overview.md   # Architecture overview (detailed)
│   ├── protobuf-development.md  # Protobuf workflow guide
│   └── workflows/          # Release and PR workflow docs
└── .changeset/             # Changeset versioning files
```

---

## Architecture

The extension follows a strict three-layer hierarchy:

```
src/extension.ts (activation)
  └── WebviewProvider  (src/core/webview/index.ts)
        └── Controller (src/core/controller/index.ts)
              └── Task (src/core/task/index.ts)
```

### WebviewProvider
- Manages webview lifecycle (create, show, hide, dispose)
- Hosts both sidebar panel and tab panel webviews
- Sets up bidirectional `postMessage` communication with the React UI
- Supports Hot Module Replacement (HMR) in development

### Controller
- **Single source of truth** for extension state
- Manages VSCode global state, workspace state, and secrets storage
- Handles all messages coming from the webview
- Coordinates task creation, resumption, and cancellation
- Manages MCP server connections via `McpHub`
- Handles user authentication via `AuthService`

### Task
- Created per user-initiated task; runs the AI request/response loop
- Calls AI providers, parses assistant messages, executes tools
- Manages context window, conversation truncation, and token tracking
- Implements checkpoint system (Git-based) for file-change rollback
- Handles Plan/Act mode switching

### Webview (React)
- Lives in `webview-ui/`; built with Vite
- `ExtensionStateContext` (`webview-ui/src/context/ExtensionStateContext.tsx`) is the single source of webview state
- Communicates with the extension via `vscode.postMessage` / `window.addEventListener('message')`
- Also uses a gRPC-over-webview-bridge (`webview-ui/src/services/grpc-client-base.ts`) for typed RPC calls

### Communication Protocols
There are two communication channels:
1. **Legacy postMessage** — `ExtensionMessage` / `WebviewMessage` types in `src/shared/`
2. **gRPC/Protobuf** — typed RPCs defined in `proto/`, generated code in `src/generated/` and `src/shared/proto/`

New features should prefer the gRPC/Protobuf approach (see [Protobuf Development Workflow](#protobuf-development-workflow)).

---

## Build System

The project uses **esbuild** for bundling the extension and **Vite** for the webview.

### Key npm Scripts

| Script | Purpose |
|--------|---------|
| `npm run install:all` | Install all dependencies (root + webview-ui) |
| `npm run compile` | Type-check + lint + bundle extension (dev) |
| `npm run package` | Full production build (extension + webview) |
| `npm run watch` | Watch mode for development |
| `npm run build:webview` | Build the webview UI |
| `npm run dev:webview` | Dev server for webview (HMR) |
| `npm run protos` | Compile `.proto` files → TypeScript in `src/generated/` |
| `npm run check-types` | TypeScript type-check (runs `protos` first) |
| `npm run lint` | Biome lint check |
| `npm run format` | Biome format (changed files) |
| `npm run format:fix` | Biome format + fix (changed files) |
| `npm run fix:all` | Biome check + fix all files |
| `npm run ci:check-all` | Types + lint + format (parallel, used in CI) |
| `npm run changeset` | Create a new changeset entry |
| `npm run test` | Run unit + integration tests |
| `npm run test:unit` | Mocha unit tests only |
| `npm run test:integration` | VSCode integration tests |
| `npm run test:e2e` | Full E2E tests with Playwright |
| `npm run e2e` | Run E2E tests without rebuilding |

### Local Development
1. `npm run install:all` — install dependencies
2. Press **F5** in VSCode (or Run → Start Debugging) to launch a new Extension Development Host window
3. The extension auto-reloads when you save files (watch mode)

---

## Code Conventions

### Language & Tooling
- **TypeScript** (strict mode, `target: es2022`)
- **Biome** for linting and formatting (replaces ESLint + Prettier)
  - Indent: **tabs**, width 4
  - Line width: 130
  - Semicolons: as needed (omit when possible)
  - Trailing commas: always
  - Arrow parens: always
  - Quote style: double for JSX attributes
- **Husky** + **lint-staged**: auto-formats staged files on commit

### Path Aliases (tsconfig.json)
Use these instead of deep relative imports in `src/`:

| Alias | Resolves to |
|-------|-------------|
| `@/*` | `src/*` |
| `@api/*` | `src/core/api/*` |
| `@core/*` | `src/core/*` |
| `@generated/*` | `src/generated/*` |
| `@hosts/*` | `src/hosts/*` |
| `@integrations/*` | `src/integrations/*` |
| `@packages/*` | `src/packages/*` |
| `@services/*` | `src/services/*` |
| `@shared/*` | `src/shared/*` |
| `@utils/*` | `src/utils/*` |

### Naming Conventions
- **Files**: `camelCase.ts` for most files, `PascalCase.ts` for classes
- **Classes**: `PascalCase`
- **Functions/methods**: `camelCase`
- **Protobuf services**: `PascalCaseService`
- **Protobuf RPCs**: `camelCase`
- **Protobuf messages**: `PascalCase`

### VSCode API Usage
- Most non-VSCode-host files should NOT import VSCode APIs directly
- VSCode-specific code belongs in `src/hosts/vscode/`
- The `src/dev/grit/vscode-api.grit` Biome plugin enforces this for non-host files

### State Management Rules
- **Core extension state**: All persistent state goes through the `Controller`
- **Secrets** (API keys): Use `vscode.SecretStorage` via Controller methods
- **Global settings**: Use `vscode.Memento` (global state)
- **Workspace-specific data**: Use `vscode.Memento` (workspace state)
- **Never** store sensitive data in workspace state or regular files

---

## Protobuf Development Workflow

New extension↔webview communication should use the gRPC/Protobuf system.

### 4-Step Process

**1. Define the RPC** in `proto/cline/<feature>.proto`:
```proto
service UiService {
  rpc scrollToSettings(StringRequest) returns (KeyValuePair);
}
```

**2. Compile**: `npm run protos`
- Outputs to `src/generated/` and `src/shared/proto/`
- Never edit generated files manually

**3. Implement backend handler** in `src/core/controller/<service>/<rpcName>.ts`:
```typescript
export async function scrollToSettings(controller: Controller, request: StringRequest): Promise<KeyValuePair> {
  return KeyValuePair.create({ key: "scrollToSettings", value: request.value || "" })
}
```

**4. Call from webview** using the generated gRPC client:
```typescript
import { UiServiceClient } from "../../../services/grpc"
await UiServiceClient.scrollToSettings(StringRequest.create({ value: "browser" }))
```

### Proto Design Principles
- Use `proto/common.proto` shared types (`StringRequest`, `Empty`, `Int64Request`) for simple values
- Define custom messages for complex data
- Use `stream` keyword for server-to-client streaming responses
- Each feature domain gets its own `.proto` file

---

## Testing

### Test Structure
- **Unit tests**: `src/**/__tests__/` — run with Mocha (`tsconfig.unit-test.json`)
- **Integration tests**: `src/test/` — run with `@vscode/test-electron` (requires a VSCode instance)
- **E2E tests**: `src/test/e2e/` — Playwright tests that spin up a real VSCode with the extension
- **Webview tests**: `webview-ui/src/**/*.test.*` — Vitest

### Running Tests
```bash
npm run test:unit          # Fast Mocha unit tests
npm run test:integration   # VSCode integration tests (needs display)
npm run test:e2e           # Full E2E (builds VSIX, installs Playwright)
npm run e2e                # E2E without rebuilding
```

### Linux E2E Requirements
The following system libraries are needed on Linux for VSCode tests:
`dbus`, `libasound2`, `libatk-bridge2.0-0`, `libatk1.0-0`, `libdrm2`, `libgbm1`, `libgtk-3-0`, `libnss3`, `libx11-xcb1`, `libxcomposite1`, `libxdamage1`, `libxfixes3`, `libxkbfile1`, `libxrandr2`, `xvfb`

### Writing Tests
- E2E tests use the `e2e` fixture for single-root workspaces or `e2eMultiRoot` for multi-root
- Follow patterns in `auth.test.ts`, `chat.test.ts`, `diff.test.ts`, `editor.test.ts`
- A mock API server is available for backend testing

---

## API Provider System

Providers live in `src/api/providers/`. Each implements a common interface and handles one AI service:

| Provider | Notes |
|----------|-------|
| Anthropic | Direct Claude API integration |
| OpenRouter | Meta-provider for many models |
| AWS Bedrock | Amazon AI services |
| Google Gemini / Vertex AI | Google's AI models |
| Mistral | Mistral AI |
| Cerebras | High-performance inference |
| Ollama | Local model hosting |
| LM Studio | Local model hosting |
| VSCode LM | Built-in VSCode language models |
| SAP AI | SAP AI services |
| Dify | Dify.ai integration |

### Adding a New Provider
1. Create `src/api/providers/<name>.ts` implementing the provider interface
2. Add the provider type to `src/shared/api.ts`
3. Register it in the API factory (`src/api/index.ts`)
4. Add UI configuration in the webview settings components

---

## MCP (Model Context Protocol) Integration

- **McpHub** (`src/services/mcp/McpHub.ts`): Central manager for all MCP server connections
- Supports **Stdio** (command-line) and **SSE** (HTTP) server types
- Settings stored in a JSON config file (separate from VSCode settings)
- Tools discovered at connection time; exposed to the AI during task execution
- Auto-approval rules can be configured per tool

---

## Key Features & Subsystems

### Plan/Act Mode
- **Plan mode**: AI uses `plan_mode_respond` tool to discuss/plan without executing
- **Act mode**: AI has access to all execution tools (file edit, terminal, browser, etc.)
- Each mode can use a different AI model
- Mode state stored in `chatSettings.mode` via Controller

### Checkpoint System
- Git-based file change tracking per task (`src/integrations/checkpoints/`)
- Checkpoints created after tool executions
- Users can restore workspace to any checkpoint

### Context Window Management
- `ContextManager` (`src/core/task/`) tracks token usage per request
- Proactively truncates conversation history when approaching model limits
- Preserves original task message and user-assistant structure when truncating
- Model-specific buffer sizes: 64K for DeepSeek, 128K for most, 200K for Claude

### .clineignore
- Like `.gitignore` but for Cline's file access
- Respected by all file read/write tools
- Implemented in `src/core/ignore/`

### Hooks System
- Pre/post-tool-execution hooks (`src/core/hooks/`)
- Configurable via `.clinerules/hooks/`

---

## Release Process

Cline uses **Changesets** for versioning.

### Creating a Changeset (required for user-facing changes)
```bash
npm run changeset
# Choose: major (breaking) | minor (new feature) | patch (bug fix)
# Write a description
```
Commit the generated `.changeset/*.md` file alongside your changes.

### Release Workflow
- Merging changesets to `main` auto-creates a "Changeset version bump" PR on branch `changeset-release/main`
- See `.clinerules/workflows/extension-release.md` for the full release process including changelog curation and announcement component updates
- Releases publish to VS Marketplace and OVSX

### Commit Message Format
Use conventional commits:
```
feat: add new feature
fix: resolve bug (#1234)
docs: update documentation
refactor: clean up controller
test: add E2E test for auth
```

---

## Important Files Reference

| File | Purpose |
|------|---------|
| `src/extension.ts` | Extension activation; registers commands and webview |
| `src/common.ts` | Shared initialization (used by VSCode and standalone hosts) |
| `src/registry.ts` | Extension command/config registration info |
| `src/core/webview/index.ts` | WebviewProvider class |
| `src/core/controller/index.ts` | Controller class (state management) |
| `src/core/task/index.ts` | Task class (AI execution loop) |
| `src/core/task/ToolExecutor.ts` | Tool dispatch and execution |
| `src/core/controller/grpc-handler.ts` | gRPC message routing for controller |
| `src/shared/ExtensionMessage.ts` | Extension→Webview message types (legacy) |
| `src/shared/WebviewMessage.ts` | Webview→Extension message types (legacy) |
| `src/shared/api.ts` | API configuration type definitions |
| `webview-ui/src/context/ExtensionStateContext.tsx` | Webview state management |
| `webview-ui/src/App.tsx` | Root React component |
| `proto/cline/` | Protobuf service definitions |
| `src/generated/` | Auto-generated protobuf code (never edit) |
| `biome.jsonc` | Linter + formatter configuration |
| `esbuild.mjs` | Bundle configuration |
| `playwright.config.ts` | E2E test configuration |

---

## Development Tips

1. **After editing `.proto` files**, always run `npm run protos` before type-checking
2. **Do not edit** anything in `src/generated/` — it is auto-generated
3. **Format before committing**: `npm run format:fix` (or it runs automatically via husky)
4. **Type-check**: `npm run check-types` (also runs `protos` first)
5. **Adding VSCode API calls**: only in `src/hosts/vscode/` or `src/extension.ts`
6. **New API providers**: follow the pattern in existing `src/api/providers/` files
7. **New gRPC endpoints**: follow the 4-step protobuf workflow above
8. **Webview UI**: uses HeroUI (formerly NextUI), Tailwind CSS, Framer Motion
9. **The `webview-ui/` directory** has its own `package.json` and `node_modules`; run `npm install` inside it separately, or use `npm run install:all` from root
10. **Biome** enforces `noUnusedImports` as an error; remove unused imports
