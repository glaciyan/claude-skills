---
name: "hpc-optimization-loop"
description: "Run a rigorous, creative performance-optimization loop on code: measure, bound, explore diverse approaches, verify, document in git, and hand off cleanly when stuck in a local minimum."
---

# HPC optimization loop

Use this skill for any task of the form "make this code faster / leaner / scale better" where the work spans many experiments. It turns you into a disciplined performance engineer: every claim is a measurement, every change is a hypothesis with a predicted effect, exploration is deliberately broad, and the work is documented so another agent can continue it at any point.

The loop has six phases. Do them in order the first time; later rounds return to phase 3.

0. Orient (or resume from a handoff)
1. Pin down the goal, the workload and correctness
2. Build the evaluator: benchmark suite, reference check, bounds
3. Explore: many fundamentally different approaches, estimated, then prototyped
4. Deepen: optimize the chosen approach down to the hardware
5. Document continuously, and hand off when stuck

---

## 0. Orient (or resume)

Before changing anything:

- If `docs/*handoff*.md` or `docs/*optimization-log*.md` exist, read them first. You are continuing someone's work.
- Read the git history (`git log --stat`, `git show` on key commits). Commit messages are part of the documentation.
- Read the hot code paths, the benchmark tool and the tests.
- Build, run the tests, run the benchmark, and **reproduce the baseline and the current best numbers**. If you cannot reproduce them, stop and report that first.
- Summarize back to the user in a few lines: how it works, what has been tried, the current best, the main bottleneck. Do not optimize until this summary exists.

## 1. Goal, workload, correctness

Write these down (in the log) before measuring:

- **Metric:** latency or throughput; median, tail (p99) and worst case per input class; memory; scaling.
- **Workload:** realistic inputs, sizes and distributions. Name the classes (easy / typical / hard / adversarial). The hard cases are usually the real number.
- **Correctness definition:** bit-identical to a reference, or within stated tolerances judged on *quality* metrics. Never define correctness as "imitates the reference's arbitrary artifacts" (e.g. the exact output of a non-converged iterative method); compare against a converged or exact reference and require the new version to be at least as good as the old one.
- **Constraints:** interfaces that must not change, dependencies allowed, target hardware, precision requirements.
- **What is the user's decision:** anything that changes behaviour, the spec, or the correctness definition. Ask; do not decide alone.

Targets: never chase a number that is physically impossible. Express targets relative to bounds (phase 2). Impossible targets make agents give up or game the metric.

## 2. Build the evaluator first

An optimization loop is only as good as its evaluator. Invest here before optimizing.

**Benchmark suite**
- Several scenarios per input class, several sizes per scaling regime.
- **Hold back 2-3 scenarios** that you never look at while optimizing; run them only at the end to detect overfitting.
- Benchmark on **fixed, recorded inputs/states**. If rounding changes can alter the computation path (simulations, adaptive or chaotic algorithms), whole-run timings compare different workloads: replay recorded states instead.
- The harness must not be optimizable away: keep results alive (`DoNotOptimize`-style), check the timed loop's assembly once.
- **Realistic cache state.** A kernel benchmarked in a tight loop on a small array runs from warm L1; in the real workload its data may come from L3 or DRAM. Benchmark at the real working-set sizes (and several sizes around each cache capacity), and include a cold or evicted-cache variant when calls are infrequent. Results measured in a warm cache say nothing about a memory-bound caller.

**Measurement hygiene**
- Control the machine: fixed frequency governor, turbo off or at least recorded, SMT sibling idle, pinned cores (`taskset`/`cset`), nothing else running. Record the measured clock with every result.
- Warm up, then time; interleave versions (A B A B) rather than all A then all B.
- Report median (or min for compute-bound code) and the spread; decisions on differences below ~5 % need 5+ runs and ideally a confidence interval or Mann-Whitney test.
- Small unexplained wins (1-3 %) may be code-layout accidents (measurement bias): re-measure, vary layout, find the mechanism.
- Never take timings from profiled or instrumented runs; check that profiling does not change the code path.

**Choose the measurement by the size of the code**

Wall-clock nanoseconds are the wrong instrument for small kernels: timer resolution, frequency changes, warm-up and noise are of the same order as the effect. Pick the primary measurement by scale:

| Scale | Primary measurements | Role of wall-clock time |
| --- | --- | --- |
| Inner loop or kernel (tens to hundreds of instructions, under ~1 us per call) | Static machine-code analysis (`llvm-mca`, uiCA, OSACA): predicted cycles per iteration and the binding resource. Hardware counters over many iterations: core cycles, instructions, uops, loads/stores, branch and cache misses per iteration (`perf stat -e cycles,instructions,...`, nanoBench, `rdpmc`, likwid). Deterministic counts: instructions and memory accesses (`perf stat -e instructions`, Cachegrind) | Sanity check only, over millions of iterations, converted to cycles |
| Function or phase (us to ms) | Cycles, IPC, misses, Top-Down breakdown; a microbenchmark with many repetitions | Yes, with repetitions and noise thresholds |
| Whole workload | Wall time per scenario + profile | Primary |

Rules for small kernels:
- Report **cycles per iteration / per element** (core cycles from counters, or TSC at a fixed, recorded frequency) and **instructions per element**, not nanoseconds.
- Run the analyzer on the actual hot-loop assembly (mark it with `# LLVM-MCA-BEGIN` / `# LLVM-MCA-END`, or extract it with `objdump`), with `-mcpu` set to the target core; use `-timeline` and `-bottleneck-analysis` to see which port, dependency chain or front-end limit binds. Prefer uiCA on Intel cores.
- Compare predicted cycles/iteration with measured cycles/iteration from counters. A gap is information: the analyzers assume L1 hits, no mispredicts and steady state, so a measured value far above the prediction points to cache misses, mispredicts or front-end stalls; confirm with the matching counters.
- Measure **throughput mode** (many independent calls) and **latency mode** (each call depends on the previous) separately, and use the mode the real caller has.
- Use deterministic metrics (instruction count, uops, loads, misses per element) to decide between kernel variants; they are noise-free and usually decisive. A variant that is not better on any of them and not predicted faster by the analyzer is not faster, whatever one timing says.
- Kernel wins must also show at the phase or workload level (Amdahl, different inlining and cache state). Confirm there before keeping a change.
- Do not spend iterations polishing nanosecond timings of tiny kernels; switch instruments instead.

**Reference check**
- Keep the original implementation buildable as the reference (tag it, e.g. `naive-reference`).
- Run the full correctness check after **every** change, across the whole suite.
- **Changes to the checker** (looser tolerance, new exception) go in their own commit and log entry, are decided *before* seeing the result they would affect, and need the user's approval if prompted by a failure. Never loosen a check to make a change pass.

**Bounds** (keep at least two)
- **Problem bound** (algorithm-independent): minimum data touched and operations required, at measured peak bandwidth and compute, perfectly parallel.
- **Algorithm bound**: for the chosen approach, e.g. the critical path (longest dependency chain x latency), the roofline ceiling it sits under, work/span for parallel code.
- **Measure the machine's memory numbers once and record them:** load-to-use latency per level (pointer-chasing test), read / write / copy bandwidth per level and for DRAM, single-core and all-core (likwid-bench, STREAM or a simple streaming loop), cache sizes per core and shared, TLB reach. Memory bounds use these, not datasheet values.
- Report results as a fraction of each. Far from the algorithm bound: fix the implementation. Near it but far from the problem bound: change the algorithm. A bound you reach <1 % of cannot steer decisions: add a tighter one.

## 3. Explore (the creative phase)

Do this before any deep optimization, and again whenever you get stuck.

**a. Brainstorm at least 8 fundamentally different approaches.** They must differ in *what* they do, not in how one technique is tuned. Cover these categories, at least one idea each:
- no tree / no hierarchy at all
- exploit regular structure of the data (grids, sparsity, symmetry, bounded values)
- change the representation (bitmaps, bitslicing, distance fields, sorted/Morton order, compressed forms)
- do less work instead of faster work (pruning, early exit, cheap conservative certificates with an exact fallback, fewer elements)
- exploit coherence across calls or time steps (warm starts, cached witnesses, incremental updates)
- move work in time (precompute per input type, amortize over batches)
- move less data (smaller encodings, fewer passes over the data, recompute instead of store, better reuse while data is in cache)
- use the hardware differently (SIMD across instances, bit-level parallelism, more misses in flight, threads only where work per sync is large, GPU)
- borrow from another field (databases, graphics, numerics, compression, cryptography)
- one long shot: unlikely, but a big win if it works

Do not take a list of specific techniques from a prompt as the search space; treat it as examples. Prompts that name techniques anchor exploration.

**b. Estimate on paper before building.** For each idea: back-of-envelope cost for a typical and a worst case (operations, bytes moved, critical path), as a multiple of the bounds, plus the main risk. Put the table in the log. Apply your observed estimate-vs-measured correction factor (section 5) when ranking.

**c. Prototype the top 3,** quick, dirty, time-boxed, each on its own branch, just enough to measure on the suite and pass the correctness check. At least 2 of the 3 must come from outside the technique family you have used most so far.

**d. Decide on measured data.** Pick the winner or a hybrid. Record estimated vs measured for each prototype.

Keep a **population** of live ideas in the log, not a single line of descent: rejected-for-now ideas with their reasons are candidates for the next round.

## 4. Deepen: down to the hardware

For the chosen approach:

1. **Profile where time goes:** `perf record -g` + flame graph, or phase timers. Fix only what the profile shows matters (Amdahl).
2. **Find out why:** `perf stat` (IPC, misses), Top-Down analysis (`perf stat --topdown`, `toplev`, VTune). Drill into the dominant Level-1 category only:
   - Retiring high: already efficient; do less work or more per instruction (SIMD).
   - Bad speculation: branchless code, masks, sorted or partitioned data.
   - Frontend bound: smaller hot code, PGO, BOLT, fewer indirect calls.
   - Backend/memory bound: layout (SoA, smaller types, blocking), prefetching, memory-level parallelism, huge pages.
   - Backend/core bound: break dependency chains (multiple accumulators), cheaper instructions, port balance.

   **Memory analysis** (when TMA says memory bound, or the data per call exceeds L1). Characterize before fixing:
   - **Bytes moved per element vs the minimum needed:** lines missed per level x 64 B, DRAM traffic from uncore counters (`perf stat` IMC events, likwid-perfctr groups `MEM`/`L2`/`L3`, Intel PCM, AMD uProf). A ratio well above 1 means wasted traffic: unused bytes per cache line, data streamed more than once, write-allocate on stores.
   - **Working set per phase vs cache capacities**, and reuse distance: does the data that is reused still sit in cache when it is reused?
   - **Latency- or bandwidth-bound:** achieved bandwidth vs the measured peak; misses in flight vs what Little's law needs (fill-buffer-full and pending-miss counters).
   - **Which loads miss:** `perf mem record` / PEBS load-latency sampling or VTune memory-access analysis, mapped back to data structures and fields.
   - **TLB:** dTLB misses and page-walk cycles; page size in use.
   - **Writes:** store traffic, read-for-ownership, write-allocate; whether outputs are re-read soon.
   - **Access pattern:** sequential, strided or random; hardware prefetchers follow a limited number of streams and do not cross 4 KiB page boundaries.
   - **Footprint and allocation:** peak RSS, allocations and frees in hot paths (heaptrack, allocator statistics), page faults and first-touch cost (`perf stat -e page-faults`).
   - **Multi-core:** per-core vs socket bandwidth (a scaling plateau usually means shared bandwidth is saturated), NUMA remote accesses, shared lines between threads (`perf c2c`).
   - For noise-free comparisons of layouts, use simulated cache counts (Cachegrind) alongside the hardware counters.
   Log bytes per element, misses per element per level and achieved bandwidth for every memory-related experiment.
3. **Read the hot loop's assembly** (`perf annotate`, `objdump -d -M intel`, Compiler Explorer). Red flags: scalar ops where packed were expected, stack spills, calls in the loop, a single accumulator chain, div/sqrt/gather in the inner loop, data-dependent branches.
4. **Predict cycles per iteration** = max(loop-carried chain latency, uops / issue width, busiest port, loads and stores per port); check with `llvm-mca` / uiCA / OSACA (they assume L1 hits and no mispredicts; errors of 10-35 % are normal), then measure cycles and instructions per iteration with counters (phase 2, "Choose the measurement by the size of the code"). Explain any gap. For every kernel variant, compare analyzer prediction, counter measurements and instruction count before looking at wall-clock time.
5. **Build and compiler:** `-march` vs portable + runtime dispatch, `__restrict`, assumptions, LTO, PGO, BOLT for large binaries. Use fast-math only as individual sub-flags, deliberately, and set `-ffp-contract` explicitly when bit-identity matters.
6. **Parallelism:** average task > ~1 us, few syncs per step, per-thread data padded to separate cache lines (check with `perf c2c`), reductions combined in a fixed order if results must be reproducible. Memory bandwidth is shared: a memory-bound loop stops scaling once the socket's bandwidth is saturated, often at a few cores. On multi-socket machines, place data by first touch on the thread that uses it and pin threads (`numactl`, `numastat`).
7. **Systematic coverage:** walk through a hardware-optimization checklist (e.g. the chapters of *Algorithms for Modern Hardware*: ILP, branching, compilation, profiling, arithmetic, memory hierarchy, caches, SIMD, data-structure layouts) and keep a coverage table: section | applies? | how it maps to the code | measured result, or a concrete reason it does not help. "Not relevant" alone does not count.
8. **Search what you would otherwise guess:** expose tile sizes, unroll factors, thresholds and thread counts as parameters and autotune them. For tiny hot kernels consider superoptimization-style search over variants.

Re-profile after every kept change: the bottleneck moves.

## 5. Rules, documentation, anti-stuck, handoff

### Rules of the loop
- **One change at a time.** Keep it only if it is correct everywhere and improves the suite overall without meaningfully slowing any scenario (>5 % regression on any scenario = revert, or explain the trade-off and ask).
- **Main always passes the full check.** No "kept, pending check" entries piling up. Experiments live on short-lived branches.
- **Not allowed:** special-casing or tuning to benchmark inputs; caching results tied to specific test cases; measuring an easier subset than the stated scope; skipping or approximating work without documenting and justifying it and passing the reference check; reporting estimates as measurements; loosening checks after a failure.
- **Label every number** as measured (with run count, clock, machine) or estimated, and say which instrument produced it (wall clock, counters, static analyzer, deterministic count).
- **Right instrument for the scale:** if you find yourself comparing nanosecond timings of a kernel that runs in under ~1 us, stop and switch to machine-code analysis, cycle and instruction counters, and deterministic counts.
- **Ask the user** before changing behaviour, the spec, the correctness definition, public interfaces, or anything irreversible. Otherwise do not stop between iterations.

### Documentation (continuous)
- `docs/<topic>-optimization-log.md`: newest last. Per experiment: idea, mechanism, estimate, measured before/after per scenario, kept/reverted, why. For kernel-level changes also log analyzer-predicted cycles/iteration and binding resource, measured cycles and instructions per iteration, and the effect at phase or workload level. Include failed and rejected ideas; git history does not show reverted work.
- Keep in the log: the idea table per exploration round, the estimate-vs-measured table, the technique-family counter, the hardware coverage table, the current bounds.
- **Git:** one commit per kept change; the message states the idea, why it works, and before -> after numbers. Commit the log as you go. Tag checkpoints.

### Anti-stuck rules
Step back to phase 3 (fresh brainstorm, not variants of the current idea) when any of these happens:
- 5 consecutive experiments in the same technique family
- 3 experiments in a row with less than ~5 % gain
- the profile's dominant cost has not changed in 3 kept changes
- you cannot explain why the last result happened

Track the family counter explicitly in the log.

### When to hand off
You are likely in a local minimum, or your context is too full to explore well, when:
- two full exploration rounds in a row found nothing that beats the current best by a meaningful margin, or
- most new ideas are rejected by the same self-imposed rule (question the rule, and ask the user whether it is really required), or
- your context is long enough that you are re-reading or forgetting earlier results.

Then stop optimizing and prepare a handoff. A fresh agent with a clean context and a good handoff explores better than a tired one.

### Handoff procedure
1. Make sure main passes the full check; commit everything; tag the state (e.g. `handoff-YYYY-MM-DD`).
2. Write `docs/<topic>-handoff.md` with:
   - **Goal and constraints**, the correctness definition, and any decisions the user made.
   - **How to build, test, benchmark** (exact commands, machine settings, which scenarios are held out).
   - **Current numbers**: baseline vs current best per scenario, as fractions of both bounds.
   - **Architecture** of the current solution and where time goes now (profile + TMA summary).
   - **What was tried**: one line per technique family with results; pointer to the log.
   - **Why you think you are stuck**: the pattern you noticed, rules that blocked ideas, assumptions you could not test.
   - **Open ideas**, ranked, with estimates, including ones you were biased against.
   - **Known risks and pending questions for the user.**
3. Tell the user, in a few lines: current best, why you are handing off, the top three ideas for the next agent.

A fresh agent starts at phase 0 with that handoff.

### Final report (when the work ends)
Per-scenario table (baseline -> final, split by phase, % of each bound), held-out results, scaling, the idea table (tried and rejected, estimated vs measured), the hardware coverage table, known weaknesses, and what would be needed to go further.

---

## Expert reference (condensed)

**Back-of-envelope numbers** (approximate for recent x86 cores at ~4 GHz; measure your own machine): L1 4-5 cycles, L2 12-16, L3 40-70, DRAM 80-120 ns; branch mispredict 15-20 cycles; 64-bit integer divide 10-40+ cycles; uncontended atomic ~20 cycles, contended 100+; thread wake-up 1-50 us; syscall 0.1-1 us; issue width 4-8 uops/cycle; SIMD 4/8/16 fp32 lanes (SSE-NEON / AVX2 / AVX-512). Memory: 64 B cache lines; pages 4 KiB (huge: 2 MiB); L1D 32-48 KiB and L2 1-2 MiB per core, L3 shared, several MiB per core cluster; L1 sustains about 2-3 loads per cycle; one core reaches roughly 10-30 GB/s from DRAM, a desktop socket roughly 50-100 GB/s, servers several hundred GB/s across all cores.

**Models:** roofline: attainable = min(peak compute, operational intensity x bandwidth). Little's law: bandwidth = requests in flight x bytes per request / latency. Amdahl: S = 1 / ((1 - f) + f / s). Work/span: T_p >= max(work / p, span).

**Memory techniques:** contiguous arrays and indices instead of pointers; SoA/AoSoA and hot/cold splitting (only helps when memory-bound); smaller types and bitmaps; blocking/tiling; implicit tree layouts (Eytzinger, static B-trees) instead of pointer trees; software prefetch at distance ~ latency / time per iteration; interleave independent queries for memory-level parallelism; huge pages for TLB-heavy working sets; padding against cache-set conflicts and false sharing; fuse passes over the same data (loop or kernel fusion) and recompute cheap values instead of storing and reloading them; cut write traffic (in-place updates, non-temporal stores for outputs not re-read soon); partition or sort irregular accesses into sequential ones (e.g. radix-partition before scattering); compress when bandwidth-bound (delta encoding, quantization, bit packing); cache-oblivious recursion and Morton (Z-order) layouts for multi-level locality; keep streams few and sequential within pages so hardware prefetchers can follow them; align hot arrays to 64 B and avoid power-of-two strides (set conflicts, 4K aliasing); no allocation in hot paths (arenas, reused buffers, a fast allocator such as mimalloc, jemalloc or tcmalloc); NUMA first-touch placement.

**SIMD techniques:** vectorize across independent instances; masks and blends instead of branches; whole-vector early-exit tests; stream compaction (`vpcompress`); several accumulators for reductions; avoid gathers; bit-level parallelism on 64- or 512-bit words. Portable options: Highway, `std::simd`, ISPC. Check frequency effects of wide vectors on the target CPU.

**Tools:** Google Benchmark / nanobench / hyperfine; perf (record, annotate, stat, `--topdown`, c2c), toplev, VTune, AMD uProf; for small kernels: llvm-mca, uiCA, OSACA, nanoBench, `rdpmc`, likwid-perfctr, Cachegrind; flame graphs, off-CPU analysis; Coz (causal profiling: what speeding up a line would be worth); Cachegrind for deterministic counts; Compiler Explorer, llvm-mca, uiCA, OSACA; PGO, LTO, BOLT; OpenTuner and similar autotuners; Halide/TVM scheduling, Polly/Pluto for affine loops; STOKE-style superoptimization; egg (equality saturation). Memory: `perf mem`, likwid-perfctr (MEM, L2, L3, TLB groups), likwid-bench or STREAM for peaks, Intel PCM, VTune memory-access analysis, Cachegrind cache simulation, heaptrack, `numastat`.

**Frontier lesson** (AlphaDev, AlphaEvolve, STOKE, autotuners): the winning structure is a space of correct variants, a fast trustworthy automatic evaluator, and search with selection. Build the evaluator early and keep several candidates alive.

**Key references:** Bakhvalov, *Performance Analysis and Tuning on Modern CPUs* (easyperf.net); Slotin, *Algorithms for Modern Hardware* (en.algorithmica.org/hpc); Agner Fog's optimization manuals and instruction tables; uops.info; Drepper, *What Every Programmer Should Know About Memory*; Yasin, *A Top-Down Method for Performance Analysis*; Williams et al., *Roofline*; Mytkowicz et al., *Producing Wrong Data Without Doing Anything Obviously Wrong!*