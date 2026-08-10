# BrahmiOS
# Volume II — Knowledge Retrieval & Memory Fabric
## Specification Version 1.0

**Document Status:** Architecture Baseline / Engineering Specification  
**Platform:** BrahmiOS — Local-First Multimodal AI Project Operating System  
**Depends On:** Volume I — Universal Semantic Document Model (USDM) Specification v1.0  
**Primary Implementation Language:** Rust  
**Specification Version:** 1.0  
**Date:** 2026-08-10

---

## Abstract

The BrahmiOS Knowledge Retrieval & Memory Fabric defines how authorized project knowledge is located, ranked, validated, assembled into evidence, remembered, promoted, invalidated, and exposed to agents and model runtimes.

The subsystem is intentionally broader than conventional Retrieval-Augmented Generation (RAG).

Its governing principle is:

> **Retrieval must return the best available evidence, not merely the nearest vectors; memory must retain useful context without becoming an uncontrolled source of truth.**

The Knowledge Retrieval Fabric combines:

- hard metadata filtering;
- keyword/BM25 retrieval;
- dense vector retrieval;
- sparse vector retrieval;
- multimodal/visual retrieval;
- structured/table retrieval;
- Entity lookup;
- Knowledge Object lookup;
- graph traversal;
- Event retrieval;
- Lineage retrieval;
- temporal reasoning;
- candidate fusion;
- reranking;
- semantic deduplication;
- evidence grouping;
- answerability assessment.

The Memory Fabric separately manages:

- Session Memory;
- Agent Working Memory;
- Semantic / Middle-Term Memory;
- Durable / Long-Term Memory;
- references to Event History.

The design deliberately prevents conversational memory, agent inference, or semantic embeddings from silently becoming canonical project truth. Memory can influence reasoning, but all persistent memory records retain scope, source, provenance, confidence, and lifecycle.

This specification defines the contracts between Volume I USDM and the Context Assembly & Budget Manager described in Volume III.

---

## Normative Language

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** are normative.

---

# Part I — Foundations

# 1. Purpose

The purpose of the Knowledge Retrieval & Memory Fabric is to convert an authorized multimodal user or agent query into a compact, evidence-backed set of relevant project knowledge while preserving enough memory to support coherent work over time.

The subsystem must support both trivial and highly investigative use cases.

Examples:

```text
"What is the drone top speed?"
```

```text
"Show me the last frozen proposal submitted to DOT."
```

```text
"Compare all production DOT and university proposals, identify conflicting
technical claims, validate them against current specifications, and show which
artifacts are stale."
```

These requests require fundamentally different retrieval strategies.

A vector-only design cannot reliably distinguish:

- latest from submitted;
- approved from draft;
- canonical technical values from historical claims;
- direct source evidence from AI summary;
- exact table values from semantically similar prose;
- source lineage from textual similarity.

The Knowledge Retrieval Fabric therefore operates as a **retrieval planner and evidence engine** over USDM rather than as a single embedding lookup.

---

# 2. Architectural Position

```text
                            QUERY
                              │
                              ▼
                     ACCESS / SCOPE CHECK
                              │
                              ▼
                    QUERY UNDERSTANDING
                              │
                              ▼
                       SEARCH PLANNER
                              │
      ┌───────────────────────┼────────────────────────┐
      ▼                       ▼                        ▼
  Metadata/SQL           Semantic Search          Graph/Event
      │                       │                        │
      │              Dense / Sparse / Visual           │
      │                       │                        │
      └───────────────────────┼────────────────────────┘
                              ▼
                       CANDIDATE FUSION
                              │
                              ▼
                           RERANK
                              │
                              ▼
                       DEDUP / GROUP
                              │
                              ▼
                         EVIDENCE SET
                              │
                              ▼
                       ANSWERABILITY
                              │
              ┌───────────────┴───────────────┐
              ▼                               ▼
          SUFFICIENT                     INSUFFICIENT
              │                               │
              ▼                               ▼
       Context Assembly                Agent Escalation
```

Memory integrates into this pipeline but remains semantically distinct:

```text
Query
  ├── Knowledge Retrieval
  └── Memory Retrieval
            │
            ▼
      Context Assembly
```

---

# 3. Design Principles

## 3.1 Evidence Before Generation

The retrieval system exists to produce evidence, not final prose.

## 3.2 Authorization Before Similarity

The system MUST reduce the searchable universe to authorized scope before semantic ranking.

## 3.3 Hybrid Retrieval by Default

No single retrieval modality is sufficient for all queries.

## 3.4 SearchDocuments Are Derived

The Knowledge Fabric searches derived SearchDocuments from USDM.

## 3.5 Canonical Knowledge and Historical Evidence Coexist

The system should not erase historical contradictions merely because a newer fact exists.

## 3.6 Memory Is Not Canonical Truth

Memory can represent assumptions, decisions, preferences, and useful context, but it must preserve origin and confidence.

## 3.7 Compact High-Density Knowledge Is Preferred

A canonical Knowledge Object may be more useful than repeating 20 semantically redundant chunks.

## 3.8 Unused Token Budget Is Acceptable

The system MUST NOT admit low-relevance context solely to fill capacity.

## 3.9 Escalation Is Explicit

Low answerability or conflicting evidence can trigger deeper agentic investigation.

## 3.10 Retrieval Is Observable

The platform should know:

```text
what was searched
what was filtered
what ranked
what was dropped
what was deduplicated
what was ultimately used
```

---

# 4. Scope

This volume defines:

- KnowledgeQuery;
- QueryIntent;
- QueryScope;
- SearchPlan;
- SearchOperation;
- metadata pre-filtering;
- lexical retrieval;
- dense/sparse retrieval;
- visual retrieval;
- structured retrieval;
- Entity and Knowledge Object retrieval;
- graph/event/lineage retrieval;
- temporal ranking;
- candidate fusion;
- reranking;
- semantic deduplication;
- evidence grouping;
- answerability;
- retrieval conflicts;
- memory hierarchy;
- memory promotion;
- memory invalidation;
- memory retrieval;
- memory provenance;
- persistence strategy;
- PostgreSQL/Qdrant responsibilities;
- Rust contracts;
- JSON examples;
- metrics and tuning.

This volume does not define:

- token heap assembly in detail;
- agent swarm decomposition;
- MCP transport details;
- model serving internals;
- artifact generation rendering.

Those are handled by later volumes.

---

# Part II — Query and Retrieval Model

# 5. KnowledgeQuery

Every retrieval operation begins from a normalized KnowledgeQuery.

```rust
pub struct KnowledgeQuery {
    pub access: AccessContext,

    pub input: QueryInput,

    pub scope: QueryScope,

    pub intent: QueryIntent,

    pub constraints: QueryConstraints,

    pub token_budget: Option<u32>,

    pub retrieval_preferences: RetrievalPreferences,
}
```

## 5.1 QueryInput

```rust
pub enum QueryInput {
    Text(String),
    Voice(AudioReference),
    Image(AssetReference),
    Multimodal(Vec<QueryPart>),
}
```

## 5.2 QueryScope

```rust
pub struct QueryScope {
    pub project_ids: Vec<ProjectId>,
    pub object_uris: Vec<UsdmUri>,
    pub entity_uris: Vec<UsdmUri>,
    pub lifecycle_states: Vec<ArtifactLifecycle>,
    pub frozen_only: Option<bool>,
}
```

## 5.3 QueryIntent

```rust
pub enum QueryIntent {
    FactualLookup,
    FindArtifact,
    FindSubmission,
    Compare,
    Summarize,
    Validate,
    Explain,
    TraceLineage,
    ImpactAnalysis,
    HistoricalLookup,
    LatestCurrent,
    StructuredLookup,
    VisualAnalysis,
    OpenEndedResearch,
    Unknown,
}
```

## 5.4 QueryConstraints

```rust
pub struct QueryConstraints {
    pub object_types: Vec<ObjectType>,
    pub semantic_tags: Vec<SemanticTagQuery>,
    pub entity_filters: Vec<UsdmUri>,
    pub event_types: Vec<EventType>,
    pub time_range: Option<TimeRange>,
    pub minimum_relevance: Option<f32>,
}
```

---

# 6. Query Understanding

Query Understanding converts raw natural language or multimodal input into structured retrieval requirements.

Example:

```text
"Show me the latest frozen DOT proposal we submitted."
```

normalized:

```json
{
  "intent": "FindSubmission",
  "entities": ["GDOT"],
  "event_types": ["Submitted"],
  "lifecycle_states": ["Approved", "Production"],
  "frozen_only": true,
  "temporal_preference": "Latest"
}
```

Example:

```text
"Which current production artifacts depend on the old 45-minute endurance claim?"
```

normalized:

```json
{
  "intent": "ImpactAnalysis",
  "concepts": ["drone endurance", "45 minutes"],
  "lifecycle_states": ["Production"],
  "operations": [
    "KnowledgeObject",
    "Lineage",
    "Relationship"
  ]
}
```

## 6.1 Requirements

**KRM-QRY-001:** Query Understanding MUST preserve explicit user constraints.

**KRM-QRY-002:** Authorization scope MUST NOT be inferred from natural language; it comes from AccessContext.

**KRM-QRY-003:** Temporal language such as "latest", "submitted in March", or "current production" SHOULD produce explicit temporal/lifecycle constraints.

---

# 7. Search Planner

The Search Planner decides which retrieval mechanisms to invoke.

```rust
pub struct SearchPlan {
    pub operations: Vec<SearchOperation>,
    pub fusion_policy: FusionPolicy,
    pub rerank_policy: RerankPolicy,
    pub answerability_policy: AnswerabilityPolicy,
}
```

```rust
pub enum SearchOperation {
    Metadata,
    Keyword,
    DenseVector,
    SparseVector,
    Visual,
    Structured,
    Entity,
    KnowledgeObject,
    Relationship,
    Graph,
    Lineage,
    Event,
    Temporal,
}
```

A simple factual lookup may use:

```text
KnowledgeObject
+ Keyword
+ Dense
```

A submission lookup may use:

```text
Entity
+ Event
+ Metadata
```

An impact query may use:

```text
KnowledgeObject
+ Lineage
+ Graph
```

A visual question may use:

```text
Visual
+ OCR
+ DetectedObject attributes
+ VLM evidence
```

---

# 8. Authorization and Metadata Pre-Filtering

Authorization must occur before retrieval.

```text
User
  ↓
Organization
  ↓
Authorized Project IDs
  ↓
Hard database/vector filters
  ↓
Retrieval
```

A Qdrant/SQL query should filter first on fields such as:

```text
organization_id
project_id
object_type
lifecycle
frozen
event type
entity
publication/submission date
semantic tags
```

## 8.1 Why Pre-Filtering Matters

It improves:

- security;
- retrieval precision;
- latency;
- vector compute efficiency;
- ranking quality.

## 8.2 Requirements

**KRM-AUTH-001:** Unauthorized data MUST NOT participate in candidate ranking.

**KRM-AUTH-002:** SearchDocument payloads MUST retain organization/project identifiers.

**KRM-AUTH-003:** Graph traversal MUST apply authorization at every returned node/edge boundary.

---

# 9. Metadata Retrieval

Metadata retrieval is deterministic and should be preferred when the query can be answered structurally.

Examples:

```text
Find PDFs created after June.
Show frozen production artifacts.
Find all PPTX objects tagged domain:transportation.
```

PostgreSQL is the preferred canonical metadata store.

Metadata results may then constrain semantic search.

---

# 10. Keyword and Lexical Retrieval

Keyword/BM25 retrieval is essential for:

- acronyms;
- model numbers;
- policy IDs;
- section numbers;
- numeric values;
- exact names;
- phrases.

Example:

```text
"Section 90210"
```

should not rely solely on semantic vectors.

Lexical retrieval MAY use PostgreSQL full-text search initially or a dedicated engine later.

The `KeywordRetriever` should remain abstract.

```rust
#[async_trait]
pub trait KeywordRetriever: Send + Sync {
    async fn search(
        &self,
        request: KeywordSearchRequest,
    ) -> Result<Vec<RetrievalCandidate>, RetrievalError>;
}
```

---

# 11. Dense Vector Retrieval

Dense vectors capture semantic similarity.

They are useful for queries such as:

```text
"How do we position autonomous response?"
```

where source wording may vary.

Dense embeddings SHOULD be model-versioned.

A change of embedding model requires reindexing SearchDocuments, not rewriting USDM.

---

# 12. Sparse Vector Retrieval

Sparse semantic/lexical vectors provide a useful bridge between exact terms and semantic meaning.

Hybrid dense+sparse retrieval is especially useful for:

- specialized product terminology;
- abbreviations;
- regulatory language;
- model names;
- domain-specific vocabulary.

---

# 13. Visual and Multimodal Retrieval

Visual retrieval searches:

- image embeddings;
- diagram embeddings;
- keyframe embeddings;
- detected region embeddings;
- multimodal descriptions.

Example:

```text
"Find the slide showing the drone, dock, and Cradlepoint architecture."
```

Potential retrieval:

```text
visual vector
+ OCR
+ diagram description
+ semantic tags
```

Visual retrieval MUST preserve source localization.

---

# 14. Structured Retrieval

Structured retrieval targets:

```text
tables
spreadsheets
forms
key/value pairs
numeric values
```

For:

```text
"What is the unit count for Atlanta?"
```

a structured table lookup is preferable to vector retrieval.

Structured retrieval SHOULD preserve typed values where possible.

---

# 15. Entity Retrieval

Entity lookup normalizes aliases.

```text
GDOT
Georgia DOT
Georgia Department of Transportation
```

becomes one canonical Entity.

Entity retrieval is especially useful for:

- organization-specific search;
- target customer history;
- all collateral related to one product;
- Event targeting.

---

# 16. Knowledge Object Retrieval

Knowledge Objects provide compact, evidence-backed canonical project knowledge.

Example:

```text
Apollo Drone Endurance
= 42 minutes
```

with supporting evidence.

Knowledge Object retrieval SHOULD be favored when the query is asking for a stable known project fact.

This avoids sending repetitive source text into context.

---

# 17. Graph Retrieval

Graph retrieval answers relationship questions.

Examples:

```text
What collateral is related to this product?
How is GDOT connected to this artifact?
Which Knowledge Objects support this proposal?
```

Graph retrieval operates against a `KnowledgeGraphRepository` abstraction.

---

# 18. Lineage Retrieval

Lineage retrieval answers derivation and impact questions.

Examples:

```text
What was this slide derived from?
Where else is this image used?
Which artifacts depend on this specification?
What versions descend from this proposal?
```

Lineage is deterministic where explicit edges exist.

---

# 19. Event Retrieval

Event retrieval answers historical state questions.

Examples:

```text
What was submitted to RTA?
When was v4 frozen?
Which artifacts were approved last quarter?
What is the latest submitted DOT version?
```

Event retrieval SHOULD dominate over semantic recency when explicit lifecycle events exist.

---

# 20. Temporal Retrieval

Temporal retrieval is intent-aware.

The system MUST NOT globally assume "newer is better."

Examples:

### Query
```text
"What is the latest specification?"
```

Strong recency/current-state weighting.

### Query
```text
"What did we submit in March?"
```

Historical temporal match dominates.

### Query
```text
"What was the approved version?"
```

Approval Event and lifecycle dominate.

Temporal scoring SHOULD therefore use query intent.

---

# Part III — Candidate Processing

# 21. RetrievalCandidate

```rust
pub struct RetrievalCandidate {
    pub source_uri: UsdmUri,
    pub search_document_id: Option<SearchDocumentId>,

    pub retrieval_method: RetrievalMethod,

    pub raw_score: f32,
    pub normalized_score: Option<f32>,

    pub estimated_tokens: u32,

    pub evidence: Evidence,

    pub content: CandidateContent,

    pub metadata: CandidateMetadata,
}
```

Each candidate should carry estimated token cost for later context packing.

---

# 22. Candidate Fusion

Different retrievers emit incomparable scores.

Fusion combines ranked lists.

Supported policies:

```text
Reciprocal Rank Fusion
Weighted Rank Fusion
Normalized Score Fusion
Learned Fusion
```

```rust
#[async_trait]
pub trait ResultFusion: Send + Sync {
    async fn fuse(
        &self,
        sets: Vec<RetrievalSet>,
        policy: &FusionPolicy,
    ) -> Result<Vec<RetrievalCandidate>, RetrievalError>;
}
```

## 22.1 Reciprocal Rank Fusion

RRF is a strong default because it does not require direct score calibration.

Conceptually:

```text
score(d) = Σ 1 / (k + rank_i(d))
```

where `rank_i(d)` is the document rank in retrieval list `i`.

The constant `k` is configuration.

## 22.2 Weighted Fusion

Domain-specific plans may weight:

```text
Event results > semantic results
```

for a submission query.

Or:

```text
Structured results > dense vectors
```

for a numeric table query.

---

# 23. Reranking

Fusion yields candidates. Reranking estimates final query relevance more precisely.

Potential rerankers:

```text
cross-encoder
local LLM
multimodal reranker
custom fine-tuned model
```

The reranker must remain behind Model Fabric.

Typical flow:

```text
150 retrieved
   ↓
fusion
   ↓
40 candidates
   ↓
reranker
   ↓
10–15 evidence candidates
```

---

# 24. Semantic Score Floors

The system MUST NOT fill context with poor results.

```rust
pub struct AdmissionPolicy {
    pub minimum_relevance: f32,
    pub minimum_rerank_score: Option<f32>,
    pub duplication_threshold: f32,
}
```

If only 3,000 tokens of relevant evidence exist inside a 20,000-token evidence budget, the system should use 3,000 tokens.

---

# 25. Semantic Deduplication

Multiple documents often repeat the same claim.

Example:

```text
Spec: 42 minutes
DOT deck: 42 minutes
Police deck: 42 minutes
University deck: 42 minutes
```

Context should not necessarily include all four passages.

The Knowledge Fabric should cluster equivalent evidence and preserve provenance.

Possible compact form:

```text
Apollo endurance is 42 minutes.

Supported by:
- Technical Specification, p. 8
- DOT Deck, slide 7
- Police Deck, slide 4
```

This increases information density.

---

# 26. Evidence Grouping

Evidence may be grouped by:

```text
canonical claim
Knowledge Object
Entity
artifact
source type
contradiction cluster
```

```rust
pub struct EvidenceGroup {
    pub group_id: String,
    pub claim: Option<String>,
    pub candidates: Vec<RetrievalCandidate>,
    pub conflict_state: ConflictState,
}
```

---

# 27. Conflicting Evidence

Conflicting evidence is not deleted.

```rust
pub struct EvidenceConflict {
    pub subject: String,
    pub competing_values: Vec<ConflictValue>,
    pub canonical_candidate: Option<ConflictValue>,
    pub reason: Option<String>,
}
```

Example:

```text
Technical Spec v4: 42 min
DOT Deck v2: 45 min
```

Answerability may be `Conflicting`.

The system can still answer with caveat and evidence.

---

# 28. Evidence Model

```rust
pub struct Evidence {
    pub source_uri: UsdmUri,

    pub object_name: String,
    pub element_uri: Option<UsdmUri>,

    pub localization: Option<Localization>,

    pub retrieval_method: RetrievalMethod,

    pub relevance_score: f32,
    pub confidence: Option<f32>,
}
```

Evidence must make it possible for the UI to open:

```text
PDF page
PPT slide
image region
video timestamp
table cell
```

---

# 29. Answerability

The retrieval engine must report whether the evidence appears sufficient.

```rust
pub enum Answerability {
    High,
    Medium,
    Low,
    Insufficient,
    Conflicting,
}
```

```rust
pub struct RetrievalResponse {
    pub hits: Vec<RetrievalHit>,

    pub evidence_groups: Vec<EvidenceGroup>,

    pub answerability: Answerability,

    pub conflicts: Vec<EvidenceConflict>,

    pub missing_information: Vec<InformationGap>,

    pub execution_trace: RetrievalTraceSummary,
}
```

Answerability should use deterministic evidence signals where possible rather than simply asking an LLM "are you confident?"

Possible signals:

```text
coverage
agreement
source authority
score margin
evidence diversity
canonical Knowledge Object match
explicit Event/Lineage match
```

---

# 30. Retrieval Escalation Contract

The Knowledge Fabric does not spawn swarms.

It provides signals to the Task Router/Agent Fabric.

Example:

```text
High
  → synthesize answer

Medium
  → single agent may retrieve more

Low / Conflicting / Insufficient
  → router may escalate
```

This preserves separation of concerns.

---

# Part IV — Memory Fabric

# 31. Memory Philosophy

Memory is information BrahmiOS retains because it may be useful beyond the immediate source retrieval.

Memory is not equivalent to source knowledge.

Examples:

```text
"For this analysis, assume 30% reserve."
```

may be session memory.

```text
"Use 30% reserve for all DOT mission planning."
```

may become durable project memory.

```text
"Technical specification states 42 minutes."
```

should generally remain canonical source/Knowledge Object knowledge rather than being copied into opaque memory.

---

# 32. Memory Classes

BrahmiOS v1 defines:

```text
1. Session Memory
2. Agent Working Memory
3. Semantic / Middle-Term Memory
4. Durable / Long-Term Memory
5. Event History (referenced, not memory)
```

Technology mapping:

| Class | Primary Store |
|---|---|
| Session | Rust in-process |
| Working | Rust in-process |
| Semantic | PostgreSQL + Qdrant index |
| Durable | PostgreSQL |
| Events | USDM Event store / PostgreSQL |

Redis is intentionally excluded from v1.

---

# 33. Session Memory

Session Memory holds active conversational context.

```rust
pub struct SessionMemory {
    pub session_id: SessionId,

    pub user_id: UserId,
    pub organization_id: OrganizationId,
    pub project_id: Option<ProjectId>,

    pub messages: VecDeque<Message>,

    pub active_context: Vec<ContextReference>,

    pub current_task: Option<TaskId>,

    pub active_artifact: Option<UsdmUri>,
    pub active_element: Option<UsdmUri>,

    pub created_at: DateTime<Utc>,
    pub last_activity: DateTime<Utc>,
}
```

Recommended in-process store:

```text
Arc<DashMap<SessionId, SessionMemory>>
```

Session Memory is fast, mutable, and disposable.

---

# 34. Agent Working Memory

Working Memory tracks one task's execution.

```rust
pub struct WorkingMemory {
    pub task_id: TaskId,

    pub plan: ExecutionPlan,

    pub completed_steps: Vec<StepResult>,
    pub pending_steps: Vec<ExecutionStep>,

    pub evidence: Vec<EvidenceReference>,

    pub intermediate_results: Vec<IntermediateResult>,

    pub started_at: DateTime<Utc>,
}
```

Working Memory may contain:

```text
task progress
candidate findings
temporary calculations
retrieval handles
agent-produced structured evidence
```

It should usually be deleted after completion unless selected results are promoted.

---

# 35. Semantic / Middle-Term Memory

Semantic Memory stores useful persistent conversational/project context that may not yet deserve canonical structured status.

Examples:

```text
Customer prefers on-prem deployment.
DOT discussions repeatedly emphasize responder safety.
Previous deck emphasized incident verification.
User previously asked to avoid a specific phrasing.
```

```rust
pub struct SemanticMemory {
    pub id: MemoryId,
    pub uri: UsdmUri,

    pub organization_id: OrganizationId,
    pub project_id: Option<ProjectId>,
    pub user_id: Option<UserId>,

    pub memory_type: MemoryType,

    pub content: String,

    pub source: MemorySource,

    pub importance: f32,
    pub confidence: Option<f32>,

    pub status: MemoryStatus,

    pub evidence: Vec<UsdmUri>,

    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}
```

PostgreSQL is authoritative.

Qdrant stores derived semantic search vectors.

---

# 36. Durable / Long-Term Memory

Durable Memory stores explicit structured knowledge intended to persist.

Examples:

```text
Project rule
Decision
Assumption
Preference
Constraint
Definition
Instruction
```

```rust
pub struct DurableMemory {
    pub id: MemoryId,
    pub uri: UsdmUri,

    pub organization_id: OrganizationId,
    pub project_id: Option<ProjectId>,
    pub user_id: Option<UserId>,

    pub memory_type: DurableMemoryType,

    pub key: String,
    pub value: serde_json::Value,

    pub source: MemorySource,

    pub evidence: Vec<UsdmUri>,

    pub status: MemoryStatus,

    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}
```

```rust
pub enum DurableMemoryType {
    Decision,
    Rule,
    Assumption,
    Preference,
    Constraint,
    Definition,
    ApprovedFact,
    Instruction,
}
```

---

# 37. Event History Is Not Memory

Events represent historical facts of system/project activity.

Example:

```text
Proposal v4 submitted to GDOT on July 21.
```

This belongs to Event History.

A Memory Item may reference that Event, but SHOULD NOT duplicate historical truth unnecessarily.

---

# 38. Memory Source and Provenance

```rust
pub enum MemorySource {
    UserExplicit,
    UserConversation,
    AgentInference,
    Workflow,
    Imported,
    KnowledgeDerived,
}
```

Every persistent Memory Item SHOULD record:

```text
scope
source
provenance
confidence
status
evidence
```

A user-explicit rule is not equivalent to an agent inference.

---

# 39. Memory Scope

```rust
pub enum MemoryScope {
    Session(SessionId),
    User(UserId),
    Project(ProjectId),
    Organization(OrganizationId),
}
```

Scope determines retrieval eligibility.

Project rules must not automatically affect unrelated projects.

Organization-level memories require stronger governance.

---

# 40. Memory Status

```rust
pub enum MemoryStatus {
    Candidate,
    Active,
    Superseded,
    Invalidated,
    Archived,
}
```

Memory should not be physically deleted merely because it becomes obsolete if audit/history matters.

---

# 41. Memory Promotion

Memory promotion prevents noise from becoming durable truth.

```text
Session / Working
      │
      │ useful beyond task?
      ▼
Semantic Memory
      │
      │ repeated / explicit / important?
      ▼
Durable Memory
      │
      │ verified / canonical?
      ▼
Knowledge Object
```

Example:

### User:
```text
"For this calculation assume 30% reserve."
```

→ Session Memory.

### Later:
```text
"Use 30% reserve for every DOT planning exercise."
```

→ Durable Project Rule.

### Later technical policy:
```text
"Return reserve is defined as 30%."
```

→ canonical Knowledge Object with source evidence.

---

# 42. Memory Candidate

```rust
pub struct MemoryCandidate {
    pub scope: MemoryScope,
    pub memory_type: MemoryType,
    pub content: String,
    pub source: MemorySource,
    pub confidence: Option<f32>,
    pub evidence: Vec<UsdmUri>,
    pub suggested_importance: f32,
}
```

Candidates may be generated by:

- user explicit statements;
- agent findings;
- workflow outputs;
- repeated conversational patterns.

Promotion is policy controlled.

---

# 43. Memory Promotion Policy

```rust
pub struct MemoryPromotionPolicy {
    pub allow_auto_semantic_memory: bool,
    pub require_explicit_user_for_rules: bool,
    pub minimum_importance: f32,
    pub minimum_confidence: f32,
    pub repetition_threshold: Option<u32>,
}
```

Durable user/project rules SHOULD require explicit or strongly validated evidence.

Agent inference SHOULD NOT automatically become `ApprovedFact`.

---

# 44. Memory Invalidation and Supersession

Memory must be updatable.

Example:

```text
Old:
"Customer prefers cloud deployment."

New explicit statement:
"Customer has decided on on-prem."
```

The old memory may become `Superseded`.

```rust
pub struct MemorySupersession {
    pub prior_memory_uri: UsdmUri,
    pub replacement_memory_uri: UsdmUri,
    pub reason: String,
    pub timestamp: DateTime<Utc>,
}
```

Search should favor active memories while preserving history.

---

# 45. Memory Conflict

Memory may conflict with canonical knowledge.

Example:

```text
Durable Project Assumption:
35-minute usable mission time

Technical Specification:
42-minute total endurance
```

These are not necessarily contradictions.

The system must preserve semantics:

```text
assumption
vs
specification
```

A true contradiction should be surfaced, not silently merged.

---

# 46. Memory Retrieval

```rust
pub struct MemoryQuery {
    pub access: AccessContext,
    pub scope: Vec<MemoryScope>,
    pub text: Option<String>,
    pub memory_types: Vec<MemoryType>,
    pub status: Vec<MemoryStatus>,
    pub token_budget: Option<u32>,
}
```

Memory retrieval may combine:

```text
exact key lookup
structured filters
semantic search
recency
importance
scope priority
```

---

# 47. Memory Ranking

Suggested ranking components:

```text
semantic relevance
scope specificity
source authority
importance
recency
status
explicitness
```

For example:

```text
Project Rule
```

should normally outrank a semantically similar agent inference.

A user-explicit active project memory may outrank old session context.

---

# 48. MemoryService

```rust
#[async_trait]
pub trait MemoryService: Send + Sync {
    async fn retrieve(
        &self,
        request: MemoryQuery,
    ) -> Result<Vec<MemoryItem>, MemoryError>;

    async fn store_candidate(
        &self,
        item: MemoryCandidate,
    ) -> Result<MemoryId, MemoryError>;

    async fn promote(
        &self,
        id: MemoryId,
        target: MemoryPromotionTarget,
    ) -> Result<(), MemoryError>;

    async fn invalidate(
        &self,
        id: MemoryId,
        reason: String,
    ) -> Result<(), MemoryError>;
}
```

---

# 49. Volatile Memory Store

Redis is intentionally not required in Version 1.

```rust
#[async_trait]
pub trait VolatileMemoryStore: Send + Sync {
    async fn get_session(
        &self,
        id: &SessionId,
    ) -> Result<Option<SessionMemory>, MemoryError>;

    async fn put_session(
        &self,
        session: SessionMemory,
    ) -> Result<(), MemoryError>;

    async fn delete_session(
        &self,
        id: &SessionId,
    ) -> Result<(), MemoryError>;
}
```

Initial implementation:

```text
InMemoryVolatileStore
```

Potential future implementation:

```text
RedisVolatileStore
```

Revisit when multi-node state sharing is necessary.

---

# Part V — Storage and Indexing

# 50. PostgreSQL Responsibilities

PostgreSQL is the authoritative structured store for:

```text
SearchDocument metadata references
Entities
Knowledge Objects
Events
Lineage
Semantic Memory
Durable Memory
Memory provenance
Memory status
Retrieval traces
Evaluation datasets
```

Qdrant is not authoritative for these concepts.

---

# 51. Qdrant Responsibilities

Qdrant stores derived search/index structures:

```text
dense vectors
sparse vectors
visual vectors
memory embeddings
SearchDocument payloads
```

Changing an embedding model should trigger reindexing.

USDM and Memory canonical records remain intact.

---

# 52. Qdrant Collection Strategy

Logical collection design can be:

```text
knowledge_search
memory_search
```

or shared with a discriminating payload.

Version 1 SHOULD favor operational simplicity while keeping indexes logically isolated.

Required payload fields should include:

```text
organization_id
project_id
source_uri
search_type
object_type
lifecycle
frozen
tags
embedding_model_id
embedding_version
```

Memory indexes should include:

```text
memory_scope
memory_type
memory_status
source_type
```

---

# 53. PostgreSQL Logical Tables

Recommended logical schema:

```text
knowledge_objects
knowledge_values
entities
entity_aliases
relationships
events
lineage
search_document_registry

memory_items
memory_evidence
memory_supersession
memory_promotion_history

retrieval_runs
retrieval_operations
retrieval_candidates
retrieval_conflicts
```

The actual implementation may optimize/partition these differently.

---

# Part VI — Context Interface

# 54. Context Assembly Boundary

This volume produces candidate knowledge and memory.

Volume III decides what actually enters the LLM context.

```text
Knowledge Retrieval
       │
       ├── evidence candidates
       │
Memory Retrieval
       │
       ├── memory candidates
       │
       ▼
Context Assembly & Budget Manager
```

The Knowledge Fabric receives token budgets where possible, so it can throttle retrieval early.

---

# 55. Token-Aware Retrieval Contract

```rust
pub struct RetrievalBudget {
    pub max_evidence_tokens: u32,
    pub max_candidates: Option<u32>,
    pub minimum_relevance: f32,
}
```

The planner should prefer:

```text
18,000-token evidence budget
```

over blindly asking:

```text
top_k = 50
```

Candidates must estimate prompt cost.

---

# 56. Information Density

A candidate's usefulness is not simply relevance.

A high-level Knowledge Object may carry more information per token than many repetitive chunks.

Conceptual density:

```text
information_density =
useful_unique_information / estimated_tokens
```

This does not need to be a literal mathematical metric in v1, but the retrieval API should expose enough data for Context Assembly to optimize.

---

# 57. Payload Stripping

Before evidence reaches the model, non-semantic metadata may be removed.

Examples:

```text
internal row IDs
Qdrant IDs
filesystem paths
debug metadata
style code
parser internals
```

Citation handles and source URIs remain.

---

# 58. Partial Retrieval Expansion

Retrieval may initially return compressed evidence.

If the model/agent needs more:

```text
Knowledge Object
  ↓ expand
source elements
  ↓ expand
original source region/page
```

This supports hierarchical retrieval and token efficiency.

---

# Part VII — Rust Contracts

# 59. KnowledgeService

```rust
#[async_trait]
pub trait KnowledgeService: Send + Sync {
    async fn search(
        &self,
        query: KnowledgeQuery,
    ) -> Result<RetrievalResponse, KnowledgeError>;

    async fn get_knowledge_object(
        &self,
        access: AccessContext,
        uri: UsdmUri,
    ) -> Result<KnowledgeObject, KnowledgeError>;

    async fn resolve_entity(
        &self,
        access: AccessContext,
        query: EntityQuery,
    ) -> Result<EntityResolution, KnowledgeError>;

    async fn graph_query(
        &self,
        access: AccessContext,
        query: GraphQuery,
    ) -> Result<GraphResult, KnowledgeError>;

    async fn lineage_query(
        &self,
        access: AccessContext,
        query: LineageQuery,
    ) -> Result<LineageResult, KnowledgeError>;

    async fn event_query(
        &self,
        access: AccessContext,
        query: EventQuery,
    ) -> Result<EventResult, KnowledgeError>;
}
```

---

# 60. Retriever Abstraction

```rust
#[async_trait]
pub trait Retriever: Send + Sync {
    fn method(&self) -> RetrievalMethod;

    async fn retrieve(
        &self,
        request: &RetrievalOperationRequest,
    ) -> Result<Vec<RetrievalCandidate>, RetrievalError>;
}
```

Implementations:

```text
MetadataRetriever
KeywordRetriever
DenseRetriever
SparseRetriever
VisualRetriever
StructuredRetriever
EntityRetriever
KnowledgeObjectRetriever
GraphRetriever
LineageRetriever
EventRetriever
```

---

# 61. Reranker Contract

```rust
#[async_trait]
pub trait Reranker: Send + Sync {
    async fn rerank(
        &self,
        query: &KnowledgeQuery,
        candidates: Vec<RetrievalCandidate>,
        limit: usize,
    ) -> Result<Vec<RetrievalCandidate>, RetrievalError>;
}
```

---

# 62. Deduplicator Contract

```rust
#[async_trait]
pub trait EvidenceDeduplicator: Send + Sync {
    async fn group(
        &self,
        query: &KnowledgeQuery,
        candidates: Vec<RetrievalCandidate>,
    ) -> Result<Vec<EvidenceGroup>, RetrievalError>;
}
```

---

# 63. Answerability Evaluator

```rust
#[async_trait]
pub trait AnswerabilityEvaluator: Send + Sync {
    async fn evaluate(
        &self,
        query: &KnowledgeQuery,
        groups: &[EvidenceGroup],
        conflicts: &[EvidenceConflict],
    ) -> Result<AnswerabilityAssessment, RetrievalError>;
}
```

---

# 64. Knowledge Error Model

```rust
pub enum KnowledgeError {
    Unauthorized,
    InvalidQuery(String),
    SearchBackendUnavailable(String),
    RerankerUnavailable(String),
    EntityResolutionFailed(String),
    GraphFailure(String),
    LineageFailure(String),
    EventFailure(String),
    Serialization(String),
    Internal(String),
}
```

---

# 65. Memory Error Model

```rust
pub enum MemoryError {
    Unauthorized,
    MemoryNotFound(MemoryId),
    InvalidScope,
    InvalidPromotion,
    Conflict(String),
    StoreUnavailable(String),
    Serialization(String),
    Internal(String),
}
```

---

# Part VIII — JSON Contracts

# 66. Knowledge Query Example

```json
{
  "access": {
    "organization_id": "ORG001",
    "user_id": "U001",
    "authorized_project_ids": ["P-DOT-001"]
  },
  "input": {
    "Text": "What is the current drone endurance and which submitted decks use a different value?"
  },
  "scope": {
    "project_ids": ["P-DOT-001"],
    "lifecycle_states": ["Approved", "Production"]
  },
  "intent": "Validate",
  "constraints": {
    "semantic_tags": ["asset:drone"]
  },
  "token_budget": 12000
}
```

---

# 67. Search Plan Example

```json
{
  "operations": [
    "KnowledgeObject",
    "Keyword",
    "DenseVector",
    "Event",
    "Lineage"
  ],
  "fusion_policy": {
    "type": "Weighted",
    "weights": {
      "KnowledgeObject": 1.2,
      "Event": 1.2,
      "Lineage": 1.0,
      "Keyword": 0.9,
      "DenseVector": 0.8
    }
  },
  "rerank_policy": {
    "enabled": true,
    "target_candidates": 20
  }
}
```

---

# 68. Retrieval Response Example

```json
{
  "answerability": "Conflicting",
  "hits": [
    {
      "source_uri": "usdm://acme/apollo/knowledge/drone-endurance",
      "score": 0.98,
      "content": "Current endurance is 42 minutes."
    },
    {
      "source_uri": "usdm://acme/apollo/artifact/dot-deck-v2/element/slide-7",
      "score": 0.94,
      "content": "Endurance: 45 minutes."
    }
  ],
  "conflicts": [
    {
      "subject": "drone endurance",
      "values": [
        {
          "value": "42 minutes",
          "source": "Technical Specification v4"
        },
        {
          "value": "45 minutes",
          "source": "DOT Deck v2"
        }
      ]
    }
  ],
  "missing_information": []
}
```

---

# 69. Semantic Memory JSON

```json
{
  "uri": "usdm://acme/apollo/memory/sem-101",
  "scope": {
    "Project": "P-DOT-001"
  },
  "memory_type": "Preference",
  "content": "DOT-facing presentations should emphasize incident verification and responder safety.",
  "source": "UserExplicit",
  "importance": 0.9,
  "confidence": 1.0,
  "status": "Active",
  "evidence": []
}
```

---

# 70. Durable Memory JSON

```json
{
  "uri": "usdm://acme/apollo/memory/durable-202",
  "scope": {
    "Project": "P-DOT-001"
  },
  "memory_type": "Rule",
  "key": "mission.return_reserve",
  "value": {
    "percentage": 30
  },
  "source": "UserExplicit",
  "status": "Active"
}
```

---

# Part IX — Worked Examples

# 71. Example — Deterministic Fact Lookup

Query:

```text
"What is the drone top speed?"
```

Planner:

```text
KnowledgeObject
+ Keyword
+ Dense
```

Results:

```text
Knowledge Object:
Apollo Top Speed = 35 mph

Evidence:
Technical Specification, p. 8
```

Answerability:

```text
High
```

No graph traversal or swarm is needed.

---

# 72. Example — Find Submitted Artifact

Query:

```text
"Show me the last proposal submitted to GDOT."
```

Planner:

```text
Resolve Entity GDOT
→ Event Submitted
→ sort timestamp descending
→ Repository exact artifact/version
```

This is fundamentally an Event/Repository problem rather than a semantic vector problem.

---

# 73. Example — Historical Lookup

Query:

```text
"What did we submit to GDOT in March?"
```

The temporal filter targets March.

A newer August artifact must not outrank the March submission.

---

# 74. Example — Cross-Market Comparison

Query:

```text
"How do DOT and university proposals position autonomous drone response differently?"
```

Planner:

```text
Entity/Tag filters
→ artifact retrieval
→ Knowledge Objects
→ dense/sparse
→ rerank
→ evidence grouping
```

This may later be routed to an agent/swarm, but the Knowledge Fabric produces the underlying evidence.

---

# 75. Example — Lineage Impact Analysis

Query:

```text
"Which production artifacts use the 45-minute endurance claim?"
```

Flow:

```text
Find evidence containing 45 minutes
→ identify Knowledge Object conflict
→ lineage descendants
→ filter Production
→ return affected artifacts
```

---

# 76. Example — Memory-Aware Generation

User says:

```text
"Create another DOT executive summary."
```

Memory retrieval returns:

```text
Project Rule:
Use 30% battery reserve

Project Preference:
Emphasize incident verification and responder safety
```

Knowledge retrieval independently returns:

```text
current specs
current proposal
approved images
```

Context Assembly receives both sets with clear type/provenance.

---

# 77. Example — Memory Conflict

Stored Memory:

```text
Assumption:
Customer prefers cloud.
```

Later explicit user statement:

```text
"They have decided on on-prem."
```

The Memory Fabric:

1. creates new candidate;
2. recognizes same semantic key/subject;
3. promotes new explicit memory;
4. marks old memory `Superseded`;
5. preserves audit history.

---

# Part X — Evaluation and Performance

# 78. Retrieval Metrics

Recommended metrics:

```text
Recall@K
Precision@K
MRR
nDCG
answerability accuracy
citation correctness
conflict detection rate
entity resolution accuracy
lineage hit rate
latency
tokens per useful evidence item
```

---

# 79. Memory Metrics

Recommended metrics:

```text
memory retrieval precision
memory false-positive rate
promotion accuracy
stale memory rate
supersession correctness
scope leakage incidents
semantic memory hit rate
tokens consumed by memory
```

---

# 80. Retrieval Evaluation Dataset

The project should maintain labeled test queries:

```text
query
expected source URIs
expected answerability
expected entity
expected event
expected lineage path
```

Example:

```json
{
  "query": "What is the current drone endurance?",
  "expected_sources": [
    "usdm://acme/apollo/knowledge/drone-endurance"
  ],
  "expected_answerability": "High"
}
```

This permits repeatable tuning across embedding/reranker changes.

---

# 81. Memory Evaluation Dataset

Examples:

```text
Should remember?
Should not remember?
Scope?
Source?
Promotion target?
```

This is especially important because memory pollution is a long-term quality risk.

---

# 82. Latency Strategy

Retrieval should parallelize independent operations.

Example:

```text
Metadata filter
    ↓
Dense ─┐
Sparse ├── parallel
BM25  ─┘
    ↓
Fusion
```

Graph/Event operations may also run in parallel if independent.

Reranking should only run after candidate reduction.

---

# 83. Caching

Potential caches:

```text
entity resolution
Knowledge Object lookup
frequent SearchDocument payloads
embedding computation
reranker outputs for stable query/evidence pairs
```

Caches MUST preserve authorization scope and version validity.

---

# 84. Reindexing

Embedding replacement:

```text
USDM/SearchDocument registry
      ↓
new embedding model
      ↓
new vector index
      ↓
validation
      ↓
atomic switch
```

Canonical data should never depend on the old index.

---

# 85. Failure Modes

## Vector store unavailable

Fallback MAY use:

```text
metadata
keyword
Knowledge Objects
events
graph
```

with degraded semantic capability.

## Reranker unavailable

Use fusion ranking and mark degraded mode.

## Graph unavailable

Fallback to known lineage/relationship tables if possible.

## Memory semantic index unavailable

Durable key-based memory remains retrievable from PostgreSQL.

---

# Part XI — Security and Governance

# 86. Project Isolation

All retrieval and memory operations MUST honor AccessContext.

No semantic similarity can override authorization.

---

# 87. User Memory Privacy

User-scoped memory SHOULD not automatically be visible to other project users unless explicitly promoted to Project or Organization scope.

---

# 88. Agent-Inferred Memory

Agent-inferred memory SHOULD remain distinguishable from user-explicit memory.

A UI or audit interface should be able to show:

```text
source = AgentInference
confidence = 0.72
```

---

# 89. Canonical Fact Promotion

Promotion from Memory to Knowledge Object SHOULD require stronger evidence than ordinary semantic persistence.

This boundary prevents a hallucinated or misunderstood conversation from contaminating canonical knowledge.

---

# Part XII — Conformance Requirements

# 90. Knowledge Retrieval Requirements

A conforming v1 implementation MUST:

1. authorize before retrieval;
2. support multiple retrieval mechanisms;
3. preserve source evidence;
4. support metadata filtering;
5. treat SearchDocument as derived;
6. keep vector index rebuildable;
7. support explicit Events and Lineage;
8. expose answerability;
9. preserve conflicts;
10. support token-aware candidate cost estimates.

---

# 91. Memory Requirements

A conforming v1 implementation MUST:

1. separate Session and Working Memory;
2. preserve persistent Memory provenance;
3. support Project/User scope;
4. distinguish AgentInference from UserExplicit;
5. support active/superseded/invalidated state;
6. avoid automatic promotion of every conversation;
7. keep Durable Memory structured;
8. keep Event History separate;
9. support a provider abstraction for volatile storage;
10. avoid requiring Redis in the initial single-node design.

---

# 92. Recommended Crate Layout

```text
crates/
├── knowledge/
│   ├── query.rs
│   ├── planner.rs
│   ├── metadata.rs
│   ├── keyword.rs
│   ├── dense.rs
│   ├── sparse.rs
│   ├── visual.rs
│   ├── structured.rs
│   ├── entity.rs
│   ├── knowledge_object.rs
│   ├── graph.rs
│   ├── lineage.rs
│   ├── events.rs
│   ├── fusion.rs
│   ├── rerank.rs
│   ├── dedup.rs
│   ├── evidence.rs
│   ├── answerability.rs
│   └── service.rs
│
├── memory/
│   ├── session.rs
│   ├── working.rs
│   ├── semantic.rs
│   ├── durable.rs
│   ├── promotion.rs
│   ├── retrieval.rs
│   ├── store.rs
│   └── service.rs
│
└── search-index/
    ├── search_document.rs
    ├── qdrant.rs
    ├── keyword_index.rs
    └── reindex.rs
```

---

# 93. Recommended Conformance Tests

```text
- Unauthorized project data never enters candidate set.
- Latest query returns current state, not merely highest vector score.
- Historical date query respects target date.
- Submitted artifact query resolves via Event model.
- Lineage impact returns known descendants.
- Knowledge Object retrieval preserves evidence.
- Conflicting evidence is surfaced.
- Low relevance candidates are rejected.
- Duplicate claims are grouped.
- Semantic Memory remains project scoped.
- Agent inference cannot silently become ApprovedFact.
- Superseded Memory is not ranked as active.
- Volatile session store works without Redis.
- Reindexing preserves canonical source references.
- Retrieval candidates include token estimates.
```

---

# 94. Final Architecture

```text
                         KNOWLEDGE FABRIC

                         KnowledgeService
                              │
            ┌─────────────────┼──────────────────┐
            ▼                 ▼                  ▼
      Query Planner       Retrieval          Evidence
            │                 │                  │
     Metadata Filters         │                  │
            │        ┌────────┼─────────┐        │
            │        ▼        ▼         ▼        │
            │      Dense    Sparse    Keyword    │
            │        │        │         │        │
            │        ├── Visual/Structured ──────┤
            │        │                            │
            │        ├── Entity / KO ────────────┤
            │        │                            │
            │        └── Graph/Event/Lineage ────┤
            │                                     │
            └─────────────────────────────────────┘
                              │
                           Fusion
                              │
                           Rerank
                              │
                         Deduplicate
                              │
                           Evidence
                              │
                        Answerability


                         MEMORY FABRIC

                         MemoryService
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
      Session             Semantic             Durable
      Working               Memory              Memory
          │                   │                   │
       Rust RAM         PostgreSQL+Qdrant      PostgreSQL
          │                   │                   │
          └───────────────────┼───────────────────┘
                              │
                         Memory Retrieval
                              │
                              ▼
                     Context Assembly Boundary
```

---

# 95. Conclusion

The Knowledge Retrieval & Memory Fabric turns USDM from a canonical semantic model into an operational knowledge system.

Its most important architectural commitments are:

> **Retrieval is hybrid, evidence-first, and authorization-aware.**

> **Canonical project knowledge is distinct from memory.**

> **Knowledge Objects compress reusable semantic truth without discarding evidence.**

> **Events and Lineage solve questions that vector similarity cannot.**

> **Memory persists useful context while preserving source, scope, confidence, and lifecycle.**

> **Qdrant is an index. PostgreSQL remains durable truth.**

> **The subsystem produces ranked evidence and answerability; it does not own swarm orchestration or final context assembly.**

Together with Volume I, this establishes a project knowledge foundation that can support direct retrieval, agent reasoning, swarm investigation, GPT-like artifact generation, and long-lived project continuity without collapsing every problem into vector RAG.

---

# Appendix A — Requirement Identifier Families

```text
KRM-QRY-*     Query normalization
KRM-AUTH-*    Authorization
KRM-PLAN-*    Search planning
KRM-META-*    Metadata retrieval
KRM-LEX-*     Lexical retrieval
KRM-VEC-*     Vector retrieval
KRM-VIS-*     Visual retrieval
KRM-STRUCT-*  Structured retrieval
KRM-ENT-*     Entity retrieval
KRM-KO-*      Knowledge Object retrieval
KRM-GRAPH-*   Graph
KRM-LIN-*     Lineage
KRM-EVT-*     Events
KRM-TIME-*    Temporal
KRM-FUSE-*    Fusion
KRM-RERANK-*  Reranking
KRM-EVID-*    Evidence
KRM-ANS-*     Answerability
MEM-SESSION-* Session memory
MEM-WORK-*    Working memory
MEM-SEM-*     Semantic memory
MEM-DUR-*     Durable memory
MEM-PROM-*    Promotion
MEM-SCOPE-*   Scope
MEM-PROV-*    Provenance
```

---

# Appendix B — Implementation Sequence

A practical implementation sequence that does not constrain architecture:

```text
1. Metadata retrieval
2. Dense vector retrieval
3. Sparse/keyword retrieval
4. Fusion
5. Evidence objects
6. Basic reranking
7. Knowledge Object retrieval
8. Event retrieval
9. Lineage retrieval
10. Entity resolution
11. Semantic Memory
12. Durable Memory
13. Memory promotion
14. Answerability
15. Graph abstraction
16. Multimodal visual retrieval
17. Evaluation/tuning
```

This sequence is implementation guidance only; it is not a statement of architectural priority.

---

**End of Volume II — Knowledge Retrieval & Memory Fabric Specification v1.0**
