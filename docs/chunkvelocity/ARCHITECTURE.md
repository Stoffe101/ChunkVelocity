# Proposed architecture (not implemented)

Retain C2ME's existing concurrent chunk system and generation graph. Build narrowly scoped extensions, not competing chunk managers.

1. Movement observer: position, dimension, smoothed velocity and direction sampled on owner thread; detect flight, turns and teleports.
2. Demand predictor: immutable projected corridor and surrounding safety margin, estimated time-to-need. Pure deterministic module with tests. Avoid sending outside legitimate client tracking range.
3. Admission controller: existing required chunks first, bounded speculative tickets, per-player/world caps, shared requests, cancellation/expiry, starvation prevention; never interrupt mandatory or unsafe work. Keep dependency status order and ticket lifetime semantics.
4. Budget controller: use measured MSPT, queue latency, GC/memory, I/O and network pressure to reduce speculative work or disable it; no unbounded executor or allocations.
5. Delivery: prioritize within legal tracking range, preserve packet ordering/ack/backpressure and vanilla clients. Do not bypass collision checks or treat ungenerated terrain as air.
6. Telemetry: per-stage timings and counters, low overhead, configurable sampling; export local stats. Distinguish predicted, requested, generated, saved, sent and received.

Failure modes: sudden direction change, world switch, disconnected player, ticket leak, overloaded server, thread contention, shutdown, modded generator non-thread-safety. Fail closed to baseline behavior; do not change worldgen algorithms by default. Feature flags separate experimental changes. Initial scope CPU-only. GPU and general tick optimizations are independently gated.

M0 must map these proposed interfaces to verified upstream files before integration.
