> **License:** This work is licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
> Attribution required. No commercial use. No derivatives.
> See [LICENSE](./LICENSE) file.

[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)

**First public commit:** March 27, 2026  
**Version:** 1.4  
**Last updated:** December 28, 2026  
**Author:** Mélanie Maquet — SEMANTIKIA

---

# SIO Conceptual Framework

This document defines the core conceptual system underlying Signal Inference Optimization (SIO).

It formalizes how signals degrade, how generative AI systems reconstruct meaning, how reconstruction gaps are observed, and how structured intervention can improve reconstruction fidelity.

The optimization objective of SIO is **reconstruction fidelity**.

---

## 1. Signal Pathologies

Signal degradation follows identifiable patterns:

- **Semantic obesity** — excessive accumulation of concepts, abstractions, or lexical variations without structure or hierarchy within a textual space, producing noise instead of signal. The response is **semantic sobriety**: one concept per textual space, explicit hierarchy, elimination of unanchored abstractions.

- **Content overload** — volume exceeding an organization's semantic governance capacity, introducing involuntary conceptual variability that fragments the signal across the corpus.

- **Terminological fragmentation** — inconsistent vocabulary breaking semantic continuity across the corpus. Fragmentation originates from three sources:
  - **Team fragmentation** — each department develops its own professional vocabulary
  - **Channel fragmentation** — LinkedIn, website, newsletter, case studies produce distinct registers
  - **Period fragmentation** — sedimentary layers of past terminology coexist with current vocabulary

- **Semantic debt** — cumulative cost of content production without terminological governance. Unlike a discrete error, semantic debt accumulates over time and becomes asymmetrically expensive to correct: publishing correct content afterward does not erase months of sedimented drift. Each ungoverned publication adds competing clusters to the existing corpus, diluting the proprietary signal and reinforcing generic reconstructions.

- **Variance operations** — five semantic transformations that probabilistic systems apply to signals during reconstruction:
  - **Generalization** — the system broadens scope beyond actual identity
  - **Amalgamation** — the system merges the entity with competitors or broader categories
  - **Truncation** — the system retains only part of the positioning
  - **Substitution** — the system replaces proprietary concepts with generic equivalents, or with a prior state of the entity
  - **Projection** — the system attributes typical category properties to the entity

- **Variance manifestations** — five observable symptoms resulting from variance operations:
  - **Distortion** — the reconstruction diverges from the canonical reference
  - **Divergence** — two systems, or two close interactions, produce incompatible reconstructions
  - **Instability** — the same system generates different responses to similar queries
  - **Amplification** — a minority signal becomes dominant through fragment selection
  - **Dilution** — no trajectory dominates, producing vague and generic outputs

- **Inferential filling** — production of an assertion where the corpus is silent. It constitutes a second family of alteration, distinct from the five variance operations: those transform an existing signal, inferential filling transforms nothing. A position with no declared source does not remain empty; it receives the most plausible value from the sectoral neighbourhood. Its observable manifestation is distinct from the five above:
  - **Unanchored assertion** — a precise and plausible statement addresses a position the corpus does not declare. It does not contradict the canonical reference; it occupies a silence within it.
  
  Provenance of content separates inferential filling from projection. Projection displaces a property established elsewhere; inferential filling produces one established nowhere. The two require opposite corrections: displacement for projection, occupation of the position for inferential filling. Hallucination is a sector category. It is not a category of analysis.

- **Interpretive sedimentation** — progressive accumulation of plausible inaccuracy layers that consolidate into the reference version used by probabilistic systems. Sedimentation follows a propagation cycle: corpus → ingestion → erroneous reconstruction → republication → re-ingestion → consolidation.

- **Interpretive diagenesis** — the process by which nascent sedimentation (still reversible at reasonable cost) transforms into consolidated sedimentation (structurally rigid, asymmetrically expensive to correct). The geological metaphor is deliberate: loose sediments become rock.

- **Stochastic fixation** — application-layer mechanism by which one probabilistic realization of a non-deterministic model is captured, associated with a cluster of semantically similar queries, and re-served as if it were the canonical response for that cluster. Stochastic fixation differs from sedimentation: sedimentation consolidates slowly through corpus ingestion and model updates; fixation operates instantly at delivery time through caching or orchestration layers.

- **Delivered reconstruction drift** — divergence between what a model would reconstruct natively and what an application actually serves to users after caching, retrieval orchestration, response reuse, or freshness decay. Delivered drift is not always visible through direct model interrogation because the drift may originate outside the model.

---

## 2. Spaces and Mechanisms

### Dual space architecture

- **Interpretive space** — the global informational environment in which linguistic signals circulate. Includes all endogenous corpus (controlled by the organization), exogenous corpus with partial control, and exogenous corpus beyond control. This is the signal source — the terrain on which an organization acts.

- **Inference space** — the internal vectorial/probabilistic space of the LLM where embeddings distribute and the model arbitrates between competing trajectories to reconstruct a response. This is the signal processing — the terrain the organization cannot control, only influence.

The distinction is foundational:  
You govern the interpretive space.  
The model operates in the inference space.  
Inference drift can emerge through the transformations connecting the two.  
It is a degradation process, not a measurement.

### Objective and diagnostic architecture

SIO distinguishes the objective being optimized, the process that can degrade the signal, the descriptive states being compared, and the gaps used for measurement.

- **Reconstruction fidelity** — the optimization objective of SIO. It designates the degree of conformity between a representation reconstructed by a generative AI system and the canonical reference established by the entity.

- **Inference drift** — the process by which an informational signal loses, shifts, or acquires meaning as it passes through the reconstruction pipeline.

- **Projected thesaurus** — the meanings and relationships the entity intends to establish.

- **Expressed thesaurus** — the meanings and relationships actually encoded in the published corpus.

- **Machine thesaurus** — the meanings and relationships reconstructed by a generative AI system.

- **Production gap** — the measured difference between the projected thesaurus and the expressed thesaurus: projected → expressed.

- **Reconstruction gap** — the measured difference between the expressed thesaurus and the machine thesaurus: expressed → machine.

- **Canonical reference** — the stable anchor established through the Semantic Codebook. It formalizes the entity's intended meanings, terms, relationships, attributions, and limits.

- **T0** — the initial observation state established before intervention.

- **T1, T2, Tn** — subsequent observation states documenting the evolution of reconstruction.

T0 is not a reference competing with the canonical reference. It is the preserved initial observation state. T0 and subsequent observations support a claim of improvement only when they are evaluated against the same canonical reference. The canonical reference must not be modified retrospectively to manufacture a favorable result.

No direct diagnostic gap is defined between the projected thesaurus and the machine thesaurus. The production gap and reconstruction gap are kept separate so that the analysis can locate whether fidelity was lost during production or during reconstruction.

Reconstruction fidelity may nevertheless be qualified against the canonical reference. This global qualification expresses the conformity of the reconstructed representation to the governed reference. It is not treated as a diagnostic gap because it does not localize whether the observed deviation originates in production or in reconstruction.

**Reconstruction Fidelity™** is the operational framework through which SEMANTIKIA observes, evaluates, and improves reconstruction fidelity for organizations.

### Fidelity and stability

Reconstruction fidelity and reconstruction stability describe distinct properties.

A reconstruction may be stable and unfaithful when the same degraded representation is produced recurrently. Conversely, individual reconstructions may preserve the canonical reference while the observations remain too variable to support a global qualification of fidelity.

- **Intra-system volatility** — materially different reconstructions produced by the same generative AI system under comparable observation conditions.
- **Inter-system divergence** — materially different reconstructions produced by different generative AI systems from the same informational signal.
- **Non-stabilized reconstruction** — an observation state in which intra-system volatility or inter-system divergence prevents the emergence of a sufficiently recurrent or convergent representation.

A non-stabilized reconstruction does not constitute a level of reconstruction fidelity. It indicates that the available observations do not support a defensible global qualification of fidelity.

**Stability does not guarantee fidelity. Its absence may prevent fidelity from being globally qualified.**

### Mechanisms

- **Probabilistic compression** — transformation of information into statistical representations with inherent loss. Operates as a filter that retains statistically dominant regularities and eliminates the rest, regardless of quality or intent.

- **Fragmentary reconstruction** — independent reconstruction of partial signals without global coherence guarantees. The fragment is the unit of meaning for LLMs; the document is the unit of meaning for humans.

- **Probabilistic reconstruction** — generation of meaning from compressed distributions rather than direct retrieval. Reconstruction is inference, not description. It produces the most probable version, not the most accurate version.

- **Semantic caching** — application-layer reuse of query-response pairs indexed by semantic proximity rather than exact string identity. In classical computing, caching or memoization assumes deterministic output. In LLM applications, the cached response may be one sample from a non-deterministic distribution. Semantic caching improves latency and cost efficiency, but it can also freeze a stochastic reconstruction and distribute it at scale.

- **Delivery layer** — the application layer through which an end user receives an AI-generated or AI-mediated response. The delivery layer may include semantic caches, RAG orchestration, prompt templates, retrieval policies, model routing, response filters, and freshness rules. It is distinct from the model layer and the corpus layer. SIO can influence corpus-level reconstruction conditions, but the delivery layer can preserve, distort, reuse, or make obsolete the final response independently of current corpus quality.

- **Inference pipeline** — sequence of transformations shaping output. Two modes are described below.

The following pipelines are analytical patterns used to describe recurrent transformation stages. They do not claim that every generative AI system implements the same architecture, sequence, retrieval process, or delivery layer.

### Single-hop pipeline

  1. **Query analysis** — intent, entities, freshness assessment. In web-enabled systems, the application or model determines whether external retrieval is required.
  2. **Query expansion** — the query is reformulated with lexical variants, synonyms, and associated terms. The search surface extends beyond the original wording.
  3. **Web search** — lexical relevance, domain authority, freshness. This is where SEO remains necessary. It conditions entry into the pipeline. But entering the pipeline is not surviving it.
  4. **Page selection** — relevant pages are identified and retrieved.
  5. **Extraction and cleaning** — noise removed (navigation, ads, non-informational blocks). Useful content isolated.
  6. **Semantic chunking** — content is split into semantically coherent, ideally autonomous fragments. From this point, the content ceases to exist as a page. It becomes a point in a vectorial space.
  7. **Embedding** — each chunk is transformed into a vector representation of its semantic content.
  8. **Hybrid retrieval** — combines vectorial signals (semantic proximity) and lexical signals (exact term matching). A chunk that covers the right subject but lacks the precise query terms can be discarded in favor of a lexically matching but conceptually weaker competitor.
  9. **Reranking** — optimizes for actual relevance to the question, beyond raw vectorial similarity.
  10. **Context construction** — retained chunks are filtered (redundancy removed), then compressed to fit the model's token limit. Some chunks disappear at this stage.
  11. **Generation** — the model produces its response from this constructed context, not from the site, not from the article, but from the fragments that survived all transformations.

### Multi-hop pipeline

  In some retrieval-augmented architectures, complex queries may be decomposed into multiple subqueries processed through distinct retrieval paths.

  1. **Complexity analysis** — multi-intent detection, dependency mapping.
  2. **Query fan-out** — decomposition into distinct sub-queries.
  3. **Parallel pipelines per sub-query** — each sub-query follows its own full single-hop pipeline: expansion → web search → selection → extraction → chunking → embedding → retrieval → reranking → **local synthesis**.
  4. **Local synthesis** — intermediate synthesis produced for each sub-query before assembly. Intermediate synthesis can introduce additional variance when evidence is distributed across sources that use inconsistent terminology, incompatible categorizations, or different levels of specificity.
  5. **Synthesis fusion** — alignment, deduplication, divergence resolution across local syntheses.
  6. **Global context construction** — final selection and compression.
  7. **Final generation** — response produced from the fused global context.

### Five recurrent signal-loss points

  Signal loss can occur at several stages of a retrieval-augmented reconstruction pipeline. It is cumulative rather than instantaneous:

  1. **Extraction** — structurally ambiguous content may produce blocks that are difficult to isolate or interpret, reducing their usefulness downstream.
  2. **Chunking** — a fragment that depends on missing context may become ambiguous or incomplete once isolated.
  3. **Retrieval** — a semantically weak or terminologically unstable fragment may not be selected when competing passages appear more relevant to the query, even when its source page was retrieved.
  4. **Internal competition** — redundant or inconsistent fragments from the same corpus may compete for limited retrieval and context capacity rather than reinforce one another.
  5. **Multi-hop synthesis** — signals distributed across subqueries may fail to reinforce one another when their terminology, attribution, or conceptual framing diverges.

  Terminological stability across a corpus is therefore not an editorial detail. It is a condition of signal survival.

### Local chunk competition

- **Chunk competition** — analytical description of how retrieval and reranking stages in retrieval-augmented systems select a limited subset of candidate passages for a given query. Competition is local to the query and to the candidate set made available by the system; it does not constitute a global ranking of all content published within a sector.

- **Semantic salience** — governable property of a fragment whose central idea is explicit, self-contained, and distinctive, independently of any query. It brings together the conceptual precision and the fragmentary autonomy of the fragment. Relevance is established between a fragment and a query; semantic salience belongs to the construction of the fragment. It may contribute to vectorial attractivity and to resistance to compression. It does not guarantee retrieval or retention.

- **Vectorial attractivity** — relative likelihood that a fragment will be retrieved or retained within a local candidate set. It may be influenced by semantic coherence (stable terminology, predictable co-occurrences), fragmentary autonomy (fragment understandable in isolation), conceptual precision (explicit distinctive markers), lexical alignment, and resistance to compression (central concept early, clear hierarchy). These dimensions are governable properties of the signal; their individual causal contribution cannot be isolated from the retrieval and reranking configuration.

Typicality bias may operate at both a broader distributional level and within local retrieval conditions. The two levels are not equally addressable. Shifting a sectoral prototype at the distributional level presupposes an accumulation of signal that few entities can reach. The governable properties of a fragment, by contrast, remain within reach of any entity that applies the discipline, whatever its size. SIO intervenes on those properties. It does not claim control over global model representations or third-party retrieval configurations.

### Context window

- **Context window** — the maximum amount of tokenized input a model can process during a generation event. When the textual context assembled for generation exceeds that capacity, the system or application must select, truncate, or compress candidate information. These operations can remove or alter signals before generation.

### Delivery layer

- **Native reconstruction** — response produced by direct interrogation of a model without an intermediate application layer that can reuse, cache, filter, or orchestrate the output. Native reconstruction is the object measured when extracting the native machine thesaurus.

- **Delivered reconstruction** — response actually served to an end user through a deployed application, assistant, chatbot, or answer engine. Delivered reconstruction includes the effects of the model plus the effects of caching, orchestration, retrieval configuration, response reuse, and freshness policy.

- **Native vs delivered machine thesaurus** — distinction between the conceptual vocabulary reconstructed by the model itself and the conceptual vocabulary served by a specific application surface. A clean native machine thesaurus can coexist with a distorted delivered machine thesaurus if the delivery layer reuses a stale, incomplete, or inaccurate reconstruction.

- **Freshness decoupling** — condition in which the delivered response no longer reflects the current state of the corpus or the current state of the world because it was generated at an earlier moment and reused without visible freshness metadata. The user receives a plausible response without knowing when it was generated, under which model version, from which source context, or whether it has since become obsolete.

---

## 3. Fundamental Laws

### Structural constraints

- Meaning is not retrieved. It is reconstructed.
- Reconstruction is probabilistic, not deterministic.
- Signal degradation is cumulative across the inference pipeline.
- Unstructured signals drift by default.
- What survives reconstruction defines perceived identity.

SIO operates under these constraints.

### The five laws of linguistic engineering

These are not recommendations. They are structural constraints. Violating one weakens the other four. They operate simultaneously, not sequentially.

- **Law of density** — a signal exists only if it reaches the statistical threshold sufficient to form a distinct and recurrent cluster in the interpretive space.
- **Law of coherence** — the same realities must be designated by the same terms, in the same conceptual associations, across all channels, teams, and periods.
- **Law of hierarchy** — not all signals are equivalent. Pillar content carries the central signal. Peripheral content illustrates and contextualizes. This hierarchy must be intentional.
- **Law of fragmentary autonomy** — each passage must be able to exist alone, be understood, be relevant, and carry complete information without depending on adjacent passages.
- **Law of freshness** — a static corpus degrades. Signals must be renewed regularly to maintain weight against model update cycles and continuous informational competition.

### Delivery constraint

- Corpus freshness and delivered freshness are distinct. A corpus can be current while an application continues serving a cached reconstruction generated before the correction. The law of freshness governs the signal made available to probabilistic systems; it does not guarantee that every delivery layer has invalidated stale responses.

---

## 4. Informational Identity

- **Probabilistic informational identity** — identity as reconstructed outputs, not retrieved facts. A statistical distribution of possible versions of an entity, never directly accessible, only observable through sampling.
- **Informational dominance** — relative influence of a signal within competing reconstruction candidates. Rests on four dimensions: density, coherence, repetition, freshness.
  - **Offensive dominance** — deliberate construction of dominant signals through oriented production, canonical structuring, and multi-source distribution.
  - **Defensive dominance** — preservation of constructed dominance through inferential audit and continuous semantic monitoring.
- **Informational corpus** — total available signal contributing to reconstruction, structured in three zones:
  - **Endogenous corpus** — internally controlled signal production (site, declarative signal files, institutional documents)
  - **Exogenous corpus with partial control** — off-site signals with influence but not final control (LinkedIn, interviews, solicited press, aligned partners)
  - **Exogenous corpus beyond control** — signals neither produced nor modifiable (forums, Reddit, third-party comparisons, unsolicited press)
- **Signal** — structured informational input entering probabilistic systems. The primary unit of influence in probabilistic reconstruction.

Informational identity cannot be controlled directly.  
It can only be influenced through signal structuring.

It emerges from the interaction between signals and probabilistic systems.

---

## 5. Methodological Foundations

### Three levels of engineering

- **Corpus engineering** (macro level) — global architecture of all content: volume, hierarchy, multi-source coherence, systemic consistency. Prevents fragmentation at scale.
- **Semantic engineering** (intermediate level) — structure of meaning within the corpus: relationships between concepts, conceptual hierarchies, intentional associations. Maintains coherence within thematic domains.
- **Linguistic engineering** (micro level) — deliberate choice of words and terms, terminological stability, Codebook application, semantic sobriety. The execution layer.

### Core tools

- **Semantic Codebook** — the governance infrastructure through which an entity formalizes the meanings, terms, relationships, attributions, and limits it intends to establish. It is the instrument of the second pillar of SIO and formalizes the canonical reference. Structure of an entry: canonical term → definition → admitted variants → excluded formulations → obligatory associations → attributions and relationships → limits → coherence note. See dedicated document: [codebook.md](https://github.com/MMaquet/signal-inference-optimization/blob/main/codebook.md).

- **Governed Writing Protocol** — the methodological framework that produces content surviving the inference pipeline. The Protocol operationalizes the five laws of linguistic engineering through three structural rules applied to every content unit:
  - **Semantic autonomy** — each passage must be extractable from its context and remain comprehensible. No orphan pronouns, no internal references requiring prior context.
  - **Conceptual density** — each passage must contain the canonical term of the concept it develops. No periphrasis, no metaphorical replacement.
  - **Terminological coherence** — one dominant concept per unit, anchored in the corpus signal.
  
  The Protocol produces Autonomous Inference Units. It is the bridge between the Semantic Codebook (which terms) and corpus deployment (how those terms travel through the pipeline).

- **Autonomous Inference Unit (AIU)** — paragraph or content block containing complete signal independently, designed to survive chunking with its proprietary terminology intact. An AIU does not depend on other paragraphs to be understood, contains no orphan pronouns, and carries the canonical term of the concept it develops. The AIU is the smallest content unit on which the Governed Writing Protocol applies. The unit name reads: a block (Unit) constructed for the model's reconstruction process (Inference) that carries its meaning independently of its origin context (Autonomous).

- **Declarative orchestration** — the technical infrastructure that makes canonical corpus signals explicitly accessible and amplified for AI systems. Encompasses machine-readable files that declare and amplify existing signal:
  - **Declarative layer**: llms.txt, llms-full.txt, sio-identity.json, sio-claims.json, sio-glossary.json, sio-corrections.json, sio-manifest.json, sio-policy.json, sio-context.txt, corpus-canon.json, corpus-exclusions.json, humans.txt, JSON-LD, Schema.org. The `sio-` prefix designates what the entity declares about itself; the `corpus-` prefix designates what its corpus canonically contains or excludes. The complete inventory and the function of each file are documented in the repository README.
  - **Thematic corpus layer**: structured Markdown files, one per key domain, optimized for retrieval by RAG systems
  
  Declarative orchestration is the infrastructure through which declarative governance is operationalized: orchestration designates the deployment and coordination of the declarative surfaces, while declarative governance designates the governed content, rules, attributions, and limits those surfaces carry.


- **Declarative Hub** — a public, indexable HTML surface deployed within declarative orchestration. It assembles selected elements of the canonical reference into compact, autonomous blocks intended to remain interpretable when retrieved independently. Its publication can create an additional path for discovery and retrieval. It does not establish that the page will be crawled, indexed, selected, incorporated into training data, or used in a reconstruction. See dedicated document: [declarative-hub.md](https://github.com/MMaquet/signal-inference-optimization/blob/main/declarative-hub.md).

- **Semantic sobriety** — editorial discipline opposing semantic obesity. One concept per textual space, explicit hierarchization, elimination of unanchored abstractions, Codebook compliance.

- **Proprietary conceptual core** — controlled semantic structure designed to resist compression and guide reconstruction. Controlled variants only: acronyms, governed translations, grammatical variations, and formally admitted short forms may coexist with the canonical term when they preserve its meaning and attribution. Generic substitutes are excluded from the core.

- **Core/Periphery architecture** — structural distribution of terminology within content, organizing the relationship between proprietary terms and market terms:
  - **Core** — proprietary terms from the Semantic Codebook. Occupy dominant positions: titles, opening paragraphs, definitions, repeated conceptual anchors. The core is what the model retains under compression.
  - **Periphery** — market terms (industry vocabulary, common search terms). Occupy secondary positions: contextual illustrations, accessibility bridges, lexical enrichment. The periphery is what enables retrieval entry, never what defines reconstruction.
  
  Market terms enter the pipeline. Proprietary terms survive inside it. Core/Periphery architecture is the structural answer to the SEO/SIO articulation: SEO needs market terms in periphery for retrieval; SIO needs proprietary terms in core for fidelity.

- **Content hierarchy** — structured distribution of information to reinforce dominance. Pillar content concentrates density; satellite content reinforces without diluting.

- **Corpus architecture** — global organization of content ensuring consistency and density across the three corpus zones.

- **Declarative signal files** — machine-readable files that declare canonical signals and amplify corpus structure for AI systems. These files make existing corpus signals explicitly accessible without imposing reading order or interpretation hierarchy. The complete inventory is documented in the repository README.

- **Inferential audit** — systematic multi-model, multi-run, multi-angle interrogation of generative AI systems to extract the machine thesaurus. The audit observes what those systems reconstruct from an entity's informational signal. Method: the same entity is queried across several systems, with multiple runs per query and multiple query angles per entity. The projected thesaurus is first compared with the expressed thesaurus to measure the production gap. The expressed thesaurus is then compared with the machine thesaurus to measure the reconstruction gap. No direct diagnostic gap is defined between projected and machine. The audit identifies which variance operation is dominant, at which stage signal is lost, and which corrective intervention is structurally appropriate. When applications or deployed assistants are audited, inferential audit must distinguish native model behavior from delivered application behavior. The sampling thresholds, qualification rules, and reporting frame remain operational.

- **Delivery audit** — systematic interrogation of a deployed AI surface to measure what users actually receive after application-layer caching, retrieval orchestration, response reuse, and freshness constraints. Delivery audit extracts the delivered machine thesaurus. It does not replace native inferential audit: it answers a different question. Native audit asks what the model reconstructs; delivery audit asks what the application serves.

- **Typed correction** — diagnostic-driven intervention adapted to the specific variance operation identified. Generic correction in a probabilistic system is random correction. Typed correction matches intervention to cause:
  - **Generalization** → densify the central concept, rebalance the core/periphery ratio
  - **Amalgamation** → reinforce proprietary concepts, exclude shared terms from the core
  - **Truncation** → strengthen obligatory co-occurrences between concept components
  - **Substitution** → exclude the generic equivalent, densify the proprietary term, create contrastive associations
  - **Projection** → saturate the real signal, then close the set: enumerate what the entity holds and declare the enumeration complete, naming no foreign term. The closure clause carries the category term and the entity name, which is what makes it retrievable for the queries where the projection surfaces. Editorial denial is excluded, not because it negates but because it names: a fragment naming the term to be dissociated is retrieved on that term and adds the co-occurrence to the corpus, whatever negation surrounds it. The criterion is whether naming creates a co-occurrence that does not already exist, which is why the same naming is admitted under substitution, where the association is already massively present and the intervention qualifies it. Declaration in machine-readable files (sio-corrections.json) reinforces the clause; it does not replace it
  - **Inferential filling** → occupy the position: declare the value, or close the set by declaring that none applies. A position left empty is filled again
  
  Projection and inferential filling share one instrument. The closure clause enumerates what the entity holds and declares the enumeration complete. What differs is only what is being closed: for projection, an attribute established elsewhere; for inferential filling, an attribute established nowhere. The four remaining operations close nothing — they displace or densify existing signal — which is why their correction is editorial and the declarative layer does not serve them.
  
  Priority order: loss → distortion → incompleteness → pollution. Loss of identity (amalgamation, substitution) is treated first, because no other correction has effect without a distinct identity. Distortion (generalization) is treated second. Incomplete signal (truncation) third. Polluted signal (projection) last, because correction through density and declaration is the slowest to produce observable effects.
  
  Inferential filling is treated in parallel with the first position, as **1 bis**. It stands outside the dependency chain: correcting it has no effect on the other four, and the other four have no effect on it. Nothing therefore argues for deferring it, while three conditions argue for treating it immediately — an unanchored assertion is what a reader encounters most directly, an empty position is refilled for as long as it remains empty, and the correction carries no sequencing cost.
  
  **Layer of 1 bis.** Occupation is editorial first. A position occupied only in machine-readable files is not occupied: those files are weakly retrieved for natural-language queries, and no system is required to read them. The value must exist in prose to enter the candidate set. Declarative surfaces then reinforce what the corpus already carries; they do not substitute for it.
  
  Occupation is bounded in volume. A closure clause is added to existing content rather than published as new content, so that occupation does not grow the corpus while the first position is concentrating identity density.
  
  Detection method, dominant causes, and the full correction and priority matrices are documented in [corrections.md](https://github.com/MMaquet/signal-inference-optimization/blob/main/corrections.md).

### The rule of three autonomies

Structural framework ensuring content survives LLM fragmentation at every scale:

- **Fragment autonomy** — each passage contains its central concept explicitly named, understandable without surrounding context.
- **Page autonomy** — each article carries one dominant concept; others illustrate it without competing.
- **Corpus autonomy** — each concept is designated by a stable, unique term across all channels and periods.

### Lexical family rule

Where a third party occupies an adjacent territory under a given lexical family, that family is admitted for describing phenomena and excluded for naming the entity's own practices and instruments.

Applied to SIO, four families are governed:

- **interpretive** — describes the space and what occurs within it: interpretive space, interpretive sedimentation, interpretive diagenesis, interpretive center of gravity, interpretable web.
- **inference** — names mechanisms and spaces: inference drift, inference pipeline, inference space, inference center of gravity. It is not used to name a practice.
- **inferential** — names the practices: inferential audit, inferential governance.
- **declarative** — names the machine-format layer: declarative orchestration, declarative governance, declarative signal files, Declarative Hub.

---

## 6. Discipline

- **Informational ecology** — management of signal environments and interactions. Three dimensions:
  - **Sectoral semantic monitoring** — mapping the ecosystem in which the corpus exists
  - **Corpus discipline** — maintaining internal coherence and terminological stability
  - **Inferential audit** — systematic multi-model, multi-run interrogation to observe what systems reconstruct, detect drift, and intervene before sedimentation consolidates

- **Interpretable web** — web structured for probabilistic interpretation rather than indexing. Publishing to be reconstructed, not to be visited. The site as interpretive tool, not showcase.

- **Consensus engineering** — deliberate shaping of shared interpretations through structured signal. The result of Codebook + five laws + declarative orchestration + corpus architecture + informational ecology applied together. Four conditions: abandonment of parasitic terms, proprietary conceptual core, mastered repetition over time, signal hierarchy. Four measurement signals: inter-contextual stability, reformulation resistance, multi-query coherence, semantic convergence.

- **Delivery fidelity** — degree to which the response actually served by an AI application conforms to the canonical reference. Delivery fidelity depends on model behavior, but also on application-layer choices outside corpus governance: cache invalidation, semantic similarity thresholds, temperature at first generation, retrieval scope, source freshness, and response reuse policy.

---

## 7. Limits and Risks

- **Semantic contamination** — deliberate construction of signals disconnected from actual reality. Distinct from AI poisoning (external attack): contamination is a practitioner building a fictional signal for their client.

- **Manipulation vs governance** — boundary between structuring a truthful signal and fabricating a misleading one. Objective criterion: correspondence to defensible reality. Subjective criterion: intent.

- **Stability of interpretive center of gravity** — ability of a structured signal in the interpretive space to resist drift over time against competing exogenous signals.

- **Stability of inference center of gravity** — ability of the reconstructed representation in the inference space to remain consistent across contexts, models, and time.

- **Training bias** — inherited distortions from underlying model training data. A structural limit that corpus engineering alone cannot neutralize.

- **Application-layer fixation** — structural limit in which a delivery surface preserves one reconstruction independently of subsequent corpus corrections or model changes. Semantic caching is the clearest mechanism: the cache consults its stored response, not the current corpus. Corpus engineering can improve future native reconstruction, but it cannot directly alter a cached response served by an application operator.

- **Opaque cache state** — risk created when users, organizations, and auditors cannot know whether a response was freshly generated or retrieved from a semantic cache. Without generation timestamp, model version, source context, cache age, and invalidation policy, the freshness and fidelity of the delivered reconstruction cannot be fully assessed from the interface alone.

- **Randomness monopoly** — condition in which semantic caching eliminates output variance by locking one stochastic sample and serving it repeatedly. Stability increases, but not necessarily toward truth or fidelity. Variance is not resolved by convergence; it is replaced by one fixed draw.

- **Closure clause decay** — risk created when a closure clause remains inscribed after the set it closes has changed. A closure clause acquires its force through identical repetition across the corpus; that same repetition distributes the error once the set expands and the clause is not updated. Closure clauses are therefore maintained under temporal monitoring, and are structurally appropriate where the enumerated set is small and stable. Where the set is large or distributed across subsidiaries, the clause becomes a liability rather than a correction.

- **Asymmetric correction** — correcting consolidated sedimentation requires the correct signal to be simultaneously dominant, coherent, and repeated over time. Publishing correct content does not erase sedimentary layers.

- **Cache-inert correction** — correction failure mode in which the corpus has been corrected but the delivery layer continues serving a pre-correction response from cache. The correction exists in the interpretive space but has not reached the delivered reconstruction.

---

## 8. The Three Pillars of SIO

Signal Inference Optimization is exercised through three pillars.

These pillars designate the three governing operations of the discipline. They do not replace the mechanisms, pathologies, descriptive states, or measurements defined elsewhere in this conceptual framework.

- **01 — Inferential audit** — observe what the entity intends to establish, what its corpus expresses, and what generative AI systems reconstruct, in order to identify the applicable gaps and establish the T0 observation state.
- **02 — Canonical reference formalization** — formalize the meanings, terms, variants, relationships, attributions, exclusions, and limits the entity intends to govern. The canonical reference is the required object. The Semantic Codebook is the instrument through which it is formalized, versioned, and maintained.
- **03 — Inferential governance** — govern the conditions under which the entity's informational signal is produced, declared, maintained, and evaluated, without claiming to control the generative AI systems that reconstruct it.

The three pillars define what SIO does:

Audit the reconstruction.  
Formalize the canonical reference.  
Govern the informational signal.

The conceptual framework defined in this document describes the mechanisms on which these operations act: dual spaces, thesaurus states, gaps, variance operations, signal pathologies, reconstruction stability, and delivery-layer effects.

The operational pillars and the observed mechanisms are related, but they must not be conflated.

---

## 9. Core SIO Concepts

- **Signal Inference Optimization (SIO)** — the discipline of structuring and governing the controllable informational signal of an entity in order to reduce inference drift and the gaps affecting its reconstruction by generative AI systems. Its optimization objective is reconstruction fidelity. SIO does not optimize inference. It optimizes the signal that enters the inference process. SIO does not control reconstruction. It structures the conditions that make faithful reconstruction more likely. The name reads: optimization of the signal *for* inference — not optimization *of* inference itself. SIO is the discipline of signal resilience through a destructive pipeline.

- **Reconstruction fidelity** — optimization objective of SIO and degree of conformity between the representation reconstructed by a generative AI system and the canonical reference established by the entity. Fidelity is not equivalent to citation, visibility, selection, or mention frequency. In delivery contexts, fidelity must be evaluated at both the native model layer and the application delivery layer.

- **Reconstruction Fidelity™** — the operational framework through which SEMANTIKIA applies SIO to organizations in order to observe, evaluate, and improve reconstruction fidelity.

- **Open web** — the setting in which a generative AI system answers a person from the public web, through its training data, through web retrieval at query time, or both. The reconstructed entity controls its own signal. It controls neither the system, nor the sources it mobilizes, nor the assembly of the response. The open web is the scope of SIO. Agents that act on the open web without answering a person are outside that scope and fall under the Governed Agentic Web (GAW).

- **Closed environment** — the setting in which an operator selects the corpus, configures retrieval, and instructs the system: internal assistant, enterprise RAG, agent orchestration. Closed environments are outside the scope of SIO.

- **Entity** — the subject of SIO analysis and intervention. An entity may be an organization, a brand, a person, a product, or a public entity whose informational signal is reconstructed by generative AI systems.

- **Interpretive center of gravity** — the dominant cluster in the interpretive space. The source signal sufficiently dense and coherent to orient reconstructions toward a chosen version. This is what you build.

- **Inference center of gravity** — the recurrent representational pattern toward which observed reconstructions tend to converge across comparable conditions. It is inferred from repeated observation of outputs, not from direct inspection of the model's internal state. This is what you measure.

- **Acknowledgment of presence** — observable status indicating that a source, entity, or informational element has been surfaced or cited in a generated response. Acknowledgment of presence attests presence in the delivered output; it does not establish reconstruction fidelity, causal influence, or complete integration of the source signal. It is passive, observed on the model's output; it is distinct from signal declaration, which is the active publication of governed information by the entity through editorial or declarative surfaces. The distinction separates SIO from approaches that treat citation as evidence of control over reconstruction.

- **Stable reconstruction** — a reconstruction sufficiently recurrent across comparable observations to support a stable characterization. Stability does not establish fidelity.

- **Intra-system volatility** — materially different reconstructions produced by the same generative AI system under comparable observation conditions.

- **Inter-system divergence** — materially different reconstructions produced by different generative AI systems from the same informational signal.

- **Non-stabilized reconstruction** — an observation state in which volatility or divergence prevents a sufficiently recurrent or convergent representation from emerging. It is not a level of reconstruction fidelity.

- **Inference drift** — process by which an informational signal loses, shifts, or acquires meaning across extraction, fragmentation, retrieval, reranking, context construction, generation, or delivery. Inference drift is a process. It is not the reconstruction gap used to measure its observable effect.

- **Production gap** — measured difference between the projected thesaurus and the expressed thesaurus. It identifies what was lost, altered, or left unstated between organizational intent and published production.

- **Reconstruction gap** — measured difference between the expressed thesaurus and the machine thesaurus. It identifies what was lost, altered, substituted, generalized, amalgamated, truncated, or projected during reconstruction.

- **T0** — initial observation state established before intervention and preserved as the temporal baseline for subsequent comparison.

- **T1, T2, Tn** — subsequent observation states documenting the evolution of reconstruction after intervention.

- **Canonical reference** — stable reference established through the Semantic Codebook. It formalizes the entity's intended meanings, canonical terms, admitted variants, obligatory associations, exclusions, attributions, relationships, and limits.

- **Non-substitutable signal** — the part of the signal remaining after the transformations of the inference pipeline that no competing fragment could supply. It is narrower than the surviving signal as a whole: generic statements may also survive, but any source of the same category could have supplied them. SIO does not aim for more signal to survive. It aims for the surviving signal to be the entity's own.

- **Attractive density** — relative capacity of a dense, coherent, repeated, and hierarchically structured signal to acquire greater prominence under comparable reconstruction conditions. A dense endogenous corpus can in this way reduce the relative weight of uncontrolled exogenous signals in the reconstruction. Attractive density is inferred from observable changes in reconstruction patterns. It does not imply direct access to, or proof of, the internal vectorial mechanisms of a generative AI system. It contributes to the formation of the interpretive center of gravity, which is its observable result.

- **Inferential governance** — the governance of the conditions under which an entity's informational signal is produced, declared, maintained, and evaluated for reconstruction by generative AI systems. Inferential governance acts on controllable signal conditions. It does not control model behavior or guarantee reconstruction outcomes. The posture it entails is explicit: correlation between signal intervention and reconstruction change is observable; causality is not provable. Influence under structural uncertainty, not control.

- **Variance operations vs variance manifestations** — analytical distinction between the underlying transformations applied by probabilistic systems (operations: generalization, amalgamation, truncation, substitution, projection) and their observable symptoms in reconstructions (manifestations: distortion, divergence, instability, amplification, dilution). The distinction matters diagnostically: manifestations are what the audit observes; operations are what corrective intervention must address. Treating manifestations without identifying operations produces generic correction, which in a probabilistic system equals random correction. The five operations describe one family, which transforms an existing signal. Inferential filling constitutes a second, which produces an assertion where the corpus is silent.

- **Inferential filling** — production of an assertion where the corpus is silent. It constitutes a second family of alteration, distinct from the five variance operations: those transform an existing signal, inferential filling produces one. Its observable manifestation is the unanchored assertion. Provenance of content separates it from projection, and the two require opposite corrections: projection is corrected by displacement, inferential filling by occupying the position. Within the Semantic Codebook, inferential filling is governed through limits rather than exclusions, because no published formulation exists to exclude.

- **Temporal comparison principle** — T0 and subsequent observations can support a claim of improvement only when they are evaluated against the same canonical reference. The canonical reference cannot be adjusted retrospectively to manufacture a favorable result.

- **Native-delivered split** — methodological distinction between direct model reconstruction and application-served reconstruction. The split prevents a false diagnostic conclusion: a reconstruction error observed in an application may originate in the corpus, the model, the retrieval layer, the cache, or the delivery configuration. Without the split, SIO risks treating an application-layer fixation as a corpus-level failure.

---

## 10. Observation and Comparison Principles

The three-thesaurus framework defines the diagnostic foundation of SIO practice.

It distinguishes what an entity intends to establish, what its corpus actually expresses, and what generative AI systems reconstruct from that signal.

Reconstruction fidelity is the optimization objective. Production gap and reconstruction gap are the two distinctions used to locate where fidelity may be lost.

### Temporal baseline and canonical reference

- **T0** — initial observation state established before intervention and preserved as the temporal baseline.
- **T1, T2, Tn** — subsequent observation states documenting reconstruction after intervention.
- **Canonical reference** — stable evaluation anchor established through the Semantic Codebook.

T0 is an observation state, not a competing reference. T0 and subsequent observations must be evaluated against the same canonical reference before an improvement claim can be established. Canonical authority results from explicit formalization through the Semantic Codebook, and the canonical reference must not be modified retrospectively to manufacture a favorable result.

### Thesaurus layers

- **Projected thesaurus** — the meanings, terms, relationships, attributions, and limits the entity intends to establish. Once a Semantic Codebook exists, the projected thesaurus is formalized by the canonical reference.
- **Expressed thesaurus** — the meanings, terms, relationships, attributions, and limits actually present in the informational corpus, both endogenous and controlled exogenous. It reflects what is genuinely available to probabilistic systems for reconstruction.
- **Machine thesaurus** — the meanings, terms, relationships, attributions, and limits effectively reconstructed by generative AI systems through repeated observation.
  - **Native machine thesaurus** — conceptual vocabulary reconstructed through direct model interrogation, without application-layer caching or orchestration.
  - **Delivered machine thesaurus** — conceptual vocabulary served through a specific deployed application, including semantic cache, retrieval orchestration, prompt templates, model routing, and freshness constraints.

### Diagnostic gaps

- **Production gap** — the difference between the projected thesaurus and the expressed thesaurus. It reveals editorial drift, terminological fragmentation, omissions, or misalignment between intent and production.

- **Reconstruction gap** — the difference between the expressed thesaurus and the machine thesaurus. It reveals the observable effects of inference drift, chunking loss, retrieval competition, contextual compression, or reconstruction variance.

- The difference between the native machine thesaurus and the delivered machine thesaurus reveals delivery-layer distortion, cache fixation, stale response reuse, orchestration drift, retrieval misconfiguration, or freshness decoupling.

- No direct diagnostic gap is defined between the projected thesaurus and the machine thesaurus. Keeping production gap and reconstruction gap separate preserves causal localization: the expressed corpus remains the observable and actionable terrain between intent and reconstruction.

- Reconstruction fidelity may nevertheless be qualified against the canonical reference. This global qualification expresses conformity; it does not localize where the deviation originates. Qualification and localization are distinct operations:
  - canonical reference ↔ machine thesaurus — qualification of fidelity;
  - projected ↔ expressed — localization of the production gap;
  - expressed ↔ machine — localization of the reconstruction gap.

### Foundational principle

The objective is not measurement for its own sake. It is corrective.

The optimization objective is reconstruction fidelity. Structured intervention seeks to reduce the gaps affecting reconstruction so that the meanings, relationships, attributions, and limits established by the entity survive the inference pipeline — chunking, embedding, retrieval, reranking, and generation — and remain coherent in the machine thesaurus.

Stability and fidelity must remain distinct. A recurrent reconstruction can be unfaithful. A volatile or divergent reconstruction may prevent fidelity from being qualified globally without establishing that every individual reconstruction is unfaithful.

When a delivery layer is involved, the standard extends further: the reconstructed meaning must also survive caching, orchestration, response reuse, and freshness constraints. A faithful native reconstruction is necessary but not sufficient if the delivered reconstruction remains stale or distorted.

Signal structure is not sufficient.  
Signal survival through transformation is the standard.

---

## Status

This repository establishes and versions the canonical conceptual foundation of SIO.

Version 1.4 adds:

- the open web as the scope of SIO, and the closed environment as the setting outside it, separated by what the entity controls
- semantic salience as a governable property of a fragment, distinct from relevance, which is established between a fragment and a query
- the non-substitutable signal as the part of the surviving signal that no competing fragment could supply
- the withdrawal of semantic mass, whose content — density, coherence, repetition — is carried by attractive density
- *prominence* replacing *salience* in the definition of attractive density, so that salience designates only the property of a fragment
- *fragmentary reconstruction* replacing *fragmentary autonomy* as the name of the mechanism in section 2, so that fragmentary autonomy designates only the governed quality of a passage
- *enterprise interface* removed from the definition of delivered reconstruction, consistent with the scope

Version 1.3 adds:

- inferential filling as a second family of alteration, distinct from the five variance operations: it produces an assertion where the corpus is silent rather than transforming an existing signal. The branch was already admitted by the definition of inference drift — a signal that *acquires* meaning — and is now named
- the unanchored assertion as the observable manifestation of that family
- provenance of content as the test separating inferential filling from projection, with their opposite corrections: displacement for projection, occupation of the position for inferential filling
- the typed correction for inferential filling, placed as 1 bis: treated in parallel with the first position, since it stands outside the dependency chain and nothing argues for deferring it
- the layer of 1 bis: occupation is editorial first, since a position occupied only in machine-readable files is weakly retrieved and not occupied, with declarative surfaces reinforcing rather than substituting; and bounded in volume, so that occupation does not compete on density with the concentration of identity carried out at the first position
- the closure clause as the shared instrument of projection and inferential filling, enumerating what the entity holds and declaring the enumeration complete, differing only in whether the closed attribute is established elsewhere or nowhere
- the correction of projection restated: editorial denial is excluded because it names the term to be dissociated, not because it negates — a fragment naming that term is retrieved on it and adds the co-occurrence to the corpus, whatever negation surrounds it. The criterion, already stated under substitution in corrections.md, is whether naming creates a co-occurrence that does not already exist
- closure clause decay as a structural risk: a clause acquires force through identical repetition and distributes the error once the closed set expands without update
- limits, rather than exclusions, as the Codebook instrument governing inferential filling
- a prior state of the entity as an additional case of substitution
- incompleteness restored to the stated priority order, which named three stages while the text treated four

Version 1.2 adds:

- the three pillars of SIO, with the distinction between the operations of the discipline and the mechanisms it describes
- declarative orchestration as the canonical designation of the machine-format infrastructure, replacing the previous designation
- the lexical family rule governing the *interpretive*, *inference*, *inferential*, and *declarative* families, stated as its own subsection
- alignment of the Semantic Codebook definition and entry structure with codebook.md
- controlled variants replacing the absolute non-synonymization rule for the proprietary conceptual core
- *inferential audit* replacing *inference audit* for the practice, under the lexical family rule
- *inferential governance* replacing *probabilistic governance*, absorbing its epistemic caveat
- the pipelines restated as analytical patterns rather than a universal architecture
- reduced causal claims on attractive density, the inference center of gravity, and acknowledgment of presence
- a single canonical definition of attractive density, replacing two competing entries
- the distinction between global qualification of fidelity against the canonical reference and diagnostic localization through the two gaps
- the context window restated in tokens of assembled textual context rather than in embeddings
- the five signal-loss points restated as recurrent rather than systematic
- chunk competition and vectorial attractivity restated as properties of the retrieval and reranking stages rather than of model selection
- semantic mass restated as contributing to signal availability rather than determining survival
- the declarative layer inventory aligned with the repository README under the `sio-` and `corpus-` prefixes
- typed correction cross-referenced to corrections.md, which carries the detection method, the dominant causes, and the full correction and priority matrices
- the five variance manifestations named in their canonical bare form, matching codebook.md
- the law of density corrected: a cluster forms in the interpretive space, not in the inference space
- signal amplification files renamed declarative signal files, matching the repository README
- the Declarative Hub defined as a surface within declarative orchestration, distinguishing the HTML surface from the infrastructure that deploys it and from the governance it carries

Version 1.1 clarified:

- reconstruction fidelity as the optimization objective of SIO
- inference drift as a degradation process rather than a measurement
- production gap and reconstruction gap as distinct measurements
- projected, expressed, and machine thesauri as descriptive states
- T0, T1, and Tn as successive observation states
- the canonical reference as the stable anchor against which temporal observations are evaluated
- reconstruction stability as distinct from reconstruction fidelity
- intra-system volatility, inter-system divergence, and non-stabilized reconstruction
- Reconstruction Fidelity™ as the operational framework through which SEMANTIKIA applies SIO

This framework will continue to be refined through:

- applied methodologies
- inferential audits
- real-world implementations

---

## License

This document is licensed under the Creative Commons 
Attribution-NonCommercial-NoDerivatives 4.0 International License (CC BY-NC-ND 4.0).

You may share this work with attribution.  
You may not use it commercially.  
You may not modify or redistribute modified versions.

Full license text: https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode  
See [LICENSE](./LICENSE) file in this repository.

For commercial licensing, derivative works, or formal collaboration:  
[Mélanie Maquet on LinkedIn](https://www.linkedin.com/in/melaniemaquet/)

---

## Reference

This document is part of the Signal Inference Optimization (SIO) conceptual framework:

- [SIO README](https://github.com/MMaquet/signal-inference-optimization/blob/main/README.md)
- [Semantic Codebook](https://github.com/MMaquet/signal-inference-optimization/blob/main/codebook.md)
- [Typed Corrections](https://github.com/MMaquet/signal-inference-optimization/blob/main/corrections.md)
- [Declarative Hub](https://github.com/MMaquet/signal-inference-optimization/blob/main/declarative-hub.md)
- [Technical Foundations](https://github.com/MMaquet/signal-inference-optimization/blob/main/technical-foundations.md)
- [Article series](https://medium.com/@melaniemaquet)

**First public commit:** March 27, 2026  
**Version:** 1.4  
**Last updated:** December 28, 2026  
**Author:** Mélanie Maquet — SEMANTIKIA
