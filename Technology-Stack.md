# BrahmiOS Technology Stack Specification
## Version 1.0

**Project:** BrahmiOS — Local Multimodal AI Project Operating System  
**Document Type:** Technology Stack & Rationale  
**Architecture:** Rust-first, local-first, multimodal, agentic, MCP-enabled  
**Initial Deployment:** Single-node on-premise workstation with NVIDIA RTX GPU  
**Future Deployment:** Distributed on-premise and cloud  
**Date:** 2026-08-10

---

# 1. Purpose

This document defines the recommended Version 1 technology stack for BrahmiOS and explains **why each technology is being selected**, how it fits into the architecture, what role it is expected to play, and which alternatives are deliberately deferred.

BrahmiOS is not being designed as a conventional web application with an LLM attached.

It is intended to operate as a **multimodal AI project operating system** that can:

- organize users, organizations, and projects;
- ingest documents, presentations, spreadsheets, images, audio, and short video;
- normalize source content into USDM;
- search knowledge using hybrid and graph-aware retrieval;
- retain memory across sessions and projects;
- assemble model context under explicit token budgets;
- route requests into direct, single-agent, or swarm execution;
- expose capabilities through MCP;
- generate text, images, PDFs, and short videos;
- support conversational editing of generated artifacts;
- support speech input and spoken responses;
- fine-tune models and embeddings;
- execute locally without cloud dependency;
- scale later without redesigning the architecture.

The stack therefore optimizes for:

```text
local control
strong interfaces
performance
model flexibility
multimodality
traceability
extensibility
production safety
```

rather than simply minimizing initial lines of code.

---

# 2. Stack at a Glance

| Layer | Recommended Technology | Primary Role |
|---|---|---|
| Core Language | Rust | Platform control plane |
| Async Runtime | Tokio | Concurrent execution |
| HTTP/API | Axum + Tower | REST, streaming, middleware |
| Internal RPC | Tonic/gRPC where useful | Rust ↔ worker/service communication |
| Serialization | Serde / serde_json | Typed contracts and JSON |
| Durable Database | PostgreSQL | USDM metadata, projects, events, memory |
| Semantic Search | Qdrant | Dense/sparse/multimodal vector retrieval |
| Graph | PostgreSQL abstraction initially | Relationships, lineage, graph traversal |
| Object Storage | Local filesystem abstraction initially | Source/generated binary assets |
| Parser Worker | Python + Docling | Heterogeneous document understanding |
| Media Processing | FFmpeg | Audio/video extraction and composition |
| Local LLM Runtime | llama.cpp | Local text/VLM inference and serving |
| Dev Model Runtime | Ollama | Fast local model experimentation |
| General ML Inference | ONNX Runtime | Embeddings, reranking, TTS and portable models |
| Rust-native ML | Candle, selectively | Native inference where mature |
| Training | PyTorch + Transformers + PEFT | Fine-tuning and model adaptation |
| Speech-to-Text | whisper.cpp | Local transcription |
| Voice Activity Detection | whisper.cpp-supported VAD | Speech segmentation |
| Text-to-Speech | Kokoro-82M provider initially | Local spoken responses |
| Voice Cloning | Pluggable training/inference provider | Authorized custom voices |
| Image Generation | Python + Diffusers provider | Text/image generation and editing |
| Short Video Generation | Diffusers/video provider + FFmpeg | Generated clips and composition |
| MCP | Official Rust MCP SDK (`rmcp`) | Client/server capability fabric |
| Frontend | React + TypeScript | Project/chat/artifact UI |
| Rich Editing | Tiptap | Structured artifact editing |
| Collaboration | Yjs/CRDT when enabled | Realtime editing and presence |
| Containerization | Docker / Compose | Initial reproducible deployment |
| Observability | tracing + OpenTelemetry-compatible export | Structured telemetry |
| GPU | NVIDIA CUDA | Local acceleration |

---

# 3. Core Platform: Rust

## Decision

Rust is the primary implementation language for the BrahmiOS operating layer.

Rust owns:

```text
organization/project workspace
authorization
USDM
repository
task router
memory manager
context manager
knowledge orchestration
agent runtime
swarm coordinator
capability gateway
MCP host
events
lineage
workflow
artifact orchestration
audit
API
observability
```

Python does not own the application lifecycle.

---

## Why Rust

BrahmiOS contains several long-running, concurrency-heavy subsystems:

```text
user sessions
streaming model responses
file ingestion
parallel retrieval
agent execution
MCP connections
audio streaming
video jobs
background pipelines
GPU job scheduling
WebSocket sessions
```

Rust gives us:

- deterministic resource ownership;
- memory safety without a garbage collector;
- high concurrency;
- low runtime overhead;
- strong typed interfaces;
- good suitability for long-running on-prem services;
- production binaries that can be deployed without a language runtime such as Python.

The stronger type system is particularly valuable because BrahmiOS depends heavily on architectural contracts:

```rust
trait Parser
trait Repository
trait KnowledgeService
trait MemoryService
trait ContextAssembler
trait TaskRouter
trait AgentRuntime
trait CapabilityGateway
trait ModelProvider
trait ArtifactGenerator
```

AI-generated code from Cursor, Claude, GPT, or similar tools must satisfy those interfaces rather than inventing new coupling between components.

---

## Why not Python for the entire platform?

Python remains indispensable for AI experimentation, but most expensive model computation is already executed in native CPU/GPU kernels.

Therefore, using Python as the orchestration language does not automatically make GPU inference better.

Conversely, using Rust as the orchestration layer does not require abandoning the Python AI ecosystem.

The selected pattern is:

```text
Rust Control Plane
       │
       ├── Native Rust capability
       ├── Native C/C++ inference
       ├── ONNX
       └── Python worker
```

Python becomes an **AI capability provider**, not a platform dependency at every layer.

---

# 4. Tokio — Async Runtime

## Decision

Use **Tokio** as the standard asynchronous runtime for Rust services.

---

## Why Tokio

BrahmiOS will frequently perform I/O rather than pure CPU computation:

```text
PostgreSQL queries
Qdrant queries
MCP requests
HTTP model inference
WebSockets
file streaming
voice streaming
worker communication
object-store access
```

Tokio provides:

- asynchronous I/O;
- scheduling;
- networking;
- timers;
- synchronization;
- task spawning.

The larger Tokio ecosystem also integrates well with:

```text
Axum
Tower
Tonic
Tracing
Hyper
```

This avoids assembling unrelated concurrency frameworks.

---

## Important rule

Do not execute large CPU/GPU-bound work directly on Tokio async executor threads.

Heavy operations should be:

- delegated to model workers;
- executed using bounded blocking pools;
- executed in external worker processes;
- scheduled through dedicated compute queues.

This prevents document parsing or video conversion from starving the API runtime.

---

# 5. Axum + Tower — API Layer

## Decision

Use **Axum** as the Rust HTTP/API layer and **Tower** middleware around it.

---

## Why Axum

BrahmiOS requires:

```text
REST APIs
streaming responses
WebSocket voice/chat
file upload
authorization middleware
request tracing
rate limits
timeouts
possibly SSE
```

Axum is deliberately modular and integrates naturally with Tokio and Tower.

The API layer should remain thin.

Example:

```rust
async fn query_project(
    State(app): State<AppState>,
    auth: AuthContext,
    Json(request): Json<QueryRequest>,
) -> Result<Json<QueryResponse>, ApiError> {

    let result = app.query_service.execute(auth, request).await?;

    Ok(Json(result))
}
```

Business logic belongs in service traits, not route handlers.

---

# 6. Tonic / gRPC — Internal Service Boundary

## Decision

Use **Tonic/gRPC selectively**, not universally.

---

## Appropriate uses

Examples:

```text
Rust control plane → Python parser worker
Rust control plane → GPU inference worker
Rust node → remote worker
distributed pipeline execution
```

Advantages include:

- explicit schemas;
- binary transport;
- streaming;
- language independence;
- efficient service-to-service communication.

---

## Why not gRPC everywhere?

For same-process Rust modules:

```text
Rust trait call
```

is simpler and faster.

For MCP:

```text
MCP protocol
```

already defines the application contract.

Therefore:

```text
in-process capability     → Rust trait
MCP capability            → MCP
worker/service boundary   → gRPC or HTTP
```

The platform should not add network serialization where it adds no value.

---

# 7. Serde — Typed Serialization

## Decision

Use **Serde** for Rust serialization/deserialization.

---

## Why

Nearly every BrahmiOS boundary carries structured information:

```text
USDM
MCP payloads
artifact specifications
events
agent results
model requests
retrieval results
memory objects
configuration
```

Serde provides one consistent typed serialization framework.

Example:

```rust
#[derive(Debug, Serialize, Deserialize)]
pub struct AgentResult {
    pub task_id: TaskId,
    pub findings: Vec<Finding>,
    pub evidence: Vec<EvidenceReference>,
    pub uncertainties: Vec<Uncertainty>,
}
```

This contract can become JSON externally without weakening the internal Rust type system.

---

# 8. PostgreSQL — Durable System of Record

## Decision

Use **PostgreSQL** as the primary structured database.

---

## PostgreSQL stores

```text
organizations
users
projects
project access
USDM objects
USDM elements
representations metadata
entities
knowledge objects
semantic tags
events
lineage
artifact versions
memory metadata
durable memory
pipeline definitions
pipeline runs
audit records
model registry metadata
```

---

## Why PostgreSQL

The BrahmiOS data model is strongly relational even though parts of it are graph-like.

For example:

```text
Project
  ├── Objects
  ├── Users
  ├── Events
  ├── Memories
  └── Artifacts
```

PostgreSQL gives us:

- transactions;
- relational constraints;
- mature indexing;
- JSON/JSONB where schemas need flexibility;
- recursive queries;
- full-text capabilities;
- excellent operational maturity.

JSONB is particularly useful for optional model- or parser-specific metadata while preserving strongly typed top-level columns.

---

## Why not make the vector database the primary database?

Because an embedding index should be disposable.

If the embedding model changes:

```text
Embedding Model v1
      ↓
discard vectors
      ↓
Embedding Model v2
      ↓
rebuild SearchDocuments
```

Canonical project knowledge must remain untouched.

Therefore:

```text
PostgreSQL = truth
Qdrant     = derived search acceleration
```

---

# 9. Qdrant — Semantic Retrieval Engine

## Decision

Use **Qdrant** for semantic vector search.

---

## Why Qdrant

The Knowledge Engine requires more than nearest-neighbor search.

It requires:

```text
dense embeddings
sparse embeddings
hybrid retrieval
payload filters
multimodal vectors
reranking pipelines
future sharding/replication
```

Qdrant supports rich payload filtering, hybrid queries, fusion of dense/sparse results, custom scoring, and distributed sharding/replication.

It is also implemented in Rust, aligning well operationally with BrahmiOS.

---

## Metadata filtering is mandatory

A query should look logically like:

```text
organization = ORG001
project ∈ authorized projects
artifact_state = production
object_type = presentation
tag = dot

THEN

dense + sparse similarity
```

not:

```text
search every vector
then filter unauthorized results
```

This improves:

- security;
- speed;
- semantic precision.

---

# 10. Search Architecture

Qdrant is only one retriever.

The Knowledge Engine combines:

```text
PostgreSQL metadata
PostgreSQL keyword/full-text search
Qdrant dense vectors
Qdrant sparse vectors
structured retrieval
entity lookup
Knowledge Object lookup
graph traversal
events
lineage
```

Typical execution:

```text
Query Understanding
      ↓
Metadata Filters
      ↓
┌───────────────┬──────────────┬─────────────┐
│ Dense/Sparse  │ Keyword/BM25 │ Graph/Event │
└───────────────┴──────────────┴─────────────┘
      ↓
Candidate Fusion
      ↓
Reranking
      ↓
Deduplication
      ↓
Evidence
```

---

# 11. Graph Technology

## Version 1 Decision

Do **not** introduce Neo4j automatically.

Implement a:

```rust
trait KnowledgeGraphRepository
```

and initially back it with PostgreSQL adjacency/relationship tables.

---

## Why

The graph workload is not yet known.

Adding another database immediately creates:

```text
another backup strategy
another security surface
another deployment unit
another consistency problem
another query language
another monitoring stack
```

BrahmiOS should earn that complexity.

---

## Later options

The abstraction allows benchmarking:

```text
PostgreSQL
Apache AGE
Neo4j
other graph technology
```

against real operations such as:

```text
find descendants
find dependency impact
resolve entity relationships
artifact lineage traversal
knowledge provenance
```

---

# 12. Object Storage

## Version 1 Decision

Use a **local filesystem-backed object store abstraction**.

Example:

```text
/data/
   organizations/
      ORG001/
         projects/
            P001/
               objects/
               generated/
               cache/
```

---

## Important

Application code must not use arbitrary physical paths.

Use:

```rust
trait ObjectStore
```

and `usdm://` references.

---

## Why

On the current workstation:

```text
local disk
```

is simpler than deploying object-storage infrastructure.

Later:

```text
FilesystemObjectStore
       ↓
S3ObjectStore
MinioObjectStore
GcsObjectStore
AzureBlobObjectStore
NasObjectStore
```

can be introduced without modifying USDM or Artifact APIs.

---

# 13. Universal Parser — Python + Docling + Rust Normalizer

## Decision

Use **Docling as an important parser provider**, but do not define Docling as the BrahmiOS parser architecture.

---

## Why Docling

Docling currently supports a broad set of formats including:

```text
PDF
DOCX
PPTX
XLSX
images
HTML
audio
and other structured formats
```

It also provides document layout and structured document representations.

That saves significant development effort.

---

## Why not expose Docling objects directly?

Because parser technology will change.

Instead:

```text
Docling
   ↓
Parser Adapter
   ↓
USDM Normalizer
   ↓
USDM
```

Tomorrow:

```text
Commercial parser
Custom parser
Vision model
New document model
```

can follow the same contract.

---

## Parser architecture

```text
Physical Asset
      ↓
Parser Router
      ↓
┌─────────────┬──────────────┬───────────────┐
│ Docling     │ FFmpeg       │ Vision/OCR    │
└─────────────┴──────────────┴───────────────┘
      ↓
Raw Provider Result
      ↓
Rust Semantic Normalizer
      ↓
USDM
      ↓
Enrichment Pipeline
```

---

# 14. FFmpeg — Media Foundation

## Decision

Use **FFmpeg** for deterministic audio/video manipulation.

---

## Responsibilities

```text
extract audio from video
sample/keyframe video
cut source segments
transcode
normalize media
combine clips
mix narration
add subtitles
resize/crop
mux audio/video
create final short video
```

---

## Why FFmpeg rather than making the video model do everything?

Generative video models are good at generating imagery.

They are not the right tool for every deterministic media operation.

For example:

```text
Use source clip 00:12–00:18
overlay logo
add narration
add captions
fade to generated scene
```

is fundamentally a media composition task.

FFmpeg makes the final video pipeline:

- repeatable;
- editable;
- deterministic;
- cheaper than regenerating whole videos.

---

# 15. Local LLM Runtime — llama.cpp

## Primary Runtime Decision

Use **llama.cpp / llama-server** as the primary low-level local LLM runtime.

---

## Why llama.cpp

The runtime provides several capabilities that directly align with BrahmiOS:

```text
quantized GGUF models
CPU/GPU inference
CUDA support
OpenAI-compatible APIs
Anthropic-compatible APIs
embeddings endpoints
reranking endpoint
tool/function calling
multimodal support
parallel decoding
continuous batching
schema-constrained output
model router/load-unload
token-count endpoint
metrics
```

The token count endpoint is particularly useful for the BrahmiOS Context Assembly & Budget Manager.

Instead of estimating model-specific token cost loosely:

```text
Context Assembler
      ↓
selected model
      ↓
exact/compatible tokenizer count
```

can be used when possible.

---

## Why quantized GGUF matters

The initial machine has constrained GPU memory compared with datacenter accelerators.

Quantized models allow BrahmiOS to trade:

```text
model quality
memory footprint
context size
latency
```

according to workload.

---

# 16. Ollama — Development Convenience Layer

## Decision

Support **Ollama for development and rapid model experimentation**, but do not couple BrahmiOS architecture to it.

---

## Why Ollama

Ollama makes it very easy to:

```text
download a model
start it locally
call a local HTTP API
experiment with models
test tool calling
```

This is excellent during development.

---

## Why llama.cpp underneath the architecture rather than only Ollama?

BrahmiOS eventually needs deeper operational control over:

```text
model loading
quantization
context sizing
token counting
batching
metrics
embeddings
reranking
model routing
```

llama.cpp exposes these more directly.

Therefore:

```text
Developer:
OllamaProvider

Production/local runtime:
LlamaCppProvider
```

Both implement the same BrahmiOS ModelProvider trait.

---

# 17. ONNX Runtime — Portable AI Inference Layer

## Decision

Use **ONNX Runtime** for models that do not need a specialized LLM runtime.

Good candidates:

```text
embedding models
rerankers
classifiers
entity models
vision utility models
TTS models
specialized encoders
```

---

## Why ONNX Runtime

ONNX Runtime provides a hardware abstraction through Execution Providers.

On the current NVIDIA system this allows:

```text
CUDA Execution Provider
TensorRT
TensorRT RTX
```

where supported.

Later the same architecture can target:

```text
CPU
Intel/OpenVINO
other hardware
```

without changing Model Fabric contracts.

---

# 18. Candle — Selective Rust-Native ML

## Decision

Use **Candle selectively**, not as a mandatory replacement for all Python/PyTorch models.

---

## Good uses

```text
stable inference workloads
Rust-native model experiments
small specialized models
embedding or transformer inference where supported
```

---

## Why not force everything into Candle?

The objective is not "100% Rust at any cost."

The objective is:

```text
Rust-owned architecture
+
best available AI engines
```

For new research models, Python usually receives support first.

Candle can progressively replace mature Python inference workloads where:

- performance is useful;
- deployment is simplified;
- model compatibility is sufficient.

---

# 19. Training Stack — PyTorch + Transformers + PEFT

## Decision

Training and fine-tuning remain Python-first.

Use:

```text
PyTorch
Hugging Face Transformers
PEFT
LoRA
```

---

## Why

Training is an experimentation-heavy workload.

The ecosystem already contains:

```text
datasets
model implementations
training loops
accelerators
quantization
LoRA
evaluation
research code
```

Rebuilding those capabilities in Rust does not improve BrahmiOS differentiation.

---

## Adaptation hierarchy

BrahmiOS supports:

```text
Level 1
Prompt + Knowledge + Memory

Level 2
LoRA / PEFT

Level 3
Full model fine-tuning / training
```

LoRA is particularly useful because it modifies a small number of trainable parameters compared with full fine-tuning.

---

# 20. Custom Embeddings

Custom embeddings belong to the training pipeline.

Flow:

```text
Search interactions
      ↓
Positive / Negative Evidence Pairs
      ↓
Training Dataset
      ↓
Embedding Fine-Tuning
      ↓
Evaluation
      ↓
Embedding Model Registry
      ↓
Re-index SearchDocuments
```

The canonical USDM content is not altered when embeddings change.

---

# 21. Voice Architecture Overview

Voice support is a first-class interface, not simply a browser feature.

```text
Microphone
    ↓
Audio Stream
    ↓
VAD
    ↓
Speech-to-Text
    ↓
Task Router
    ↓
Direct / Agent / Swarm
    ↓
Text Response
    ↓
Text-to-Speech
    ↓
Audio Stream
    ↓
User
```

Voice should use the same project, memory, knowledge, and authorization context as text chat.

---

# 22. Speech-to-Text — whisper.cpp

## Decision

Use **whisper.cpp** for local speech recognition.

---

## Why whisper.cpp

It gives BrahmiOS:

```text
local inference
no cloud dependency
C/C++ runtime
GPU acceleration options
streaming-friendly architecture
speech transcription
VAD integration
```

whisper.cpp supports Voice Activity Detection so only detected speech segments need transcription.

This matters because processing silence wastes compute and may increase erroneous transcription behavior.

---

## Voice input pipeline

```text
Browser microphone
      ↓
WebSocket
      ↓
PCM / supported audio frames
      ↓
VAD
      ↓
Speech segment
      ↓
Whisper
      ↓
Transcript
      ↓
Session Message
```

---

## Initial interaction model

Use:

```text
push-to-talk
```

before always-listening wake-word operation.

Why:

- dramatically easier echo handling;
- simpler segmentation;
- easier user privacy;
- lower GPU use;
- predictable demo behavior.

Wake-word/continuous mode can be introduced later.

---

# 23. Voice Activity Detection

VAD sits before transcription.

```text
Audio
  ↓
speech?
 / \
No  Yes
│    ↓
drop Whisper
```

Benefits:

```text
less transcription compute
lower latency
cleaner segments
reduced silence processing
```

The VAD provider should remain pluggable.

---

# 24. Text-to-Speech — Kokoro-82M

## Initial Recommendation

Use **Kokoro-82M** as the initial local TTS provider.

---

## Why Kokoro

Kokoro is lightweight relative to many speech generation models and has permissively licensed model weights.

For BrahmiOS this matters because TTS must coexist with:

```text
LLM
embedding model
vision model
STT
```

on one workstation.

A small TTS footprint reduces GPU contention.

---

## Deployment

Initial implementation can run as a Python or dedicated voice worker:

```text
Rust VoiceService
      ↓
TTS Provider Interface
      ↓
Kokoro Worker
```

A future ONNX/native provider can replace it without affecting UI or agents.

---

# 25. VoiceProvider Interface

```rust
#[async_trait]
pub trait SpeechToTextProvider: Send + Sync {
    async fn transcribe(
        &self,
        audio: AudioInput,
        options: TranscriptionOptions,
    ) -> Result<Transcript, VoiceError>;
}

#[async_trait]
pub trait TextToSpeechProvider: Send + Sync {
    async fn synthesize(
        &self,
        request: SpeechSynthesisRequest,
    ) -> Result<AudioArtifact, VoiceError>;
}
```

---

# 26. Voice Cloning

Voice cloning should be architected now but should **not be tied permanently to one model in Version 1**.

Reasons:

```text
rapidly changing model quality
licensing differences
training data requirements
GPU requirements
speaker similarity evaluation
enterprise consent requirements
```

Architecture:

```text
Authorized Voice Samples
      ↓
Consent / Ownership Metadata
      ↓
Voice Dataset
      ↓
Voice Adaptation Pipeline
      ↓
Voice Profile
      ↓
Model Registry
      ↓
TTS Provider
```

---

## Voice profile

```rust
pub struct VoiceProfile {
    pub id: VoiceProfileId,
    pub owner_user_id: Option<UserId>,
    pub organization_id: OrganizationId,

    pub name: String,

    pub model_id: ModelId,
    pub adapter_uri: Option<UsdmUri>,

    pub consent_record: ConsentReference,

    pub created_at: DateTime<Utc>,
}
```

Voice cloning should only occur on authorized voices with explicit provenance and access control.

---

# 27. Audio Output as USDM

Generated narration is an artifact.

Example:

```text
OBJ-VOICE-102
"DOT Executive Narration"
```

It receives:

```text
version
speaker/voice profile
source script
model
duration
lineage
generation event
```

A video can therefore say:

```text
USES → Narration v3
```

rather than hiding audio inside one MP4 file.

---

# 28. Image Generation — Diffusers Provider

## Decision

Use a Python image generation/editing provider based on **Hugging Face Diffusers-compatible models**.

---

## Why

The image model ecosystem changes rapidly.

Diffusers provides a common pipeline abstraction across many:

```text
text-to-image
image-to-image
inpainting
controlled generation
```

models.

This lets BrahmiOS experiment with models without rewriting Artifact Studio.

---

## Image pipeline

```text
User Request
      ↓
Artifact Planner
      ↓
ImageSpec
      ↓
Image Model Provider
      ↓
Generated Image
      ↓
USDM Object
      ↓
Lineage
```

---

## Editing existing images

If the user says:

```text
"Use the existing drone image but replace the background."
```

the system should preserve lineage:

```text
New Image
  DERIVED_FROM old image
```

and refer to source regions by stable USDM URIs where possible.

---

# 29. Short Video Generation

## Decision

Use **two layers**:

```text
Generative video provider
+
FFmpeg composition
```

---

## Why

A single text-to-video call is too difficult to control for enterprise collateral.

BrahmiOS needs:

```text
existing project images
source video clips
generated scenes
voice-over
captions
logos
timing
transitions
```

Therefore:

```text
Video Planner
      ↓
Storyboard
      ↓
Scene generation
      ↓
Media assets
      ↓
FFmpeg timeline/composition
      ↓
Final MP4
```

Diffusers-compatible video pipelines can provide generated scenes while FFmpeg owns final deterministic assembly.

---

# 30. PDF Generation

PDF generation should not depend on a generative model for physical file layout.

Flow:

```text
LLM / Agent
    ↓
ArtifactSpec
    ↓
Structured document
    ↓
Renderer
    ↓
PDF
```

The renderer can initially be implemented through a controlled HTML/CSS or document-rendering pipeline behind an ArtifactRenderer interface.

The important architectural rule is:

```text
PDF != canonical knowledge
```

The structured artifact content remains reusable.

---

# 31. MCP — Official Rust SDK

## Decision

Use the **official Rust MCP SDK (`rmcp`)**.

---

## Why

BrahmiOS needs to act as both:

```text
MCP Host / Client
MCP Server
```

The official Rust SDK supports building clients and servers using Rust and Tokio.

That aligns exactly with the BrahmiOS control plane.

---

## Logical MCP domains

```text
Repository MCP
Parser MCP
Knowledge MCP
Memory MCP
Event/Lineage MCP
Model MCP
Artifact MCP
Workflow MCP
Collaboration MCP
External MCP
Infrastructure MCP
```

---

# 32. MCP vs Native Calls

Do not make Rust services call themselves through MCP unnecessarily.

Use:

```text
Internal Rust:
direct trait/service invocation

External capability:
MCP

Remote worker:
gRPC/HTTP or MCP according to semantics
```

The same underlying service can be exposed through MCP.

Example:

```text
KnowledgeService
    ├── called directly by Rust agent
    └── exposed through Knowledge MCP
```

---

# 33. Capability Gateway

The Capability Gateway sits above MCP.

```text
Agent
  ↓
Capability Gateway
  ↓
MCP Host / Native Provider
```

Responsibilities:

```text
authorization
capability discovery
schema validation
risk policy
agent permission scope
token/tool budget
audit
routing
```

This allows a capability to migrate between:

```text
native Rust
MCP server
Python worker
external service
```

without changing the agent.

---

# 34. Frontend — React + TypeScript

## Decision

Use **React + TypeScript** for the web UI.

---

## Why

The UI is more than a chat page.

It will eventually contain:

```text
project browser
repository
chat
citations
artifact editor
image preview/editor
video timeline
voice controls
workflow designer
agent activity view
collaborative editing
```

A component-based frontend is appropriate for these independent but composable surfaces.

TypeScript improves contract consistency with JSON schemas generated from the Rust API.

---

# 35. Tiptap — Rich Text / Artifact Editing

## Decision

Use **Tiptap** for rich editable text-based artifacts.

---

## Why

BrahmiOS needs more than a textarea.

Artifacts may contain:

```text
headings
paragraphs
tables
images
comments
citations
AI modifications
structured selections
```

Tiptap provides a structured editor model and integrates with collaboration systems.

---

# 36. Yjs — Real-Time Collaboration

## Decision

Use **Yjs when realtime collaborative editing is activated**.

Do not require Yjs for the earliest single-user workflow.

---

## Why

Yjs is a CRDT implementation designed for collaborative state synchronization.

This supports:

```text
multiple users editing
offline changes
conflict-free merging
presence
cursor state
AI + human edits
```

Tiptap integrates directly with Yjs.

---

## Architectural role

```text
User A ─┐
User B ─┼── Yjs Document
AI Edit ─┘
```

USDM remains the canonical repository representation at committed/version boundaries.

Yjs manages active collaborative editing state.

---

# 37. Containerization — Docker Compose Initially

## Decision

Use containers to isolate runtime dependencies.

Initial topology:

```text
brahmios-core
postgres
qdrant
parser-worker
model-worker
llama-server
voice-worker
web-ui
```

---

## Why Docker Compose initially

One-node on-prem deployment does not justify Kubernetes.

Compose provides:

```text
repeatable builds
isolated dependencies
controlled versions
easy local deployment
service restart
volume management
```

---

## Why not Kubernetes yet?

Kubernetes solves problems we do not initially have:

```text
large node pools
automatic rescheduling across hosts
cluster networking
horizontal service scaling
multi-node GPU scheduling
```

When those become real requirements, containers already give us the migration path.

---

# 38. GPU Strategy

The current machine has one NVIDIA RTX GPU.

GPU memory is the scarce resource.

BrahmiOS should not attempt to keep every model loaded concurrently.

---

## Model residency manager

```text
Task Request
   ↓
Model Router
   ↓
Needed model already loaded?
   ├── yes → execute
   └── no
        ↓
   enough VRAM?
        ├── yes → load
        └── no → unload lower-priority model
```

Possible priority:

```text
active LLM
> realtime STT
> reranker
> embedding
> image generation
> video generation
```

depending on current operation.

Image/video generation can be queued rather than competing with real-time chat.

---

# 39. Model Registry

Every model should have metadata:

```rust
pub struct ModelDescriptor {
    pub id: ModelId,
    pub capability: ModelCapability,

    pub runtime: ModelRuntime,

    pub model_uri: String,

    pub quantization: Option<String>,

    pub context_profile: Option<ModelContextProfile>,

    pub gpu_memory_hint_mb: Option<u64>,

    pub license: Option<String>,

    pub status: ModelStatus,
}
```

This allows intelligent model routing.

---

# 40. Context Budget Integration

The selected model stack must expose model-specific context behavior to the Context Manager.

The Context Manager needs:

```text
maximum context
tokenizer
multimodal costs
output reserve
```

llama.cpp token counting is useful for locally served language models.

Multimodal costs should remain model-specific.

Never hard-code one global:

```text
image = N tokens
```

rule.

---

# 41. Observability

Use Rust's `tracing` ecosystem for structured application instrumentation.

Record:

```text
request_id
organization_id
project_id
session_id
task_id
agent_id
model_id
MCP tool
pipeline
artifact
```

Metrics:

```text
API latency
retrieval latency
model latency
token count
context utilization
MCP calls
agent count
GPU job duration
parser duration
artifact render duration
memory hits
answerability
```

---

# 42. Security

The stack must enforce:

```text
project authorization before retrieval
Argon2id password hashes
JWT/session tokens initially
capability-scoped agent permissions
no direct agent DB access
audit events
high-impact tool approvals
immutable frozen artifacts
voice profile consent
local network binding by default where appropriate
```

---

# 43. Technology We Are Deliberately Not Using Yet

## Redis

Reason:

One Rust control-plane process can manage volatile session/working state directly.

Add Redis only when active state must be shared across nodes/processes.

---

## Kubernetes

Reason:

Single-node deployment does not justify cluster orchestration.

---

## Neo4j

Reason:

Graph requirements need workload measurement first.

---

## A custom LLM runtime

Reason:

llama.cpp already provides mature local inference primitives.

BrahmiOS differentiation is in project knowledge, context, agent orchestration, and generation—not writing matrix kernels.

---

## A custom PDF parser from scratch

Reason:

Docling and other parsers provide strong starting capability.

BrahmiOS should differentiate through:

```text
universal parser routing
USDM normalization
enrichment
multimodal semantics
provenance
```

rather than reimplementing every file format.

---

# 44. Deployment Diagram

```text
                         Browser
                            │
                   React / TypeScript
                            │
                     HTTP / WebSocket
                            │
                            ▼
                  ┌──────────────────┐
                  │ BrahmiOS Core    │
                  │ Rust             │
                  │ Axum + Tokio     │
                  └───────┬──────────┘
                          │
       ┌──────────────────┼─────────────────────┐
       ▼                  ▼                     ▼
 PostgreSQL             Qdrant             Object Store
       │                  │                     │
       └──────────────────┼─────────────────────┘
                          │
                          ▼
                 Capability Gateway
                          │
                    Official Rust MCP
                          │
       ┌──────────────────┼─────────────────────┐
       ▼                  ▼                     ▼
 Parser Worker       Model Runtime        Media/Voice
 Python/Docling      llama.cpp            whisper.cpp
 FFmpeg              ONNX Runtime         Kokoro
 PyTorch             Python models        FFmpeg
       │                  │                     │
       └──────────────────┼─────────────────────┘
                          │
                         GPU
                    NVIDIA RTX / CUDA
```

---

# 45. Processing Flow — Uploaded PowerPoint

```text
User uploads deck.pptx
       ↓
Rust Repository
       ↓
Object Store
       ↓
Parser MCP
       ↓
Docling Worker
       ↓
Parser Output
       ↓
Rust USDM Normalizer
       ↓
USDM:
Object
Slides
Titles
Paragraphs
Images
Tables
       ↓
Enrichment:
OCR
Vision
Entities
Knowledge Objects
Embeddings
       ↓
PostgreSQL + Qdrant
       ↓
READY
```

---

# 46. Processing Flow — Voice Query

```text
User presses microphone
       ↓
React captures audio
       ↓
WebSocket
       ↓
VAD
       ↓
whisper.cpp
       ↓
"Show me the last proposal submitted to DOT"
       ↓
Task Router
       ↓
Direct / Single Agent
       ↓
Event MCP
       ↓
Repository MCP
       ↓
Evidence
       ↓
LLM
       ↓
"Version 4 was submitted..."
       ↓
Kokoro TTS
       ↓
stream audio to browser
```

---

# 47. Processing Flow — Generate Short Video

```text
User:
"Turn this PDF into a 45-second executive video."
       ↓
Task Router
       ↓
Swarm
       ↓
Research Agent
Narrative Agent
Visual Agent
Artifact Agent
       ↓
ArtifactSpec
       ↓
Storyboard
       ↓
Source asset retrieval
       +
Image/video generation
       +
Narration generation
       ↓
TTS
       ↓
FFmpeg composition
       ↓
MP4
       ↓
USDM Object
       ↓
Lineage
       ↓
Search index
```

---

# 48. Processing Flow — Custom Voice

```text
Authorized user provides voice samples
       ↓
Consent validation
       ↓
USDM Audio Objects
       ↓
Voice Dataset Pipeline
       ↓
Voice Adaptation Provider
       ↓
Voice Profile
       ↓
Model Registry
       ↓
Artifact / TTS pipeline
```

A custom voice must not become globally available merely because training succeeded.

Authorization remains organization/user scoped.

---

# 49. Recommended Version 1 Runtime Boundaries

## In Rust process

```text
API
authorization
workspace
USDM
repository service
memory coordinator
context manager
knowledge planner
task router
agent runtime
swarm coordinator
capability gateway
MCP host
events
lineage
artifact orchestration
```

## Separate process / service

```text
PostgreSQL
Qdrant
llama.cpp
Docling worker
image/video generation worker
TTS worker when Python-backed
```

## Native library / subprocess where appropriate

```text
whisper.cpp
FFmpeg
ONNX Runtime
```

---

# 50. Final Recommendation

The BrahmiOS stack deliberately avoids treating one framework as the center of the system.

The center of BrahmiOS is the **architecture contract**.

```text
Rust
  = operating system

USDM
  = knowledge ABI

PostgreSQL
  = durable truth

Qdrant
  = semantic index

Docling / FFmpeg / AI models
  = understanding providers

llama.cpp / ONNX / Python
  = model runtimes

Memory + Context Manager
  = model cognition support

Task Router + Agent Runtime + Swarm
  = reasoning/execution fabric

MCP
  = capability bus

Artifact Studio
  = creation engine

whisper.cpp + TTS provider
  = voice interface
```

This division is intentional.

It allows BrahmiOS to replace individual technologies as the AI ecosystem changes while preserving the platform's most valuable intellectual property:

```text
project knowledge model
universal multimodal representation
retrieval strategy
memory semantics
context budgeting
agent orchestration
capability security
artifact lineage
GPT-like iterative creation
```

That is where BrahmiOS should differentiate.
