# Results

A summary of what has been measured during continuous operation. Every number on this page comes from telemetry captured during real work sessions — no staged benchmarks, no reconstructed transcripts. Methodology, mechanism, and reproduction are reserved for the research paper; this page reports *what was measured*, not *how the measurement was built*.

Numbers are the most recent consolidated snapshot (day 45 of continuous operation). Order-of-magnitude stability is the meaningful signal; exact figures move every day.

---

## Scale at day 45

![Knowledge graph at multi-hundred-thousand-node scale](assets/brain-explorer-5025-nodes.png)

| Indicator | Value |
|-----------|------:|
| Indexed knowledge nodes | ~6,228,000 |
| Typed edges | ~19.6 million |
| Projects validated | 60+ |
| Programming languages | 14 |
| Error→solution pairs captured | 3,850+ |
| Sessions traced with full telemetry | 620+ |
| Emergent behaviors documented | 80+ |
| Continuous operation | 6+ weeks |
| Manual brain curation | 0 operations |

From ~30 nodes on day 1 to ~6.2 million at day 45 — roughly five orders of magnitude — with no rebuild events and no regression on core retrieval latency.

---

## Ablation study — fifty questions, three conditions

The strongest single result so far. Same base model, same data on disk; the only variable is the environmental scaffolding around the model.

| Condition | Accumulated structure | Tool surface | Identity across runs |
|-----------|-----------------------|--------------|----------------------|
| Full scaffolding | Structured knowledge + session history | Full | Stable |
| Stateless | None (prompt-only) | None | Default |
| Large context, no scaffolding | Context window populated with raw data | Minimal | Default |

Results aggregated over fifty questions:

| Metric | Full scaffolding | Stateless | Large context, no scaffolding |
|--------|-----------------:|----------:|------------------------------:|
| Total tool calls | 65 | 0 | 34 |
| Index retrievals | 24 | 0 | 0 |
| Exploratory agent launches | 0 | 0 | 34 |
| Answers from memory (zero tools) | 29 (58%) | 50 (100%) | 16 (32%) |
| Errors in answers | 0 | 2 | 0 |
| Self-identification | Consistent | Default | Default |

![Ablation — fifty questions, three conditions](assets/fig-ablation-study.png)

The data on disk is identical across conditions. What differs is the environmental structure around the model. The scaffolded run uses low-cost indexed retrieval and produces zero errors; the stateless run produces two errors despite the same information being retrievable in principle; the large-context run launches thirty-four exploratory agents to find information already present in an index it does not consult. Access to information is not the same as activation of information.

### Secondary ablation — tools without scaffolding

| Condition | Indexed retrievals | Questions asked | Agent launches | Tokens consumed |
|-----------|-------------------:|----------------:|---------------:|----------------:|
| Tools + scaffolding | Used | Used | 0 | ~5,000 |
| Tools only, no scaffolding | 0 | 0 | 2 | ~236,000 |

Providing the tools without the behavioral scaffolding that teaches their use did not reproduce any of the gains. The model reverted to its defaults and consumed roughly fifty times the tokens for the same answer. Infrastructure existed in both runs; behavior did not appear without reinforcement.

---

## Retrieval latency at scale

Local indexed retrieval across the full knowledge graph. All queries at zero remote-token cost.

| Query class | Example | Results | Latency |
|-------------|---------|--------:|--------:|
| Specific technical term | *"metaprogramming template"* | ~4,100 | ~10 ms |
| Cross-domain | *"persistence serialization"* | ~2,700 | ~10 ms |
| Multi-term | *"concurrency io networking"* | ~15,100 | ~21 ms |
| Bilingual (Spanish query, English corpus) | *"manejo errores"* | ~9,300 | ~31 ms |
| Common operational query | *"error handling"* | ~12,300 | ~45 ms |
| High-frequency term | *"class module"* | ~138,000 | ~78 ms |

![Retrieval latency against graph scale](assets/fig-search-latency-dark.png)

![Retrieval at zero remote-token cost](assets/fig-search-zero-tokens.png)

For comparison: a remote-model search over an equivalent corpus typically costs on the order of two cents per query and two to five seconds per round-trip.

### Growth without degradation

| Scale | Nodes | Edges | Retrieval latency | Visualization | Status |
|-------|------:|------:|------------------:|:--------------|:-------|
| Week 1 | ~30 | ~100 | <1 ms | — | bootstrap |
| End of week 1 | ~1,000 | ~4,000 | <1 ms | force-graph | validated |
| Two weeks | ~5,000 | ~41,000 | <5 ms | web GPU, 60 FPS | validated |
| Three weeks | ~540,000 | ~2.57 M | <10 ms | real-time 3D, 90+ FPS | validated |
| Four weeks | ~572,000 | ~2.68 M | <10 ms | real-time 3D, 90+ FPS | validated |
| Current (day 45) | ~6.2 M | ~19.6 M | <15 ms | real-time 3D, 90+ FPS | running |

![Growth over the first 24 days](assets/fig-brain-growth-day24.png)

Five orders of magnitude from start to current scale. Retrieval latency added under 15 milliseconds over the full expansion. Indexed full-text search has logarithmic behavior in target size; for queries of normal complexity, the constant factor dominates.

---

## Cross-project validation

The system has been exercised across 60+ real projects covering 14 programming languages. Each project represents a complete onboarding cycle: scan, audit, fix, and capture.

![Knowledge distribution by category](assets/fig-knowledge-distribution.png)

| Language | Projects | Nodes |
|----------|---------:|------:|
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

Additional projects have been onboarded in weeks five and six; a consolidated per-project table with audit scores is maintained in the Research Log.

### Sample of audited projects (first two weeks)

| Project | Stack | Bugs fixed | Quality score |
|---------|-------|-----------:|:-------------|
| Self-analysis | Python | 8 | 9/10 |
| Documentation tool | Python | 2 | 8/10 |
| Docs studio | Python / FastAPI | 0 (clean) | 9/10 |
| Learning academy | WordPress / PHP | 21 | 9/10 |
| Desktop application | Python / Qt | 2 | pending |
| UE5 plugin | C++ / Unreal 5.4 | 9 | 9/10 |
| UE5 plugin suite (28 plugins) | C++ / Unreal 5.4 | 14 | 9/10 |

All quality scores are the consensus output of a post-session multi-reviewer audit on a one-to-ten scale. The reviewer set is not the model that produced the work — separation of creator from auditor is a design invariant, not a suggestion.

---

## Cost distribution

One of the less-expected observations: cost does not scale linearly with work volume. Exploration — historically the expensive, parallelizable part of agent work — runs at zero marginal cost here via subscription tooling and local indexing. Judgment — the cheap, sequential part — runs on a paid model. The dominant cost driver is *decisions made*, not *data processed*, and this property strengthens as accumulated context grows.

![Cost distribution by layer](assets/fig-cost-pyramid.png)

| Layer | Share of compute | Role |
|-------|-----------------:|:-----|
| Local tooling | ~0% | Index lookups, local operations |
| Subscription-tier providers | ~0% marginal | Audit, code review |
| Cache hits | ~90% savings | Repeated context |
| Higher-capability paid model | ~0.3% | Decision, consolidation |

Across the first two weeks alone, local retrieval saved an estimated 2.2 million tokens that would otherwise have required remote calls. The savings compound with scale.

---

## Error-driven learning

Every bug surfaced during development was captured — problem, solution, file, line, severity, confidence — and indexed alongside positive knowledge. A subsequent query replaces a fresh investigation.

![Captured errors by severity](assets/fig-forensic-severity.png)

By day 45, 3,850+ such pairs had been captured. Recidivism — fixing the same bug twice — is detectable and actively measured; it trends toward zero over time. Failure memory compounds faster than positive-instruction memory, a finding that showed up independently in at least one of the convergent publications cited below.

---

## Retired measurement: BEI, a case study

Early in the project we tracked the **Brain Efficiency Index (BEI)** — a composite score (four dimensions, 0–100) intended to give a single reading of system health at a glance. Eight calibration rounds later, we retired it. The failures were instructive enough to preserve:

- **Observer effect.** The dashboard displaying BEI generated the majority of the events used to compute BEI. The measurement instrument was contaminating the measurement.
- **Saturation.** One of the four dimensions always scored at the maximum because it measured an operation that always succeeded — a dimension that never changes carries no information.
- **Undiagnosable aggregation.** A drop in the composite did not localize to any dimension without decomposition, which made the composite redundant.

![BEI v3 dashboard — since retired](assets/bei-3.0-dashboard.png)

BEI was replaced by decomposed, per-subsystem metrics, each independently actionable. The general lesson: composite metrics on agent behavior are prone to self-contamination in ways that decomposed metrics are not. The metric itself is gone; the current measurement approach has evolved materially and is documented in the research paper. The BEI case study remains part of the paper as an account of what not to do.

---

## External validation — convergent independent work

Four papers published during or shortly after the research period converged with findings recorded here. They were not cited during the system's early design and did not influence it. Convergence is discussed in the research paper; the citations are noted here without commentary:

- **Zhang, 2026** — theoretical convergence on the claim that environmental structure, not base-model weights, is the dominant factor in long-running agent behavior.
- **Chen et al., 2026 (SWE-CI)** — benchmark alignment on autonomous coding agents; our validation corpus and their evaluation design converge independently.
- **Diep, 2025** — epistemic confirmation that failure-history drives behavior more reliably than positive-direction instructions.
- **Xiong et al., 2025** — independent investigation of autonomous maintenance processes for LLM knowledge stores.

---

## Honest limitations

A research log is not a sales page. What has not been tested, alongside what has:

**Formally tested.**
- Ablation between scaffolded and stateless conditions on an identical model with an identical question set.
- Cross-project transfer across 60+ projects and 14 languages.
- Retrieval latency as a function of graph size across a ~200,000× expansion.
- Compound reduction of per-operation cost as accumulated context grows.

**Designed but not yet run.**
- A 30-project scaling benchmark with a formal anti-memorization protocol, to distinguish genuine transfer from large-context memorization.
- A second ablation that swaps the base-model family while holding the environment constant.
- Long-range persistence tests measuring behavior retention across multi-week idle periods.

**Known limitations.**
- The lead operator designed, ran, and evaluated the observations. Independent replication is work for other research groups. Telemetry is transparent and methodology is documented in the paper, but there is no substitute for an independent team.
- Positive instances of the central claim are over-represented here because failures are less glamorous to write up. The internal error→solution index partially compensates; full symmetry between positive and negative reporting is a standing objective.
- Cross-family behavioral transfer is preliminary. Claims framed as model-independent require cross-family replication at scale.

---

## References

- Full methodology, statistical framework, and mechanism — reserved for the research paper (in preparation).
- Per-project audit reports — retained in the private evidence base.
- Session transcripts for the ablation study — retained with timestamp traceability in the private evidence base.
