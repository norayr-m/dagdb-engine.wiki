# DagDB Wiki

> Amateur engineering project. No competitive claims. Errors likely.

The practical manual. [`README.md`](https://github.com/norayr-m/dagdb-engine/blob/main/README.md) at the repo
root is the pitch; [`ARCHITECTURE.md`](https://github.com/norayr-m/dagdb-engine/blob/main/ARCHITECTURE.md) is the
internals. This wiki is what you read when you're using DagDB or
debugging it.

**First time here?** Read [**Home**](Home) first — a friendly
five-minute introduction explaining what DagDB is, what it isn't,
and what problems fit naturally on it, with worked examples.

---

## Quick

If you only have five minutes:

1. **[Home.md](Home)** — what DagDB is and isn't. 30-second
   working example. The concept tour.
2. **[quick-start.md](quick-start)** — build the daemon, open a
   socket, do a round-trip. Five commands, about 60 seconds if
   `swift` is cached.
3. **[data-and-persistence.md](data-and-persistence)** — where
   every persistent byte goes on your disk, what's safe to commit,
   what is not, and how to stop your own data from leaking to
   GitHub.
4. **[dsl.md](dsl)** — every DSL verb the daemon speaks.

If you have twenty minutes, read those four plus:

5. **[queries.md](queries)** — BFS, ancestry, similarity,
   secondary index, and when to use which.

---

## Topics

- **[Home.md](Home)** — friendly first-time introduction.
- **[llm-reference.md](llm-reference)** — dense single-page
  reference for an LLM operating DagDB: full DSL surface, result
  format, evaluation model, footguns, known live bugs.
- **[quick-start.md](quick-start)** — build + run + first query.
- **[data-and-persistence.md](data-and-persistence)** — file
  layout, paths, git safety, backup, WAL, autosnapshot,
  `DAGDB_DATA_ROOT` policy.
- **[dsl.md](dsl)** — the daemon's command language.
- **[mcp.md](mcp)** — Python MCP surface (116 tools on port 8787).
- **[plugins.md](plugins)** — biology rank policies + Loom event
  adapter.
- **[queries.md](queries)** — BFS, subgraph distances,
  ancestry, similar-decisions, secondary index.
- **[mvcc.md](mvcc)** — reader sessions, snapshot-on-read.
- **[invariants.md](invariants)** — the four things DagDB
  enforces on every insert + the 9 error categories.
- **[back-edges.md](back-edges)** — typed second edge type for
  synchronous-circuit recurrence. Latches state across tick
  boundaries. Demonstrated: 1-bit toggle + 4-bit ripple counter
  (committed XCTests) and AC-3 Australia arc consistency (committed
  encoding spec + verifier vs a pure-Python reference; run receipt in
  examples/ac3_australia/). Hopfield / general feedback networks:
  expressible, not yet demonstrated.
- **[nested-luts.md](nested-luts)** — why one LUT6 is a provable
  ceiling and how multi-rank composition breaks it exactly; the
  verified 40-gate multiplier microcircuit.
- **[microcircuit-compilation.md](microcircuit-compilation)** —
  how to compile continuous functions into LUT subgraphs at substrate
  throughput. Bulk-install verbs, rank-depth budgeting, LUT input
  packing, BACK_EDGE for recurrence. The recipe behind the
  electrical digital-twin work.
- **[Benchmarks.md](Benchmarks)** — reproducible numbers, one
  command per row.
- **[troubleshooting.md](troubleshooting)** — things that go
  wrong, in order of frequency.

For the 4-cycle runtime (paper 4), see
[`docs/engine.md`](engine).

---

## Status (2026-04-21)

- **Tests**: 129 Swift + 16 Python adapter, all green, no skips. As
  of 2026-10-29: 1,408 Swift (48 fixture-gated skips) and 82 Python,
  0 failures.
- **Daemon**: launchd-supervised on `/tmp/dagdb.sock`, grid 1024 ≈
  1 M nodes.
- **Loom Pass 1**: 694 events ingested end-to-end on the u32
  daemon; dual-write live through `capture_latest`.
- **MCP bridge**: `http://localhost:8787/dagdb/`, 116 tools (the
  `@mcp.tool()` functions in `dagdb/mcp_server.py`, counted by AST on 2026-11-18).
- **Persistence root**: `~/dag_databases/`. Daemon enforces via
  `DAGDB_DATA_ROOT`. One allow-listed sample
  (`dagdb/sample_db/demo_graph.dagdb`) is tracked in git;
  everything else is private.

### Ship-storm 2026-04-21

Six engine changes landed in one day. In shipping order:

1. **u32 rank**, then **u64 rank** — snapshot format widened to
   v3 (42 B/node, u64 rank). Load is backward-compat with v1 (u8)
   and v2 (u32); save now writes v5 (env-origin trailer, body
   geometry from v3). See [`../../CURRENT_STATE.md`](https://github.com/norayr-m/dagdb-engine/blob/main/CURRENT_STATE.md).
2. **`rankPolicy` Protocol** + three defaults.
3. **`SET_RANKS_BULK`** — shm-fed u64 vector rewrite (was u32
   at landing; widened with the u64 rank). The frame now carries
   the header `[u32 nodeCount][u32 0x314D4801]` ([`dsl.md`](dsl)
   § Input frames).
4. **MVCC snapshot-on-read** — `OPEN_READER` / `READER id …`.
5. **`bfsDepths` primitive** + `BFS_DEPTHS FROM <seed>` DSL.
6. **Loom Pass 1 complete** — 694 events, ~140 ms aggregate.

## Humble disclaimer

Numbers come from one M5 Max laptop. No peer review, no controlled
benchmark. Errors likely. Use at your own discretion.
