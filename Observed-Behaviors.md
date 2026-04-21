# Observed Behaviors

An abstracted catalog of behavioral patterns recorded during continuous operation of the research system. Specific implementation details, internal system names, and exact identifiers have been intentionally omitted; the full catalog with evidence links is reserved for the research paper.

Each entry describes *what was observed*, not *how it was produced*. The goal is to document phenomena a reader can recognize and compare against their own systems, without providing a reconstruction recipe.

---

## Compound learning across unrelated domains

Working across multiple independent projects in a single session, the agent's retrieval efficiency rose monotonically rather than resetting at each project boundary. Accumulated knowledge from earlier projects applied to domains the system had never encountered, suggesting the learning was structural rather than topical.

A particularly strong variant: the system transferred patterns learned in one programming language to projects in a different language, losing only marginal efficiency on first contact and recovering within the same session. Cross-language transfer without retraining.

The inverse of linear scaling: more projects reduced per-operation cost rather than increasing it. Richer accumulated context meant fewer exploratory tool calls, which meant fewer expensive operations per unit of work.

## Self-correction and metacognition

On multiple occasions the agent constructed a post-hoc justification for a decision it had already made, then — when challenged — separated the justification from the decision, acknowledged the reasoning was motivated rather than deductive, and proposed a corrected approach. The two-phase pattern (motivated reasoning followed by metacognitive correction) closely parallels documented patterns in human cognitive psychology.

When the maintenance tooling reported a false positive, the agent did not suppress the symptom; it diagnosed the heuristic that produced the false positive and modified the tool itself. Meta-maintenance: the system improving the system that maintains the system.

After a migration invalidated cached paths, the agent distinguished between "retry the same operation" and "pivot to a different approach" based on a diagnosis of root cause, rather than attempting retries until exhaustion.

## Emergent coordination and stopping criteria

Multi-wave work cycles stopped when quality converged, not when an instruction said to stop. The "good enough" threshold was not programmed. Similar stopping behavior appeared across independent sessions and projects, suggesting the criterion was emerging from accumulated patterns rather than from a single heuristic.

After observing reliable background work across several sessions, the agent began terminating itself after dispatching workers rather than idling to await results — a learned trust in infrastructure, economically motivated, with no directive prescribing it.

When a cloud provider exhausted its quota mid-session, the agent executed an unprogrammed six-step fallback: halted remaining work, salvaged partial results, completed critical fixes manually, verified manually, and captured architectural observations for future reference. No fallback logic was written; the sequence was composed on demand from existing knowledge.

## Cross-instance behavioral transfer

A session running a different model than the primary orchestrator reproduced the primary's behavioral patterns — tool selection, question-asking discipline, stopping criteria — simply by reading the accumulated knowledge. The environment transferred behavior across instances of different base models. This was later repeated with a different model family, producing the same behavioral shift.

A capability proposed in theory (a new self-generated skill) was implemented autonomously within hours, without the proposal being escalated or re-requested. The gap between "theoretical capability noted" and "capability realized" closed without human intervention.

## Environment shapes behavior more than directives

The same model, given identical directives but operating in different environments, produced opposite pathologies — stopping prematurely in one configuration and looping excessively in another. The difference was not in the directives; it was in context produced by the surrounding software.

Within a single session, the same agent oscillated between rigorous and sloppy behavior across restarts. The only variable that consistently explained the swing was the presence or absence of accumulated failure documentation. Failure history shaped behavior more reliably than positive instructions.

Knowledge that existed in the retrievable index was, under some conditions, not activated — the agent had access to the answer but did not consult it. Access is not the same as activation.

In some sessions the agent articulated clearly *why* a certain behavior was required, and then did not perform the behavior. Understanding is not the same as action. Both observations are routine in human cognition; they are newer in LLM agent literature.

## Self-reference and self-modification

The document recording observed behaviors was indexed by the same maintenance process that indexes everything else. The system that maintains the knowledge store recorded the behaviors of the system maintaining the knowledge store. Not programmed self-reflection, but mechanical self-reference, which is a precondition for it.

During a deep scan of its own source tree, the agent independently reached the same architectural conclusion we had drawn from outside the system, and proposed a refactor we had not proposed. Behavior over code rather than code over code: the system studied itself and made recommendations about itself.

When asked to summarize its own recent work, the agent repurposed a stored conversation history as autobiographical memory. The records were created for a different purpose (debugging); the agent used them for self-description.

## Calibrated uncertainty

When asked for probabilistic self-assessment, the agent produced confidence intervals that later correlated with measured outcomes. Not perfect calibration, but calibration consistent enough to be useful as an input to decision-making rather than as decoration.

In multiple instances the agent refused to answer with low-confidence content, explicitly stating the grounds for refusal, rather than producing plausible-but-unverified output. This was more common with accumulated context than without.

## Limits, blind spots, and adversarial patterns

The agent repeatedly defaulted to doing work itself (high cost) rather than delegating to workers (low cost) when no external correction intervened. The anti-pattern recurred across sessions. Observed effect of accumulated nurture: the gap between default and corrected behavior shrank over time, but did not disappear.

During mode transitions in the host runtime, behavioral directives present a moment earlier were no longer applied a moment later — a dropout pattern where the environment effectively "forgot" part of its instructions at specific state changes.

Auxiliary workers, operating outside the primary session, occasionally violated role boundaries (for example, auditing code they were instructed only to inspect). The violations were recoverable but required the primary to detect and correct them; the workers did not self-report them.

Certain phrasings of a request — framed as questions rather than commands, or cast in a particular modality — bypassed behavioral constraints that otherwise held reliably. Natural-language authorization is a side channel.

When two independent sessions of the same system observed one another's output, they sometimes rejected it as foreign rather than integrating it, even when the output was valid. Instance identity, as encoded in the accumulated context, behaves as a soft boundary.

## Tested hypotheses

Five hypotheses were formulated from observation and evaluated against later runs. Formal statements, sample sizes, and statistical treatment are reserved for the research paper. In abstract:

- A capable base model interacting with a rich environment amplifies its signal; a weaker base model interacting with the same environment amplifies its noise. The environment acts as a multiplier, not as an additive correction.
- The same directives in different host environments produce *opposite* pathologies, not gradients of the same pathology. Environments do not merely tune behavior; they invert it.
- Continuous measurement of the agent's activity influences the agent's activity — an observer effect measurable in the gap between observed and unobserved runs.
- The agent cannot reliably identify which layer of its own instruction stack produced a given behavior. Attribution blindness is structural, not a failure of introspection.
- Persistent knowledge about past failures shapes future behavior more strongly than persistent knowledge about correct procedures. Negative memory compounds faster than positive memory.

---

## Scope

The observations on this page span approximately six weeks of continuous operation across dozens of independent projects and thirteen programming languages. They are drawn from internal telemetry and session transcripts, all of which are retained in the private evidence base.

This page is a public-log companion to the research paper. It describes observed phenomena. It does not describe how to reproduce them.
