# Library Learning Pipeline

Shield's second learning path: ingesting knowledge from open-source code libraries.

---

## The Problem

Shield's brain grows from analyzing projects it works on. But there's a vast body of knowledge in open-source libraries that the system could benefit from — design patterns, API conventions, architectural decisions — without needing to "work on" those projects.

The Library Learning Pipeline is an experiment in **passive knowledge acquisition**: can Shield learn from reading code the same way a developer learns from studying well-written libraries?

---

## How It Works (Conceptual)

### Phase 1: Structural Analysis

Code is analyzed using deterministic structural tools — no tokens spent. The system extracts functions, classes, type signatures, module relationships, and documentation from source code. This produces a structured representation of the library's architecture.

Languages supported: Python, JavaScript/TypeScript, C/C++, Rust, PHP, and more.

### Phase 2: Concept Extraction

Multiple independent models analyze the structural data and extract **concepts** — not just "what functions exist" but "what patterns does this library teach." Each model works independently, producing its own interpretation.

### Phase 3: Consensus

The independent extractions are compared. Concepts that multiple models agree on are retained with high confidence. Concepts only one model identified are flagged for review. This multi-model consensus reduces individual model bias.

### Phase 4: Quality Measurement

Every extracted concept is scored on multiple dimensions:
- **Specificity**: Is this about THIS library or is it generic knowledge?
- **Actionability**: Could a developer use this insight?
- **Accuracy**: Does the claim match what the code actually does?
- **Novelty**: Does the brain already know this?

A minimum quality threshold must be met before concepts enter the brain.

### Phase 5: Poison Testing (Falsification)

Before concepts become permanent knowledge, they undergo a **falsification protocol**: can the system find evidence that contradicts the extracted concept? If a concept survives falsification, it's considered reliable. If contradicted, it's discarded or corrected.

This is inspired by the scientific method — knowledge that can't survive scrutiny shouldn't be trusted.

### Phase 6: Brain Integration

Surviving concepts are formatted as brain nodes with relationships to existing knowledge. The knowledge store grows with cross-references between libraries, between patterns, and between library knowledge and project-specific knowledge.

---

## First Results

| Metric | Value |
|--------|-------|
| Test cluster | 9 files (38KB) |
| Concepts extracted | 35 |
| Brain nodes created | 30 |
| Concept density | 333% (3.3 concepts per file) |
| Quality score | 6.5/10 (target: 8.5/10) |
| Duration | 19 minutes |
| Workers used | 4 extraction + 1 quality judgment |

### What worked
- Concept coverage: 100% of expected concepts found (12/12 for the test cluster)
- Relationship detection: 93% accuracy (6.5/7 expected relationships)
- The hard part — understanding code and extracting meaningful concepts — already works

### What needs improvement
- Summaries are too thin (model extracts correctly but explains poorly)
- Excessive duplication (similar concepts with slightly different names)
- Noise nodes (implementation details that aren't really "concepts")

These are prompting and post-processing problems, not architectural ones. The core pipeline is sound.

---

## Why This Matters

Most AI coding tools retrieve documentation or search Stack Overflow. Shield's approach is different: it **reads and understands the source code itself**, building a relational knowledge graph of what patterns exist, how they connect, and why they matter.

The goal is a brain that doesn't just know "library X has function Y" but understands "library X solves problem P using pattern Q, which is similar to how library Z approaches the same problem."

This is the second learning path for the brain:
1. **Project work**: Learn by doing (existing pipeline)
2. **Library study**: Learn by reading (this pipeline)

Both paths feed the same knowledge store. Knowledge from studying libraries enhances future project work, and project experience improves library analysis.

---

## Design Principles

- **No tokens wasted on structure**: Deterministic tools handle all structural analysis. Models only judge meaning.
- **Multi-model consensus**: No single model decides what's important. Independent diverse models cancel individual bias.
- **Falsification over validation**: We don't ask "is this correct?" — we ask "can we prove this wrong?"
- **Quality over quantity**: Better to have 20 high-confidence concepts than 200 noisy ones.

---

*This pipeline is under active development. First test completed March 10, 2026.*
