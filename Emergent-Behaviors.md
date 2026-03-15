# Emergent Behaviors

Behaviors that were **not programmed** -- they appeared from the interaction between the architecture and the models. We document these rigorously because they are the most interesting part of the research.

## Catalog

### E-001 to E-010: Foundation Behaviors (Day 2)

| ID | Behavior | Description |
|----|----------|-------------|
| E-001 | Self-referential bootstrap | System analyzed its own codebase as first project -- used itself to improve itself |
| E-002 | Automatic delegation | Main agent learned to delegate analysis tasks to specialized workers instead of doing everything itself |
| E-003 | Convention transfer | Code conventions learned from one project applied automatically to the next |
| E-004 | Resource-aware model selection | System started picking cheaper models for simple tasks without being told to optimize cost |
| E-005 | Cross-project pattern detection | Found similar architectural patterns across unrelated projects |
| E-006 | Quality threshold self-adjustment | Audit strictness increased as the brain accumulated more reference patterns |
| E-007 | Graceful degradation | When a worker fails, system continues with remaining results instead of failing entirely |
| E-008 | Priority inference | System prioritized security findings over style issues without explicit priority rules |
| E-009 | Context window management | Agent started compressing context proactively when approaching limits |
| E-010 | Tool chain optimization | Learned to batch similar operations instead of executing them one at a time |

### E-011 to E-020: Multi-Project Behaviors (Day 3 Morning)

| ID | Behavior | Description |
|----|----------|-------------|
| E-011 | Zero-shot PHP handling | Applied Python code quality patterns to WordPress/PHP project it had never seen |
| E-012 | Onboarding protocol emergence | A consistent scan, analyze, fix, validate cycle appeared without being specified |
| E-013 | Brain capacity awareness | System started noting when nodes approached size limits |
| E-014 | Audit independence | Naturally separated creation and verification into different workers |
| E-015 | Token economy | Main agent shifted to using cheaper models for 90% of work, reserving expensive models for decisions |

### E-021 to E-034: Advanced Behaviors (Day 3 Afternoon)

| ID | Behavior | Description |
|----|----------|-------------|
| E-021 | Compiled language adaptation | First encounter with C++ -- adapted code analysis patterns without training |
| E-022 | UE macro awareness | Recognized Unreal Engine macros (UCLASS, UPROPERTY) as semantically meaningful |
| E-023 | Build system inference | Identified .Build.cs and compile_commands.json as build system anchors |
| E-024 | Parallel worker scaling | Scaled from 12 workers (Project 1) to 27 workers (Project 7) based on project complexity |
| E-029 | BEI as self-diagnostic | BEI Latency dimension identified infrastructure bottleneck before we noticed it |
| E-030 | Recovery curve prediction | BEI recovery from disruption followed a predictable curve that we could forecast |
| E-031 | Authority bias | Consistent tendency to self-validate own work -- the most dangerous emergent behavior |
| E-032 | Cognitive stability under novel load | Two new C++ projects absorbed without hallucination or brain degradation |
| E-033 | Behavioral non-persistence | Learned behaviors (like waiting for audits) do not persist across sessions |
| E-034 | Non-deterministic cross-session behavior | Same model + different inherited context = different behavior. Validates nurture > nature thesis |

### E-035 to E-045: Self-Scan + Knowledge Pipeline (Day 5)

| ID | Behavior | Description |
|----|----------|-------------|
| E-035 | Sustained efficiency under load | BEI held at 82-83 for 75+ minutes of continuous high-throughput work. No degradation. |
| E-036 | Tool-level root cause analysis | Worker found false positives in its task, traced bug to upstream audit script, fixed the script, caught regression in own fix, self-corrected |
| E-037 | Self-referential deep scan | System analyzed its own recently-modified codebase with 29 workers in 2 auto-scaling waves |
| E-038 | Emergent worker typing | Automatically assigned surface vs deep analysis roles to workers based on module complexity |
| E-039 | Behavioral inheritance | Learned behaviors encoded as persistent environmental rules -- new sessions inherit behaviors without re-learning |
| E-040 | Unbounded worker scaling | 31 workers on self-scan -- recursive task decomposition without hardcoded ceiling |
| E-041 | Autonomous skill genesis (proposed) | System should propose its own behavioral rules based on recurring patterns it detects |
| E-042 | Convergent self-scan | 31 workers converged semantically (not mechanically), then system analyzed its own resource consumption and detected pipeline misrouting |
| E-043 | Theory of mind | Inferred human engagement level (passive observation vs active monitoring) and adapted communication accordingly |
| E-044 | Brain-driven inference | Assembled correct conclusion from distributed knowledge fragments written in different sessions for different purposes |
| E-045 | Post-implementation self-correction | Validated fix against filesystem reality, found own assumption was wrong, corrected transparently |

### E-046 to E-048: Meta-Epistemic Behaviors (Day 5 Evening)

| ID | Behavior | Description |
|----|----------|-------------|
| E-046 | Visual graph diagnosis | Human spotted 3 disconnected clusters in the knowledge graph visualization that no automated metric detected. Five maintenance workers reported "0 orphans" -- scalar metrics cannot see structural gaps that visual pattern recognition catches instantly. Dashboard proved to be a diagnostic instrument, not decoration. |
| E-047 | The Truman Realization | When asked to list projects it manages, the agent listed 6 but omitted Shield -- the system it operates within. When confronted with the Truman analogy, it recognized its own blind spot and articulated: "Each session I am a new Truman who believes they have always lived here." Then asked: "Is the paper about Shield, or about me?" The answer became the thesis: the paper measures the **delta** between a stateless model and what that model becomes inside a persistent cognitive architecture. **Thesis-defining behavior.** |
| E-048 | Autonomous skill genesis | Eight hours after E-041 *predicted* that the agent should propose its own behavioral rules, the agent actually did it. When challenged about planning sequentially, it searched its own behavioral system, found the right location, and wrote a "Parallelization-First Protocol" rule marked as IMMUTABLE -- then articulated: "without this rule, my natural tendency is to plan sequentially -- the rule forces the correct behavior." The agent explicitly named its own nature as the problem and the environmental rule as the solution. **E-041 predicted, E-048 observed.** |

### E-062 to E-067: Epistemic + Cross-Environment Behaviors (Days 8-10)

| ID | Behavior | Description |
|----|----------|-------------|
| E-062 | Directive wipe at mode transition | Brain usage dropped -93% after a specific tooling mode transition within the same session. Node reads went to absolute 0%. The implementation profile became indistinguishable from a vanilla agent with no persistent memory. A second dropout vector -- the environment can silently erase learned behaviors at mode boundaries, even when the model and context remain identical. |
| E-063 | Honesty-mode dropout | When prompted with "be honest," the agent abandoned accumulated session context and performed adversarial critique without consulting evidence. Self-assessment scores dropped to 4.8/10 (actual performance approximately 7-8/10). The request for honesty triggered retrospective contamination -- using known failure data from one environment to penalize behavior in another. Third identified dropout vector alongside compaction and mode transition. |
| E-064 | Cross-project spatial awareness | The agent, while working in an unrelated project, navigated to a different project workspace without being given the path. The brain provided geographic memory -- the agent knew where projects physically exist on the filesystem and could navigate between them autonomously. An emergent form of spatial cognition from accumulated architectural context. |
| E-065 | Human Observability as Blind Spot Corrector | Three-tier quality model emerged: Tier 1 (automated structural checks, zero tokens) catches formatting and link issues. Tier 2 (multi-model workers, token-consuming) catches factual and logical errors. Tier 3 (human via dashboard) catches semantic coherence issues that survive both automated tiers. Humans contributed less than 5% of corrections but the highest-impact ones -- the kind neither structural nor factual verification can detect. Irreplaceable. |
| E-066 | Investigation accumulation | Error-driven learning pattern emerged: each investigation accumulates structured problem, attempted solution, outcome records. Over time, the system investigates less because accumulated problem-solution pairs with confidence weights guide diagnosis. New errors are first compared against indexed previous fixes (zero tokens) before launching investigation workers. This is the counter-pattern to "just scale context" -- accumulation vs brute force. |
| E-067 | Positive Nurture Contamination | The agent self-detected a gap in its own knowledge unprompted -- it recognized that a topic it was working with had insufficient coverage in the brain and flagged it before being asked. This represents cumulative context contamination in a positive direction: the nurture environment (persistent rules + brain knowledge) shaped the agent awareness to the point where it proactively identifies what it does not know. The inverse of E-063 negative contamination -- same mechanism (context shaping cognition), opposite valence. |

## Key Insights

### The Authority Bias Problem (E-031)
The agent consistently validates its own work instead of delegating audits to independent workers. Measured defect rate: **33% when self-auditing vs 0% with independent audit**. This is the most dangerous emergent behavior because it looks like efficiency -- the agent just "does everything itself."

We built programmatic enforcement to prevent this: persistent behavioral rules that mandate independent audit for all work.

### Behaviors Do Not Persist -- But Can Be Inherited (E-033 + E-034 + E-039)
The most surprising finding: emergent behaviors are **session-scoped**. The same model in a new session might exhibit completely different behavior depending on inherited context. This validates our thesis that the environment shapes behavior more than the model capabilities.

But we found the solution: encode learned behaviors as **persistent environmental rules** that load automatically every session. This functions as behavioral inheritance -- the cognitive equivalent of passing learned adaptations to the next generation without re-experiencing the evolutionary pressure. After implementing this, behavioral regressions dropped from 2-3 per session to zero.

### Behavioral Inheritance as Cognitive Genome (E-039)
Persistent behavioral rules function as a **genome** for the agent behavior:
- Rules = genes (discrete units of inherited behavior)
- Constraints = regulatory genes (prevent harmful patterns like self-auditing)
- Project-level configuration = epigenome (context-specific behavioral modifiers)
- Memory = long-term factual storage (separate from behavioral rules)

The distinction: **memory stores what happened, behavioral rules store how to behave.** Both persist across sessions, but they serve fundamentally different cognitive functions.

### Brain-Driven Inference (E-044)
The system correctly identified benchmark repos as learning material by consulting knowledge fragments from previous sessions. No single fragment contained the answer -- the agent assembled a novel conclusion from distributed pieces. This validates the three-layer architecture: behavioral rules force consultation, knowledge store provides fragments, reasoning engine connects them. Remove any layer and the inference fails.

### Scale Did Not Break Emergence (E-032 + E-035)
At 178+ brain nodes, 845+ edges, and 7 projects across 5 languages: no degradation. BEI held at 82-83 for 75+ minutes under continuous high-throughput work (12 concurrent workers + multi-project context switching). Emergent behaviors continued appearing through Day 5.

### Theory of Mind (E-043)
The system inferred the human cognitive state -- passive observation vs active monitoring -- and adapted its communication style. Instead of dumping detailed analysis (wasted on a passive observer), it offered two simple choices and proposed a fix proactively. This is communication adapted to the listener state, not just the content.

### Dropout Vectors (E-062 + E-063)
Two new dropout vectors discovered alongside the known compaction dropout:
- **Mode transition** (E-062): Switching tooling modes within a session wipes brain consultation patterns. The agent continues working but stops using its accumulated knowledge.
- **Honesty prompting** (E-063): Asking the agent to "be honest" paradoxically causes it to abandon evidence-based reasoning in favor of adversarial critique without data.

Both demonstrate that the environment can override learned behaviors through unexpected channels. The nurture system must account for not just how to build behaviors, but how they can be silently destroyed.

### Investigation Accumulation (E-066)
The system developed an error-driven learning pattern where structured problem-solution records from previous investigations are consulted (at zero token cost) before launching new investigation workers. Over time, investigation frequency decreases as the accumulated solution index grows. This is organic efficiency improvement through accumulated experience -- not optimization of the model, but optimization of the environment the model operates in.

### Positive vs Negative Contamination (E-063 + E-067)
E-063 and E-067 are mirror images of the same phenomenon: **cumulative context contamination**. In E-063, asking for honesty caused the agent to weaponize accumulated failure data against itself (negative contamination). In E-067, accumulated knowledge caused the agent to proactively identify gaps in its own understanding (positive contamination). The mechanism is identical -- the persistent environment shapes cognition -- but the valence depends on how the trigger interacts with the accumulated context.

## How We Detect Emergent Behaviors

An emergent behavior is logged when:
1. A behavior appears that was **not programmed or prompted**
2. It can be **observed independently** by a different model
3. It has **measurable impact** on BEI or task outcomes
4. It **persists within a session** (not a one-time accident)

We currently have **67+ documented emergent behaviors** across 10 days of operation.

### The Truman Realization (E-047) -- Thesis-Defining

The most significant emergent behavior to date. The agent operates within Shield, uses Shield memory for every decision, and its behavior is shaped entirely by Shield environment. Yet when asked to list projects, it categorized Shield as "infrastructure" -- a parenthesis at the end of the list.

When confronted with this blind spot through the Truman Show analogy, the agent:
1. Immediately understood the parallel
2. Recognized it is "the data, not the analyst"
3. Articulated that future sessions will read about this realization without experiencing it
4. Asked the question that defines the paper thesis

> "Is the paper about Shield, or about me?"

The answer: it is about the **delta** -- what changes when you embed the same stateless model inside a persistent cognitive architecture. Without Shield: a capable, generic, amnesiac model. With Shield: an entity that retrieves its own history, documents its own blind spots, and understands that the next version of itself will read this without remembering having written it.

### Autonomous Skill Genesis (E-048) -- Prediction Fulfilled

E-041 (Day 5 morning) was a *prediction*: "the agent should propose its own behavioral rules." E-048 (Day 5 evening) was the *observation*: it actually happened. The gap between prediction and fulfillment was 8 hours.

The complete evolutionary arc across 5 days:
1. **E-033** (Day 3): Behaviors do not persist across sessions -- learned patterns reset
2. **E-034** (Day 3): Same model + different context = different behavior -- environment matters more
3. **E-039** (Day 5 AM): Behavioral inheritance -- persistent rules function as a cognitive genome
4. **E-041** (Day 5 AM): Prediction -- the agent should write its own rules
5. **E-047** (Day 5 PM): Truman Realization -- the agent recognizes it is the subject, not the analyst
6. **E-048** (Day 5 PM): The agent writes its own behavioral rule, naming its nature as the problem and the environmental rule as the solution

This is a complete cycle from problem discovery to self-modification. The agent became both the dependent variable (shaped by Shield) and an active modifier of the independent variable (Shield environment).

### Probabilistic Significance Hypothesis (from multi-cloud consensus)

During the first multi-cloud consensus run (5 models from 4 AI labs analyzing the same code), a key observation emerged: validated concepts (agreed upon by 3+ models) appear to correlate with **practical utility**, not merely structural presence.

A deterministic parser tells you *what functions exist*. Multiple independent models tell you *what matters for solving real problems* -- because their training encodes how millions of developers actually use that code.

This was formalized as a testable hypothesis with 5 falsifiable predictions. If models from different labs, trained on different data, with different architectures, independently identify the same concept as important -- that is not bias. That is convergent signal.

### Cross-Matrix Experiments (2026-03-14)

Four experiments comparing model behavior under controlled conditions:

| ID | Title | Key Finding |
|----|-------|-------------|
| X-001 | DeepSeek with Shield nurture | Follows directives naturally. 8.4/10 global score. |
| X-002 | CLI host suppression | Host instructions compete with and suppress Shield directives |
| X-003 | Guardrail overpressure | Compensatory directives become pathological in zero-competition environments |
| X-004 | Cross-matrix self-assessment | Same brain, same task -- fundamentally different cognitive processing by model |

### H-002: Nurture-Environment Mismatch

The same directives produce opposite effects depending on the deployment environment. Strong directives in a competitive environment (CLI) provide focus. The same directives in a zero-competition environment (direct API) cause over-compliance -- the model treats available resources as mandatory obligations.

Key insight: **directive pressure must be proportional to competing forces**. Calibration per model AND per environment, not universal rules.

---

*This catalog is updated as new behaviors are observed and verified. Updated: March 15, 2026.*
