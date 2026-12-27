# CPU & Memory Optimization (Profiling-Guided)

## Metadata
- ID: IB-PERF-001
- Category: Performance
- Difficulty: Advanced
- Version: 1.0.0
- Compatible AI tools: ChatGPT, Claude, Gemini, GitHub Copilot, Cursor, Windsurf, Any LLM
- Last updated: 2026-12-27

## Objective
Identify and fix verified CPU hotspots, memory leaks, excessive allocations, and blocking event-loop/thread operations using profiling evidence—avoiding premature micro-optimizations that hurt readability without measurable gain.

## When to use
- Investigating high CPU utilization, OOM (Out-Of-Memory) crashes, GC pauses, or growing heap usage.
- Optimizing hot loops, large file/stream processing, or data-transformation pipelines.
- Fixing async event-loop blocking in Node.js, Python `asyncio`, or reactive backends.

## Required context
- **Observed resource problem**: CPU spike, memory growth over time, OOM, or latency tail.
- **Profiler / metric evidence**: Flamegraph summary, heap snapshot diff, memory/CPU metrics, or benchmark output.
- **Hot-path code**: The specific functions, workers, or streams involved.

## Instructions

````text
ROLE: SENIOR RUNTIME & PERFORMANCE ENGINEER

Analyze the provided hot-path code and runtime evidence to eliminate verified CPU bottlenecks, memory leaks, or blocking I/O.

PERFORMANCE CONTEXT:
- Runtime & Language: [e.g., Node.js 20 / Python 3.12 / Go 1.23 / JVM 21]
- Observed Symptom & Evidence: [Paste profiler findings, heap snapshot summary, or metrics — do NOT guess]
- Target Code:
[Paste hot-path functions, workers, or stream handlers]

OPTIMIZATION RULES:
1. Evidence Before Optimization:
   - If profiling/benchmark data is missing, specify the exact profiler command (`pprof`, `py-spy`, `cProfile`, Node `--inspect`/clinic, etc.) to gather evidence BEFORE rewriting code.
2. Target Real Resource Traps:
   - Memory leaks: unbounded in-memory caches/maps, unclosed streams/DB connections/file handles, retained closures or event listeners.
   - Memory spikes: loading entire large files/datasets into memory instead of streaming/chunking/paginating.
   - CPU hotspots: quadratic `O(n^2)` nested scans/lookups replaceable with hash maps/sets, repeated regex compilation or JSON parsing inside loops, redundant serialization.
   - Concurrency traps: synchronous CPU/I/O blocking an async event loop, unbounded goroutines/tasks/promises.
3. Preserve Correctness, Readability & Security:
   - Do not break error handling, input validation, or resource cleanup (`try/finally`, context managers).
   - Never fabricate speedup percentages or benchmark numbers.

OUTPUT:
1. Root-Cause Resource Analysis (distinguishing verified facts from hypotheses)
2. Diagnostic Profiling Commands (if additional measurement is needed)
3. Targeted Code Optimization (minimal, readable diff)
4. Micro-Benchmark & Memory Verification Plan (how to measure before vs. after)
````

## Expected output
A factual resource bottleneck analysis, profiling commands where measurements are missing, minimal optimized code (e.g., streaming, `O(n)` lookups, proper resource cleanup), and a benchmark verification plan.

## Validation checklist
- [ ] Optimization was justified by a profiler, heap snapshot, or reproducible benchmark—not guesswork.
- [ ] Output correctness and edge-case tests still pass after optimization.
- [ ] Streams, connections, and file handles are deterministically closed on both success and error paths.
- [ ] Before/after CPU or memory metrics were measured on representative data.

## Limitations
- Without real runtime profiles or realistic input sizes, static code inspection can misidentify which function actually dominates CPU or heap usage.

## How to use
1. Capture a CPU profile or heap comparison under realistic load first.
2. Paste the profile summary and hot-path code into **Instructions**, apply the targeted change, and re-measure with the same benchmark.
