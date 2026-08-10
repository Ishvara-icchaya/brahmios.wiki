# Consolidated Platform Architecture + Rust Interface Specification
## Version 1.0

**Project:** BrahmiOS
**Purpose:** The Enterprise Multimodal AI Operating System
**Architecture Style:** Rust-first control plane with heterogeneous AI/model workers  
**Primary Deployment Target:** On-premise, single-node initially; cloud/distributed capable by design  
**Canonical Knowledge Contract:** USDM — Universal Semantic Document Model  
**Status:** Architecture Baseline v1  
**Date:** 2026-08-10

---

# 1. Executive Summary

This specification defines the Version 1 architecture for a **local multimodal AI project operating system**.

The platform is intended to allow users to:

- Belong to an organization.
- Access one or more authorized projects.
- Upload heterogeneous project content:
  - PDF
  - DOCX
  - PPTX
  - spreadsheets
  - images
  - audio
  - short videos
- Convert all content into a common semantic representation.
- Query project knowledge using robust, hybrid retrieval rather than simple vector search.
- Maintain short-, middle-, and long-term memory.
- Manage finite model context windows using a token-aware context assembly layer.
- Dynamically route user tasks to:
  - direct deterministic execution,
  - a single specialized agent,
  - or a coordinated swarm.
- Expose all platform capabilities through an MCP-oriented capability layer.
- Generate new multimodal artifacts from existing knowledge:
  - text,
  - images,
  - PDFs,
  - short videos.
- Continue editing those artifacts conversationally in a GPT-like loop.
- Preserve lineage, provenance, versioning, submission history, production states, and frozen versions.
- Support local voice interaction.
- Remain deployable on a single workstation initially while preserving a migration path to distributed on-prem and cloud infrastructure.

The system is deliberately designed as a **Rust-first operating system for AI**, rather than as a Python application with selected Rust extensions.

Python remains available as an execution provider for capabilities where its AI ecosystem is materially stronger, including:

- document understanding,
- model experimentation,
- model training,
- image/video generation,
- specialized multimodal processing.

Rust owns:

- system lifecycle,
- task routing,
- project authorization,
- orchestration,
- MCP hosting,
- agent/swarm execution,
- memory coordination,
- context management,
- repository access,
- eventing,
- lineage,
- workflow control,
- observability,
- security boundaries.

---

# 2. Core Architectural Principle

The platform follows this fundamental rule:

> **Rust owns the operating system. Models and parsers are interchangeable capability providers.**

The system is therefore organized around stable contracts.

```text
Users
  ↓
Project Workspace
  ↓
Task Router
  ↓
Direct / Single Agent / Swarm
  ↓
Capability Gateway
  ↓
MCP / Native Capabilities
  ↓
Repository / Parser / Knowledge / Memory / Artifact / Model
  ↓
USDM + Persistent Stores
```

The architecture intentionally avoids direct coupling between agents and physical infrastructure.

Agents do **not** directly know about:

- PostgreSQL schemas
- Qdrant collections
- file-system paths
- Python libraries
- REST clients
- object-store internals
- container registries
- model runtime details

Agents consume capabilities.

---

# 3. Functional Architecture

The platform is organized into eight primary functional subsystems.

```text
1. Organization / Project Workspace
2. Universal Multimodal Repository
3. Universal Parser / Understanding Engine
4. Knowledge & Retrieval Engine
5. Memory Fabric
6. Context Assembly & Budget Manager
7. Agent / Swarm + MCP Fabric
8. Generative Workspace / Artifact Studio
```

These are supported by additional cross-cutting capabilities:

```text
- Model Fabric
- Event / Lineage Fabric
- Workflow Fabric
- Collaboration Fabric
- Training / Evaluation / Optimization Fabric
- Voice Interaction
- Security / Authorization
- Observability
```

---

# 4. Organization / Project Workspace

## 4.1 Purpose

The workspace provides the minimum hierarchy required to isolate knowledge and project access.

The architecture intentionally avoids a heavyweight identity platform in Version 1.

```text
ORGANIZATION
    │
    ├── USER
    │
    └── PROJECT
```

A user:

- belongs to an organization,
- can access assigned projects,
- may access all organization projects if granted an administrator role.

Authentication is deliberately separated from authorization so that local passwords can later be replaced by:

- Google OAuth / OIDC
- Azure AD
- Okta
- SAML
- enterprise SSO

without changing project authorization.

---

## 4.2 Bootstrap Organization Data

### `organizations.csv`

```csv
organization_id,organization_name,status
ORG001,Acme Corporation,active
ORG002,Demo Organization,active
```

### `organization_users.csv`

```csv
organization_id,user_id,email,display_name,role,status
ORG001,U001,john@acme.com,John Smith,admin,active
ORG001,U002,mary@acme.com,Mary Jones,user,active
ORG002,U003,david@demo.com,David Lee,admin,active
```

The CSV files are bootstrap/configuration inputs.

Dynamic project information should be stored in PostgreSQL.

---

## 4.3 Local Password Storage

Passwords must never be stored in the CSV files.

Local credentials should be stored using a cryptographic password hash such as Argon2id.

Example local credential table:

```sql
CREATE TABLE credentials (
    user_id TEXT PRIMARY KEY,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Example:

```text
U001
$argon2id$v=19$...
```

---

## 4.4 Project Authorization

```sql
CREATE TABLE projects (
    project_id UUID PRIMARY KEY,
    organization_id TEXT NOT NULL,
    project_name TEXT NOT NULL,
    created_by TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE project_users (
    project_id UUID NOT NULL,
    user_id TEXT NOT NULL,
    role TEXT NOT NULL,
    PRIMARY KEY (project_id, user_id)
);
```

Suggested project roles:

```text
owner
member
viewer
```

Organization administrators may optionally inherit access to all projects.

---

## 4.5 Authorization Rule

Authorization must happen **before retrieval**, not after.

```text
User
  ↓
Organization Membership
  ↓
Project Authorization
  ↓
Knowledge / Object / Memory Access
```

Every downstream request should receive an authorization context.

```rust
pub struct AccessContext {
    pub organization_id: OrganizationId,
    pub user_id: UserId,
    pub authorized_project_ids: Vec<ProjectId>,
    pub organization_role: OrganizationRole,
}
```

---

# 5. Universal Multimodal Repository

## 5.1 Purpose

The repository stores every source and generated asset as a project knowledge object.

Supported inputs include:

```text
PDF
DOCX
PPTX
XLSX
Images
Audio
Video
Website
Generated Text
Generated Image
Generated PDF
Generated Video
Generated Audio
```

Original binary assets remain authoritative.

Derived semantic knowledge is represented through USDM.

---

## 5.2 Storage Principle

```text
USDM = canonical logical representation

PostgreSQL = durable structured state

Qdrant = derived semantic search indexes

Object Store = original and generated binary assets

Graph Repository = semantic graph / lineage traversal
```

The application must never treat Qdrant as the source of truth.

---

# 6. USDM — Universal Semantic Document Model

## 6.1 Role

USDM is the platform's shared knowledge ABI.

The foundational principle is:

> Every piece of knowledge is an Object. Every meaningful part of that Object is an Element. Every Element or Object may have multiple Representations. Objects and Elements may be connected through Relationships and Lineage. Search operates over derived SearchDocuments, not arbitrary parser output.

USDM is shared across:

- parsing,
- storage,
- search,
- memory,
- agents,
- artifact generation,
- lineage,
- collaboration,
- training,
- enrichment.

---

## 6.2 Core Structural Hierarchy

The structural hierarchy remains intentionally simple.

```text
ORGANIZATION
    ↓
PROJECT
    ↓
OBJECT
    ↓
ELEMENT
    ↓
ELEMENT
```

Elements retain parent-child structure for physical/logical containment.

Arbitrary semantic graph relationships are **not** embedded into the Element hierarchy.

This prevents expensive dependency maintenance.

---

## 6.3 Stable USDM URI

Every addressable object should receive a stable platform URI.

Examples:

```text
usdm://acme/apollo/object/01JXYZ...
usdm://acme/apollo/object/01JXYZ.../element/01KABC...
usdm://acme/apollo/entity/gdot
usdm://acme/apollo/knowledge/drone-endurance
usdm://acme/apollo/artifact/dot-proposal/v4
```

Database IDs may remain UUID/ULID values.

The URI becomes the portable cross-system identity.

```rust
pub struct UsdmIdentity {
    pub id: uuid::Uuid,
    pub uri: UsdmUri,
}
```

Stable URIs enable:

- lineage,
- MCP resources,
- external references,
- image reuse,
- asset inheritance,
- graph traversal,
- artifact composition,
- duplication avoidance.

---

## 6.4 Object

```rust
pub struct UsdmObject {
    pub id: ObjectId,
    pub uri: UsdmUri,

    pub organization_id: OrganizationId,
    pub project_id: ProjectId,

    pub object_type: ObjectType,

    pub name: String,
    pub description: Option<String>,

    pub source: SourceDescriptor,

    pub version: ObjectVersion,
    pub lifecycle: ArtifactLifecycle,
    pub frozen: bool,

    pub root_element_id: Option<ElementId>,

    pub metadata: ObjectMetadata,
    pub semantic_tags: Vec<SemanticTag>,

    pub lineage: Vec<LineageEdge>,

    pub permissions: AccessDescriptor,

    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,

    pub schema_version: String,
}
```

---

## 6.5 Object Type

```rust
pub enum ObjectType {
    Document,
    Presentation,
    Spreadsheet,
    Image,
    Video,
    Audio,
    Website,

    GeneratedText,
    GeneratedDocument,
    GeneratedPresentation,
    GeneratedImage,
    GeneratedVideo,
    GeneratedAudio,

    Dataset,
    Unknown,
}
```

Physical format and semantic type remain separate.

Example:

```text
ObjectType = Document
mime_type = application/pdf
```

---

## 6.6 Element

```rust
pub struct UsdmElement {
    pub id: ElementId,
    pub uri: UsdmUri,

    pub object_id: ObjectId,

    pub parent_id: Option<ElementId>,
    pub children: Vec<ElementId>,

    pub element_type: ElementType,
    pub order: Option<u32>,

    pub localization: Option<Localization>,

    pub representations: Vec<RepresentationId>,

    pub metadata: ElementMetadata,
    pub semantic_tags: Vec<SemanticTag>,

    pub confidence: Option<f32>,
    pub created_at: DateTime<Utc>,
}
```

---

## 6.7 Representation

Representations are not forced to belong to exactly one Element.

```rust
pub enum RepresentationOwner {
    Object(ObjectId),
    Element(ElementId),
    KnowledgeObject(KnowledgeObjectId),
    Composite,
}

pub struct UsdmRepresentation {
    pub id: RepresentationId,
    pub uri: UsdmUri,

    pub owner: RepresentationOwner,

    pub representation_type: RepresentationType,
    pub payload: RepresentationPayload,

    pub sources: Vec<SourceReference>,

    pub model_info: Option<ModelDescriptor>,
    pub confidence: Option<f32>,

    pub generated_at: DateTime<Utc>,
}
```

This allows one summary or representation to be derived from multiple elements.

---

# 7. Semantic Layer

The semantic layer sits above the physical Element hierarchy.

```text
ENTITY
   ↓
KNOWLEDGE OBJECT
   ↓
RELATIONSHIPS
   ↓
SEMANTIC TAGS
```

---

## 7.1 Entity

An Entity represents a canonical real-world or conceptual thing.

```rust
pub struct Entity {
    pub id: EntityId,
    pub uri: UsdmUri,

    pub organization_id: OrganizationId,
    pub project_id: Option<ProjectId>,

    pub entity_type: EntityType,

    pub canonical_name: String,
    pub aliases: Vec<String>,

    pub semantic_tags: Vec<SemanticTag>,

    pub attributes: HashMap<String, AttributeValue>,
}
```

Possible entity types:

```text
Person
Organization
Location
Product
Technology
Agency
Regulation
Asset
Concept
Unknown
```

Entity creation should use a promotion lifecycle:

```text
Detected Mention
    ↓
Candidate Entity
    ↓
Resolved / Confirmed
    ↓
Canonical Entity
```

This prevents uncontrolled graph growth.

---

## 7.2 Knowledge Object

Knowledge Objects represent canonical project knowledge above source documents.

Example:

```text
Entity:
Apollo Drone

Knowledge Objects:
- Apollo Endurance
- Apollo Maximum Speed
- Apollo Deployment Architecture
- Apollo Pricing
- Apollo DOT Positioning
```

```rust
pub struct KnowledgeObject {
    pub id: KnowledgeObjectId,
    pub uri: UsdmUri,

    pub organization_id: OrganizationId,
    pub project_id: ProjectId,

    pub name: String,
    pub description: Option<String>,

    pub knowledge_type: KnowledgeType,

    pub values: Vec<KnowledgeValue>,
    pub evidence: Vec<EvidenceReference>,

    pub semantic_tags: Vec<SemanticTag>,

    pub temporal_context: Option<TemporalContext>,

    pub status: KnowledgeStatus,

    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}
```

---

## 7.3 Temporal Context

Temporal context is optional and should not contaminate every entity.

```rust
pub struct TemporalContext {
    pub kind: TemporalKind,
    pub timestamp: Option<DateTime<Utc>>,
    pub interval: Option<TimeInterval>,
    pub confidence: Option<f32>,
}
```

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

Older values do not need explicit end dates unless the source itself defines them.

---

## 7.4 Semantic Tags

```rust
pub struct SemanticTag {
    pub namespace: Option<String>,
    pub value: String,
    pub source: TagSource,
    pub confidence: Option<f32>,
}
```

Examples:

```text
#dot
#drone
#proposal

domain:transportation
asset:drone
use_case:incident_verification
region:georgia
```

Tag sources:

```text
User
Parser
Model
Agent
Rule
Imported
```

---

# 8. Events, Artifact Lifecycle, and Freeze

## 8.1 Event Model

Events capture what happened.

```rust
pub struct UsdmEvent {
    pub id: EventId,
    pub uri: UsdmUri,

    pub organization_id: OrganizationId,
    pub project_id: ProjectId,

    pub event_type: EventType,

    pub actor: Option<ActorReference>,
    pub subjects: Vec<NodeReference>,

    pub timestamp: DateTime<Utc>,

    pub metadata: EventMetadata,
}
```

Possible events:

```text
Created
Uploaded
Modified
Generated
Reviewed
Approved
Rejected
Submitted
Published
Productionalized
Frozen
Superseded
Archived

ParserExecuted
EnrichmentExecuted
ModelFineTuned
WorkflowExecuted
AgentExecuted
```

This enables deterministic queries such as:

```text
Show me all artifacts submitted to DOT.
Show me the production version submitted to RTA.
Show me the latest frozen proposal.
```

---

## 8.2 Artifact Lifecycle

```rust
pub enum ArtifactLifecycle {
    Draft,
    Review,
    Approved,
    Production,
    Archived,
}
```

`frozen` is separate.

Example:

```text
v1 Draft
v2 Draft
v3 Approved
v4 Production + Frozen
v5 Draft
```

Therefore:

```text
latest version != current production version != submitted version
```

---

# 9. Universal Parser / Understanding Engine

## 9.1 Purpose

The parser is intended to be a platform differentiator.

The goal is not merely to parse files.

The goal is:

> Convert heterogeneous physical information into a normalized semantic representation.

---

## 9.2 Parsing vs Enrichment

```text
Parsing:
"What physically exists?"

Enrichment:
"What does it mean?"
```

Examples:

```text
PDF parser:
- page
- paragraph
- table
- image

Enrichment:
- OCR
- entity detection
- captioning
- VLM interpretation
- object detection
- embeddings
```

Objects can be re-enriched without reparsing the original asset.

---

## 9.3 Parser Contract

```rust
#[async_trait]
pub trait Parser: Send + Sync {
    async fn parse(
        &self,
        request: ParseRequest,
    ) -> Result<ParseResult, ParserError>;
}
```

```rust
pub struct ParseRequest {
    pub organization_id: OrganizationId,
    pub project_id: ProjectId,

    pub source: AssetReference,

    pub parser_hint: Option<String>,

    pub options: ParseOptions,
}
```

```rust
pub struct ParseResult {
    pub object: UsdmObject,

    pub elements: Vec<UsdmElement>,

    pub representations: Vec<UsdmRepresentation>,

    pub relationships: Vec<UsdmRelationship>,

    pub warnings: Vec<ParserWarning>,
}
```

---

## 9.4 Parser Providers

The parser contract can be implemented by multiple providers.

```text
Docling
FFmpeg
Whisper
OCR
VLM
YOLO
DETR
RF-DETR
Grounding Models
Custom Rust parser
Future commercial parser
```

These are implementation details.

USDM remains the output contract.

---

# 10. Knowledge & Retrieval Engine

## 10.1 Purpose

The Knowledge & Retrieval Engine transforms an authorized multimodal query into ranked, evidence-backed knowledge.

It is **not simply RAG**.

It supports:

```text
Metadata retrieval
Keyword / BM25
Dense vector search
Sparse vector search
Visual / multimodal retrieval
Structured table retrieval
Entity retrieval
Knowledge Object retrieval
Graph retrieval
Lineage retrieval
Event retrieval
Temporal retrieval
```

---

## 10.2 SearchDocument

SearchDocument replaces the earlier SearchProjection concept.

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

SearchDocuments are derived.

USDM remains canonical.

---

## 10.3 Knowledge Query

```rust
pub struct KnowledgeQuery {
    pub access: AccessContext,

    pub input: QueryInput,

    pub scope: QueryScope,

    pub intent: QueryIntent,

    pub constraints: QueryConstraints,

    pub token_budget: Option<u32>,
}
```

```rust
pub enum QueryInput {
    Text(String),
    Voice(AudioReference),
    Image(AssetReference),
    Multimodal(Vec<QueryPart>),
}
```

---

## 10.4 Retrieval Planning

```rust
pub struct SearchPlan {
    pub operations: Vec<SearchOperation>,
    pub reasoning_mode: ReasoningMode,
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
    Lineage,
    Event,
    Temporal,
}
```

---

## 10.5 Metadata-First Filtering

Hard filters execute before semantic search.

Example:

```json
{
  "organization_id": "ORG001",
  "project_ids": ["P001", "P002"],
  "object_types": ["Presentation", "Document"],
  "artifact_lifecycle": ["Production", "Approved"],
  "semantic_tags": ["domain:transportation"],
  "event_type": "Submitted"
}
```

Then semantic retrieval executes only within that filtered search space.

---

## 10.6 Candidate Fusion

```rust
#[async_trait]
pub trait ResultFusion: Send + Sync {
    async fn fuse(
        &self,
        sets: Vec<RetrievalSet>,
    ) -> Result<Vec<RetrievalCandidate>, RetrievalError>;
}
```

Supported strategies:

```text
Reciprocal Rank Fusion
Weighted Fusion
Learned Fusion
```

---

## 10.7 Reranking

```text
Candidate retrieval
      ↓
Fusion
      ↓
Reranking
      ↓
Semantic deduplication
      ↓
Evidence grouping
```

The reranker is supplied through the Model Fabric.

---

## 10.8 Evidence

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

---

## 10.9 Answerability

The Retrieval Engine returns evidence and answerability.

It does not make routing decisions.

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
    pub answerability: Answerability,
    pub conflicts: Vec<EvidenceConflict>,
    pub missing_information: Vec<InformationGap>,
}
```

---

# 11. Knowledge Graph

## 11.1 Logical Graph

The knowledge graph is first-class logically.

Physical storage remains abstracted.

Graph nodes may include:

```text
Object
Entity
KnowledgeObject
Event
Lineage
```

Elements remain structurally hierarchical.

---

## 11.2 Graph Repository Contract

```rust
#[async_trait]
pub trait KnowledgeGraphRepository: Send + Sync {
    async fn neighbors(
        &self,
        node: UsdmUri,
        filter: GraphFilter,
    ) -> Result<Vec<GraphEdge>, GraphError>;

    async fn traverse(
        &self,
        start: UsdmUri,
        query: TraversalQuery,
    ) -> Result<TraversalResult, GraphError>;

    async fn find_paths(
        &self,
        source: UsdmUri,
        target: UsdmUri,
    ) -> Result<Vec<GraphPath>, GraphError>;
}
```

Possible implementations:

```text
PostgreSQL adjacency tables
Apache AGE
Neo4j
Future distributed graph engine
```

The platform should benchmark these using actual USDM workload before committing permanently.

---

# 12. Memory Fabric

## 12.1 Final Memory Classes

```text
1. Session Memory
2. Agent Working Memory
3. Semantic / Middle-Term Memory
4. Durable / Long-Term Memory
5. Event History
```

Event History is referenced by memory but is not itself memory.

---

## 12.2 Session Memory

Technology:

```text
Rust process memory
```

No Redis in Version 1.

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

Recommended structure:

```text
Arc<DashMap<SessionId, SessionMemory>>
```

---

## 12.3 Agent Working Memory

```rust
pub struct WorkingMemory {
    pub task_id: TaskId,

    pub plan: ExecutionPlan,

    pub completed_steps: Vec<StepResult>,
    pub pending_steps: Vec<ExecutionStep>,

    pub evidence: Vec<EvidenceReference>,
    pub intermediate_results: Vec<IntermediateResult>,
}
```

Working memory is temporary unless promoted.

---

## 12.4 Semantic Memory

Persistent metadata lives in PostgreSQL.

Semantic index lives in Qdrant.

```rust
pub struct SemanticMemory {
    pub id: MemoryId,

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
}
```

---

## 12.5 Durable Memory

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

Suggested durable memory types:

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

## 12.6 Memory Promotion

```text
Session / Working
      ↓
Semantic Memory
      ↓
Durable Memory
      ↓
Knowledge Object
```

Promotion must not be automatic merely because something was mentioned once.

---

## 12.7 Volatile Memory Abstraction

Redis remains optional for future distributed deployments.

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

Implementations:

```text
InMemoryVolatileStore   ← Version 1
RedisVolatileStore      ← future
```

---

# 13. Context Assembly & Budget Manager

## 13.1 Governing Principle

> Treat the context window like managed dynamic RAM.

The Context Manager reserves critical token regions first, computes residual capacity, and admits history, memory, knowledge, multimodal inputs, and agent evidence only within the residual budget.

---

## 13.2 Heap Layout

```text
┌──────────────────────────────────────────────┐
│ SYSTEM / IMMUTABLE                          │
│ System instructions                         │
│ Security                                    │
│ Agent role                                  │
│ Rolling project summary                     │
├──────────────────────────────────────────────┤
│ MANAGED CONTEXT                             │
│ Memory                                      │
│ History                                     │
│ Knowledge evidence                          │
│ MCP results                                 │
│ Agent evidence                              │
├──────────────────────────────────────────────┤
│ ACTIVE INPUT                                │
│ Current user message                        │
│ Current attachments                         │
├──────────────────────────────────────────────┤
│ RESERVED OUTPUT                             │
│ Generation budget                           │
└──────────────────────────────────────────────┘
```

---

## 13.3 Residual Calculation

```text
Residual =
Model Context Limit
- System Tokens
- Active Input Tokens
- Multimodal Cost
- Output Reserve
```

```rust
pub struct ContextBudget {
    pub model_context_limit: u32,

    pub system_tokens: u32,
    pub active_input_tokens: u32,
    pub modality_tokens: u32,
    pub output_reserve_tokens: u32,

    pub residual_tokens: u32,
}
```

---

## 13.4 Model Context Profile

Multimodal costs are model-specific.

```rust
pub struct ModelContextProfile {
    pub max_context_tokens: u32,
    pub preferred_output_reserve: u32,

    pub image_cost_policy: ImageCostPolicy,
    pub audio_cost_policy: AudioCostPolicy,
    pub video_cost_policy: VideoCostPolicy,

    pub tokenizer_id: String,
}
```

---

## 13.5 Reverse History Eviction

History is evaluated newest to oldest.

Conversation turns should generally remain atomic.

```rust
pub struct ConversationTurn {
    pub user: Message,
    pub assistant: Option<Message>,
    pub tool_events: Vec<ToolEvent>,
}
```

Older turns are evicted when the history budget is exhausted.

---

## 13.6 Rolling Summary Compaction

When residual history budget drops below a configurable threshold, evicted content is compacted.

```rust
pub struct HistoryCompactionPolicy {
    pub trigger_ratio: f32,
    pub target_ratio: f32,
    pub max_summary_tokens: u32,
}
```

The internally maintained summary should remain structured.

```rust
pub struct ConversationSummary {
    pub goals: Vec<String>,
    pub decisions: Vec<String>,
    pub constraints: Vec<String>,
    pub active_topics: Vec<String>,
    pub unresolved_items: Vec<String>,
    pub referenced_entities: Vec<EntityId>,
    pub source_turns: Vec<TurnId>,
}
```

---

## 13.7 Dynamic RAG Throttle

Retrieval receives a **token budget**, not merely `top_k`.

```rust
pub struct RetrievalCandidate {
    pub evidence: Evidence,
    pub relevance: f32,
    pub estimated_tokens: u32,
    pub information_density: Option<f32>,
}
```

The Context Manager packs evidence to maximize:

```text
relevance
+ diversity
+ information density
```

subject to residual capacity.

---

## 13.8 Payload Stripping

Rich internal metadata should not automatically enter model context.

Example fields commonly stripped:

```text
internal UUIDs
database IDs
Qdrant point IDs
file-system paths
parser debugging fields
CSS
layout internals
styling metadata
```

Prompt projection:

```rust
pub struct PromptEvidence {
    pub label: String,
    pub content: String,
    pub citation_handle: CitationHandle,
    pub relevant_attributes: Vec<(String, String)>,
}
```

---

## 13.9 Semantic Partial Truncation

Truncation priority:

```text
Full Element
    ↓
Sentence boundary
    ↓
Clause / semantic boundary
    ↓
Whole table rows / list items / transcript segments
    ↓
Raw token clipping as final safety
```

---

## 13.10 Context Assembly Contract

```rust
pub struct ContextAssembly {
    pub model_id: ModelId,

    pub sections: Vec<ContextSection>,

    pub estimated_input_tokens: u32,
    pub reserved_output_tokens: u32,

    pub dropped_items: Vec<DroppedContextItem>,
    pub compressed_items: Vec<CompressedContextItem>,
}
```

The system must preserve observability of:

```text
what was retrieved
what was dropped
what was compressed
what was truncated
what actually reached the model
```

---

# 14. Agent / Swarm + MCP Fabric

## 14.1 Execution Modes

```rust
pub enum ExecutionMode {
    Direct,
    SingleAgent,
    Swarm,
}
```

---

## 14.2 Task Router

The Task Router minimizes cost and latency.

### Direct Path

Used for:

```text
deterministic retrieval
simple transformations
bounded LLM synthesis
single MCP calls
```

Example:

```text
"What is the drone speed?"
```

---

### Single Agent Path

Used for isolated tasks that require a reasoning/tool loop but no collaboration.

Example:

```text
"Summarize this PDF and identify the three biggest risks."
```

---

### Swarm Path

Used for:

```text
multi-domain work
parallelizable subtasks
cross-validation
conflict resolution
deep lineage
multi-artifact synthesis
```

Example:

```text
Compare DOT, police, and university submissions,
validate technical claims against current specs,
and identify production artifacts requiring updates.
```

---

## 14.3 Router Decision

```rust
pub struct RoutingDecision {
    pub mode: ExecutionMode,

    pub complexity: f32,
    pub ambiguity: f32,
    pub parallelism: f32,
    pub verification_need: f32,

    pub required_capabilities: Vec<CapabilityId>,
}
```

---

## 14.4 Escalation

Execution may escalate.

```text
Direct
  ↓ insufficient
Single Agent
  ↓ conflicting / multi-domain
Swarm
```

Perfect routing is not required at the first step.

---

# 15. Swarm Coordinator

## 15.1 Purpose

The Swarm Coordinator owns:

```text
strategy
task decomposition
dependency analysis
parallelization
agent spawning
budget control
completion criteria
verification criteria
dynamic DAG expansion
```

---

## 15.2 Dynamic Task DAG

Example:

```text
T1 Find DOT artifacts ─┐
                       ├── T3 Extract claims ─┐
T2 Find university ────┘                     │
                                             ├── T5 Compare
T4 Retrieve canonical technical facts ───────┘
                                                   ↓
                                              T6 Lineage
                                                   ↓
                                              T7 Report
```

---

## 15.3 Agent Instance

Agents are generic runtime instances.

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

Do not create permanent code classes such as:

```text
DotAgent
UniversityAgent
PdfAgent
```

unless a stable product requirement later justifies them.

---

## 15.4 Agent Result

Agents communicate through structured results.

They do not conduct uncontrolled peer-to-peer chat.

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

---

# 16. Capability Gateway

## 16.1 Purpose

The Capability Gateway forms the abstraction and security boundary between agents and execution providers.

Responsibilities:

```text
Capability discovery
Authorization
Capability permissions
Tool policy
Schema validation
Risk classification
Budget enforcement
Rate limiting
Audit
Invocation routing
```

```rust
#[async_trait]
pub trait CapabilityGateway: Send + Sync {
    async fn discover(
        &self,
        context: CapabilityContext,
    ) -> Result<Vec<Capability>, CapabilityError>;

    async fn invoke(
        &self,
        request: CapabilityRequest,
    ) -> Result<CapabilityResult, CapabilityError>;
}
```

A capability may be implemented by:

```text
Native Rust
Local MCP
Remote MCP
Python worker
External REST service
```

Agents do not know which implementation was used.

---

# 17. MCP Host and Capability Fabric

## 17.1 Role

MCP is the standardized capability protocol.

The Agent Fabric owns orchestration state.

MCP servers are deterministic by default.

```text
Agent
  ↓
Capability Gateway
  ↓
MCP Host
  ↓
MCP Server
```

---

## 17.2 Logical MCP Domains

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

These are logical domains and may initially run in one process.

---

# 18. Repository MCP

Repository MCP owns canonical object access.

Capabilities:

```text
repository.find_objects
repository.get_object
repository.get_element
repository.get_representation
repository.get_version
repository.get_production_version

repository.render_page
repository.render_slide
repository.extract_region
repository.extract_video_segment
```

USDM URIs should be exposed naturally as MCP resources.

---

# 19. Parser MCP

Capabilities:

```text
parser.parse
parser.enrich
parser.extract_text
parser.ocr
parser.analyze_image
parser.transcribe_audio
parser.analyze_video
parser.detect_objects
parser.extract_tables
```

All outputs normalize into USDM.

---

# 20. Knowledge MCP

Capabilities:

```text
knowledge.search
knowledge.search_multimodal

knowledge.resolve_entity
knowledge.get_entity

knowledge.get_knowledge_object
knowledge.compare_knowledge

knowledge.related
knowledge.graph_query

knowledge.retrieve_evidence
knowledge.answerability
```

---

# 21. Memory MCP

Capabilities:

```text
memory.retrieve
memory.store_candidate
memory.promote
memory.invalidate

memory.get_project_rules
memory.get_user_preferences
```

Agents should not directly manipulate Qdrant or PostgreSQL memory tables.

---

# 22. Event / Lineage MCP

Capabilities:

```text
event.search
event.timeline
event.get_submissions
event.get_approvals

lineage.parents
lineage.children
lineage.descendants
lineage.impact
lineage.compare_versions
```

---

# 23. Model MCP

Expose capability rather than implementation.

```text
model.generate_text
model.generate_embedding
model.rerank
model.analyze_image
model.transcribe
model.synthesize_voice
model.generate_image
model.generate_video
```

Model Fabric decides whether execution uses:

```text
Candle
Burn
llama.cpp
ONNX
Python
PyTorch
Diffusers
Whisper
future local model runtime
cloud provider
```

---

# 24. Artifact MCP

Artifact MCP is a first-class product capability.

```text
artifact.create_text
artifact.edit_text

artifact.create_image
artifact.edit_image
artifact.compose_image

artifact.create_pdf
artifact.edit_pdf
artifact.render_pdf

artifact.create_video
artifact.edit_video
artifact.render_video

artifact.get_version
artifact.compare_versions

artifact.freeze
artifact.productionalize
artifact.publish
```

---

# 25. Tool Risk Classification

```text
READ
WRITE
EXTERNAL_EFFECT
IRREVERSIBLE
```

Examples:

```text
knowledge.search             READ
memory.store_candidate       WRITE
artifact.create_draft        WRITE
artifact.productionalize     HIGH-IMPACT WRITE
email.send                   EXTERNAL_EFFECT
project.delete               IRREVERSIBLE
```

Policy can require explicit human approval for higher-risk actions.

---

# 26. Swarm Budgets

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

Each agent receives an independent context budget.

Agents return compact Evidence Packages rather than entire transcripts.

---

# 27. Execution Events

Swarm execution emits Events.

Examples:

```text
TaskCreated
AgentSpawned
ToolInvoked
EvidenceFound
ConflictDetected
ArtifactGenerated
ApprovalRequested
TaskCompleted
```

The platform stores execution state and results, not hidden model chain-of-thought.

---

# 28. Generative Workspace / Artifact Studio

## 28.1 Governing Principle

The platform is not merely a retrieval system.

It must behave like a project-aware GPT workspace.

```text
Upload
  ↓
Understand
  ↓
Discuss
  ↓
Create
  ↓
Modify
  ↓
Create Again
  ↓
Reuse
  ↓
Version
  ↓
Freeze / Productionalize
```

---

## 28.2 First-Class Output Classes

Version 1 defines four primary generated artifact classes:

```text
TEXT
IMAGE
PDF
SHORT VIDEO
```

---

# 29. Unified Artifact Specification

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

The LLM or agent swarm determines **what** should be created.

A renderer/generator determines **how** it is physically created.

---

# 30. Text Generation

```text
Knowledge
+ Memory
+ Sources
    ↓
Content Planner
    ↓
Structured Draft
    ↓
Review / Rewrite
    ↓
Text Artifact
    ↓
USDM
```

---

# 31. Image Generation

```text
Source Images
+ Project Knowledge
    ↓
Visual Planner
    ↓
Prompt / Composition Spec
    ↓
Generation or Edit Model
    ↓
Generated Image
    ↓
USDM + Lineage
```

Example lineage:

```text
Image C
  DERIVED_FROM Image A
  USES Region from Image B
  GENERATED_FOR Proposal v4
```

---

# 32. PDF Generation

PDF should be treated as a rendered output, not the canonical content model.

```text
ArtifactSpec
  ↓
Document Layout Model
  ↓
PDF Renderer
  ↓
PDF Object
```

Example internal specification:

```json
{
  "artifact_type": "Pdf",
  "title": "DOT Incident Response Overview",
  "sections": [
    {
      "type": "cover",
      "title": "Autonomous Incident Response"
    },
    {
      "type": "content",
      "heading": "Operational Challenge",
      "body": [
        "Slow incident verification",
        "Responder safety",
        "Traffic impact"
      ],
      "image_uri": "usdm://acme/apollo/object/image-123"
    }
  ]
}
```

---

# 33. Short Video Generation

Short video should be modeled as composition.

```text
Project Knowledge
      ↓
Video Planner
      ↓
Storyboard
      ↓
Scenes
 ├── generated image/video
 ├── existing project image
 ├── extracted source clip
 ├── text overlay
 └── transition
      ↓
Narration Script
      ↓
Voice Synthesis
      ↓
Subtitles
      ↓
Video Renderer / FFmpeg
      ↓
MP4
      ↓
USDM
```

Example:

```json
{
  "artifact_type": "Video",
  "duration_seconds": 45,
  "format": "mp4",
  "scenes": [
    {
      "start": 0,
      "duration": 7,
      "visual_source": "usdm://acme/apollo/object/image-123",
      "narration": "Traffic incidents require faster verification."
    },
    {
      "start": 7,
      "duration": 8,
      "visual_source": "generated",
      "visual_prompt": "autonomous drone launching from roadside dock",
      "narration": "Autonomous response provides immediate situational awareness."
    }
  ]
}
```

---

# 34. Conversational Artifact Editing

Users should be able to continue naturally:

```text
"Make this less technical."
"Use the image from the DOT deck."
"Replace slide 3."
"Make the opening more dramatic."
"Reduce the video to 30 seconds."
"Freeze this version."
```

The system must maintain:

```text
Current Organization
Current Project
Current Conversation
Current Artifact
Current Artifact Version
Current Element / Selection
```

---

## 34.1 Active Artifact Context

```rust
pub struct ActiveArtifactContext {
    pub artifact_uri: UsdmUri,
    pub version: u32,
    pub active_element: Option<UsdmUri>,
    pub selected_sources: Vec<UsdmUri>,
}
```

---

## 34.2 Artifact Operations

Do not regenerate entire artifacts for minor edits.

```rust
pub enum ArtifactOperationType {
    Replace,
    Insert,
    Delete,
    Move,
    Restyle,
    Regenerate,
}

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
  "artifact_uri": "usdm://acme/apollo/artifact/dot-proposal/v4",
  "target_uri": "usdm://acme/apollo/artifact/dot-proposal/v4/slide/7/title",
  "operation": "Replace",
  "payload": {
    "text": "Autonomous Response for Modern Transportation"
  }
}
```

---

# 35. Generated Artifacts Re-enter USDM

Every generated artifact becomes a new USDM Object.

```text
Existing Objects
    ↓
Agent / Artifact Studio
    ↓
New Artifact
    ↓
USDM Object
    ↓
Elements
Representations
Tags
Version
Events
Lineage
    ↓
Immediately available for:
search
retrieval
generation
comparison
training
reuse
```

---

# 36. Voice Interaction

Voice is a user interaction modality.

```text
Microphone
   ↓
Speech-to-Text
   ↓
Task Router
   ↓
Agent / Retrieval / Artifact
   ↓
Response
   ↓
Text-to-Speech
```

Push-to-talk is a practical initial interaction pattern.

Voice models remain behind Model Fabric.

---

# 37. Model Fabric

## 37.1 Purpose

Model Fabric isolates the platform from specific AI runtimes.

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

Potential providers:

```text
Candle
Burn
llama.cpp
Ollama
ONNX Runtime
PyTorch Python worker
Diffusers
Whisper
future GPU service
cloud APIs
```

---

# 38. Rust / Python Boundary

Rust remains the platform.

Python is an optional compute provider.

```text
                         RUST

Organization / Projects
Authorization
Repository
Knowledge orchestration
Memory manager
Context budgeting
Task router
Agent runtime
Swarm coordinator
Capability gateway
MCP host
Workflow
Events
Lineage
Audit
Artifact orchestration
API / WebSocket


                          │
                    Model / Worker ABI
                          │

        ┌─────────────────┼──────────────────┐
        ▼                 ▼                  ▼

Native Rust          Python Workers      External Models
Candle               PyTorch             Remote MCP
ONNX                 Docling             Cloud APIs
llama.cpp            Diffusers
whisper.cpp          Training
                     Video models
```

---

# 39. Core Rust Interfaces

The architecture should be implemented behind stable interfaces.

---

## 39.1 Repository

```rust
#[async_trait]
pub trait Repository: Send + Sync {
    async fn get_object(
        &self,
        access: &AccessContext,
        uri: &UsdmUri,
    ) -> Result<UsdmObject, RepositoryError>;

    async fn get_element(
        &self,
        access: &AccessContext,
        uri: &UsdmUri,
    ) -> Result<UsdmElement, RepositoryError>;

    async fn save_object(
        &self,
        access: &AccessContext,
        object: UsdmObject,
    ) -> Result<(), RepositoryError>;
}
```

---

## 39.2 Knowledge Service

```rust
#[async_trait]
pub trait KnowledgeService: Send + Sync {
    async fn search(
        &self,
        query: KnowledgeQuery,
    ) -> Result<RetrievalResponse, KnowledgeError>;

    async fn graph_query(
        &self,
        access: AccessContext,
        query: GraphQuery,
    ) -> Result<GraphResult, KnowledgeError>;

    async fn retrieve_source(
        &self,
        access: AccessContext,
        reference: UsdmUri,
    ) -> Result<SourceResult, KnowledgeError>;
}
```

---

## 39.3 Memory Service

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
}
```

---

## 39.4 Context Assembler

```rust
#[async_trait]
pub trait ContextAssembler: Send + Sync {
    async fn assemble(
        &self,
        request: ContextAssemblyRequest,
    ) -> Result<ContextAssembly, ContextError>;
}
```

---

## 39.5 Task Router

```rust
#[async_trait]
pub trait TaskRouter: Send + Sync {
    async fn route(
        &self,
        request: TaskRequest,
    ) -> Result<RoutingDecision, RoutingError>;
}
```

---

## 39.6 Agent Runtime

```rust
#[async_trait]
pub trait AgentRuntime: Send + Sync {
    async fn execute(
        &self,
        task: AgentTask,
        context: AgentContext,
    ) -> Result<AgentResult, AgentError>;
}
```

---

## 39.7 Swarm Coordinator

```rust
#[async_trait]
pub trait SwarmCoordinator: Send + Sync {
    async fn plan(
        &self,
        objective: Objective,
        context: CoordinatorContext,
    ) -> Result<SwarmPlan, SwarmError>;

    async fn coordinate(
        &self,
        plan: SwarmPlan,
    ) -> Result<SwarmResult, SwarmError>;
}
```

---

## 39.8 Artifact Generator

```rust
#[async_trait]
pub trait ArtifactGenerator: Send + Sync {
    async fn generate(
        &self,
        request: ArtifactGenerationRequest,
    ) -> Result<ArtifactResult, ArtifactError>;

    async fn apply_operation(
        &self,
        operation: ArtifactOperation,
    ) -> Result<ArtifactResult, ArtifactError>;
}
```

---

# 40. Example End-to-End Request

## 40.1 User Request

```json
{
  "project_id": "P-DOT-001",
  "message": "Compare our last three DOT submissions, validate the drone endurance claims against the current technical specification, and create a 2-page PDF executive summary."
}
```

---

## 40.2 Router Output

```json
{
  "mode": "Swarm",
  "complexity": 0.92,
  "ambiguity": 0.35,
  "parallelism": 0.81,
  "verification_need": 0.95,
  "required_capabilities": [
    "event.get_submissions",
    "knowledge.search",
    "knowledge.get_knowledge_object",
    "lineage.compare_versions",
    "artifact.create_pdf"
  ]
}
```

---

## 40.3 Swarm Plan

```json
{
  "objective": "Validate DOT artifact claims and produce executive summary",
  "tasks": [
    {
      "id": "T1",
      "role": "SubmissionResearch",
      "objective": "Retrieve last three DOT submissions",
      "depends_on": []
    },
    {
      "id": "T2",
      "role": "TechnicalVerification",
      "objective": "Retrieve canonical endurance specification",
      "depends_on": []
    },
    {
      "id": "T3",
      "role": "ClaimComparison",
      "objective": "Compare endurance claims",
      "depends_on": ["T1", "T2"]
    },
    {
      "id": "T4",
      "role": "LineageAnalysis",
      "objective": "Identify artifacts using stale claims",
      "depends_on": ["T3"]
    },
    {
      "id": "T5",
      "role": "ArtifactWriter",
      "objective": "Create 2-page executive PDF",
      "depends_on": ["T3", "T4"]
    }
  ]
}
```

---

## 40.4 Evidence Package

```json
{
  "task_id": "T3",
  "status": "Completed",
  "findings": [
    {
      "claim": "DOT Submission v2 states 45-minute endurance",
      "status": "conflict"
    },
    {
      "claim": "Current technical specification states 42 minutes",
      "status": "canonical"
    }
  ],
  "evidence": [
    {
      "uri": "usdm://acme/apollo/artifact/dot-submission/v2/slide/7"
    },
    {
      "uri": "usdm://acme/apollo/object/drone-spec/page/8"
    }
  ],
  "uncertainties": [],
  "suggested_followups": [
    {
      "type": "LineageTrace",
      "subject": "45-minute endurance claim"
    }
  ]
}
```

---

## 40.5 Artifact Request

```json
{
  "artifact_type": "Pdf",
  "title": "DOT Submission Technical Validation",
  "objective": "Summarize claim inconsistencies and recommended updates",
  "source_objects": [
    "usdm://acme/apollo/artifact/dot-submission/v1",
    "usdm://acme/apollo/artifact/dot-submission/v2",
    "usdm://acme/apollo/artifact/dot-submission/v3",
    "usdm://acme/apollo/object/drone-spec"
  ],
  "output_constraints": {
    "pages": 2,
    "audience": "executive",
    "include_evidence": true
  }
}
```

---

# 41. Physical Runtime Architecture

Initial on-prem deployment:

```text
Browser UI
   ↓
Rust API / Control Plane
   │
   ├── PostgreSQL
   ├── Qdrant
   ├── Object Storage
   ├── Local Model Runtime
   └── Python Worker Pool
```

Suggested deployment components:

```text
ui
rust-core
postgres
qdrant
object-store
python-parser-worker
python-model-worker
local-llm-runtime
voice-worker
```

A local object store can initially be file-system based behind an abstraction.

Later it can be replaced by:

```text
MinIO
S3
GCS
Azure Blob
enterprise NAS
```

---

# 42. Scalability Principles

The Version 1 laptop deployment remains single-node.

However, each major capability should preserve a distributed implementation path.

```text
In-memory session store
    ↓ later
Redis / distributed volatile state

Single Qdrant node
    ↓ later
Qdrant cluster

Local file object store
    ↓ later
MinIO / S3

Single Rust control plane
    ↓ later
multiple stateless Rust API instances

Python worker
    ↓ later
distributed GPU worker pool
```

---

# 43. Training / Optimization

The platform should support three adaptation levels.

```text
Level 1
Prompt + RAG + Memory

Level 2
LoRA / PEFT / Embedding Fine-Tuning

Level 3
Full Model Training
```

Pipeline should track:

```text
model
dataset
parameters
GPU
latency
memory
Recall@K
MRR
answerability
generation quality
```

Processing History should therefore be modeled as Pipeline definitions and Pipeline runs.

---

# 44. Pipeline Model

```rust
pub struct PipelineDefinition {
    pub id: PipelineId,
    pub name: String,
    pub version: u32,
    pub stages: Vec<PipelineStageDefinition>,
}
```

```rust
pub struct PipelineRun {
    pub id: PipelineRunId,

    pub pipeline_id: PipelineId,

    pub object_uri: Option<UsdmUri>,

    pub parameters: serde_json::Value,

    pub stage_runs: Vec<PipelineStageRun>,

    pub metrics: HashMap<String, f64>,

    pub started_at: DateTime<Utc>,
    pub completed_at: Option<DateTime<Utc>>,
}
```

---

# 45. Observability

Every major architectural boundary should emit structured telemetry.

Recommended dimensions:

```text
request_id
session_id
user_id
organization_id
project_id
task_id
agent_id
capability_id
model_id
pipeline_id
artifact_uri
```

Track:

```text
latency
token use
context size
retrieval candidates
rerank scores
memory hits
MCP calls
tool failures
GPU time
artifact generation time
```

---

# 46. Security Principles

Security rules include:

```text
Authorization before retrieval
Project-scoped access
Capability-scoped agents
Tool risk classification
Audit events
No plaintext passwords
No agent direct database access
No unbounded external side effects
Frozen artifacts immutable
Production actions policy-controlled
```

---

# 47. Architecture Rules to Freeze

The following rules are considered Version 1 architectural commitments.

1. Rust is the primary control plane.
2. Python is an optional AI/compute provider, not the system owner.
3. USDM is the canonical knowledge ABI.
4. Elements remain structurally hierarchical.
5. Arbitrary semantics live in Entities, Knowledge Objects, Relationships, Tags, Events, and Lineage.
6. Stable `usdm://` URIs identify addressable knowledge.
7. Qdrant is a derived index, not the source of truth.
8. PostgreSQL stores durable structured state.
9. Original source assets remain authoritative.
10. Generated artifacts become new USDM Objects.
11. Artifact generation supports text, images, PDFs, and short video.
12. User editing remains conversational and GPT-like.
13. Minor artifact edits should be operations, not full regeneration.
14. Frozen and production versions are distinct concepts.
15. Events record submissions, approvals, freezes, and meaningful system activity.
16. Session and working memory remain Rust-native in Version 1.
17. Redis is deferred unless multi-process/node volatile state becomes necessary.
18. Semantic memory uses PostgreSQL + Qdrant.
19. Durable memory remains structured and auditable in PostgreSQL.
20. Context windows are managed as finite heaps.
21. Critical reservations occur before RAG/history admission.
22. RAG retrieval receives token budgets, not only `top_k`.
23. Metadata filters execute before semantic scoring.
24. Duplicate evidence is compressed.
25. Old conversation history is summarized rather than silently forgotten.
26. Task Router selects Direct, Single Agent, or Swarm.
27. Swarm is used only when complexity justifies it.
28. Swarm Coordinator owns decomposition and spawning.
29. Agents are generic runtime instances with bounded roles and capabilities.
30. Agents do not directly access databases or parser implementations.
31. Capability Gateway is the policy and abstraction boundary.
32. MCP is the standardized capability bus.
33. MCP servers are deterministic by default.
34. Agent results are structured evidence packages, not uncontrolled peer chat.
35. Swarm execution is a bounded DAG.
36. Each agent and coordinator has an independent token/context budget.
37. External-effect and irreversible actions can require human approval.
38. Meaningful outputs return to USDM with lineage and provenance.
39. Model implementations remain behind Model Fabric.
40. Graph storage remains abstracted until actual workload benchmarking justifies a physical engine.

---

# 48. Recommended Rust Workspace

```text
/crates
    core-types
    usdm
    auth
    projects
    repository
    parser-api
    knowledge
    graph
    memory
    context
    router
    agent-runtime
    swarm
    capability
    mcp-host
    events
    lineage
    artifacts
    models
    pipelines
    observability

/apps
    server
    worker
    cli

/ui
    web

/config
    organizations.csv
    organization_users.csv

/data
    objects
    cache
```

---

# 49. Example Core Type Relationships

```text
TaskRequest
    ↓
TaskRouter
    ↓
RoutingDecision

Direct
    ↓
CapabilityGateway

SingleAgent
    ↓
AgentRuntime
    ↓
CapabilityGateway

Swarm
    ↓
SwarmCoordinator
    ↓
AgentRuntime[]
    ↓
CapabilityGateway

CapabilityGateway
    ↓
MCP / Native Capability
    ↓
Repository / Parser / Knowledge / Memory / Artifact / Model

Knowledge + Memory
    ↓
ContextAssembler
    ↓
ModelProvider

Generated Output
    ↓
ArtifactGenerator
    ↓
USDM Object
    ↓
Event + Lineage + SearchDocument
```

---

# 50. Final Platform View

```text
                           USER
                             │
                    Text / Voice / Media
                             │
                             ▼
                     PROJECT WORKSPACE
                             │
                             ▼
                        TASK ROUTER
                             │
           ┌─────────────────┼──────────────────┐
           ▼                 ▼                  ▼
        DIRECT          SINGLE AGENT          SWARM
                                                │
                                         SWARM COORDINATOR
                                                │
                                          DYNAMIC TASK DAG
                                                │
                             ┌──────────────────┼──────────────────┐
                             ▼                  ▼                  ▼
                           Agent              Agent              Agent
                             │                  │                  │
                             └──────────────────┼──────────────────┘
                                                │
                                      CAPABILITY GATEWAY
                                                │
                                             MCP HOST
                                                │
      ┌──────────────────┬──────────────────────┼────────────────────┐
      ▼                  ▼                      ▼                    ▼
 Repository MCP       Parser MCP           Knowledge MCP        Memory MCP
      │                  │                      │                    │
      ├──────────────────┼──────────────────────┼────────────────────┤
      ▼                  ▼                      ▼                    ▼
 Event/Lineage MCP   Model MCP             Artifact MCP          External MCP
      │                  │                      │                    │
      └──────────────────┴──────────────────────┴────────────────────┘
                                                │
                                                ▼
                                            PLATFORM
                                                │
              ┌─────────────────────────────────┼────────────────────────────────┐
              ▼                                 ▼                                ▼
          PostgreSQL                         Qdrant                         Object Store
              │                                 │                                │
              └─────────────────────────────────┼────────────────────────────────┘
                                                │
                                                ▼
                                               USDM
                                                │
                                     Entities / Knowledge Objects
                                     Events / Lineage / Tags
                                                │
                                                ▼
                                      GENERATIVE WORKSPACE
                                                │
                            ┌───────────────────┼───────────────────┐
                            ▼                   ▼                   ▼
                           Text               Images               PDF
                                                │
                                                ▼
                                           Short Video
                                                │
                                                ▼
                                         New USDM Objects
                                                │
                                                ▼
                                     Reuse / Edit / Freeze / Submit
```

---

# 51. Version 1 Conclusion

This architecture intentionally avoids optimizing for a narrow five-week prototype at the expense of the long-term platform.

The design instead establishes stable functional boundaries so that implementation can be aggressively accelerated using AI-assisted development tools without creating architectural drift.

The defining characteristics of the platform are:

- **Rust-first orchestration**
- **Universal multimodal ingestion**
- **USDM-based canonical knowledge**
- **robust hybrid retrieval**
- **semantic Knowledge Objects and Entities**
- **structured memory**
- **managed context windows**
- **adaptive direct/single-agent/swarm routing**
- **MCP-based capability access**
- **GPT-like multimodal artifact creation**
- **versioning, events, lineage, freeze, and production states**
- **local-first deployment with distributed scalability**

The circular knowledge model remains the central differentiator:

```text
SOURCE CONTENT
      ↓
USDM
      ↓
KNOWLEDGE
      ↓
AGENTS
      ↓
GENERATION
      ↓
NEW ARTIFACT
      ↓
USDM
      ↓
LINEAGE / EVENTS
      ↓
SEARCH / MEMORY
      ↓
GENERATE AGAIN
```

The platform therefore evolves from a repository or RAG system into a continuously growing, locally controlled **multimodal AI project operating system**.
