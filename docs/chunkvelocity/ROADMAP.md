# Development roadmap

## M0 — Establish a trustworthy baseline (first Claude Code assignment)
1. Clone with recursive submodules; record exact upstream/fork commit, submodule SHAs, JDK, Gradle and native tool requirements. README calls for JDK 22+, Clang 18+ and MinGW; validate actual platform-specific needs. Inspect build/release workflows and disable or isolate publishing in the fork before running new workflows; do not invoke release tasks.
2. Run an unchanged baseline build and existing tests where feasible. Document exact results and blockers. Inspect existing tests:test-mod, tests:vanilla-test, tests:c2me-test and tests:world-diff, and reuse rather than duplicate.
3. Map chunk lifecycle, scheduling, tickets, generation dependencies, lighting, serialization, send/ack flow, no-tick view distance and existing instrumentation to real classes/methods. Identify safe extension points.
4. Implement a reproducible local benchmark harness for same-version Vanilla, Paper, Fabric without C2ME, stock C2ME and fork. Pin versions, hashes, JVM settings; isolate runs/worlds. Record warmup, route, settings, CPU/RAM, results and failure status. Use free tools only. Start with a smoke scenario and repeated live-flight runs; use a test client/bot or server-side driver as appropriate; distinguish simulated movement from real client-delivery measurements.
5. Add machine-readable results schema and summary report, fixtures and harness tests. Add build/test CI only after workflow safety review; no publishing, secrets, or expensive benchmark jobs by default.
6. Deliver a draft PR, exact commands and raw results. If prerequisites prevent tests, state that explicitly; do not claim readiness or speedup.

Gate: reproducible build, smoke run, metrics validation, no unaccounted errors, and a documented baseline or explicit blocked measurement with reproduction instructions. No speculative scheduler in M0.

## M1 — Observe the pipeline
Low-overhead opt-in telemetry, queue depth, phase latencies, send/ack, tick and memory metrics; compare telemetry-on/off overhead. Validate measurement accuracy.

## M2 — Deadline-aware predictive scheduling
Begin with pure prediction and priority logic, then integrate bounded prefetch via existing engine. Preserve dependencies, ticket lifetimes and fairness. Start disabled/opt-in. Compare against identical baseline under turns, boosts, teleports and multi-player load.

## M3 — Adaptive budgets and delivery
Tune backpressure, cache, saving, lighting, network and worker allocation only against measured bottlenecks. Retain safe fallback and regression tests.

## M4 — Compatibility and durability
World diff, structures, dimensions, shutdown/restart, long-run memory, modpack tests; evaluate Lithium and other compatible mods separately. Document supported versions. No blanket claims.

## M5 — Porting and release
Assess NeoForge and Forge separately; review candidate upstream ports and licensing. Package independently only after mod identity, distribution rights, CI and release workflow review. Optional GPU research follows CPU correctness and performance gates.
