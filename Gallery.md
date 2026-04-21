# Gallery

Visualizations of the knowledge graph at different scales, drawn from real development sessions. Every image was captured from live state; none were staged or rendered for documentation.

Where a visualization or dashboard depicts a system component whose implementation has since changed, the caption notes that explicitly. Historical snapshots are preserved as part of the project's development record.

---

## Real-time 3D — half a million nodes and above

![First successful load of the native 3D viewer at ~571K nodes](assets/ue5-brain-first-load-nanite.png)

*First successful load of the native 3D viewer — ~571,000 node instances rendered at 90+ frames per second. Each point is one unit of indexed knowledge: a function, class, module, decision, error, or cross-reference drawn from a real codebase.*

![Force simulation convergence at half-million-node scale](assets/ue5-540k-sphere-initial.png)

*Early force-simulation output at half-million-node scale. Uniform repulsion without semantic differentiation — a spherical mass. This image drove the investigation into better clustering algorithms.*

![Cluster structure emerging from project affiliations](assets/ue5-cluster-formation-edges.png)

*After project-based clustering was introduced, distinct regions separate visibly. Cyan lines are real code relationships connecting nodes within clusters. The structure of the knowledge graph becomes legible.*

![Semantic clustering visible at scale](assets/ue5-50-galaxies-solar-field.png)

*Spatial clustering under semantic attraction — each region corresponds to a category of knowledge, with nodes settling near their semantic centers. Historical snapshot; the spatial model has evolved further since.*

![Cross-cluster relationships rendered as edges](assets/ue5-galaxies-edges-connections.png)

*With edges activated: connections between semantic regions become visible. Each line is a real code relationship (calls, defined_in, inherits_from) crossing a domain boundary.*

---

## Web-based visualization — predecessor to the 3D migration

The first large-scale visualization ran in the browser on GPU. It served well up to roughly half a million nodes, at which point memory pressure and frame-rate degradation motivated the migration to a native 3D viewer.

![Web visualization at ~540K nodes with edge density visible](assets/cosmograph-540k-edges-clusters.png)

*Browser-GPU visualization at ~540K nodes. Edge density heatmap reveals cluster structure. Last state before migration. Historical snapshot; current visualization stack has evolved.*

![Same data, dark mode, cluster separation visible](assets/cosmograph-540k-nodes-dark.png)

*Same dataset, dark mode. Clusters separate by project of origin. The browser-based approach reached the end of its useful scale at this point.*

---

## Knowledge graph at intermediate scales

![Knowledge graph at ~5K nodes](assets/brain-explorer-5025-nodes.png)

*~5,000 nodes, ~41,000 edges — state at the end of the first two weeks.*

![Knowledge graph at ~2.4K nodes](assets/brain-explorer-2411-nodes.png)

*~2,400 nodes, ~21,000 edges — state at the end of week two, rendered by the web GPU viewer.*

![Cross-cutting cluster appears around day 7](assets/brain-day7-investigation-cluster.png)

*Day 7: a new structural feature appears on the right — cross-cutting error-pattern nodes that do not belong to any single project. This region emerged without being designed; the system built it.*

![CPU visualization at its practical wall](assets/brain-day6-700-nodes.png)

*Around 700 nodes, CPU-based force-graph rendering hit its interactive wall — hover latency of several seconds, unreadable labels. This is where the migration to GPU rendering was scheduled. Historical snapshot; visualization has evolved substantially since.*

![Starting state, day 1](assets/brain-day1-32-nodes.png)

*Day 1: 32 nodes, 68 edges, two visible clusters. The starting state from which every subsequent image grew.*

---

## Growth curve

![Growth over the first 24 days](assets/fig-brain-growth-day24.png)

*Nodes over time, log scale. Three observable phases: project onboarding (days 1–5, ~50 nodes per day), library ingestion (days 6–7, ~400 per day), sustained autonomous growth thereafter. The leap to six-digit scale in week four corresponds to a code-parser pipeline that absorbed full project ASTs — historical, since further evolved.*

![Growth over the first 11 days for comparison](assets/fig-brain-growth.png)

*Same axes, earlier window — growth over the first eleven days.*

---

## Control surfaces and operational dashboards

Operational views captured during active sessions. Several of the subsystems shown here have since been restructured; captions annotate where that is the case.

![Operational dashboard at ~2,400 nodes](assets/dashboard-v2-2411-nodes.png)

*Operational dashboard around the ~2,400-node mark — card-based layout with per-subsystem panels. Historical snapshot; current dashboard has evolved.*

![Parallel-work console under sustained load](assets/daemon-console-31-workers.png)

*A moment during sustained parallel work — multiple background runs active simultaneously. Historical snapshot; the orchestration surface has evolved.*

![Session-efficiency panel that replaced the retired composite metric](assets/session-efficiency-panel.png)

*Per-subsystem efficiency panel introduced after the Brain Efficiency Index (BEI) was retired. Historical snapshot; measurement has evolved further since.*

![Early maintenance daemon — autonomous cycles](assets/keeper-autonomous.png)

*Early maintenance-daemon activity. The specific maintenance pipeline depicted here has been superseded; details of the current approach are reserved for the paper.*

![Knowledge surface measurement panel](assets/nurtex-knowledge-surface-755m.png)

*Knowledge-surface panel — total indexed text across the graph, reaching 755M tokens as of the capture. Historical snapshot; the surface has grown since.*

![Neural mesh viewer at 540K-node scale](assets/nurtex-neural-mesh-540k.png)

*Neural-mesh viewer at 540K-node scale — total synapses visible, disconnected-node count tracked. Historical snapshot; the visualization stack has evolved.*

---

## An intentional omission

There are several visualizations we could include that would reveal specific properties of the current system. They are absent deliberately. This page shows what the project has *looked like* across six weeks; how the current system is built is reserved for the research paper.

*All images are from real development sessions with timestamps traceable to the private evidence base. No visualization was staged or rendered specifically for this repository.*
