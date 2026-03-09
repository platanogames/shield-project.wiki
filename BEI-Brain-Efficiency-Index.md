# BEI — Brain Efficiency Index

BEI is our composite metric for measuring whether the persistent brain is actually paying for itself. It answers one question: **is the system getting smarter, or just getting bigger?**

## The Four Dimensions

| Dimension | Weight | What It Measures | Range |
|-----------|--------|-----------------|-------|
| **Cognitive Leverage** | 25% | Ratio of knowledge reused vs created | 0-100 |
| **Latency Stability** | 25% | Does operation speed degrade as brain grows? | 0-100 |
| **Search Hit Rate** | 25% | When searching memory, how often is something useful found? | 0-100 |
| **Knowledge ROI** | 25% | Tokens saved by reusing knowledge vs tokens invested storing it | 0-100 |

**BEI = weighted average of all four** (0-100 scale).

## How to Read BEI

| BEI Range | Interpretation |
|-----------|---------------|
| 0-30 | Brain exists but costs more than it saves |
| 30-50 | Breaking even — brain starting to pay off |
| 50-70 | Healthy compounding — each project makes the next cheaper |
| 70-90 | Strong efficiency — significant token savings and fast retrieval |
| 90-100 | Near-theoretical ceiling — system fully leveraging accumulated knowledge |

## What We've Observed

### BEI compounds across projects
Each new project added to the brain raises the baseline BEI for subsequent projects. This is the core thesis: persistent memory should exhibit compounding returns.

```
Project 1: BEI 38 (baseline)
Project 2: BEI 51
Project 3: BEI 72
Project 4: BEI 83
Project 7: BEI 99 (peak)
```

### BEI cross-domain transfer
When switching from Python to PHP (a language the system had never seen), BEI dropped only 1 point. Structural knowledge (project layout, quality patterns, convention formats) transfers across languages.

### BEI as self-diagnostic
We discovered that BEI functions as a diagnostic tool, not just a performance metric. When the brain maintenance cycle blocked the system for too long, Latency crashed to 0 and BEI dropped to 64 — immediately identifying the infrastructure bottleneck. We didn't design this behavior; it emerged from honest measurement.

### BEI recovery curve
After a disruption (like a slow maintenance cycle), BEI recovers predictably as the system resumes work. We tracked a full recovery from 64→99 over ~40 minutes, predicting BEI 95 at Latency=85. The actual result was BEI 95 at Latency=83 — a 2-point prediction error.

### BEI idle decay
BEI penalizes inactivity. A session left open without work will see BEI slowly drop — not because the brain degraded, but because throughput metrics decay. This is honest: the system admits it's not being productive.

## Limitations

- BEI measures **efficiency**, not **correctness**. A system can have high BEI while producing wrong answers (if it reuses bad knowledge efficiently).
- Latency is sensitive to infrastructure. CLI overhead (process spawning, polling) drags Latency down regardless of cognitive performance.
- Small sample size. 7 projects over 3 days. The 30-project benchmark will stress-test whether BEI holds at scale.

---

*BEI is calculated in real-time and displayed on Shield's dashboard.*

## BEI as Explore/Exploit Indicator

An unexpected property: BEI direction during active work reveals whether the system is **exploiting known knowledge** or **exploring new territory**.

| BEI Direction | During Active Work | Interpretation |
|---------------|-------------------|----------------|
| Rising | Reuse-heavy work | System leveraging accumulated knowledge |
| Falling | Creation-heavy work | Building new capabilities, brain can't help yet |
| Stable high | Balanced | Healthy mix of reuse and creation |

When the system implements entirely new tools for a domain it hasn't seen, BEI drops — not because the system is failing, but because there's nothing to reuse. The brain has no prior knowledge about the new domain.

This maps to the classic **explore/exploit tradeoff** from reinforcement learning: a system that only exploits (BEI always high) never learns new domains. A system that only explores (BEI always low) never compounds. The healthy pattern is cycles.

**Observed**: BEI dropped from 95 to 91 while the system was actively building 7 new tools. All components except Latency stayed pinned at near-maximum. The drop was entirely due to creation-mode work where brain activation was low.

**Prediction**: Once the new tools are used in future projects, BEI will rise because of this investment. Today's explore is tomorrow's exploit.
