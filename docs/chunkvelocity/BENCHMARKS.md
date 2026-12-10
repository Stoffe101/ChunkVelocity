# Benchmark protocol

## Primary question
Can the fork deliver new chunks to a moving player with latency and missing-terrain rates approaching pregenerated Paper, while maintaining better tick performance than fresh-world Paper on identical hardware?

## Baselines
Same Minecraft 1.21.1, seed, dimension, view/simulation distance, JVM heap/flags and equivalent gameplay settings: Vanilla, Paper, Fabric, stock C2ME, fork; add compatible optimization stacks as separately labeled variants. Run fresh and fully pregenerated variants. Pin builds, configuration and checksums; record any unavoidable differences (Paper behavior, no-tick settings, packet limits). Do not compare different worldgen datapacks or hardware as if equivalent.

## Workloads
Single and five players in non-overlapping areas; straight and diagonal flight, sharp turns, boost bursts, walking, teleports; view distance 8/12/16, simulation distance 6 unless changed explicitly. Reference route 10,000 blocks, 35 blocks/s, plus 70–80 blocks/s stress. Separate cold generation, warm disk load, pregenerated and warm cache runs. Start with shorter smoke tests; minimum five measured repetitions per headline comparison after warmup. Randomize run order where practical. Report all runs, spread and median, not best-only.

## Metrics
- Primary: fraction of required visible chunks ready by deadline, p95/p99 chunk request-to-client-ready latency (actual client receipt/ready instrumented separately from server send), near-front missing chunks/time, longest missing interval. Define the required set and deadline before tests. Distinguish client rendering from network receipt; no claim about client FPS without client data.
- Secondary: full generated and sent chunks/s (unique coordinate, stage explicit), MSPT p50/p95/p99, TPS, tick stalls, CPU, peak RSS/heap, GC pauses, I/O, network, queue depth, fairness, disk growth, speculative hit/waste rates, error count.
- World integrity: compare appropriate deterministic fields to same engine baseline; test structures, lighting, region reload, save integrity, restart and collisions. Explain legitimate cross-engine differences.

## Aspirational gates (not measured claims)
Aim for >=2x fresh Paper throughput, p95 MSPT <35 ms and near-zero missed deadlines on the reference single-player route at view distance 12, 35 blocks/s. Aim to approach pregenerated Paper client-ready latency. Require no correctness regressions and report overhead and tradeoffs. Do not mark as achieved until measured. Resource limits and thresholds may be revised with evidence.

## Artifacts
JSON/CSV per-run data, raw logs, version manifest, settings, machine specs, command lines, seed/route, timing definitions and summarized distributions. Redact secrets/local personal paths. Tests run only on disposable worlds. Server EULA acceptance is a user prerequisite. CI smoke is not a hardware performance claim. No benchmark results yet.
