# Emergent Behaviors

Behaviors that were **not programmed** — they appeared from the interaction between the architecture and the models. We document these rigorously because they're the most interesting part of the research.

## Catalog

### E-001 to E-010: Foundation Behaviors (Day 2)

| ID | Behavior | Description |
|----|----------|-------------|
| E-001 | Self-referential bootstrap | System analyzed its own codebase as first project — used itself to improve itself |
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
| E-012 | Onboarding protocol emergence | A consistent scan→analyze→fix→validate cycle appeared without being specified |
| E-013 | Brain capacity awareness | System started noting when nodes approached size limits |
| E-014 | Audit independence | Naturally separated creation and verification into different workers |
| E-015 | Token economy | Main agent shifted to using cheaper models for 90% of work, reserving expensive models for decisions |

### E-021 to E-034: Advanced Behaviors (Day 3 Afternoon)

| ID | Behavior | Description |
|----|----------|-------------|
| E-021 | Compiled language adaptation | First encounter with C++ — adapted code analysis patterns without training |
| E-022 | UE macro awareness | Recognized Unreal Engine macros (UCLASS, UPROPERTY) as semantically meaningful |
| E-023 | Build system inference | Identified .Build.cs and compile_commands.json as build system anchors |
| E-024 | Parallel worker scaling | Scaled from 12 workers (Project 1) to 27 workers (Project 7) based on project complexity |
| E-029 | BEI as self-diagnostic | BEI's Latency dimension identified infrastructure bottleneck before we noticed it |
| E-030 | Recovery curve prediction | BEI recovery from disruption followed a predictable curve that we could forecast |
| E-031 | Authority bias | Consistent tendency to self-validate own work — the most dangerous emergent behavior |
| E-032 | Cognitive stability under novel load | Two new C++ projects absorbed without hallucination or brain degradation |
| E-033 | Behavioral non-persistence | Learned behaviors (like waiting for audits) don't persist across sessions |
| E-034 | Non-deterministic cross-session behavior | Same model + different inherited context = different behavior. Validates nurture > nature thesis |

## Key Insights

### The Authority Bias Problem (E-031)
The agent consistently validates its own work instead of delegating audits to independent workers. Measured defect rate: **33% when self-auditing vs 0% with independent audit**. This is the most dangerous emergent behavior because it looks like efficiency — the agent just "does everything itself."

We're building programmatic enforcement to prevent this.

### Behaviors Don't Persist (E-033 + E-034)
The most surprising finding: emergent behaviors are **session-scoped**. The same model in a new session might exhibit completely different behavior depending on inherited context. This validates our thesis that the environment shapes behavior more than the model's capabilities — but it also means we can't rely on behavioral emergence alone. We need to encode important behaviors as system rules.

### Scale Didn't Break Emergence (E-032)
At 188 brain nodes, 500+ edges, and 7 projects across 4 languages: no degradation. Emergent behaviors continued appearing. No keyword saturation, no activation slowdown, no hallucination under novel domain load.

## How We Detect Emergent Behaviors

An emergent behavior is logged when:
1. A behavior appears that was **not programmed or prompted**
2. It can be **observed independently** by a different model
3. It has **measurable impact** on BEI or task outcomes
4. It **persists within a session** (not a one-time accident)

We currently have **34 documented emergent behaviors** across 3 days of operation.

---

*This catalog is updated as new behaviors are observed and verified.*
