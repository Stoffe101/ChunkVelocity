# ChunkVelocity agent instructions

ChunkVelocity is an experimental downstream fork of RelativityMC/C2ME-fabric. Goal: live generation and chunk delivery that feel like pregenerated terrain, with better measured performance than Paper under controlled workloads. No results are claimed yet.

## Start here
Read CHUNKVELOCITY.md, docs/chunkvelocity/ROADMAP.md, docs/chunkvelocity/BENCHMARKS.md and docs/chunkvelocity/COMPATIBILITY.md before changing code. The upstream README and LICENSE remain authoritative for inherited code. CLAUDE.md points here.

## Working rules
- Base: chunkvelocity/1.21.1, Fabric first. Work in a separate feature branch; do not modify upstream tracking branches, force-push, merge, publish packages, or deploy without explicit approval.
- Keep upstream copyright, license notices, commit history and submodule references. Audit licenses at exact commits before copying any external implementation; root MIT does not establish licensing of all dependencies. No proprietary code or upstream release credentials.
- No changes to chunk status semantics, worldgen determinism, collision, saves, packet protocol, game rules or mod identity by default. Never treat missing terrain as air or skip generation dependencies. Respect thread ownership and locks; use bounded queues, backpressure, fair scheduling, safe cancellation and fallbacks.
- First establish a reproducible baseline and telemetry before production engine changes. Measure live exploration and pre-generated loading separately. Report regressions and missing measurements, not estimated or invented speedups.
- Use disposable worlds, no personal saves; run server and client/bot processes isolated, stop only processes you started. No paid services, purchases, secrets, or uploads of private data. Do not silently accept EULAs on behalf of the user; document prerequisite.
- Use upstream build/test commands after inspecting requirements. Record exact JDK/toolchain, Gradle wrapper, dependencies and commit hashes. Do not run publishing tasks or inherited release workflows.
- Prefer small reviewable commits and tests. Do not claim compatibility with Forge or NeoForge until separately built and validated. Preserve C2ME mod ID initially; never install both this fork and upstream C2ME together.
- Each handoff must include branch, commit, actual commands/results, known failures, benchmark artifacts, and recommended next step. Do not merge your own PR.
