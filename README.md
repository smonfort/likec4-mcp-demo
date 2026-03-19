# LikeC4 Sample

Architecture model of a simple SaaS product, described with [LikeC4](https://likec4.dev).

This repository demonstrates how to query an architecture model conversationally using [Claude Code](https://claude.ai/claude-code) and the LikeC4 MCP server — ask questions about your system in plain language instead of navigating diagrams manually.

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org) >= 18
- [pnpm](https://pnpm.io)

### Install

```bash
pnpm install
```

### Dev server

Start the LikeC4 development server with hot-reload:

```bash
pnpm dev
```

Then open [http://localhost:5173](http://localhost:5173) in your browser.

### LikeC4 MCP server

Start the LikeC4 MCP server in HTTP mode:

```bash
pnpm mcp
```

The server starts at `http://localhost:33335/mcp` by default.

### Claude Code — query the model with AI

1. Start the MCP server (see above)
2. Start a Claude Code session in this directory:

```bash
claude
```

The MCP configuration is already committed in `.mcp.json` — no manual registration needed.

Claude can then query the architecture model directly, for example:

- _"What are the building blocks?"_
- _"Who calls the backend?"_
- _"Show me the frontend dependencies."_

### Generate web components

Generate a self-contained JavaScript bundle of web components for all views:

```bash
pnpm generate-components
```

This produces `likec4-mcp-demo.js` in the project root. Include it in any HTML page and use the `<likec4-mcp-demo-view>` custom element to embed interactive diagrams:

```html
<script src="./likec4-mcp-demo.js"></script>

<likec4-mcp-demo-view view-id="index" />
```

Replace `index` with any view ID defined in your model. Each component renders the corresponding diagram and supports pan/zoom interactions.

## Source

Model defined in [`architecture.c4`](./architecture.c4).
