# ADR-0001 — BrahmiOS Architecture Baseline v1

**Status:** Accepted  
**Decision Type:** Foundational / Platform Architecture  
**Date:** 2026-08-10  
**Owners:** BrahmiOS Architecture Team  
**Applies To:** Entire BrahmiOS platform  
**Supersedes:** None  
**Superseded By:** None  
**Related Specifications:**  
- https://github.com/Ishvara-icchaya/brahmios/wiki/Project-Concept

---

# 1. Decision Summary

BrahmiOS will be built as a **Rust-first, local-first, multimodal AI project operating system** with the following foundational architecture:

1. **Rust owns the platform control plane and orchestration runtime.**
2. **Python is retained as an optional compute and AI capability provider where its ecosystem is materially stronger.**
3. **USDM — Universal Semantic Document Model — is the canonical knowledge ABI.**
4. **All source and generated content becomes a USDM Object.**
5. **Elements remain structurally hierarchical; semantic complexity is represented separately using Entities, Knowledge Objects, Relationships, Tags, Events, and Lineage.**
6. **All addressable platform knowledge receives a stable `usdm://` URI.**
7. **Knowledge retrieval is hybrid and evidence-driven, not simple vector RAG.**
8. **Qdrant is used as a semantic search index, not as the system of record.**
9. **PostgreSQL is the durable structured persistence layer.**
10. **Binary content is retained in an Object Store abstraction.**
11. **Graph storage remains abstracted until workload evidence justifies PostgreSQL adjacency tables, Apache AGE, Neo4j, or another engine.**
12. **Memory is split into session, agent working, semantic/middle-term, durable/long-term, and event history.**
13. **Redis is not required for Version 1; Rust-native in-process structures will store volatile memory.**
14. **Context windows are managed as a finite heap through a Context Assembly & Budget Manager.**
15. **Task execution is dynamically routed to Direct, Single Agent, or Swarm execution.**
16. **The Swarm Coordinator owns decomposition and dynamic DAG execution.**
17. **Agents consume capabilities and are isolated from infrastructure details.**
18. **The Capability Gateway is the policy, security, and abstraction boundary.**
19. **MCP is the standardized capability transport and discovery layer, but not the reasoning engine.**
20. **Generated artifacts are first-class project knowledge and support text, images, PDFs, and short video.**
21. **Users interact with artifacts conversationally in a GPT-like iterative editing loop.**
22. **Artifacts support versions, lineage, production lifecycle, submission events, and immutable frozen versions.**
23. **The platform is designed for single-node on-prem deployment first, while preserving distributed and cloud migration paths.**

---

# 2. Context

BrahmiOS is intended to provide a local multimodal AI environment where users can create projects, upload heterogeneous content, query and reason over accumulated project knowledge, generate new collateral, and continue refining that collateral conversationally.

The target content includes:

```text
PDF
DOCX
PPTX
Spreadsheets
Images
Audio
Short Video
Generated Text
Generated Images
Generated PDF
Generated Video
```

Users belong to organizations and receive access to projects through project-level authorization.

The platform must support:

- local/on-premise deployment,
- eventual cloud deployment,
- multimodal ingestion,
- strong project authorization,
- persistent project knowledge,
- memory,
- robust retrieval,
- local LLM execution,
- agentic reasoning,
- MCP interoperability,
- artifact generation,
- voice interaction,
- training/fine-tuning,
- collaborative workflows,
- scalability beyond a single workstation.

The initial development environment is a single workstation/laptop class system with a multi-core CPU, NVIDIA RTX GPU, and approximately 32 GB system memory.

The architecture therefore must avoid choices that are convenient only for a prototype but force a fundamental redesign for larger on-prem or cloud deployments.

At the same time, unnecessary infrastructure should not be introduced solely in anticipation of future scale.

---

# 3. Architectural Drivers

The following drivers informed this decision.

## 3.1 Local-first operation

The platform must be able to operate without requiring a public cloud control plane.

This supports:

- enterprise confidentiality,
- air-gapped or controlled environments,
- lower dependency on external SaaS,
- predictable data residency,
- eventual edge/on-prem deployments.

---

## 3.2 Multimodal knowledge

The platform must not treat documents as plain text.

It must understand and retain:

```text
document structure
slides
tables
images
visual regions
audio segments
video scenes
transcripts
object tracks
generated artifacts
```

---

## 3.3 Reusability of project knowledge

A project should evolve over time.

Example:

```text
Drone Technical Specification
       ↓
DOT Proposal
       ↓
Police DFR Presentation
       ↓
University Proposal
       ↓
Executive Summary
       ↓
Marketing Video
```

The platform must preserve the lineage between these artifacts.

---

## 3.4 GPT-like generation

The target user experience is not:

```text
Upload
→ Search
→ Answer
```

It is:

```text
Upload
→ Understand
→ Discuss
→ Create
→ Edit
→ Regenerate
→ Reuse
→ Freeze
→ Submit
→ Build from prior work
```

---

## 3.5 AI ecosystem flexibility

The AI ecosystem is changing rapidly.

The architecture must allow replacement of:

```text
LLMs
VLMs
Embedding models
Rerankers
Parsers
Image models
Video models
Speech models
Vector stores
Graph engines
```

without rewriting the platform core.

---

## 3.6 Strong evidence and provenance

Answers and generated artifacts must be traceable to source material.

The system must answer questions such as:

```text
What source supports this statement?
Which slide did this number come from?
Which version was submitted to DOT?
Which artifact inherited this image?
Which artifacts depend on an obsolete specification?
```

---

# 4. Decision 1 — Rust-First Platform

## Decision

Rust will own the primary platform runtime.

Rust responsibilities include:

```text
API server
organization/project authorization
repository
USDM
task routing
agent runtime
swarm coordinator
MCP host
capability gateway
memory manager
context manager
workflow engine
events
lineage
artifact orchestration
observability
audit
job control
```

Python remains available as an execution provider.

---

## Rationale

Rust provides:

- strong compile-time safety,
- predictable memory behavior,
- high concurrency,
- low runtime overhead,
- strong suitability for local/on-prem services,
- straightforward production binaries,
- strong alignment with systems-level orchestration.

The platform itself is expected to become long-lived infrastructure.

That makes reliability and strong interfaces more important than maximizing early scripting convenience.

---

## Alternatives Considered

### Python-first application

Rejected as the architectural center.

Advantages:

```text
rapid prototyping
large AI ecosystem
excellent notebook tooling
fast experimentation
```

Disadvantages:

```text
weaker systems guarantees
greater runtime dependency complexity
less attractive for long-running local platform services
harder boundary between experimentation and production runtime
```

Python remains supported where it provides meaningful AI ecosystem leverage.

---

### Pure Rust, no Python

Rejected.

Reason:

The current AI ecosystem contains substantial capability that is most readily available through Python.

Examples include:

```text
Docling
PyTorch
Transformers
Diffusers
training/fine-tuning frameworks
new multimodal research models
video generation
```

Forcing zero Python would create unnecessary implementation cost and reduce development velocity.

---

## Consequences

Positive:

- one stable systems runtime,
- clearer ownership,
- safer concurrency,
- controlled infrastructure dependencies.

Negative:

- some AI integration requires Rust/Python boundaries,
- engineering team must understand Rust async/concurrency,
- some model integrations may require wrappers.

---

# 5. Decision 2 — USDM as Canonical Knowledge ABI

## Decision

All source and generated project content is represented canonically through USDM.

```text
Parser
   ↓
USDM
   ↓
Repository
   ↓
Knowledge
   ↓
Agents
   ↓
Generation
   ↓
New USDM Object
```

Parser-specific output is never allowed to become the platform-level knowledge contract.

---

## Rationale

Without a normalized model, every subsystem eventually becomes coupled to file formats and parser-specific JSON.

Example of rejected coupling:

```text
PDF parser JSON
     ↓
RAG
```

Preferred:

```text
PDF parser
Docling
PPT parser
Video parser
Image detector
     ↓
Semantic Normalizer
     ↓
USDM
```

---

## Consequences

Positive:

- parser independence,
- unified multimodal knowledge,
- consistent provenance,
- reusable downstream services,
- easier lineage and generation.

Negative:

- USDM becomes foundational and must evolve carefully,
- normalizers must translate heterogeneous parser output,
- schema versioning becomes important.

---

# 6. Decision 3 — Structural Elements Remain Hierarchical

## Decision

USDM Elements preserve only structural parent-child relationships.

Example:

```text
Presentation
   ↓
Slide
   ↓
Diagram
   ↓
Region
```

Arbitrary semantic relationships will not be added directly to Element parent/child structure.

---

## Rationale

Turning every Element into a generalized graph introduces:

```text
cycle management
dependency resolution
graph maintenance
complex delete/update behavior
expensive traversal
greater ingestion complexity
```

The physical/structural hierarchy should remain deterministic.

Semantic relationships belong in:

```text
Entity
KnowledgeObject
Relationship
Event
Lineage
SemanticTag
```

---

## Consequences

The system preserves cheap structural traversal while retaining rich semantics separately.

---

# 7. Decision 4 — Stable `usdm://` URIs

## Decision

Every addressable knowledge unit receives a stable platform URI.

Examples:

```text
usdm://acme/apollo/object/01J...
usdm://acme/apollo/object/01J.../element/01K...
usdm://acme/apollo/entity/gdot
usdm://acme/apollo/knowledge/drone-endurance
usdm://acme/apollo/artifact/dot-proposal/v4
```

---

## Rationale

Stable URIs support:

```text
MCP resources
cross-artifact references
lineage
image inheritance
reuse
graph edges
citations
external integration
version references
```

They also reduce unnecessary duplication.

---

# 8. Decision 5 — Entity and Knowledge Object Semantic Layer

## Decision

BrahmiOS will introduce a semantic layer distinct from structural Elements.

```text
Entity
   ↓
Knowledge Object
   ↓
Evidence
```

Entity example:

```text
Apollo Drone
GDOT
Georgia State University
```

Knowledge Object examples:

```text
Apollo Endurance
Apollo Maximum Speed
Apollo DOT Positioning
Apollo Pricing Model
```

---

## Entity Promotion

Not every extracted noun becomes an Entity.

```text
Mention
  ↓
Candidate
  ↓
Resolution / Confidence / User Confirmation
  ↓
Canonical Entity
```

This avoids graph explosion.

---

# 9. Decision 6 — Optional Temporal Context

## Decision

Temporal semantics are modeled only when applicable.

No universal `effective_from/effective_to` fields will be added to every Object or Entity.

Example:

```json
{
  "knowledge_object": "Drone Endurance",
  "value": "42 minutes",
  "temporal_context": {
    "kind": "specified_as_of",
    "timestamp": "2026-03-15T00:00:00Z"
  }
}
```

---

## Rationale

Time is important for some knowledge but irrelevant to much project content.

The platform should not force every knowledge item into a temporal versioning model.

---

# 10. Decision 7 — Event Model is First-Class

## Decision

Events represent things that happened.

Examples:

```text
Created
Uploaded
Generated
Reviewed
Approved
Submitted
Published
Productionalized
Frozen
Superseded
Archived
AgentExecuted
WorkflowExecuted
ModelFineTuned
```

---

## Example

```json
{
  "event_type": "Submitted",
  "project_id": "P001",
  "subject": "usdm://acme/apollo/artifact/dot-proposal/v4",
  "target_entity": "usdm://acme/apollo/entity/gdot",
  "timestamp": "2026-07-21T15:20:00Z"
}
```

This enables deterministic queries such as:

```text
Show me the last proposal submitted to DOT.
Show me all frozen artifacts sent to RTA.
```

---

# 11. Decision 8 — Artifact Lifecycle and Frozen Versions

## Decision

Artifact lifecycle and immutability are separate.

Lifecycle:

```text
Draft
Review
Approved
Production
Archived
```

Frozen:

```text
true / false
```

Example:

```text
v1 Draft
v2 Draft
v3 Approved
v4 Production + Frozen
v5 Draft
```

---

## Rationale

The latest editable artifact may not be the artifact officially submitted or approved.

The platform must distinguish:

```text
latest version
production version
approved version
frozen version
submitted version
```

---

# 12. Decision 9 — Universal Parser is a Product Capability

## Decision

BrahmiOS will not simply wrap one parser.

It will provide a Universal Parser / Understanding Engine behind a stable Parser contract.

```rust
#[async_trait]
pub trait Parser: Send + Sync {
    async fn parse(
        &self,
        request: ParseRequest,
    ) -> Result<ParseResult, ParserError>;
}
```

Providers may include:

```text
Docling
FFmpeg
Whisper
OCR
VLM
YOLO
DETR / RF-DETR
Grounding models
native Rust parser
future commercial parser
```

---

## Parsing vs Enrichment

```text
Parsing:
What physically exists?

Enrichment:
What does it mean?
```

Objects may be repeatedly enriched without reparsing originals.

---

# 13. Decision 10 — Knowledge Retrieval is Hybrid

## Decision

BrahmiOS will not use vector-only RAG.

The Knowledge & Retrieval Engine supports:

```text
metadata
BM25 / keyword
dense vector
sparse vector
visual / multimodal
structured table retrieval
entity lookup
Knowledge Object lookup
graph traversal
lineage
event queries
temporal queries
```

---

## Search Flow

```text
Query
   ↓
Authorization
   ↓
Metadata Pre-Filter
   ↓
Search Plan
   ↓
Parallel Retrieval
   ↓
Candidate Fusion
   ↓
Reranker
   ↓
Semantic Deduplication
   ↓
Evidence
   ↓
Answerability
```

---

# 14. Decision 11 — SearchDocument is Derived

## Decision

SearchDocument is the unit projected into search engines.

USDM remains canonical.

```rust
pub struct SearchDocument {
    pub id: SearchDocumentId,
    pub source_uri: UsdmUri,
    pub organization_id: OrganizationId,
    pub project_id: ProjectId,
    pub search_type: SearchDocumentType,
    pub text: Option<String>,
    pub dense_vector: Option<VectorRef>,
    pub sparse_vector: Option<VectorRef>,
    pub visual_vector: Option<VectorRef>,
    pub semantic_tags: Vec<SemanticTag>,
    pub metadata: SearchMetadata,
    pub evidence: EvidenceReference,
}
```

---

# 15. Decision 12 — Qdrant as Semantic Index

## Decision

Qdrant is the initial semantic/vector index.

It does not own canonical knowledge.

```text
PostgreSQL
   = durable structured truth

Qdrant
   = derived semantic index

Object Store
   = source and generated binary assets
```

---

## Rationale

This allows:

- reindexing,
- changing embedding models,
- changing vector database technology,
- rebuilding search state from canonical USDM.

---

# 16. Decision 13 — Graph Engine Remains Abstracted

## Decision

Knowledge graph access is first-class logically but graph storage is not frozen.

```rust
#[async_trait]
pub trait KnowledgeGraphRepository: Send + Sync {
    async fn neighbors(...);
    async fn traverse(...);
    async fn find_paths(...);
}
```

Candidate physical implementations:

```text
PostgreSQL adjacency tables
Apache AGE
Neo4j
other graph engine
```

---

## Rationale

Graph databases may provide substantial value for:

```text
lineage
relationship traversal
dependency analysis
Knowledge Object connectivity
entity networks
```

However, introducing a dedicated graph engine before measuring actual workload creates unnecessary operational complexity.

---

## Revisit Trigger

Benchmark graph storage when any of the following occur:

- traversal latency becomes unacceptable,
- graph depth/complexity materially increases,
- relationship analytics become product-critical,
- PostgreSQL recursive queries become operationally limiting.

---

# 17. Decision 14 — Memory Fabric

## Decision

Memory is separated by operational behavior.

```text
Session Memory
Agent Working Memory
Semantic / Middle-Term Memory
Durable / Long-Term Memory
Event History
```

---

## Session Memory

Technology:

```text
Rust in-process structures
```

Suggested pattern:

```text
Arc<DashMap<SessionId, SessionMemory>>
```

---

## Agent Working Memory

Temporary task state:

```text
plan
pending tasks
evidence
intermediate results
```

Discarded after task completion unless promoted.

---

## Semantic Memory

```text
PostgreSQL metadata
+
Qdrant semantic index
```

Examples:

```text
prior discussion
useful project context
candidate preference
repeated assumptions
agent discoveries
```

---

## Durable Memory

PostgreSQL structured records.

Types:

```text
Decision
Rule
Assumption
Preference
Constraint
Definition
ApprovedFact
Instruction
```

---

# 18. Decision 15 — No Redis in Version 1

## Decision

Redis will not be introduced for Version 1.

Rust process memory will manage volatile session and working state.

---

## Rationale

Initial architecture uses one Rust control-plane process.

For that topology:

```text
Rust
  ↓
RAM lookup
```

is simpler and faster than:

```text
Rust
  ↓
network
  ↓
Redis
```

---

## Abstraction

```rust
#[async_trait]
pub trait VolatileMemoryStore: Send + Sync {
    async fn get_session(...);
    async fn put_session(...);
    async fn delete_session(...);
}
```

Initial implementation:

```text
InMemoryVolatileStore
```

Future implementation:

```text
RedisVolatileStore
```

---

## Revisit Trigger

Introduce distributed volatile state when:

- multiple Rust control-plane instances are deployed,
- workflows must move between nodes,
- active sessions require cross-node failover,
- agent tasks are distributed across independent processes.

---

# 19. Decision 16 — Context Window as Managed Heap

## Decision

The Context Assembly & Budget Manager will treat the model context window as finite managed memory.

Critical reservations occur first.

```text
Model Context Limit
   -
System
   -
Active Input
   -
Multimodal Cost
   -
Output Reserve
   =
Residual Context Budget
```

---

## Heap Regions

```text
SYSTEM / IMMUTABLE
MANAGED CONTEXT
ACTIVE INPUT
RESERVED OUTPUT
```

---

# 20. Decision 17 — Token-Aware Retrieval

## Decision

RAG should receive a token budget rather than a fixed `top_k`.

Example:

```text
evidence_budget_tokens = 18,000
```

instead of:

```text
top_k = 20
```

Candidates include estimated token cost and relevance.

```rust
pub struct RetrievalCandidate {
    pub evidence: Evidence,
    pub relevance: f32,
    pub estimated_tokens: u32,
    pub information_density: Option<f32>,
}
```

---

# 21. Decision 18 — Metadata Filtering Before Similarity

## Decision

Hard structured filters execute before vector scoring.

Examples:

```text
organization
authorized project IDs
object type
artifact lifecycle
submission status
tags
date/time
entity
```

This reduces irrelevant vector candidates and enforces project isolation.

---

# 22. Decision 19 — History Summarization

## Decision

Older chat history is not silently discarded.

When context pressure exceeds a configured threshold:

```text
old turns
+
existing summary
   ↓
small fast model
   ↓
updated rolling summary
```

The internal summary remains structured to reduce semantic drift.

---

# 23. Decision 20 — Direct / Single Agent / Swarm Routing

## Decision

Task Router selects among three execution paths.

```text
DIRECT
SINGLE_AGENT
SWARM
```

### Direct

For deterministic, bounded operations.

### Single Agent

For isolated reasoning/tool loops.

### Swarm

For:

```text
parallel research
multi-domain work
validation
cross-artifact comparison
conflict resolution
deep lineage
complex generation
```

---

# 24. Decision 21 — Escalation is Allowed

A request can move upward:

```text
Direct
   ↓ insufficient
Single Agent
   ↓ conflicting / complex
Swarm
```

The router therefore does not need perfect classification before execution begins.

---

# 25. Decision 22 — Swarm Uses a Dynamic DAG

## Decision

The Swarm Coordinator creates and manages a Directed Acyclic Graph of tasks.

Example:

```text
T1 Research A ─┐
               ├── T3 Compare ─── T5 Report
T2 Research B ─┘       ↑
                       │
T4 Verify Canonical ───┘
```

The DAG determines:

```text
parallel execution
dependencies
completion
retry
failure propagation
```

---

# 26. Decision 23 — Agents Are Generic Runtime Instances

## Decision

Do not create permanent code classes for every domain-specific agent.

Instead:

```text
Agent Runtime
+
Role
+
Objective
+
Allowed Capabilities
+
Context Budget
+
Working Memory
```

```rust
pub struct AgentInstance {
    pub id: AgentId,
    pub role: AgentRole,
    pub objective: String,
    pub allowed_capabilities: Vec<CapabilityId>,
    pub context_budget: ContextBudget,
    pub working_memory: WorkingMemory,
    pub completion_criteria: CompletionCriteria,
}
```

---

# 27. Decision 24 — No Uncontrolled Agent-to-Agent Chat

## Decision

Agents return structured results to the Coordinator.

```rust
pub struct AgentResult {
    pub task_id: TaskId,
    pub status: TaskStatus,
    pub findings: Vec<Finding>,
    pub evidence: Vec<EvidenceReference>,
    pub generated_objects: Vec<UsdmUri>,
    pub uncertainties: Vec<Uncertainty>,
    pub suggested_followups: Vec<FollowupTask>,
}
```

This improves:

```text
observability
budgeting
termination
security
reproducibility
```

---

# 28. Decision 25 — Capability Gateway as Security Boundary

## Decision

Agents never access implementation infrastructure directly.

```text
Agent
  ↓
Capability Gateway
  ↓
MCP Host / Native Capability
  ↓
Provider
```

Gateway responsibilities:

```text
capability discovery
authorization
agent permissions
schema validation
risk classification
budget enforcement
rate limiting
audit
routing
```

---

# 29. Decision 26 — MCP is the Capability Bus

## Decision

MCP is used to expose standardized tools/resources/prompts.

MCP is **not** the reasoning or orchestration engine.

Logical MCP domains:

```text
Repository MCP
Parser MCP
Knowledge MCP
Memory MCP
Event / Lineage MCP
Model MCP
Artifact MCP
Workflow MCP
Collaboration MCP
External MCP
Infrastructure MCP
```

---

# 30. Decision 27 — MCP Servers Deterministic by Default

## Decision

MCP servers should generally execute deterministic capability requests.

The Agent Fabric owns model orchestration.

Avoid unnecessary nesting such as:

```text
Agent
  ↓
MCP
  ↓
LLM
  ↓
another tool
  ↓
another MCP
```

unless a capability explicitly requires model-mediated behavior.

---

# 31. Decision 28 — Capability-Scoped Agent Permissions

## Decision

An agent receives only capabilities required for its task.

Example:

```text
TechnicalVerificationAgent

Allowed:
knowledge.search
knowledge.get_knowledge_object
repository.get_element
lineage.trace

Denied:
artifact.publish
project.delete
email.send
```

Authorization chain:

```text
User Authorization
   ↓
Project Authorization
   ↓
Task Policy
   ↓
Agent Capability Set
   ↓
Tool Permission
```

---

# 32. Decision 29 — Tool Risk Classes

Capabilities are classified:

```text
READ
WRITE
EXTERNAL_EFFECT
IRREVERSIBLE
```

Examples:

```text
knowledge.search           READ
memory.store_candidate     WRITE
artifact.create_draft      WRITE
artifact.productionalize   HIGH-IMPACT WRITE
email.send                 EXTERNAL_EFFECT
project.delete             IRREVERSIBLE
```

Human approval may be required by policy.

---

# 33. Decision 30 — Swarm Budgets

## Decision

Swarm execution is bounded.

```rust
pub struct SwarmBudget {
    pub max_agents: u32,
    pub max_depth: u32,
    pub max_tool_calls: u32,
    pub max_input_tokens: u64,
    pub max_output_tokens: u64,
    pub minimum_answerability: f32,
}
```

This prevents runaway execution.

---

# 34. Decision 31 — Generative Workspace is First-Class

## Decision

Artifact generation is not a secondary utility.

It is a core product surface.

Users must be able to create and iteratively modify:

```text
TEXT
IMAGES
PDF
SHORT VIDEO
```

using existing project content.

---

# 35. Decision 32 — Unified Artifact Specification

## Decision

Generation first produces a structured ArtifactSpec.

```rust
pub enum ArtifactType {
    Text,
    Image,
    Pdf,
    Video,
}

pub struct ArtifactSpec {
    pub artifact_type: ArtifactType,
    pub title: Option<String>,
    pub objective: String,
    pub source_objects: Vec<UsdmUri>,
    pub style: ArtifactStyle,
    pub sections: Vec<ArtifactSection>,
    pub output_constraints: OutputConstraints,
}
```

The model determines content/intent.

Specialized renderers determine physical output.

---

# 36. Decision 33 — PDF is a Rendered Artifact

PDF is not the canonical content representation.

Structured content exists first.

```text
ArtifactSpec
   ↓
Layout
   ↓
PDF Renderer
```

This allows the same content to later become:

```text
text
PDF
image
video
```

without recreating source reasoning.

---

# 37. Decision 34 — Video is Composed

Short video generation is modeled as composition.

```text
Knowledge
   ↓
Storyboard
   ↓
Scenes
   ↓
Visuals / Existing Clips
   ↓
Narration
   ↓
Voice
   ↓
Subtitles
   ↓
FFmpeg / Video Renderer
```

This is preferred over relying exclusively on one text-to-video model invocation.

---

# 38. Decision 35 — Conversational Artifact Editing

## Decision

The user can continue editing an artifact conversationally.

Session state includes:

```text
active project
active conversation
active artifact
active version
active element
selected source objects
```

Example:

```text
"Make this more executive."
"Use the image from the DOT presentation."
"Shorten the video to 30 seconds."
"Freeze this version."
```

---

# 39. Decision 36 — Minor Changes Use Artifact Operations

## Decision

Small edits should not trigger complete regeneration.

```rust
pub struct ArtifactOperation {
    pub artifact_uri: UsdmUri,
    pub target_uri: Option<UsdmUri>,
    pub operation: ArtifactOperationType,
    pub payload: serde_json::Value,
}
```

Example:

```json
{
  "artifact_uri": "usdm://acme/apollo/artifact/proposal/v4",
  "target_uri": "usdm://acme/apollo/artifact/proposal/v4/section/3/title",
  "operation": "Replace",
  "payload": {
    "text": "Autonomous Response"
  }
}
```

---

# 40. Decision 37 — Generated Artifacts Re-enter USDM

## Decision

Generated content is immediately represented as project knowledge.

```text
Sources
  ↓
Generation
  ↓
New Artifact
  ↓
USDM
  ↓
Lineage + Version + Events
  ↓
Searchable / Reusable
```

This creates the platform's circular knowledge model.

---

# 41. Decision 38 — Model Fabric Abstracts AI Providers

## Decision

Agents and platform services do not depend directly on individual model runtimes.

```rust
#[async_trait]
pub trait ModelProvider: Send + Sync {
    async fn execute(
        &self,
        request: ModelRequest,
    ) -> Result<ModelResponse, ModelError>;

    async fn profile(
        &self,
        model: &ModelId,
    ) -> Result<ModelContextProfile, ModelError>;
}
```

Possible providers:

```text
Candle
Burn
llama.cpp
Ollama
ONNX
PyTorch
Diffusers
Whisper
future cloud providers
```

---

# 42. Decision 39 — Local-First, Distributed-Capable

## Decision

Version 1 physically runs on a single node.

Logical interfaces must preserve distributed evolution.

```text
Single Rust process
   → multiple stateless API nodes

In-memory sessions
   → distributed volatile store

Single Qdrant
   → Qdrant cluster

Local object directory
   → MinIO / S3 / enterprise object storage

Python worker
   → GPU worker pool
```

---

# 43. Decision 40 — Architecture Contracts Before Implementation Detail

## Decision

AI-assisted code generation will be used aggressively.

Therefore, stable interfaces are more important than prematurely fixing implementation internals.

Core contracts include:

```text
Parser
Repository
KnowledgeService
KnowledgeGraphRepository
MemoryService
VolatileMemoryStore
ContextAssembler
TaskRouter
AgentRuntime
SwarmCoordinator
CapabilityGateway
ModelProvider
ArtifactGenerator
```

AI-generated modules must conform to these interfaces.

---

# 44. Consequences

## 44.1 Positive Consequences

The architecture provides:

- clear subsystem boundaries,
- strong local-first deployment,
- flexibility in model selection,
- parser independence,
- robust knowledge retrieval,
- explainable lineage,
- controlled memory,
- bounded agent execution,
- scalable MCP integrations,
- conversational generation,
- support for both current laptop deployments and future clusters.

---

## 44.2 Negative Consequences

The architecture introduces meaningful platform complexity.

The following components require disciplined implementation:

```text
USDM schema evolution
model provider abstraction
context budgeting
search fusion
agent routing
swarm termination
capability authorization
artifact lineage
memory promotion
event consistency
```

The platform must avoid over-engineering implementation details before actual workload data is available.

---

# 45. Risks

## Risk 1 — USDM becomes too complex

Mitigation:

Keep structural hierarchy simple.

Add optional semantics through representations, tags, entities, knowledge objects, and relationships.

---

## Risk 2 — Agent swarms become expensive

Mitigation:

```text
Direct-first routing
Single-agent path
Escalation
Swarm budgets
Context budgets
Structured evidence packages
```

---

## Risk 3 — Memory becomes polluted

Mitigation:

```text
Session
→ Candidate
→ Semantic
→ Durable
→ Knowledge Object
```

with explicit promotion.

---

## Risk 4 — Tool ecosystem becomes unmanageable

Mitigation:

Capability Gateway + logical MCP domains.

---

## Risk 5 — Graph technology chosen too early

Mitigation:

Graph repository abstraction and workload benchmarking.

---

## Risk 6 — Python becomes architectural dependency

Mitigation:

Python workers sit behind contracts and can be replaced by Rust/native providers where appropriate.

---

## Risk 7 — Context costs grow unpredictably

Mitigation:

Context Assembly Manager and strict token budgets.

---

# 46. Rejected Architectural Patterns

The following are explicitly rejected for Version 1.

## 46.1 Vector-only RAG

Reason:

Insufficient for:

```text
exact metadata
version queries
events
lineage
tables
entities
graph relationships
temporal queries
```

---

## 46.2 Agent-to-database direct access

Reason:

Violates capability isolation and authorization boundaries.

---

## 46.3 Swarm for every request

Reason:

Unnecessary latency and compute cost.

---

## 46.4 Redis-first architecture

Reason:

No distributed volatile state requirement yet.

---

## 46.5 Dedicated graph database by default

Reason:

Insufficient workload evidence.

---

## 46.6 Generated artifact outside repository

Reason:

Breaks reuse, lineage, search, memory, and project continuity.

---

## 46.7 Parser-specific downstream contracts

Reason:

Creates permanent coupling to parser technology.

---

## 46.8 Full artifact regeneration for every edit

Reason:

Expensive, layout-destructive, and inconsistent with GPT-like iterative editing.

---

# 47. Implementation Boundaries

Recommended Rust workspace:

```text
brahmios/
│
├── apps/
│   ├── server/
│   ├── cli/
│   └── web/
│
├── crates/
│   ├── core-types/
│   ├── auth/
│   ├── workspace/
│   ├── usdm/
│   ├── repository/
│   ├── parser-api/
│   ├── knowledge/
│   ├── graph/
│   ├── memory/
│   ├── context/
│   ├── router/
│   ├── agent-runtime/
│   ├── swarm/
│   ├── capability/
│   ├── mcp-host/
│   ├── models/
│   ├── artifacts/
│   ├── events/
│   ├── lineage/
│   ├── workflow/
│   ├── pipelines/
│   └── observability/
│
├── workers/
│   ├── parser-python/
│   ├── model-python/
│   ├── image/
│   ├── video/
│   └── voice/
│
├── docs/
│   ├── architecture/
│   └── adr/
│
└── Cargo.toml
```

---

# 48. Canonical End-to-End Execution Example

User asks:

> Compare our last three DOT submissions, validate drone endurance claims against the current technical specification, and create a two-page executive PDF.

Execution:

```text
User
  ↓
Task Router
  ↓
SWARM
  ↓
Swarm Coordinator
  ↓
Dynamic DAG

Submission Research Agent
       ↓
Event MCP
       ↓
last 3 submitted artifacts

Technical Verification Agent
       ↓
Knowledge MCP
       ↓
canonical Drone Endurance Knowledge Object

Comparison Agent
       ↓
Evidence packages
       ↓
conflict detected

Lineage Agent
       ↓
Lineage MCP
       ↓
affected derived artifacts

Artifact Agent
       ↓
Artifact MCP
       ↓
2-page PDF

PDF
       ↓
new USDM Object
       ↓
lineage
events
search indexing
```

---

# 49. Architectural Revisit Triggers

This ADR should be revisited if any of the following become true.

## Identity

- enterprise SSO becomes mandatory,
- multi-organization federation is required.

## Volatile State

- more than one control-plane process owns active sessions,
- distributed failover is required.

## Vector Infrastructure

- Qdrant cannot meet required scale, locality, or multimodal indexing needs.

## Graph Infrastructure

- relationship traversal becomes a dominant workload,
- recursive SQL becomes a bottleneck.

## Agent Runtime

- dynamic swarms create unacceptable latency/cost,
- deterministic workflows outperform agent decomposition for major use cases.

## Model Infrastructure

- local model scheduling becomes GPU-bound across multiple workers,
- model routing requires distributed inference.

## Artifact System

- collaborative real-time editing requires CRDT/OT architecture,
- artifact formats expand substantially beyond the initial generation model.

## Cloud

- multi-region deployments or tenant-isolated compute become requirements.

---

# 50. Approval

This ADR establishes the Version 1 architectural baseline for BrahmiOS.

Implementation details may evolve, but changes that violate these foundational decisions should require:

1. a new ADR,
2. rationale,
3. impact analysis,
4. migration strategy,
5. explicit supersession of the affected decision.

---

# 51. Final Architectural Principle

The architecture is designed around a circular knowledge lifecycle:

```text
SOURCE
  ↓
UNDERSTAND
  ↓
USDM
  ↓
KNOWLEDGE
  ↓
MEMORY
  ↓
REASON
  ↓
CREATE
  ↓
NEW ARTIFACT
  ↓
LINEAGE + EVENTS
  ↓
USDM
  ↓
SEARCH / REUSE / CREATE AGAIN
```

BrahmiOS is therefore not a document repository, a RAG engine, an agent framework, or a content generator in isolation.

It is intended to become a **local-first multimodal AI project operating system in which enterprise knowledge can be understood, reasoned over, transformed, generated, versioned, and continuously reused**.
