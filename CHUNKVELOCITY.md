# ChunkVelocity

Experimental downstream fork of [C2ME](https://github.com/RelativityMC/C2ME-fabric), targeting Minecraft 1.21.1 / Fabric first. The upstream README and source remain intact for traceability.

**Mission:** make high-speed exploration through genuinely new terrain feel as smooth as travel through pregenerated terrain, while improving general server performance and preserving gameplay and world integrity.

## Scope
- Dedicated server first, unmodified clients where supported by the tested configuration.
- CPU-first; optional GPU acceleration only after CPU baseline, licensing and correctness gates.
- Improve deadline-to-client-ready latency, not merely aggregate generation throughput. Keep ticking, memory, I/O and network budgets under control.
- Forge 1.20.1 and NeoForge 1.21.1 are possible separate port targets, not current support promises.

## Engineering
- [Roadmap](docs/chunkvelocity/ROADMAP.md)
- [Benchmark protocol](docs/chunkvelocity/BENCHMARKS.md)
- [Architecture](docs/chunkvelocity/ARCHITECTURE.md)
- [Compatibility and safety](docs/chunkvelocity/COMPATIBILITY.md)
- [Agent instructions](AGENTS.md)

## Status
Planning only. No fork-specific engine optimizations, benchmark results, validated builds, or releases yet. This is not an official C2ME release. Keep upstream attribution and do not install both implementations together.
