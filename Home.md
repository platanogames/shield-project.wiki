![571K nodes rendered as interactive constellation](assets/brain-explorer-5025-nodes.png)

# Shield

### An LLM agent that learns, accumulates, and self-maintains — without retraining the model.

Shield is a research project on **environmental conditioning** of AI agents. The question behind it is simple: does the long-run behavior of a language-model agent depend more on the weights inside the model or on the structure of the environment around it?

The answer, measured over six weeks of continuous operation across dozens of projects, turned out to be measurable.

---

## The numbers tell the story

| | Start | 24 days later | 45 days later |
|-|------:|-------------:|-------------:|
| Knowledge nodes | 32 | 571,907 | 6.2 M |
| Projects onboarded | 1 | 93 | 110+ |
| Programming languages | 1 | 13 | 14 |
| Error→solution captures | 0 | 1,218 | 3,850+ |
| Sessions traced | 0 | 368 | 620+ |

The same base model. Different accumulated environment. Measurably different behavior.

---

## Read the log

- **[Research Log](Research-Log)** — day-by-day chronicle of how a thirty-two-node graph became a half-million-node one, with the dead ends, the surprises, and the mistakes.
- **[Results](Results)** — headline numbers: ablation study, retrieval latency at scale, cross-project validation, cost inversion, honest limitations.
- **[Observed Behaviors](Observed-Behaviors)** — a catalog of things the agent did that weren't instructed to do — compound learning, cross-domain transfer, self-correction, stopping-at-quality without stopping-rules.
- **[Gallery](Gallery)** — the knowledge graph rendered at different scales, from force-graph at one hundred nodes to real-time 3D at half a million.

---

## What's on this repository (and what isn't)

This is a **public research log**. It documents what the system does, how it behaves, and what has been measured. It does not document how to build one — the research paper covers that, as does the patent application now in preparation.

A reader with only this repository should walk away with an accurate sense of scale, outcomes, and failure modes. Reconstruction from these pages is not intended and is not possible.

---

## Current status

Continuous operation. Latest consolidated figures are in **[Results](Results)**. Public-facing paper and patent filings will be linked here on publication.

---

> *Every number on these pages comes from real telemetry captured during active development. No benchmark was staged, no transcript was rewritten, no session was reconstructed after the fact. The full evidence base is retained in the private research repository.*
