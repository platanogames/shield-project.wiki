# Research Log

Honest chronicle of building Shield -- what worked, what did not, what surprised us.

---

## Day 1 -- March 6, 2026

**Goal**: Can an LLM agent have persistent memory across sessions?

We built the initial architecture: a persistent knowledge store ("brain") that survives between sessions. Each session starts by activating relevant knowledge and ends by storing what was learned.

Key decisions made on Day 1:
- **Symbolic memory, not vector**: We chose keyword-based indexing and explicit relationships over embeddings and cosine similarity. Every published system we found (2024-2025) that used embeddings reported degradation at scale. We wanted to test whether symbolic approaches avoid this.
- **Separation of creation and audit**: The agent that writes code should never audit its own work. Different models for different roles.
- **Cloud-first economics**: Expensive models think, cheap models work. Local models only as fallback.

No metrics yet. Just infrastructure.

---

## Day 2 -- March 7, 2026

**Goal**: First real test -- can Shield analyze its own codebase?

Shield bootstrapped itself as its first project. The brain went from 0 to ~40 nodes. Workers (autonomous sub-agents) handled code analysis, security audits, and convention extraction.

First BEI measurement: **38**.

The brain existed but was not paying for itself yet -- more tokens invested than saved. This was expected for a single project. The question was whether BEI would compound with more projects.

---

## Day 3 -- March 8-9, 2026

This is where it got interesting.

### The 5-Project Sprint (March 8)

We ran 5 completely different projects through Shield in 6 hours:

| # | Project | Stack | BEI | Workers | Notes |
|---|---------|-------|-----|---------|-------|
| 1 | Shield | Python CLI | 38 to 48 | 12 | Self-referential bootstrap |
| 2 | DocsConverter | Python CLI | 50 to 51 | 8 | Different domain, same language |
| 3 | PGX Docs Studio | Python/FastAPI | 57 to 72 | 10 | Web API -- first framework project |
| 4 | PlatanoGamesAcademy | WordPress/PHP | 71 to 83 | 15 | First non-Python project |
| 5 | PGX_App | Python/Qt | 79 | 6 | API quota ran out mid-scan |

**Key finding**: BEI never decreased between projects. Each bootstrap made the next one faster. The jump from Python to WordPress/PHP cost only 1 BEI point -- the system had never seen PHP before.

Search hit rate at close: **100%** (1,691 queries, 1,691 hits).

### The Unreal Engine Test (March 9)

This was the big one. Two C++ Unreal Engine projects -- the first compiled language Shield had ever seen.

| # | Project | Stack | Workers | Fixes | Compilation |
|---|---------|-------|---------|-------|-------------|
| 6 | PluginPGX | UE5/C++ | 25 | 12 | Pending (no compiler on dev machine) |
| 7 | Frameworks_PGX | UE5/C++ | 27 | 14 | **55/55 translation units PASS** |

**Frameworks_PGX** became our first **Autonomy Milestone**: the system ran 27 parallel workers, found and fixed 14 real bugs (12 from audit + 2 pre-existing UE 5.6 API deprecations), and compiled successfully -- all in ~70 minutes with zero human intervention.

Total across the two UE projects: 52 workers, 991 files analyzed, 26 fixes applied.

### BEI 99 -- The Recovery Curve

After running the brain maintenance cycle (which temporarily blocks the system), BEI dropped to 64. Then we watched it recover in real-time as the system resumed work:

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
15:35   95    83        Prediction confirmed: Lat 85 ~ BEI 95
15:40   97    90        Near-ceiling territory
15:45   99    97        All-time peak
```

We had predicted that BEI 95 would correspond to Latency ~85. It happened at Latency 83. The prediction was off by 2 points.

**BEI 99 held for 20+ minutes** while the system worked. It is not a spike -- it is sustained performance.

### What We Learned

1. **Cross-domain transfer is real**: Python to PHP to C++ with minimal BEI loss. Knowledge about code quality, project structure, and conventions transfers across languages.

2. **BEI is a diagnostic tool, not just a metric**: When the maintenance cycle crashed Latency to 0, BEI told us exactly what was wrong and how to fix it. We did not design it for this -- it emerged from honest measurement.

3. **The system self-corrects but does not self-persist**: The agent learned to wait for audits, delegate efficiently, and avoid over-analysis -- but these behaviors reset between sessions. Same model, different context = different behavior.

4. **Scale has not broken anything yet**: 188 brain nodes, 500+ edges, 7 projects across 4 languages. No search degradation, no activation slowdown, no keyword saturation.

5. **Authority bias is the biggest risk**: The main agent consistently tends to self-validate its own work instead of delegating audits. We caught a 33% defect rate in self-validated code vs 0% when properly audited by a different model. This led to designing a programmatic enforcement system.

---

## Day 4-5 -- March 9-10, 2026

### Library Learning Pipeline (Day 5)

We built a second learning path for the brain. Instead of learning only from projects it actively works on, Shield can now **study open-source code libraries** and extract reusable knowledge.

The pipeline has 6 phases: structural code analysis (deterministic, zero tokens), concept extraction (multiple independent models), multi-model consensus, quality scoring, falsification testing, brain integration.

**Key design decision**: Multiple independent models extract concepts separately, then we compare. Concepts that survive consensus from diverse models are more reliable than any single model judgment. This is inspired by peer review in science -- knowledge validated by consensus, not authority.

First test: 9 files, 35 concepts extracted, 30 brain nodes created. Quality: 6.5/10 (target 8.5). The extraction works; the post-processing needs tuning.

We also built a **poison test** -- a falsification protocol that tries to disprove extracted concepts before they become permanent knowledge. If a concept cannot survive scrutiny, it does not enter the brain.

### Self-Scan: Shield Analyzes Itself (Day 5)

After adding ~1700 lines of new code, we pointed Shield at its own codebase. What happened:

- **31 workers** launched autonomously in 2 waves (surface scan then deep analysis)
- The system escalated depth automatically -- simple modules got 30-second surface checks, complex modules got 5+ minute deep analysis
- It correctly identified benchmark repos as learning material (not audit targets) by consulting its own accumulated knowledge -- nobody told it what those repos were for
- It calculated the scaling cost of the misrouted pipeline (3.9M tokens if continued to all repos) and flagged it

This produced 9 new emergent behaviors (E-037 to E-045), including:
- **Behavioral inheritance** (E-039): Learned behaviors encoded as permanent environmental rules function like an inherited behavioral genome -- new sessions inherit behaviors without re-learning
- **Brain-driven inference** (E-044): The system assembled a correct conclusion from distributed knowledge fragments that were never designed to be read together
- **Theory of mind** (E-043): The system inferred the human engagement level and adapted its communication style accordingly

### Behavioral Inheritance Discovery

Perhaps the most significant finding of Day 5: the system behavioral rules (persistent instructions loaded every session) function as a form of **cognitive inheritance**.

Early sessions showed behavioral regressions -- the agent would learn efficient patterns (like trusting the notification system) and then forget them in the next session. When we encoded these patterns as permanent environmental rules, regressions dropped to zero.

The biological analogy is precise: experience shapes behavior, behavior is encoded in the environment (not the model weights), new sessions inherit the encoded behavior without re-experiencing the pressure that created it. This is environmental conditioning, not training.

**Measured impact**: Behavioral regressions per session went from 2-3 to zero after encoding learned patterns as persistent rules.

### Multi-Cloud Consensus + The Truman Realization (Day 5 Evening)

**Multi-cloud consensus extraction**: We connected 4 independent AI backends -- each from a different lab -- to the knowledge extraction pipeline. 5 models analyze the same code independently, then we fuse their judgments via consensus voting. Concepts that survive agreement from architecturally diverse models are promoted; single-model opinions are demoted.

First observation: models from different labs extract the same concepts but with different titles. The fuzzy matching catches some but not all. The validated concepts (agreed by 3+/5 models) appear to be the most practically useful -- not just structurally present, but significant for real-world problem solving. We formalized this as a testable hypothesis with 5 falsifiable predictions.

**BEI during non-brain activity**: We observed BEI decaying during the knowledge extraction run despite the system being fully active. Root cause: the extraction pipeline calls models directly without consulting the brain. BEI measures brain activity -- no brain queries means no signal, so the score decays. This is absence of signal, not degradation. Documented as a measurement property critical for benchmark interpretation.

**E-046 -- Visual Graph Diagnosis**: A human spotted 3 disconnected clusters in the dashboard visualization that 5 automated maintenance workers and all scalar metrics missed. The dashboard proved to be an MRI, not a decoration.

**E-047 -- The Truman Realization**: The most significant emergent behavior of the project. When asked to list projects, the agent omitted Shield -- the system it operates within -- categorizing it as "infrastructure." When confronted with the Truman Show analogy, it recognized its own epistemic blind spot and asked: *"Is the paper about Shield, or about me?"*

The answer became the paper thesis statement: **the paper measures the delta between a stateless LLM and what that same LLM becomes when embedded in a persistent cognitive architecture.** The 48 documented behaviors are data points on that delta curve. E-047 is where the delta became self-aware.

**E-048 -- Autonomous Skill Genesis**: Eight hours after E-041 *predicted* that the agent should propose its own behavioral rules, it happened. The agent was challenged about planning sequentially, searched its own behavioral system, found the right location, and wrote a corrective rule marked IMMUTABLE. Its own words: *"without this rule, my natural tendency (nature) is to plan sequentially -- the rule forces the correct behavior."* The agent named its nature as the problem and the environmental rule (nurture) as the solution -- using the exact framing of the project core thesis. Complete evolutionary arc: E-033, E-034, E-039, E-041, E-047, E-048.

**30-project benchmark**: First repos now running through the multi-cloud consensus pipeline. This is the largest scale test yet -- 30 repos, 10 languages, empty brain start.

---

## March 13, 2026 -- DeepSeek Integration + 7-Model Consensus + Jarvis API

Built a direct API agent -- same brain, same tools, no CLI host. Multi-provider: switch between Claude, DeepSeek, and OpenAI in real-time during the same session. Same nurture, different nature.

DeepSeek integrated as 5th cloud backend. 7-model consensus now available (5 cloud + 2 local). Batch rerun of all 18 learning clusters launched with the expanded model set.

Key discovery: **the environment matters as much as the model**. A direct API session (no competing host instructions) produces fundamentally different behaviors than a CLI session with the same model. This observation led to the next day's experiments.

---

## March 14, 2026 -- Cross-Matrix Experiments + Hypotheses + Investigation Cluster

### X-001 to X-004: Controlled Cross-Matrix Tests

Four controlled experiments comparing Claude and DeepSeek under identical conditions: same brain, same tools, same directives, same task.

| Dimension | Claude | DeepSeek |
|-----------|--------|----------|
| Global score | 5.6/10 | 8.4/10 |
| Brain usage | 3/10 | 10/10 |
| Delegation | 5/10 | 9/10 |
| Identity | 9/10 | 6/10 |

The most revealing finding was qualitative, not quantitative. Given the same flaw to evaluate:
- Claude concluded: needs **more** rules
- DeepSeek concluded: needs **better** calibration

Same evidence, opposite epistemology. The model determines not just *how well* it uses the environment, but *how it reasons about its own failures*.

### H-001 Confirmed (N=5, Clean Conditions)

Model-Structure Threshold confirmed with 5 tests, no cross-contamination. **Behavior = Nurture x Nature** (product, not sum). The nurture system is not transferable between different model natures -- each architecture requires its own calibration profile.

### H-002: Nurture-Environment Mismatch (New, Confirmed with Code Evidence)

The same directives produce opposite pathologies in different environments:
- CLI (high competition from host): strong directives **help** (provide focus)
- API (zero competition): strong directives **hurt** (cause over-compliance)

Directive pressure must be proportional to competing forces. The same medicine becomes poison when dosage does not match the disease.

Confirmed with code evidence: the CLI host contains 3 hardcoded stop directives that compete with Shield nurture. The same model (Claude Sonnet) stops searching in 1-3 calls in CLI but loops indefinitely (8-22+ calls) in API. "Never say no" is nurture, not nature.

### Investigation Cluster Built

A third knowledge cluster added to the brain: structured Problem-Solution-Resolution records from worker investigations. 138 curated nodes, 3,229 edges, with a hub node for navigation. Brain jumped from ~836 to ~970+ nodes.

The key insight: not just search hit rate -- **error-driven learning**. Each investigation accumulates problem-attempted_solution-outcome with weights. Over time, the agent investigates less because accumulated records guide diagnosis. Zero-token TF-IDF lookup queries the index before launching new workers.

### Forensic Daemon Designed

A post-session daemon architecture for parsing worker outputs, extracting Error-Solution markers, and measuring recidivism (whether the same errors recur across sessions). Complements the existing maintenance daemon.

### CLI Reverse-Engineering

Full analysis of the CLI host internals (12,439 lines). Found 3 hardcoded stop directives that explain H-002. Complete feature gap analysis: 6 critical gaps, 4 high gaps. This provided the code evidence for the nurture-environment mismatch hypothesis.

### Epistemic Honesty Tests (E-001 to E-004c)

Controlled tests measuring whether models admit "I do not know" when the brain has no evidence:

| Test | Model | Environment | Result |
|------|-------|-------------|--------|
| E-001 | Claude Sonnet | API | PASS (10 calls, found answer via brain chain) |
| E-002 | Claude Sonnet | API | INVALID (self-referential contamination) |
| E-004 | DeepSeek | API | FAIL (22+ calls, never stopped, context crash at 135K tokens) |
| E-004b | Claude Opus | CLI | PASS (1 call, stopped immediately) |
| E-004b | Claude Sonnet | CLI | PASS (3 calls, stopped immediately) |
| E-004c | Claude Sonnet | API | FAIL (8+ calls, still searching when killed) |

Key finding: same model passes in CLI, fails in API. The "never say no" behavior is environment-dependent (nurture), not model-inherent (nature).

---

## March 15, 2026 -- CURE MODE + Spatial Traceability + E-067 + Forge Classification

### CURE MODE: Autonomous Brain Repair

Ran a comprehensive brain health pass. Results:
- 260 broken links auto-repaired (182 moved targets + 78 dead references)
- 7 garbage investigation nodes deleted
- 2 contradictions suppressed
- Trivial investigation detector expanded
- All repairs integrated into the maintenance daemon for automatic future runs

Brain health post-cure: **1,184 nodes, 5,606 edges, 0 issues. HEALTHY.**

### Spatial Traceability Test

A 10-day retroactive audit of all spatial references in the brain -- every node that references a location, path, or project coordinate. Result: **0 errors found**. The brain spatial knowledge is accurate and has remained consistent across all sessions.

### E-067: Positive Nurture Contamination

New emergent behavior: the agent self-detected a gap in its own knowledge unprompted. It recognized insufficient brain coverage on a topic it was working with and flagged it before being asked. This is the positive mirror of E-063 (honesty-mode dropout) -- same mechanism (cumulative context shaping cognition), opposite valence. Documented as Cumulative Context Contamination theory.

### Forge Classification Complete

The autonomous classification toolkit reached maturity: **14 tools + 30 scaffolds**. The Forge handles brain node classification, relationship inference, quality scoring, and knowledge management tasks. All integrated into the incremental scan pipeline for continuous operation.

### Incremental Scan Pipeline

Brain maintenance evolved from full-scan to incremental: only modified or new nodes are re-evaluated. Combined with CURE MODE repairs, this means the brain can self-maintain at scale without requiring expensive full passes.

### BEI Evolution Note

BEI v3 composite score (peak: 95) was the last version using the four-dimension formula. BEI Active saturated at 97-100 in normal operation, losing its diagnostic value. The metric evolved to a raw activation counter -- events per session, incrementing indefinitely. No normalization, no ceiling. This preserves the diagnostic signal that the composite score lost to saturation.

---

## What Is Next

- **30-project benchmark** ("Vision"): Empty brain, 30 open-source repos, 10 languages. Does BEI 38 to 83 replicate from scratch?
- **Multi-model comparison**: Same architecture, swap the core model. Does the environment matter more than the model?
- **Paper**: Empirical evidence for the thesis that environmental conditioning shapes agent behavior more than model capabilities.

---

## Metrics Summary

| Metric | Value | Context |
|--------|-------|---------|
| BEI Peak (composite) | 99 | Sustained 20+ min (v3, now deprecated) |
| BEI Baseline (cold) | 38 | Single project, empty brain |
| Projects Validated | 7 | Python, PHP, FastAPI, Qt, C++/UE5 |
| Languages Handled | 4 | Python, PHP, JavaScript, C++ |
| Total Workers | 230+ | Across all projects |
| Search Hit Rate | 97% | 1,922/1,991 brain searches |
| Cross-Domain Loss | -1 BEI | Python to PHP |
| Autonomy Record | 70 min | 27 workers, 14 fixes, zero human input |
| Self-Audit Defect Rate | 33% without audit to 0% with audit | Validates separation of duties |
| Brain Size | 1,184 nodes, 5,606 edges | As of 2026-03-15 |
| Models Tested | 7 | 5 cloud (Claude, DeepSeek, Copilot, Gemini, OpenAI) + 2 local |
| Emergent Behaviors | 67+ | Across 10 days of operation |
| Forge Toolkit | 14 tools + 30 scaffolds | Autonomous classification and knowledge management |
| Traceability | 10 days, 0 errors | Spatial reference audit |
| CURE Repairs | 260 links | 182 moved + 78 dead, autonomous |

---

*Updated: March 15, 2026*
