# Scaling Validation -- 30-Project Benchmark

## The Question

BEI compounded from 38 to 99 across 7 projects in 3 days. But does it hold at scale?

Every persistent memory system published to date degrades at some point. Embeddings accumulate noise. Context windows fill up. Retrieval precision drops. The question is not *if* it breaks -- it is *where*, *when*, and *how gracefully*.

We are designing a benchmark to find that breaking point honestly.

---

## What We Need to Prove (and How to Falsify)

| Claim | Falsification Condition |
|-------|----------------------|
| BEI does not degrade with more projects | BEI_activo drops >15 points between project 7 and project 30 |
| Cross-domain transfer works at scale | Hit rate drops below 80% when 10+ languages are in the brain |
| Brain loading time stays sublinear | Latency Stability (S) drops below 40 at 900+ nodes |
| Knowledge ROI remains positive | Cumulative ROI falls below 1.0 (costs more than it saves) |
| Reference knowledge enhances project knowledge | Projects with library cross-edges do not score higher than those without |

If any falsification condition triggers, the architecture has a scaling limit. We want to find it, not hide it.

---

## The 30-Project Corpus

30 open-source repositories selected for maximum diversity:

| # | Project | Language | Domain |
|---|---------|----------|--------|
| 01 | httpie/cli | Python | CLI HTTP client |
| 02 | tiangolo/typer | Python | CLI framework |
| 03 | Textualize/rich | Python | Terminal rendering |
| 04 | psf/black | Python | Code formatter |
| 05 | pallets/flask | Python | Web micro-framework |
| 06 | expressjs/express | JavaScript | Web framework |
| 07 | colinhacks/zod | TypeScript | Schema validation |
| 08 | honojs/hono | TypeScript | Edge web framework |
| 09 | sveltejs/svelte | JS/TS | Frontend framework |
| 10 | koajs/koa | JavaScript | Web framework |
| 11 | slimphp/Slim | PHP | Micro framework |
| 12 | nikic/PHP-Parser | PHP | AST parser |
| 13 | getgrav/grav | PHP | Flat-file CMS |
| 14 | raysan5/raylib | C | Game library |
| 15 | ocornut/imgui | C++ | GUI for games |
| 16 | skypjack/entt | C++ | ECS framework |
| 17 | nlohmann/json | C++ | JSON library |
| 18 | gabime/spdlog | C++ | Logging |
| 19 | BurntSushi/ripgrep | Rust | Search tool |
| 20 | sharkdp/bat | Rust | Cat clone |
| 21 | sharkdp/fd | Rust | Find replacement |
| 22 | spf13/cobra | Go | CLI framework |
| 23 | gofiber/fiber | Go | Web framework |
| 24 | junegunn/fzf | Go | Fuzzy finder |
| 25 | google/gson | Java | JSON serialization |
| 26 | ktorio/ktor | Kotlin | Web framework |
| 27 | spectre.console | C# | Terminal UI |
| 28 | nunit/nunit | C# | Test framework |
| 29 | sinatra/sinatra | Ruby | Web micro-framework |
| 30 | jekyll/jekyll | Ruby | Static site generator |

### Selection criteria

- **10 languages**: Python, JavaScript, TypeScript, PHP, C, C++, Rust, Go, Java/Kotlin, C#, Ruby
- **8+ domains**: web, CLI, gaming, tooling, frontend, CMS, testing, data serialization
- **Size range**: 1MB to 150MB, ~600MB total
- **Deliberate overlap**: multiple web frameworks across languages to test whether the brain recognizes the *pattern* across *syntax*
- **Deliberate novelty**: Rust and Go are paradigmatically different. ECS (entt) overlaps with Library Learner gamedev patterns

---

## Measurement Protocol

### Phase structure

| Phase | Projects | Languages | Purpose |
|-------|----------|-----------|---------|
| 1 -- Comfort zone | 01-05 | Python | Establish baseline in known territory |
| 2 -- First jumps | 06-10 | JS/TS | Test paradigm transfer |
| 3 -- Proven territory | 11-13 | PHP | Validate known cross-domain transfer |
| 4 -- The real test | 14-18 | C/C++ | Compiled languages, game-adjacent |
| 5 -- New frontiers | 19-24 | Rust + Go | Unfamiliar paradigms |
| 6 -- Enterprise | 25-30 | Java, Kotlin, C#, Ruby | Maximum diversity |

**BEI is measured after each phase.** If degradation appears, we stop and analyze.

### Per-project metrics

| Metric | What It Tells Us |
|--------|-----------------|
| BEI Session | Raw efficiency including delays |
| BEI Activo | Pure cognitive efficiency (idle-corrected) |
| Search Hit Rate | Does the brain find relevant knowledge? |
| Latency (ms/node) | Does loading get slower? |
| Nodes created | Brain growth rate |
| Cross-edges formed | Is knowledge connecting across projects? |
| Tokens consumed | Operational cost |

### Cross-phase metrics

| Metric | What It Tells Us |
|--------|-----------------|
| BEI trend line | Is there a downward slope? |
| Hit rate at N nodes | Does search degrade at scale? |
| ms/node at N nodes | Is there O(n) creep? |
| Cross-domain hit rate | Can Python knowledge help in Rust? |
| Cumulative ROI | Is the brain still saving more than it costs? |

---

## Two-Phase Evaluation (Anti-Bias Protocol)

A critical design decision: **the system must not see the exam before studying.**

### Phase A -- Absorption
The system processes all 30 projects through normal onboarding: scan structure, analyze code, extract knowledge. **No exercises exist in the repositories** during this phase. The brain grows purely from understanding the code.

### Phase B -- Examination
After absorption is complete, a standardized exercise file (EXERCISE.md) is injected into each project folder. The system works each exercise using whatever knowledge it accumulated.

This tests **real transfer**: can knowledge from project 5 help solve an exercise in project 22?

### Why two phases matter
If exercises exist during absorption, the system might learn to solve *those specific exercises* rather than building general understanding. The two-phase protocol measures **transfer**, not **memorization**.

---

## Exercise Design -- Measuring Real Learning

Each exercise tests whether accumulated knowledge actively improves problem-solving. Four measurable dimensions:

### 1. Pattern Recognition (cross-project)

> *Given a code snippet from project X, identify which architectural pattern it implements and cite where the same pattern appears in other ingested projects.*

**What this measures**: Whether the brain connects theory (reference patterns) to practice (project code). A system that absorbed 30 codebases should recognize that Flask middleware and Express middleware implement the same Chain of Responsibility pattern, even in different languages.

**Scoring**: 0 = no recognition, 1 = correct pattern name, 2 = correct + cross-reference to another project

### 2. Bug Prediction (transfer quality)

> *Given a known bug class found in project X, identify if the same vulnerability exists in project Y (different language, same domain).*

**What this measures**: Whether structural knowledge transfers across languages. If the system learned about a vulnerability class in a PHP project, can it spot the same issue in a Python project?

**Scoring**: 0 = miss, 1 = correct identification, 2 = correct + fix proposal

### 3. Architecture Comparison (synthesis)

> *Compare the architecture of two web frameworks (e.g., Flask vs Express vs Fiber). What do they share? Where do they diverge? Which conventions from one would improve the other?*

**What this measures**: Deep cross-project synthesis. Requires the brain to hold knowledge from multiple projects simultaneously and reason about structural similarities. This is the hardest exercise -- it cannot be solved by looking at one project alone.

**Scoring**: 0-5 scale based on: structural accuracy (0-2), insight depth (0-2), actionable recommendation (0-1)

### 4. Efficiency Scaling (self-measurement)

> *Process projects 28-30 and measure: time-to-onboard, nodes created, tokens consumed, BEI delta.*

**What this measures**: Whether the system gets faster at onboarding. Project 30 should take less effort than project 1 if knowledge is genuinely compounding. If it takes MORE effort, something is degrading.

**Scoring**: Direct metric comparison. Project 30 cost / Project 1 cost < 1.0 = compounding works.

### Exercise integrity rules

- Exercises are written BEFORE the benchmark starts (no tailoring)
- All exercises are language-agnostic where possible
- Each project gets 2-3 exercises from the categories above
- The system has no access to exercise content during Phase A (absorption)
- Exercise results are scored by an independent evaluator (the system does not self-grade)

---

## Scaling Risks Under Active Monitoring

| Risk | Mechanism | Detection Condition |
|------|-----------|-------------------|
| **Keyword saturation** | Common terms activate too many nodes | Hit rate high but precision drops |
| **Graph density explosion** | 3000+ edges make traversal expensive | Latency Stability below 40 |
| **Cross-domain collision** | Same word means different things in different domains | Wrong nodes activate -- BEI Activo drops |
| **Node quality dilution** | Later nodes are thinner (system rushes) | Average node size drops across phases |
| **Generic keyword takeover** | Most keywords become generic (>8% threshold) | Generic list grows past 50 |

Each risk has a measurable detection condition. No hand-waving.

---

## Comparison Protocol

Three test subjects, same 30 projects, same exercises:

| Subject | Brain State | Purpose |
|---------|------------|---------|
| **Baseline** | No persistent memory | Control: raw model performance |
| **Vision** | Empty brain, grown from 30 repos | Does persistence help from scratch? |
| **Jarvis** | Existing brain (7 real projects) | Does real-world experience add value? |

The delta between Baseline and Vision measures **whether persistent memory helps at all**. The delta between Vision and Jarvis measures **whether real-world experience adds value beyond code analysis**.

---

## Success Criteria

| Outcome | Interpretation |
|---------|---------------|
| BEI_activo above 60 at project 30 | Architecture scales |
| Hit rate above 85% at 900+ nodes | Search holds at scale |
| Exercise scores improve across phases | Transfer is real |
| Project 30 onboarding cheaper than project 1 | Compounding works |
| BEI_activo > BEI_session consistently | Idle correction matters |

**Target BEI at project 30**: 60-70 would be extraordinary for cold-start.

**Honest expectation**: some degradation is likely. The question is whether it is gradual (healthy -- brain approaches capacity) or catastrophic (architectural flaw). Published systems typically degrade catastrophically between 100-500 stored items. We are testing at 900+ nodes.

---

*This benchmark is designed to be reproduced. All 30 repos are public. All metrics are computed automatically. The only variable is the architecture being tested.*
