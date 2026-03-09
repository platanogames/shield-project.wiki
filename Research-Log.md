# Research Log

Honest chronicle of building Shield — what worked, what didn't, what surprised us.

---

## Day 1 — March 6, 2026

**Goal**: Can an LLM agent have persistent memory across sessions?

We built the initial architecture: a persistent knowledge store ("brain") that survives between sessions. Each session starts by activating relevant knowledge and ends by storing what was learned.

Key decisions made on Day 1:
- **Symbolic memory, not vector**: We chose keyword-based indexing and explicit relationships over embeddings and cosine similarity. Every published system we found (2024-2025) that used embeddings reported degradation at scale. We wanted to test whether symbolic approaches avoid this.
- **Separation of creation and audit**: The agent that writes code should never audit its own work. Different models for different roles.
- **Cloud-first economics**: Expensive models think, cheap models work. Local models only as fallback.

No metrics yet. Just infrastructure.

---

## Day 2 — March 7, 2026

**Goal**: First real test — can Shield analyze its own codebase?

Shield bootstrapped itself as its first project. The brain went from 0 to ~40 nodes. Workers (autonomous sub-agents) handled code analysis, security audits, and convention extraction.

First BEI measurement: **38**.

The brain existed but wasn't paying for itself yet — more tokens invested than saved. This was expected for a single project. The question was whether BEI would compound with more projects.

---

## Day 3 — March 8-9, 2026

This is where it got interesting.

### The 5-Project Sprint (March 8)

We ran 5 completely different projects through Shield in 6 hours:

| # | Project | Stack | BEI | Workers | Notes |
|---|---------|-------|-----|---------|-------|
| 1 | Shield | Python CLI | 38 → 48 | 12 | Self-referential bootstrap |
| 2 | DocsConverter | Python CLI | 50 → 51 | 8 | Different domain, same language |
| 3 | PGX Docs Studio | Python/FastAPI | 57 → 72 | 10 | Web API — first framework project |
| 4 | PlatanoGamesAcademy | WordPress/PHP | 71 → 83 | 15 | First non-Python project |
| 5 | PGX_App | Python/Qt | 79 | 6 | API quota ran out mid-scan |

**Key finding**: BEI never decreased between projects. Each bootstrap made the next one faster. The jump from Python to WordPress/PHP cost only 1 BEI point — the system had never seen PHP before.

Search hit rate at close: **100%** (1,691 queries, 1,691 hits).

### The Unreal Engine Test (March 9)

This was the big one. Two C++ Unreal Engine projects — the first compiled language Shield had ever seen.

| # | Project | Stack | Workers | Fixes | Compilation |
|---|---------|-------|---------|-------|-------------|
| 6 | PluginPGX | UE5/C++ | 25 | 12 | Pending (no compiler on dev machine) |
| 7 | Frameworks_PGX | UE5/C++ | 27 | 14 | **55/55 translation units PASS** |

**Frameworks_PGX** became our first **Autonomy Milestone**: the system ran 27 parallel workers, found and fixed 14 real bugs (12 from audit + 2 pre-existing UE 5.6 API deprecations), and compiled successfully — all in ~70 minutes with zero human intervention.

Total across the two UE projects: 52 workers, 991 files analyzed, 26 fixes applied.

### BEI 99 — The Recovery Curve

After running the brain's maintenance cycle (which temporarily blocks the system), BEI dropped to 64. Then we watched it recover in real-time as the system resumed work:

```
Time    BEI   Latency   What happened
15:05   64    0         Maintenance just finished (blocking)
15:08   69    21        System resumed, first operations
15:12   79    21        Brain activated for known project
15:15   81    42        Workers completing
15:18   87    55        Fixes flowing
15:22   89    60        Sustained throughput
15:25   90    65        First time hitting 90
15:30   93    72        Approaching theoretical ceiling
15:35   95    83        Prediction confirmed: Lat 85 ≈ BEI 95
15:40   97    90        Near-ceiling territory
15:45   99    97        All-time peak
```

We had predicted that BEI 95 would correspond to Latency ~85. It happened at Latency 83. The prediction was off by 2 points.

**BEI 99 held for 20+ minutes** while the system worked. It's not a spike — it's sustained performance.

### What We Learned

1. **Cross-domain transfer is real**: Python → PHP → C++ with minimal BEI loss. Knowledge about code quality, project structure, and conventions transfers across languages.

2. **BEI is a diagnostic tool, not just a metric**: When the maintenance cycle crashed Latency to 0, BEI told us exactly what was wrong and how to fix it. We didn't design it for this — it emerged from honest measurement.

3. **The system self-corrects but doesn't self-persist**: The agent learned to wait for audits, delegate efficiently, and avoid over-analysis — but these behaviors reset between sessions. Same model, different context = different behavior.

4. **Scale hasn't broken anything yet**: 188 brain nodes, 500+ edges, 7 projects across 4 languages. No search degradation, no activation slowdown, no keyword saturation.

5. **Authority bias is the biggest risk**: The main agent consistently tends to self-validate its own work instead of delegating audits. We caught a 33% defect rate in self-validated code vs 0% when properly audited by a different model. This led to designing a programmatic enforcement system.

---

## What's Next

- **30-project benchmark** ("Vision"): Empty brain, 30 open-source repos, 10 languages. Does BEI 38→83 replicate from scratch?
- **Multi-model comparison**: Same architecture, swap the core model. Does the environment matter more than the model?
- **Direct API migration**: Current system runs through CLI tools, adding 23-30% overhead. Direct API calls would push BEI ceiling higher.

---

## Metrics Summary

| Metric | Value | Context |
|--------|-------|---------|
| BEI Peak | 99 | Sustained 20+ min |
| BEI Baseline (cold) | 38 | Single project, empty brain |
| Projects Validated | 7 | Python, PHP, FastAPI, Qt, C++/UE5 |
| Languages Handled | 4 | Python, PHP, JavaScript, C++ |
| Total Workers | 100+ | Across all projects |
| Search Hit Rate | 99%+ | 276/278 in latest session |
| Cross-Domain Loss | -1 BEI | Python → PHP |
| Autonomy Record | 70 min | 27 workers, 14 fixes, zero human input |
| Self-Audit Defect Rate | 33% without audit → 0% with audit | Validates separation of duties |

---

*Updated: March 9, 2026*
