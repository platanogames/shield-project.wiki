# BEI -- Brain Efficiency Index

BEI is our composite metric for measuring whether a persistent memory system is paying for itself. It answers one question: **is the system getting smarter, or just getting bigger?**

---

## Mathematical Definition

BEI is the equally-weighted average of four orthogonal dimensions, each scored 0-100:

```
BEI = 0.25*L + 0.25*S + 0.25*H + 0.25*R
```

| Symbol | Dimension | Formula | Intuition |
|--------|-----------|---------|-----------|
| **L** | Cognitive Leverage | `min(100, (A / (A + C + M)) * 200)` | How much does the system *reuse* vs *create*? |
| **S** | Latency Stability | `50 - delta(ms/node) * 100`, clamped [0,100] | Does retrieval speed degrade as the brain grows? |
| **H** | Search Hit Rate | `(searches_with_hits / total_searches) * 100` | When the system searches memory, does it find something useful? |
| **R** | Knowledge ROI | `50 - delta(tokens/op) * 50`, clamped [0,100] | Does each operation get cheaper over time? |

Where:
- `A` = activated nodes (existing knowledge reused in context)
- `C` = new edges created (new connections discovered between concepts)
- `M` = ramifications (knowledge expanded into subtopics)
- `delta(ms/node)` = relative change in milliseconds-per-node between the first and second half of the measurement window
- `delta(tokens/op)` = relative change in tokens-per-operation across session segments

**Equal weighting is deliberate.** No single dimension dominates. A system that retrieves fast but never reuses knowledge (high S, low L) scores the same as one that reuses heavily but degrades under load (high L, low S). All four must compound together.

### Scoring details

**Cognitive Leverage (L):** The ratio is doubled (* 200) so that 50% reuse = perfect score. A brain that reuses half its knowledge and creates the other half is considered fully leveraged. Below 50% means it creates more than it reuses -- the brain is not paying for itself yet.

**Latency Stability (S):** We split the measurement window in half and compare average ms/node. If the second half is faster (brain scales well), score goes up. If slower (degradation), score goes down. Baseline is 50 (no change). This catches O(n) degradation that would kill the system at scale.

**Search Hit Rate (H):** Direct measurement. 100 searches, 98 hits = 98. The most intuitive dimension and the hardest to game -- either the brain has the answer or it does not.

**Knowledge ROI (R):** Same split-half trend comparison as Latency, but for tokens-per-operation. If each operation gets cheaper over time, the brain is amortizing its investment.

---

## The Three BEIs

We discovered that a single BEI conflates two independent signals: **system cognitive efficiency** and **human usage patterns**. A developer taking a coffee break should not penalize the system intelligence score.

### BEI Session (the original)

Measures raw efficiency across the entire session timeline, including idle gaps.

```
BEI_session = f(all events from session start to session end)
```

**Problem**: 20 minutes of idle time between two bursts of work inflates the time denominators without adding meaningful operations. Latency and ROI degrade -- not because the system got slower, but because the human was not using it.

### BEI Activo (idle-corrected)

Same four-dimension formula, but **only events within active windows** are included. An active window is a burst of meaningful operations with no gap exceeding 120 seconds.

```
BEI_activo = f(events within active_windows)

where active_window_i = [t_first_i, t_last_i]
and for consecutive meaningful events e_j, e_{j+1} in window_i:
    t(e_{j+1}) - t(e_j) <= 120s
```

**What this isolates**: Pure cognitive efficiency -- how well the system performs when it is actually being used. Human behavior (breaks, context switches) is factored out.

**Observed**: BEI_activo is typically 5-15 points different from BEI_session. The gap quantifies how much human idle time was contaminating the original metric.

### BEI Passive / Active Split

An orthogonal decomposition measuring **how** the brain is accessed:

| Metric | What It Measures | Score Formula |
|--------|-----------------|---------------|
| **BEI Passive** | Automatic context loading (graph load, node activation at startup) | `min(100, sqrt(nodes_loaded) * 6)` |
| **BEI Active** | Explicit queries to the brain (searches, lookups, reads) | `min(50, queries * 5) + hit_rate / 2` |

A brain that loads 200 nodes at startup but never gets queried (high passive, low active) is fundamentally different from one that loads nothing but answers every question on demand (low passive, high active).

---

## BEI Evolution: From Composite Score to Raw Activation Counter

### The Saturation Problem

BEI v3 composite score peaked at **95** (sustained). BEI Active routinely saturated at **97-100** during normal operation. When a metric is always near its ceiling, it loses diagnostic value -- it can no longer distinguish between "good" and "great" sessions, or detect subtle regressions.

The saturation happened because the brain reached a maturity point where:
- Search hit rate was consistently 97%+
- Latency stability was consistently 100 (no degradation)
- Cognitive leverage was consistently 95+ (heavy reuse)

All four dimensions converged near their maxima simultaneously. The composite formula worked perfectly during the growth phase (BEI 38 to 95) but became uninformative at steady state.

### The Raw Activation Counter

BEI evolved to a **raw activation counter**: the total number of brain + forge activation events per daemon session. This is an incrementing number with no ceiling and no normalization.

Properties:
- **No saturation**: The counter never maxes out. A session with 500 activations is distinguishable from one with 5,000.
- **Session-scoped**: Resets at session boundaries. Each session starts at 0.
- **Diagnostic**: A sudden drop in activation count signals a behavioral dropout (like E-062) more clearly than a composite score that was already at 97.
- **Not normalized to 0-100**: This is deliberately a raw count, not a score. It measures activity volume, not efficiency ratio.

### What This Means for the Research

The composite BEI (v3) remains valid for the growth phase narrative: how does a brain go from empty (38) to productive (95)? That curve is the core research result.

The raw counter is the operational metric going forward: it answers "is the agent actually using its brain this session?" with a number that scales indefinitely. The composite score answered that question with "yes, 97" for every session -- which is the same as not answering it.

---

## Properties We Have Observed

### Compounding across projects

```
Project 1 (Python):     BEI 38  -- brain exists but does not pay for itself
Project 2 (Python):     BEI 51  -- starting to reuse patterns
Project 3 (FastAPI):    BEI 72  -- structural knowledge transfers
Project 4 (PHP):        BEI 83  -- cross-language transfer (-1 BEI)
Project 7 (C++/UE5):    BEI 99  -- near-theoretical ceiling
```

BEI never decreased between projects. The cost of each subsequent project went down.

### BEI Component Analysis at Peak (99)

| Component | Score | Meaning |
|-----------|-------|---------|
| Cognitive Leverage | 97 | Brain reuses almost all activated knowledge |
| Latency Stability | 100 | Zero degradation as brain grows |
| Search Hit Rate | 99 | 276/278 queries returned useful results |
| Knowledge ROI | 100 | Maximum return on token investment |

The single missing point: 2 search misses out of 278 (race conditions during initial scan, not architectural). A perfect 100 would require zero misses across all sessions.

**Key insight**: At BEI 99, all cognitive components are at or near maximum. The only historical drag was infrastructure speed (blocking operations, CLI overhead). The "brain" works -- the "body" was slow. This is a maturity signal: the system graduated from "learning to learn" to "optimizing execution."

### Cross-domain transfer
Python to PHP (never seen before): **BEI dropped 1 point.** Structural knowledge is language-agnostic.

### BEI as self-diagnostic
When a maintenance cycle blocked the system, Latency crashed to 0 and BEI dropped to 64 -- pinpointing the bottleneck before humans noticed. Recovery from 64 to 99 took ~35 minutes. This was not designed; it emerged from honest measurement.

### Explore/exploit indicator

| BEI Direction | Interpretation |
|---------------|----------------|
| Rising | Exploiting known knowledge (reuse-heavy) |
| Falling | Exploring new territory (creation-heavy) |
| Stable high | Balanced reuse and creation |

Maps to the **explore/exploit tradeoff** from reinforcement learning.

---

## Two Learning Pathways

### 1. Learning by Doing (Scan)
Works on real projects -- scanning code, fixing bugs, auditing quality. Knowledge accumulates as a byproduct of productive work.

### 2. Learning by Studying (Library Learner)
Curated reference material (design patterns, reference implementations) is processed into brain nodes as **reference knowledge**.

Key decisions:
- **Experiential knowledge outranks reference knowledge.** A pattern from a real project is weighted higher than the same pattern from a textbook.
- **Cross-domain linking**: When reference knowledge connects to project knowledge (e.g., recognizing a C++ plugin implements the Observer pattern), both nodes strengthen.
- **Same quality pipeline**: Library knowledge goes through the same curation process as project knowledge.

---

## Limitations

- **BEI composite measures efficiency, not correctness.** High BEI with bad knowledge is possible. Independent audit is required separately.
- **Latency is infrastructure-sensitive.** CLI overhead affects it independently of cognitive performance.
- **The 120s window threshold is fixed.** Not yet adaptive to different work styles.
- **Sample size**: 7 projects over 10 days. The 30-project benchmark will stress-test at 900+ nodes.
- **Dimensions are session-relative.** BEI 80 in a 2-project brain vs a 200-project brain are not directly comparable.
- **BEI decays during non-brain activity.** When the system is active but not consulting the brain (e.g., during knowledge extraction where models are called directly), BEI decreases. This is absence of signal, not degradation -- like a heart rate monitor showing low BPM during sleep. Critical for benchmark interpretation: a BEI dip during extraction phases should not be read as system regression.
- **Composite BEI saturated at scale.** At 1,184 nodes and 5,606 edges, the composite formula consistently produces scores of 95-100 -- informative during growth, uninformative at steady state. The raw activation counter addresses this limitation.

---

*BEI composite is calculated in real-time during growth phases. The raw activation counter is the operational metric at steady state. Both are visible on the dashboard. Updated: March 15, 2026.*
