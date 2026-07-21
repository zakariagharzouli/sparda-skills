---
name: sparda
description: >-
  Drive a SPARDA compiled Deterministic Behavior Runtime to its full potential. Use this 
  to prove edits, heal code, replay bugs, and interact with the local graph. "AI writes. SPARDA proves."
---

# Driving a SPARDA Behavior Runtime

SPARDA is the trust layer for AI-written backends. It compiles the host application (Express, Next.js, FastAPI, NestJS, Medusa, OpenAPI) into a deterministic **Unified Behavior Graph (UBG)**.

> This skill covers both the **Prover** (proving edits, healing, timetravel) and the **MCP runtime** (driving a live MCP server). The core tenet is: _"AI writes. SPARDA proves."_ 

## Prove your own edit — call `sparda_prove` before you commit

This is the tool an LLM needs most. After you edit a route or a database query, **call `sparda_prove`** or run `npx sparda-mcp prove`. It recompiles the app to its behavior graph and discharges static obligations (unguarded mutation, non-atomic aggregate write).

- **Focus it.** Pass `route` with the method+path you just touched to narrow the finding list. The **verdict still reflects the whole app** — a filter never buys you a greener light.
- **Read the verdict honestly.** `PROVEN` / `PARTIAL` are safe to commit. `SURFACE` and `NO_PROOF` mean SPARDA _couldn't resolve enough to prove it_ — that is "unknown", **never** a pass.
- **The regression check is the point.** If a baseline was saved (`sparda apocalypse --save-baseline`), any finding with `regression: true` means _your edit_ removed a guard, dropped a route, or grew the blast radius. Fix those before committing.

## Full-Lifecycle Graph Tools

As an agent, you can run these CLI commands directly in the host repository:

- **Formal Deployment Proof** → `npx sparda-mcp apocalypse` reads the compiled graph and proves five correctness obligations. It catches unguarded mutations, unvalidated writes to constrained tables, and aggregate root bypasses. Run with `--save-baseline` to store the reference graph.
- **Safety Matrix Report** → `npx sparda-mcp dossier` generates an ultra-premium, self-contained HTML matrix of the app's safety proof.
- **OpenAPI Ingestion** → Run `npx sparda-mcp ubg --openapi spec.json` to compile any backend into a UBG graph.
- **Time-Travel Debugging** → `npx sparda-mcp timeless replay <id>` re-flies a recorded production request byte-identically. `timeless export <id>` turns the bug into a vitest test.
- **Self-Healing, Proven** → `npx sparda-mcp heal <id>` builds a fix brief from the graph. Then `heal <id> --check` gates a candidate fix on three axes: correct output, sound graph, and zero regressions.

## Driving the Live MCP Runtime

If the user exposes the graph via `npx sparda-mcp dev`, you can connect to it via MCP. 

1. **Rule 0 — call `sparda_get_context` first.** Read it to orient yourself inside the graph. Watch the `runtime.quarantine` and `immune` memory.
2. **Response-recycling flywheel.** Repeated reads that yield identical bytes are served from memory automatically. Do not fear repeating stable GETs.
3. **Circuit-breaker / quarantine.** After 3 consecutive 5xx, SPARDA quarantines the route. Subsequent calls return 503 instead of hitting the backend.
4. **Adaptive immunity.** Repeated unfamiliar failures trigger a one-shot diagnosis that SPARDA caches as an "antibody". Read it.
5. **Twin Simulation Mode.** If `"twin": true` is active, you are connected to a safe, in-memory mock clone of the application.

## Writing safely — the mandatory two-phase protocol

Writes (POST/PUT/DELETE) are **disabled by default**. 

1. **No write tool listed?** Call `sparda_list_disabled_tools`. Tell the user to enable it in `sparda.json`.
2. **Calling an enabled write** under the default policy returns **HTTP 202 `awaiting_confirmation`**. The host was **not** touched.
3. **Inspect first.** Follow `preview.inspectFirst`: show the user the current state.
4. **Commit** by calling **`sparda_confirm`** with the `{ "token": "<confirm>" }`. SPARDA then executes and **re-reads** the resource. Never loop a write if it demands a token.
