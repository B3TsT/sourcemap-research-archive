# Source Map Reconstruction Archive

> **Educational & Research Purposes Only — Non-Commercial — No Rights Claimed**

This repository contains a full reconstruction of the original TypeScript source code for
`@anthropic-ai/claude-code` version **2.1.88**, recovered entirely from the publicly
distributed `cli.js.map` source map file included in the official npm package.

---

## Purpose

- **Preservation of knowledge** — Ensure the source code is available for study,
  analysis, and understanding of how a modern AI-powered CLI tool is architected.
- **Educational research** — Allow developers, researchers, and students to learn
  from real-world patterns in large-scale TypeScript/React CLI applications.
- **Security auditing** — Enable independent security researchers to review the code
  for vulnerabilities, data-handling practices, and privacy concerns.
- **Interoperability** — Help the open-source community understand the tool's internals
  for building compatible tools, plugins, and integrations.
- **Non-commercial** — This repository generates no revenue and exists solely for
  educational and analytical purposes.

---

## Disclaimer & Legal Notice

- **This repository is NOT affiliated with, endorsed by, or connected to Anthropic, Inc.
  in any way.**
- All original source code, trademarks, and intellectual property belong to
  **Anthropic, Inc.** (https://www.anthropic.com).
- The code was reconstructed from a **publicly distributed source map** file
  (`cli.js.map`) that Anthropic chose to include in the npm package
  `@anthropic-ai/claude-code@2.1.88`. Source maps are intentionally published to aid
  debugging and are publicly accessible to anyone who installs the package.
- No proprietary secrets were reverse-engineered, decompiled, or obtained through
  unauthorized access. The source map is a standard, publicly available artifact.
- This reconstruction respects Anthropic's copyright. If Anthropic requests removal,
  this repository will be taken down immediately.
- **License:** The original code is licensed under Anthropic's terms. This reconstruction
  does not grant any additional rights beyond what the original license permits.

---

## Reconstruction Process (Step-by-Step)

### Step 1 — Clone the GitHub Repository

```bash
git clone https://github.com/anthropics/claude-code.git
```

The public GitHub repository for Claude Code was cloned. Upon inspection, it was found to
contain **only documentation, examples, plugins, and scripts** — no actual source code
or source maps are present in the repository.

### Step 2 — Search Git History for Source Maps

```bash
git log --all --diff-filter=A --name-only -- "*.js.map"
git log --all --name-only -- "*.map"
```

The entire git history (all branches and tags) was searched for any `.map` files.
**No source map files were ever committed** to the GitHub repository. This confirmed that
the source code was never publicly available through GitHub.

### Step 3 — Identify the npm Package as the Source

Since the code is distributed as a compiled npm package (`@anthropic-ai/claude-code`),
the npm registry was queried to list all published versions:

```bash
npm view @anthropic-ai/claude-code versions --json
```

Over **300 versions** were identified, ranging from `0.2.9` to `2.1.88`.

### Step 4 — Systematic Version Scan for Source Maps

Each version was inspected using `npm pack --dry-run` to check its file listing
without actually downloading the package:

```bash
npm pack @anthropic-ai/claude-code@<version> --dry-run 2>&1 | grep "cli.js.map"
```

Versions tested in batches:

| Version Range | Result |
|---|---|
| `0.2.9` — `0.2.32` | Uses `cli.mjs`, no `.map` file |
| `0.2.33` — `0.2.126` | Uses `cli.js`, no `.map` file |
| `1.0.0` — `1.0.128` | `cli.js` only, no `.map` file |
| `2.0.0` — `2.0.77` | `cli.js` only, no `.map` file |
| `2.1.0` — `2.1.87` | `cli.js` only, no `.map` file |
| **`2.1.88`** | **`cli.js` + `cli.js.map` (59.8 MB)** |

**Version 2.1.88 is the first and only version that includes the source map file.**
This is also the latest version available on npm at the time of reconstruction.

### Step 5 — Download and Extract the Package

```bash
npm pack @anthropic-ai/claude-code@2.1.88
tar -xzf anthropic-ai-claude-code-2.1.88.tgz
```

The package was downloaded and extracted. The contents included:

| File | Size |
|---|---|
| `cli.js` | 13.0 MB (minified/bundled) |
| `cli.js.map` | 59.8 MB (source map with embedded sources) |
| `sdk-tools.d.ts` | 116.9 KB |
| `bun.lock` | 596 B |
| `package.json` | 1.2 KB |
| Various vendor binaries | ~50 MB |

### Step 6 — Analyze the Source Map Structure

```javascript
const fs = require('fs');
const sm = JSON.parse(fs.readFileSync('package/cli.js.map', 'utf8'));
console.log('version:', sm.version);           // 3
console.log('source count:', sm.sources.length); // 4756
console.log('has sourcesContent:', !!sm.sourcesContent); // true
```

The source map (version 3 format) contained:

- **4,756 source files** referenced in the `sources` array
- **Full original source code** embedded in `sourcesContent` array
- **1,906 files** belonging to the actual Claude Code source (`src/` directory)
- **2,850 files** from `node_modules/` dependencies (lodash, etc.)

### Step 7 — Extract the Source Code

A Node.js script was written to extract all source files:

```javascript
const fs = require('fs');
const path = require('path');

const sm = JSON.parse(fs.readFileSync('package/cli.js.map', 'utf8'));

for (let i = 0; i < sm.sources.length; i++) {
  const sourcePath = sm.sources[i];
  const content = sm.sourcesContent?.[i];

  if (!content) continue;

  // Skip node_modules dependencies
  if (sourcePath.includes('node_modules/')) continue;

  // Remove '../' prefix and write to disk
  const relativePath = sourcePath.replace(/^\.\.\//, '');
  const outputPath = path.join('claude-code-src', relativePath);

  fs.mkdirSync(path.dirname(outputPath), { recursive: true });
  fs.writeFileSync(outputPath, content, 'utf8');
}
```

### Step 8 — Reconstruction Results

| Metric | Value |
|---|---|
| **Total source files** | 1,906 |
| **Total lines of code** | 514,587 |
| **Total size** | 29.0 MB |
| **TypeScript files (.ts)** | 1,332 |
| **TSX files (.tsx)** | 552 |
| **JavaScript files (.js)** | 18 |
| **Comments preserved** | Yes (JSDoc, inline, block) |
| **Type annotations preserved** | Yes (full TypeScript) |
| **Original directory structure** | Yes |

---

## Source Code Structure

```
src/
├── main.tsx                    # Application entry point (4,684 lines)
├── tools/                      # 43 tool implementations
│   ├── BashTool/               # Shell command execution
│   ├── FileEditTool/           # File editing with diff
│   ├── FileReadTool/           # File reading
│   ├── FileWriteTool/          # File writing
│   ├── GlobTool/               # File pattern matching
│   ├── GrepTool/               # Content search
│   ├── WebFetchTool/           # Web content fetching
│   ├── WebSearchTool/          # Web search
│   ├── AgentTool/              # Sub-agent spawning
│   ├── TaskCreateTool/         # Task management
│   ├── TodoWriteTool/          # Todo list management
│   ├── MCPTool/                # Model Context Protocol
│   └── ...                     # 30+ more tools
├── services/                   # 36 service modules
│   ├── analytics/              # Usage analytics
│   ├── api/                    # API communication
│   ├── mcp/                    # Model Context Protocol
│   ├── oauth/                  # OAuth authentication
│   ├── voice/                  # Voice input handling
│   ├── lsp/                    # Language Server Protocol
│   └── ...
├── utils/                      # 329 utility modules
│   ├── auth.ts                 # Authentication
│   ├── git.ts                  # Git operations
│   ├── permissions/            # Permission system
│   ├── sandbox/                # Sandbox isolation
│   ├── bash/                   # Bash AST parsing
│   ├── systemPrompt.ts         # System prompt builder
│   └── ...
├── components/                 # React/Ink UI components
├── state/                      # Application state management
├── hooks/                      # React hooks
├── assistant/                  # Assistant mode (Kairos)
├── coordinator/                # Coordinator mode
├── bootstrap/                  # Application bootstrap
├── entrypoints/                # SDK and CLI entry points
├── schemas/                    # JSON schema definitions
├── keybindings/                # Keyboard shortcuts
├── screens/                    # Terminal UI screens
├── vim/                        # Vim mode support
├── voice/                      # Voice interface
└── plugins/                    # Plugin system
```

---

## Key Technical Observations

### Architecture
- **Runtime:** Built with Bun bundler, targets Node.js runtime
- **UI Framework:** React with Ink (terminal rendering)
- **State Management:** Custom React state with hooks
- **Tool System:** Plugin-like architecture with 43+ tools, each with permission
  validation, security checks, and result rendering

### Security Features
- Bash command AST parsing for security validation
- Permission system with rule-based access control
- Sandbox isolation for untrusted commands
- Read-only command detection and enforcement
- Destructive command warnings
- File path validation and sandboxing
- Git operation tracking

### Notable Patterns
- Dead code elimination via `bun:bundle` feature flags
- Lazy imports to avoid circular dependencies
- Background task management with foreground registration
- Source map intentionally included for debugging support
- Comprehensive error handling and graceful shutdown
- Multi-platform support (darwin, linux, win32, arm64, x64)

---

## Version Information

| Detail | Value |
|---|---|
| **Reconstructed version** | `2.1.88` |
| **Latest npm version** | `2.1.88` |
| **Status** | Up to date — this is the latest version |
| **First version with source map** | `2.1.88` |
| **Versions without source maps** | All previous (0.2.9 through 2.1.87) |
| **Package size increase** | ~5 MB (from ~26 MB to ~31 MB) due to source map |

---

## Non-Commercial Statement

This repository and its contents are provided **strictly for non-commercial,
educational, and research purposes**. No revenue is generated from this repository.
No competitive product is being built from this code. The sole intent is to:

1. Study and understand modern CLI tool architecture
2. Enable security auditing by independent researchers
3. Preserve knowledge for future reference
4. Support the developer community's learning

If you are the copyright holder (Anthropic, Inc.) and wish for this repository to be
removed, please open an issue or contact the repository owner and it will be taken down
promptly.

---

## How to Reproduce

Anyone with Node.js and npm can reproduce this reconstruction:

```bash
# 1. Download the npm package
npm pack @anthropic-ai/claude-code@2.1.88

# 2. Extract it
tar -xzf anthropic-ai-claude-code-2.1.88.tgz

# 3. Run the extraction script (Node.js)
node -e "
const fs = require('fs');
const path = require('path');
const sm = JSON.parse(fs.readFileSync('package/cli.js.map', 'utf8'));
for (let i = 0; i < sm.sources.length; i++) {
  const src = sm.sources[i];
  const content = sm.sourcesContent?.[i];
  if (!content || src.includes('node_modules/')) continue;
  const rel = src.replace(/^\.\.\//, '');
  const out = path.join('reconstructed', rel);
  fs.mkdirSync(path.dirname(out), { recursive: true });
  fs.writeFileSync(out, content, 'utf8');
}
"

# 4. Source files will be in ./reconstructed/src/
```

This process uses only publicly available, officially distributed artifacts.
No reverse engineering, decompilation, or unauthorized access is involved.

---

## Acknowledgments

- **Anthropic, Inc.** for building Claude Code and making the source map publicly
  available in the npm package.
- The open-source community for tools and libraries that make this kind of analysis
  possible.

---

*Last updated: March 31, 2026*
