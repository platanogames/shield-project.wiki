# Research Log

A day-by-day chronicle of the first two weeks of continuous operation. Each section records what happened, the approximate numbers, the dead ends, and the things that surprised us. Implementation details are intentionally omitted; the full evidence base is retained in the private research repository.

---

## Overview

Everything that follows was built in public, with every session logged and every metric recorded. The log covers March 8–18, 2026 — the first thirteen days. Operation has continued past this window; later observations are summarized in **[Results](Results)** and **[Observed Behaviors](Observed-Behaviors)**.

| Span | 13 days (March 8–18, 2026) |
|------|------|
| Commits during the period | ~430 |
| Knowledge graph at close | ~2,400 nodes · ~21K edges |
| Projects validated during the period | 14 across 8 programming languages |
| Background work runs dispatched | 500+ |

---

## Final state at Day 13

| Metric | Value |
|--------|-------|
| Nodes | ~2,400 |
| Edges | ~21,000 |
| Edge/node ratio | ~8.8 |
| Average degree | ~17.8 |
| Largest hub | 634 connections |
| Indexed keywords | ~7,200 |
| Telemetry events captured | ~42,700 |
| Retrieval calls at zero token cost | ~18,700 |
| Error→solution pairs captured | 171 |
| Library clusters curated | 26 |

![Knowledge constellation at the close of Day 13](assets/brain-explorer-2411-nodes.png)

---

## Knowledge distribution at Day 13

| Category | Nodes | Share | What it contains |
|----------|-------|-------|------------------|
| Library | 1,392 | 57% | 26 open-source libraries across C, C++, Go, Python, JavaScript, PHP, Rust, Java |
| Errors | 402 | 17% | Error→solution pairs extracted from the system's own failures |
| Investigations | 311 | 13% | Deep-analysis outputs with traceability |
| Projects | 158 | 7% | Architecture maps, hotspots, and conventions for 14 real projects |
| Design | 116 | 5% | Architectural decisions, hypotheses, experimental results |
| Other | 48 | 2% | Patterns, directives, identity, conventions |

![Knowledge distribution across categories](assets/fig-knowledge-distribution.png)

---

## Day 1 — March 8: Birth (0 → ~100 nodes)

The system starts with its own architecture. Thirty-two nodes, sixty-eight edges, two visible clusters: design/philosophy and architecture documentation — connected but structurally distinct.

![Day 1 — first graph, thirty-two nodes](assets/brain-day1-32-nodes.png)

The first project onboarded is the system itself. Within hours, three more projects enter, spanning Python, FastAPI, and WordPress/PHP. Each addition visibly changes the graph's shape.

The most striking event of Day 1: between 9:28 PM and 9:48 PM, the graph jumps from 73 to 95 nodes as a background scan runs over a previously-unseen project. Twenty-two nodes in twenty minutes, zero human input. The first sign that autonomous scanning generates knowledge faster than manual analysis.

Day 1 closes with the **Brain Efficiency Index (BEI)** at 72 out of 100. BEI is the first health metric — four dimensions combined into a single score. It will not survive Day 10.

![Day 1 end — BEI at 72, ~100 nodes, 5 projects. Historical snapshot; BEI has since been retired and the current measurement approach has evolved materially.](assets/brain-day1-bei-72.png)

---

## Days 2–3 — March 9–10: First C++ Projects (~100 → ~400 nodes)

The first Unreal Engine C++ plugin enters. Then a family of 28 C++ plugins — nine-hundred-plus files, years of accumulated code. The graph now spans Python, PHP, JavaScript, and C++ simultaneously.

Library ingestion activates for the first time. Abstract concepts begin appearing as nodes: spatial-partitioning, command-pattern, finite-state-machine. The system is no longer just recording project architectures — it is learning transferable patterns.

Background work grows to 30+ parallel runs. Each run card shows role, provider, duration, and output volume.

![A session startup with multiple parallel providers](assets/jarvis-startup.png)

---

## Days 4–5 — March 11–12: Epistemic Immune System

The first self-diagnostic crisis. Background workers were producing findings, but how do you know a finding is real and not a hallucination? A forensic pipeline is designed: every bug fixed becomes a knowledge node with problem, solution, file path, and severity. Error-driven learning becomes a first-class pathway.

Local models are tested for audit quality. Result: a 71% false-positive rate on code audit (five of seven findings hallucinated). Local models are reclassified to translation and batch classification only; higher-capability providers handle all audits from this point forward.

A dedicated subregion is designed for worker-driven deep-analysis outputs, cross-indexed for traceability and kept separate from project and library knowledge.

**Sixty-three parallel work runs in one session. Forty-four bugs fixed.**

![Autonomous background work at scale](assets/daemon-console-31-workers.png)

---

## Day 6 — March 13: The visualization wall (~700 nodes)

At approximately seven hundred nodes, the CPU-based force-graph hits its practical limit. The graph renders, but interaction is sluggish. Labels are unreadable. Hover tooltips lag.

This is a measurement, not a failure. The force-graph served well from Day 1; the transition to GPU-accelerated rendering is scheduled.

![Day 6 — force-graph at its practical limit](assets/brain-day6-700-nodes.png)

Cluster filtering becomes the main navigation mode. Library knowledge now dominates the graph: multi-model validation produces enough consensus-filtered nodes that the library regions outweigh project regions.

---

## Day 7 — March 14: Investigation cluster born (+470 nodes in one day)

The largest single-day growth. Three things happen simultaneously:

1. Library ingestion runs at scale across multiple targets — multi-model validation dispatches many chunks in parallel.
2. A new subregion is built from historical investigation output, converting 138 prior worker outputs into structured, cross-referenced nodes.
3. A background process begins autonomously extracting error/solution pairs from every completed work run.

The graph grows by roughly 470 nodes in a day. A new structural feature appears on the right side: nodes with no project color, because they represent cross-cutting error patterns rather than project-specific knowledge.

![Day 7 — new cross-cutting cluster visible, ~866 nodes](assets/brain-day7-investigation-cluster.png)

A three-region structure becomes visible for the first time: a large project mass on the left, design and architecture bridges in the middle, and an error-driven cross-cutting cluster on the right.

A semantic-lookup tool is built over the investigation subregion, at zero token cost per query. Test result: an unrelated query ("cooking recipes") returns zero hits; a plausible technical query returns five exact matches with file:line references. Knowledge is now addressable.

During the same day, an epistemic test is run: does the system admit "I don't know" when its index has no evidence? The same base model, in one host environment, stops in one to three calls; in a different host environment, the same model loops twenty-two or more calls before giving up. Epistemic honesty is a property of the environment around the model, not of the model alone.

---

## Days 8–9 — March 15–16: Autonomous maintenance

The maintenance daemon of that period — an early version since substantially evolved — runs its first fully autonomous quality cycle: health scan, cluster bridging, edge validation, metrics refresh.

Result: zero orphan nodes (was thirteen); zero dangling edges; zero unresolved contradictions.

The orphan-bridge rule is discovered empirically — connecting orphans only to other orphans creates isolated mini-clusters. Each orphan must bridge to at least one node in the main connected component. The maintenance process now enforces this automatically.

![Autonomous maintenance cycles](assets/keeper-autonomous.png)

Commits per day peak around forty-five during this window.

![Commits per day across the first thirteen days](assets/fig-commits-per-day.png)

---

## Day 10 — March 17: Retirement of BEI

After eight calibration rounds over ten days, the **Brain Efficiency Index (BEI)** is deprecated.

Three documented failures:

- **Self-contamination.** The dashboard displaying the score generated roughly ninety percent of the events used to compute the score. The measurement instrument was contaminating the measurement. Twenty-four hundred raw events reduced to about one hundred thirty clean samples after filtering observer traffic.
- **Saturation.** One of the four dimensions always scored at the maximum, because it measured an operation that always succeeded. A metric that never changes carries no information.
- **Undiagnosable composite.** When the score dropped, it could not tell you which dimension failed. You had to decompose anyway, making the composite redundant.

BEI is replaced by a set of decomposed metrics — one per subsystem — each independently actionable. The full calibration history is preserved as part of the measurement narrative; it is a case study in how measuring a system changes the system. The current measurement approach has evolved further since; details are in the research paper.

![Decomposed subsystem panel that replaced BEI — historical snapshot; measurement has evolved further since.](assets/session-efficiency-panel.png)

---

## Day 11 — March 18: GPU visualization + dashboard redesign

A GPU-accelerated constellation viewer replaces the CPU force-graph. Twenty-four hundred nodes and twenty-one thousand edges render in real time at sixty frames per second. The visualization that struggled at seven hundred nodes now handles roughly three times that without frame drops.

Features: interactive search with live highlight, filterable histograms (degree, confidence, date), a timeline with growth-animation playback, detail panels on selection, relation-type filtering.

![GPU-rendered constellation at ~2,400 nodes](assets/brain-explorer-2411-nodes.png)

The dashboard is redesigned in parallel. The old composite widget is gone; each subsystem has its own panel with independent metrics. Left-sidebar navigation, card-based layout, real-time status feeds.

![Dashboard after redesign](assets/dashboard-v2-2411-nodes.png)

Three phases are visible in the growth curve at this point:

- **Bootstrap (Days 1–5).** Project onboarding drives growth at roughly fifty nodes per day.
- **Acceleration (Days 6–7).** Library ingestion and the cross-cutting cluster produce a peak around four hundred per day.
- **Sustained (Days 8–11).** All autonomous processes running at roughly three hundred per day.

![Growth curve across the first thirteen days](assets/fig-brain-growth.png)

---

## Library inventory at Day 13 (26 clusters, ~1,400 nodes)

Each library was processed by a **multi-model consensus pipeline** before entering the knowledge graph — at its peak, seven independent models voting per concept, with single-model outputs unable to create a node. This ingestion approach has since been superseded; its details are part of the historical record and are reserved for the paper. The resulting clusters, listed below, remain in the knowledge graph as historical artifacts.

| Cluster | Language | Nodes | Domain |
|---------|----------|-------|--------|
| raylib | C | 107 | Game development, graphics |
| nlohmann-json | C++ | 105 | JSON parsing |
| php-parser | PHP | 84 | AST parsing |
| black | Python | 82 | Code formatting |
| typer | Python | 80 | CLI frameworks |
| entt | C++ | 68 | Entity component system |
| rich | Python | 64 | Terminal rendering |
| hono | TypeScript | 62 | Web framework |
| gson | Java | 61 | JSON serialization |
| svelte | JavaScript | 54 | UI framework |
| bat | Rust | 51 | File viewer |
| ripgrep | Rust | 50 | Search tool |
| flask | Python | 48 | Web framework |
| slim | PHP | 48 | Micro-framework |
| express | JavaScript | 47 | Web framework |
| cobra | Go | 43 | CLI framework |
| fzf | Go | 40 | Fuzzy finder |
| imgui | C++ | 39 | Immediate-mode GUI |
| spdlog | C++ | 39 | Logging |
| grav | PHP | 38 | CMS |
| zod | TypeScript | 37 | Schema validation |
| koa | JavaScript | 37 | Web framework |
| fd | Rust | 31 | File finder |
| gamedev-patterns | Multi | 30 | Design patterns |
| fiber | Go | 27 | Web framework |
| nurture-patterns | Multi | 20 | Behavioral patterns |

![Library clusters by size](assets/fig-library-clusters.png)

---

## Projects validated during the period (14)

| Project | Stack | Background runs | Quality score |
|---------|-------|-----------------|---------------|
| System under development | Python | 80+ | 9/10 |
| Documentation tool | Python | 12 | 8/10 |
| Docs studio | Python / FastAPI | 15 | 9/10 |
| Learning academy | WordPress / PHP | 20 | 9/10 |
| Desktop application | Python / Qt | 8 | pending |
| UE5 plugin | C++ / Unreal 5.4 | 11 | 9/10 |
| UE5 plugin suite (28 plugins) | C++ / Unreal 5.4 | 25 | 9/10 |
| CLI prototype | Go | in progress | — |
| + library analyses | Multi | 200+ | — |

---

## Background work

Five hundred-plus background runs across the thirteen-day window. Three tiers in terms of cost structure: subscription CLIs (zero marginal cost), API-based providers (pay-per-use), and local models (zero cost, narrow scope).

![Work dispatches over time](assets/fig-worker-timeline.png)

Routing prioritizes subscription capacity first, falls back to API providers for capability gaps, and uses local models only for classification and translation. The priority ordering is tuned from measured audit quality, not set in advance.

---

## Error→solution capture (171 entries at Day 13)

Every bug fixed during development was captured to a searchable index with problem, solution, file, line, severity, confidence, and domain tags. A subsequent query replaces a fresh investigation.

![Captured errors by severity](assets/fig-forensic-severity.png)

| Severity | Count | Share |
|----------|-------|-------|
| HIGH | 81 | 47% |
| MEDIUM | 75 | 44% |
| LOW | 15 | 9% |

The system's own failures become its training data, indexed alongside its positive knowledge.

---

## Telemetry (~42,700 events)

The largest event class by volume: retrieval calls against the local index (~18,700). Each call is at zero token cost and sub-50ms latency. The index behaves as a query cache that becomes more valuable as it grows.

Across the first thirteen days, local retrieval saved an estimated 2.2 million tokens that would otherwise have required remote calls.

---

## Autonomous maintenance activity

A maintenance process runs quality cycles without human intervention: health scans, orphan bridging, contradiction detection, edge validation, metrics refresh.

Sixty-seven maintenance runs during the window. The process reached its operational form on Day 8, when it ran a full cycle (thirteen orphans bridged, no unresolved contradictions) without direction.

---

## Cost distribution

| Layer | Share of compute | Role |
|------|-----------------|------|
| Local tooling (Python) | ~0% | Index lookups, local operations |
| Subscription CLIs | ~0% marginal | Audit, code review |
| Cache hits | ~90% savings | Repeated context |
| Higher-capability model | ~0.3% | Decision, consolidation |

Exploration (the expensive, parallelizable part) runs at zero marginal cost; judgment (the cheap, sequential part) runs on the paid model. Token cost scales with decisions made, not with data processed.

---

## Key discoveries across the first 13 days

| Day | Discovery | Evidence type |
|-----|-----------|---------------|
| 1 | Autonomous scanning produces knowledge faster than manual analysis | Twenty-two nodes in twenty minutes, zero human input |
| 2 | Local LLMs hallucinate at a 71% rate for code audit | Five of seven false positives in measured audit output |
| 4 | Measurement instruments can contaminate their own measurements | Observer traffic accounted for ~90% of events used to compute the composite |
| 5 | Work dispatched without adequate context underperforms regardless of provider | Coverage raised after diagnosing context starvation |
| 6 | CPU force-graph visualization hits a practical wall around seven hundred nodes | Interaction latency exceeded three seconds; labels unreadable |
| 7 | Epistemic honesty is a property of the environment, not of the model | Same model stops quickly in one host environment and loops in another |
| 8 | Orphan-to-orphan bridging produces isolated mini-clusters instead of integrating them | Rule detected and automated |
| 9 | Composite metrics hide the signal they claim to expose | Composite retired in favor of decomposed per-subsystem metrics |
| 10 | Host runtime mode transitions can drop accumulated behavioral directives | Observed behavioral dropout at specific state transitions |
| 11 | GPU visualization scales roughly three times further than CPU without rework | Real-time sixty-frames-per-second rendering at ~2,400 nodes |

---

## Continuation

Operation continued past Day 13. Later results — including larger-scale validation, an ablation study, and an order-of-magnitude expansion of the knowledge graph — are summarized in **[Results](Results)** and **[Observed Behaviors](Observed-Behaviors)**.

---

*All screenshots were taken during active development sessions. Metrics visible in images match the system's recorded state at those timestamps. No data was staged or modified for documentation.*
