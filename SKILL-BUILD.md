---
name: sparda-build
description: >-
  Build, compile, and expose a Deterministic Behavior Graph (UBG) from existing
  Express, Next.js, FastAPI, NestJS, Medusa, or OpenAPI backends using SPARDA.
---

# Building and Exposing SPARDA Behavior Graphs

SPARDA compiles a backend codebase into a deterministic **Unified Behavior Graph (UBG)**. This graph can be used to statically prove deployment safety, auto-heal bugs, and expose safe API routes to AI agents via MCP.

## Supported Tech Stacks
- **Express 4/5** (JS/TS, ESM or CommonJS)
- **Next.js App Router** (13/14/15)
- **FastAPI** (Python >= 3.9)
- **NestJS** (Prisma, TypeORM, Kysely)
- **MedusaJS**
- **Any Backend On Earth** via OpenAPI 3.x ingestion

## Step-by-Step Implementation

### 1. Compile and Initialize the Graph
Run the initialization command at the root of the backend project:
```bash
npx sparda-mcp init
```
SPARDA will auto-detect the framework, AST-parse the routes, generate the marked router, and write a `sparda.json` configuration file.

### 2. Save a Safe Baseline (Apocalypse)
Before doing anything else, save the current safe behavior of the backend as a baseline. Subsequent AI edits can be diffed against this baseline to ensure no security guards or invariants were dropped.
```bash
npx sparda-mcp apocalypse --save-baseline
```

### 3. Configure Tool Permissions (Write-Safety)
By default, all write operations (POST, PUT, DELETE) are disabled for safety.
To enable them for the MCP runtime, open `sparda.json` and enable the desired tools:
```json
"tools": {
  "post_api_users": {
    "method": "POST",
    "path": "/api/users",
    "enabled": true
  }
}
```
Run `npx sparda-mcp init --yes` to regenerate the router with updated rules.

### 4. Run the Local Bridge (MCP)
1. Start your host application as usual (e.g., `npm run dev` or `uvicorn main:app`).
2. Start the SPARDA MCP bridge:
   ```bash
   npx sparda-mcp dev
   ```

### 5. Link to AI Clients
Add the configuration to the AI client (e.g., `claude_desktop_config.json`):
```json
{
  "mcpServers": {
    "my-app-mcp": {
      "command": "npx",
      "args": ["sparda-mcp", "dev"],
      "cwd": "/absolute/path/to/your/backend"
    }
  }
}
```

## Security Posture
- **Apocalypse Proofs**: Catches unguarded mutations and broken aggregate writes statically.
- **Two-phase writes**: Write calls require human confirmation via a single-use token.
- **Answer recycling**: GET requests returning identical payloads are cached in-memory.
- **Automatic quarantine**: Failing endpoints are isolated to prevent agent infinite-loop retries.
