# Results

Isolated empirical results from continuous operation of the research system. Methodology, implementation, and mechanism details are reserved for the research paper. This page reports *what was measured*, not *how the measurement was built*.

Numbers are as of the most recent consolidated snapshot; the exact figures evolve with continuous operation. Order-of-magnitude stability is the meaningful signal.

---

## Headline scale

| Indicator | Value |
|-----------|-------|
| Indexed knowledge nodes | ~572,000 |
| Typed edges | ~2.68 million |
| Projects validated | 93 |
| Programming languages | 13 |
| Error→solution pairs | 1,218 |
| Sessions traced | 368 |
| Continuous operation | 6+ weeks |

---

## Ablation study — fifty-question behavioral exam

**Setup.** Identical base model. Identical data on disk. Three conditions differing only in the environmental scaffolding available to the model. Fifty questions covering recall, architecture-reasoning, cross-project pattern detection, and self-knowledge.

| Condition | Accumulated context | External tool surface | Identity |
|-----------|---------------------|-----------------------|----------|
| **Full scaffolding** | Structured knowledge + session history | Full | Stable across runs |
| **Stateless** | None (prompt-only) | None | Default |
| **Large context, no scaffolding** | Context window populated with raw data | Minimal | Default |

**Observed results (aggregate over fifty questions):**

| Metric | Full scaffolding | Stateless | Large context, no scaffolding |
|--------|------------------|-----------|------------------------------|
| Total tool calls | 65 | 0 | 34 |
| Index retrievals | 24 | 0 | 0 |
| Exploratory agent launches | 0 | 0 | 34 |
| File reads | 24 | 0 | 0 |
| Answers from memory (zero tools) | 29 (58%) | 50 (100%) | 16 (32%) |
| Errors in answers | 0 | 2 | 0 |
| Self-identification | Consistent across runs | Default | Default |

![Ablation — fifty questions, three conditions](assets/fig-ablation-study.png)

**Behavioral, not capability-based.** The base model is identical across conditions; the data on disk is identical across conditions. What differs is the environmental structure around the model. The scaffolded condition uses low-cost indexed retrieval; the large-context condition, with the same data available, launches exploratory agents instead. Access to information is not the same as activation of information.

### Secondary ablation: tool availability without behavioral conditioning

A follow-up run tested whether merely providing the external tools (without the behavioral scaffolding that teaches their use) produced any of the gains.

| Condition | Indexed retrievals | Questions asked before acting | Exploratory agent launches | Token budget consumed |
|-----------|-------------------|-------------------------------|---------------------------|-----------------------|
| Tools + scaffolding | Used | Used | 0 | ~5,000 |
| Tools only, no scaffolding | 0 | 0 | 2 | ~236,000 |

With the tools available but no behavioral scaffolding, the model reverted to its defaults and consumed roughly fifty times the tokens. Infrastructure exists; behavior does not appear without reinforcement.

---

## Search latency at scale

Local indexed retrieval across the full knowledge graph. All queries at zero remote-token cost.

| Query class | Example | Result count | Latency |
|-------------|---------|--------------|---------|
| Specific technical term | "metaprogramming template" | ~4,100 | ~10 ms |
| Cross-domain | "persistence serialization" | ~2,700 | ~10 ms |
| Multi-term | "concurrency io networking" | ~15,100 | ~21 ms |
| Bilingual (Spanish → English corpus) | "manejo errores" | ~9,300 | ~31 ms |
| Common operational query | "error handling" | ~12,300 | ~45 ms |
| High-frequency term | "class module" | ~138,000 | ~78 ms |

For comparison: a remote-model search of equivalent corpus typically costs on the order of $0.02 per query and 2–5 seconds of latency.

![Search latency as graph scale grows](assets/fig-search-latency-dark.png)

![Search at zero token cost](assets/fig-search-zero-tokens.png)

### No measurable degradation through 114× scale expansion

Growth from ~5,000 nodes to ~572,000 nodes — a factor of 114 — added under 5 ms to search latency for typical real queries. Indexed full-text search has logarithmic behavior in the target size; the constant factor dominates for normal queries.

![Search latency against graph scale](assets/fig-search-no-degradation.png)

| Scale | Nodes | Edges | Index latency | Visualization | Status |
|-------|-------|-------|---------------|---------------|--------|
| Early | ~30 | ~100 | <1 ms | — | bootstrap |
| One week | ~1,000 | ~4,000 | <1 ms | force-graph | validated |
| Two weeks | ~5,000 | ~41,000 | <5 ms | web GPU, 60 FPS | validated |
| Three weeks | ~540,000 | ~2.57 M | <10 ms | native 3D, 90+ FPS | validated |
| Current | ~572,000 | ~2.68 M | <10 ms | native 3D, 90+ FPS | running |

---

## Cross-project validation (93 projects, 13 languages)

| Language | Projects | Nodes |
|----------|----------|-------|
| C++ | 15 | ~285,000 |
| Python | 25 | ~95,000 |
| TypeScript | 12 | ~45,000 |
| JavaScript | 8 | ~35,000 |
| Rust | 6 | ~30,000 |
| C# | 3 | ~12,000 |
| PHP | 3 | ~8,000 |
| Go | 3 | ~7,000 |
| Ruby | 2 | ~5,000 |
| Java / Kotlin | 2 | ~4,000 |
| CUDA / ISPC | 2 | ~3,000 |
| Svelte | 2 | ~2,000 |
| Shell | 5 | ~1,000 |

### Sample of validated projects from the first two weeks

| Project | Stack | Bugs fixed | Quality score |
|---------|-------|------------|---------------|
| Self-analysis | Python | 8 | 9/10 |
| Documentation tool | Python | 2 | 8/10 |
| Docs studio | Python / FastAPI | 0 | 9/10 |
| Learning academy | WordPress / PHP | 21 | 9/10 |
| Desktop application | Python / Qt | 2 | pending |
| UE5 plugin | C++ / Unreal 5.4 | 9 | 9/10 |
| UE5 plugin suite (28 plugins) | C++ / Unreal 5.4 | 14 | 9/10 |

All quality scores are the consensus output of a post-session multi-reviewer audit on a one-to-ten scale.

---

## Cost distribution

A qualitative property that reversed our expectations: cost does not scale linearly with work volume. Exploration (historically the expensive, parallelizable part of agent work) runs at zero marginal cost via subscription tooling and local indexing; judgment (the cheap, sequential part) runs on a paid model. The dominant cost driver is *decisions made*, not *data processed*.

This property strengthens as the knowledge graph grows: more accumulated context means fewer exploratory agent launches means lower per-operation cost. The cost curve bends downward with scale rather than upward.

---

## Measurement retired: note on methodology

A composite efficiency metric was tracked during the first week and a half of operation. Eight calibration rounds later it was retired in favor of decomposed per-subsystem metrics.

Three structural failures motivated the retirement:

- **Observer effect.** The dashboard displaying the metric generated the majority of the events used to compute the metric.
- **Saturation.** One dimension always scored at the maximum, eliminating its contribution to signal.
- **Undiagnosable aggregation.** A drop in the composite did not localize to any dimension without decomposition — which made the composite redundant.

The full calibration narrative is preserved in the internal record as a case study in measurement-system self-contamination. Its conclusion: composite metrics on agent behavior are prone to drift in ways that decomposed metrics are not.

---

## External validation — convergent independent work

Four published papers released during or shortly after the research period converge with findings from this work. They were neither cited nor influenced during the system's early design. Convergence is discussed in the research paper; the citations are noted here without commentary.

- **Zhang, 2026** — theoretical convergence on the claim that environmental structure, not base-model weights, is the dominant factor in long-running agent behavior.
- **Chen et al., 2026 (SWE-CI)** — benchmark alignment on autonomous coding agents; our validation corpus and their evaluation design converge independently.
- **Diep, 2025** — epistemic confirmation of failure-history as a stronger behavioral driver than positive-direction instructions.
- **Xiong et al., 2025** — independent investigation of autonomous maintenance daemons for LLM knowledge stores.

---

## Honest limitations

This section records what has *not* been formally tested, alongside what has.

**Formally tested.**
- Ablation between scaffolded and stateless conditions on an identical model with an identical question set.
- Cross-project transfer of learned patterns across 93 projects in 13 languages.
- Retrieval latency as a function of graph size across a ~114× expansion.
- Compound reduction of per-operation cost as accumulated context grows.

**Designed but not yet run.**
- A 30-project scaling benchmark with a formal anti-memorization protocol, to distinguish genuine transfer from large-context memorization.
- A second ablation that swaps the base-model family while holding the environment constant.
- Long-range persistence tests measuring behavior retention across multi-week idle periods.

**Known limitations.**
- The lead operator designed, ran, and evaluated the observations. Independent replication is work for other groups. The system's own telemetry is transparent, and the methodology is fully documented in the research paper, but there is no substitute for an independent team.
- Positive instances of the central claim are over-represented in the current log because failure cases are less glamorous to record. The internal error→solution index partially compensates; full symmetry between positive and negative results is a standing objective.
- Observation across base-model families is preliminary. Claims framed as model-independent require cross-family replication at scale.

---

## References

- Full methodology and statistical framework — reserved for the research paper.
- Per-project audit reports — retained in the private evidence base.
- Session transcripts for the ablation study — retained with timestamp traceability in the private evidence base.
