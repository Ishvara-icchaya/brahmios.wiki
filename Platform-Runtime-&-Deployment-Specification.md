# BrahmiOS
# Volume VII — Platform Runtime & Deployment Specification
## Specification Version 1.0

**Document Status:** Architecture Baseline / Engineering Specification  
**Platform:** BrahmiOS — Local-First Multimodal AI Project Operating System  
**Primary Implementation Language:** Rust  
**Specification Version:** 1.0  
**Date:** 2026-08-10

**Depends On:**
- Volume I — Universal Semantic Document Model (USDM) Specification v1.0
- Volume II — Knowledge Retrieval & Memory Fabric Specification v1.0
- Volume III — Agent Fabric, Swarm & MCP Specification v1.0
- Volume IV — Artifact Studio Specification v1.0
- Volume V — Workspace, Repository & Security Specification v1.0
- Volume VI — Model Fabric Specification v1.0

---

## Abstract

The BrahmiOS Platform Runtime & Deployment layer converts the logical architecture defined in Volumes I–VI into an executable, observable, recoverable, scalable software platform.

The runtime is responsible for answering a different class of questions than the semantic, agent, repository, or model layers:

```text
Which process runs this service?
How does a request enter the platform?
How are services discovered?
Where is state persisted?
How are background jobs executed?
How is GPU work scheduled?
How do workers communicate?
How does the platform start and stop safely?
How are failures isolated?
How are upgrades performed?
How is the system backed up?
How is it monitored?
How does one laptop evolve into an on-prem cluster or cloud deployment?
```

The initial BrahmiOS deployment target is deliberately pragmatic:

```text
Single on-prem workstation/laptop
24 CPU cores
NVIDIA RTX GPU
32 GB RAM
local storage
local model execution
```

However, the architecture MUST NOT encode assumptions that permanently bind BrahmiOS to one machine.

The runtime therefore follows a progressive deployment model:

```text
Development Monolith
        ↓
Single-Node Modular Runtime
        ↓
Multi-Process Node
        ↓
Dedicated GPU Workers
        ↓
On-Prem Cluster
        ↓
Hybrid / Cloud Deployment
```

The key architectural principle is:

> **Distribution is a deployment concern, not a domain-model concern.**

The same Workspace, USDM, Repository, Knowledge, Agent, Artifact, and Model contracts should operate whether services are in one Rust process or distributed across many machines.

---

# Part I — Runtime Objectives

# 1. Purpose

This specification defines:

- executable runtime topology;
- process boundaries;
- Rust service host;
- API gateway;
- background job system;
- event infrastructure;
- service communication;
- runtime configuration;
- storage topology;
- model/GPU workers;
- parser workers;
- artifact workers;
- media workers;
- MCP processes;
- task execution;
- concurrency;
- backpressure;
- scheduling;
- health checks;
- readiness;
- graceful shutdown;
- observability;
- logs;
- metrics;
- traces;
- deployment packaging;
- containers;
- local development;
- single-node production;
- on-prem clusters;
- Kubernetes evolution;
- cloud/hybrid evolution;
- backup/recovery;
- upgrade/migration;
- high availability;
- disaster recovery;
- capacity planning;
- performance isolation;
- runtime security;
- Rust interfaces and configuration.

---

# 2. Runtime Position

```text
                        USERS / CLIENTS
                              │
                              ▼
                       BrahmiOS Frontend
                              │
                              ▼
                         API / Gateway
                              │
             ┌────────────────┼─────────────────┐
             ▼                ▼                 ▼
         Workspace        Repository       Cognitive API
             │                │                 │
             └────────────────┼─────────────────┘
                              ▼
                       Runtime Services
                              │
      ┌───────────────────────┼────────────────────────┐
      ▼                       ▼                        ▼
 Background Workers       Model Workers           MCP Processes
      │                       │                        │
      └───────────────────────┼────────────────────────┘
                              ▼
                         Persistence
               PostgreSQL / Qdrant / Object Store
```

---

# 3. Core Runtime Principles

## 3.1 Modular Monolith First

The initial deployment SHOULD favor a modular Rust application rather than prematurely creating dozens of network microservices.

## 3.2 Service Contracts Before Service Distribution

Every major subsystem exposes stable Rust traits/contracts so it can later move out-of-process without changing domain behavior.

## 3.3 Stateless Compute Where Practical

Durable state belongs in repositories/databases/object stores, not process memory.

## 3.4 In-Memory State Is Allowed for Ephemeral Work

Rust structures are preferred over introducing Redis solely for:

```text
temporary queues
short-lived caches
active request state
local coordination
```

when running on one node.

## 3.5 Durable Jobs Require Durable State

A task that must survive process restart MUST have durable job metadata.

## 3.6 GPU Is a Shared Scarce Resource

LLM inference, vision, diffusion, video, and training must be scheduled rather than independently assuming GPU availability.

## 3.7 Backpressure Is Mandatory

The runtime must reject, delay, or queue work rather than exhausting RAM/VRAM.

## 3.8 Failures Are Contained

Parser/model/media worker failure SHOULD NOT terminate the platform control plane.

## 3.9 Observability Is Built In

Every major request should be traceable through:

```text
API
Task Router
Agent
MCP
Repository
Model
Artifact
```

## 3.10 Local-First Does Not Mean Local-Only

Deployment topology may later span local and cloud resources while preserving policy controls.

---

# Part II — Logical Runtime Components

# 4. Runtime Component Map

```text
brahmios-server
│
├── API Host
├── Identity / Session
├── Workspace / Authorization
├── Repository
├── USDM
├── Knowledge Retrieval
├── Memory
├── Context Assembly
├── Task Router
├── Agent / Swarm Coordinator
├── Capability Gateway
├── MCP Host
├── Artifact Studio
├── Model Fabric Control Plane
├── Job Manager
├── Event Manager
├── Audit / Telemetry
└── Runtime Administration

Worker Processes
│
├── parser-worker
├── model-worker
├── vision-worker
├── media-worker
├── artifact-render-worker
├── training-worker
└── optional MCP servers
```

Not every worker must exist as a separate process in v1.

---

# Part III — Deployment Profiles

# 5. Development Profile

```text
Single Rust process
PostgreSQL
Qdrant
Filesystem object store
Local model runtime
Optional Python worker
```

Goal:

```text
fast development
simple debugging
minimal operational overhead
```

---

# 6. Single-Node Production Profile

```text
BrahmiOS API / Control Plane
PostgreSQL
Qdrant
Object Store
Model Runtime
Worker Runtime
Reverse Proxy
```

Services may run as separate containers/processes on one host.

---

# 7. On-Prem Cluster Profile

```text
Control Node(s)
Database Node
Vector Node(s)
Object Storage
CPU Worker Pool
GPU Worker Pool
MCP Integration Nodes
```

---

# 8. Hybrid Profile

```text
On-Prem BrahmiOS
    │
    ├── Local Repository
    ├── Local Models
    ├── Local Knowledge
    │
    └── Policy-controlled External Capabilities
              │
              ├── cloud model
              ├── cloud video generation
              └── enterprise SaaS MCP
```

---

# Part IV — Rust Runtime Host

# 9. Application Runtime

BrahmiOS SHOULD use Tokio as the primary asynchronous runtime.

Representative startup:

```rust
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let config = RuntimeConfig::load()?;

    let platform = PlatformRuntime::bootstrap(config).await?;

    platform.run().await
}
```

---

# 10. PlatformRuntime

```rust
pub struct PlatformRuntime {
    pub services: ServiceRegistry,
    pub workers: WorkerSupervisor,
    pub telemetry: TelemetryRuntime,
    pub shutdown: ShutdownCoordinator,
}
```

---

# 11. Bootstrap Sequence

```text
Load Configuration
      ↓
Initialize Telemetry
      ↓
Connect PostgreSQL
      ↓
Run/Validate Migrations
      ↓
Connect Object Store
      ↓
Connect Qdrant
      ↓
Initialize Security
      ↓
Initialize Repositories
      ↓
Initialize Model Registry
      ↓
Initialize MCP Registry
      ↓
Start Worker Supervisor
      ↓
Start API
      ↓
Mark Ready
```

---

# Part V — API Runtime

# 12. HTTP Framework

A Rust HTTP framework such as Axum is suitable for the API/control plane.

---

# 13. API Families

```text
/api/v1/auth
/api/v1/organizations
/api/v1/projects
/api/v1/repository
/api/v1/search
/api/v1/chat
/api/v1/agents
/api/v1/artifacts
/api/v1/models
/api/v1/jobs
/api/v1/admin
```

---

# 14. Streaming

BrahmiOS SHOULD support:

```text
Server-Sent Events
WebSocket
streaming HTTP responses
```

for:

```text
LLM tokens
agent progress
artifact generation progress
voice interaction
job status
```

---

# 15. Request Context

```rust
pub struct RequestContext {
    pub request_id: RequestId,
    pub access: AccessContext,
    pub trace_id: TraceId,
    pub deadline: Option<Instant>,
}
```

---

# Part VI — Internal Communication

# 16. In-Process Communication

Initial modules SHOULD use direct Rust calls/traits.

This avoids unnecessary serialization and network overhead.

---

# 17. Out-of-Process Communication

When a service becomes distributed, preferred contracts may use:

```text
gRPC
HTTP/JSON
streaming RPC
```

depending on workload.

---

# 18. Protocol Rule

Do not expose internal database schemas as service contracts.

Service contracts use domain DTOs.

---

# 19. MCP Boundary

MCP remains the standardized tool/integration boundary for agents and external capability servers.

It is not required for ordinary internal service-to-service calls.

---

# Part VII — Service Registry

# 20. ServiceRegistry

```rust
pub struct ServiceRegistry {
    pub workspace: Arc<dyn WorkspaceService>,
    pub authorization: Arc<dyn AuthorizationService>,
    pub repository: Arc<dyn RepositoryService>,
    pub knowledge: Arc<dyn KnowledgeService>,
    pub memory: Arc<dyn MemoryService>,
    pub agents: Arc<dyn AgentFabricService>,
    pub artifacts: Arc<dyn ArtifactStudioService>,
    pub models: Arc<dyn ModelFabricService>,
}
```

---

# 21. Dependency Injection

Dependencies SHOULD be constructed explicitly at bootstrap.

Avoid hidden global mutable state.

---

# Part VIII — Background Job Fabric

# 22. Why Jobs Exist

Many BrahmiOS operations exceed normal request latency:

```text
document parsing
video processing
embedding generation
large indexing
artifact rendering
image generation
video generation
fine-tuning
re-indexing
backup
```

These become jobs.

---

# 23. Job

```rust
pub struct Job {
    pub id: JobId,

    pub organization_id: OrganizationId,
    pub project_id: Option<ProjectId>,

    pub job_type: JobType,

    pub priority: JobPriority,

    pub status: JobStatus,

    pub payload: serde_json::Value,

    pub created_at: DateTime<Utc>,
    pub started_at: Option<DateTime<Utc>>,
    pub completed_at: Option<DateTime<Utc>>,

    pub retry: RetryState,
}
```

---

# 24. Job Status

```rust
pub enum JobStatus {
    Pending,
    Queued,
    Running,
    Waiting,
    Succeeded,
    Failed,
    Cancelled,
}
```

---

# 25. Job Priority

```rust
pub enum JobPriority {
    Interactive,
    High,
    Normal,
    Background,
    Maintenance,
}
```

---

# 26. Durable Job State

Job metadata SHOULD be stored in PostgreSQL when restart survival matters.

---

# 27. Initial Queue Strategy

For single-node v1:

```text
PostgreSQL durable job table
        +
Tokio in-process dispatch channels
```

is sufficient.

Redis is not required.

---

# 28. Distributed Queue Evolution

When multi-node workers are introduced, BrahmiOS may adopt:

```text
PostgreSQL SKIP LOCKED
NATS JetStream
Kafka
other durable broker
```

based on scale.

The domain Job contract remains unchanged.

---

# Part IX — Job Leasing

# 29. Worker Lease

Distributed workers SHOULD lease jobs rather than permanently claim them.

```rust
pub struct JobLease {
    pub job_id: JobId,
    pub worker_id: WorkerId,
    pub lease_expires_at: DateTime<Utc>,
}
```

---

# 30. Lease Recovery

If a worker dies:

```text
lease expires
   ↓
job becomes eligible
   ↓
retry / reassignment
```

---

# Part X — Worker Architecture

# 31. Worker

```rust
#[async_trait]
pub trait Worker: Send + Sync {
    fn capabilities(&self) -> WorkerCapabilities;

    async fn execute(
        &self,
        job: LeasedJob,
    ) -> Result<JobResult, WorkerError>;
}
```

---

# 32. Worker Capabilities

```rust
pub struct WorkerCapabilities {
    pub job_types: Vec<JobType>,
    pub gpu: bool,
    pub memory_bytes: Option<u64>,
    pub labels: Vec<String>,
}
```

---

# 33. Worker Types

```text
CPU Worker
Parser Worker
Embedding Worker
GPU Inference Worker
Vision Worker
Artifact Renderer
Media Worker
Training Worker
Maintenance Worker
```

---

# Part XI — Worker Supervisor

# 34. WorkerSupervisor

```rust
pub struct WorkerSupervisor {
    pub workers: Vec<WorkerHandle>,
    pub scheduler: Arc<dyn JobScheduler>,
}
```

---

# 35. Supervision

The supervisor handles:

```text
worker startup
worker health
restart
job lease cleanup
graceful shutdown
```

---

# Part XII — Scheduling

# 36. JobScheduler

```rust
#[async_trait]
pub trait JobScheduler: Send + Sync {
    async fn submit(
        &self,
        job: NewJob,
    ) -> Result<JobId, SchedulerError>;

    async fn acquire(
        &self,
        worker: WorkerCapabilities,
    ) -> Result<Option<LeasedJob>, SchedulerError>;

    async fn complete(
        &self,
        result: JobResult,
    ) -> Result<(), SchedulerError>;
}
```

---

# 37. Scheduling Factors

```text
priority
job age
GPU requirement
RAM requirement
VRAM requirement
worker capability
project quota
interactive demand
estimated execution time
```

---

# Part XIII — Backpressure

# 38. Backpressure Sources

```text
HTTP request rate
job queue
database pool
embedding queue
GPU queue
artifact rendering
video processing
```

---

# 39. Backpressure Responses

The runtime may:

```text
queue
rate limit
return 429
defer background work
reduce concurrency
route to fallback model
reject oversized task
```

---

# 40. Bounded Channels

Tokio channels SHOULD be bounded for workload paths where unbounded growth could exhaust memory.

---

# Part XIV — Concurrency

# 41. Concurrency Classes

Different workloads require different limits.

Example:

```text
HTTP lightweight requests       high concurrency
PostgreSQL operations           pool-limited
document parsing                CPU-limited
embedding                       batched
large LLM                       VRAM-limited
image generation                GPU-limited
video generation                serialized/queued initially
training                        maintenance/explicit
```

---

# 42. Semaphore Control

```rust
pub struct RuntimeLimits {
    pub parser_slots: Arc<Semaphore>,
    pub gpu_inference_slots: Arc<Semaphore>,
    pub image_generation_slots: Arc<Semaphore>,
    pub video_generation_slots: Arc<Semaphore>,
}
```

---

# Part XV — Event Infrastructure

# 43. Events vs Jobs

```text
Job
    requests work.

Event
    records that something happened.
```

---

# 44. Domain Event

```rust
pub struct DomainEvent {
    pub id: EventId,
    pub event_type: String,
    pub aggregate: ResourceReference,
    pub organization_id: OrganizationId,
    pub project_id: Option<ProjectId>,
    pub occurred_at: DateTime<Utc>,
    pub payload: serde_json::Value,
}
```

---

# 45. Event Uses

Events drive:

```text
audit
index updates
artifact lifecycle
notifications
memory updates
lineage
analytics
```

---

# 46. Initial Event Strategy

For v1:

```text
transactional database event/outbox
      ↓
local dispatcher
```

is preferable to introducing a full event broker immediately.

---

# Part XVI — Transactional Outbox

# 47. Outbox Pattern

When a durable state change and event must remain consistent:

```text
Database Transaction
   ├── update domain state
   └── insert outbox event
COMMIT
```

A dispatcher later publishes/processes the event.

---

# 48. Why Outbox

This prevents:

```text
database committed
event lost
```

or:

```text
event emitted
database rollback
```

---

# Part XVII — PostgreSQL Runtime

# 49. PostgreSQL Responsibilities

```text
identity
workspace
authorization
repository metadata
USDM structured metadata
versions
events
lineage
jobs
audit
model registry
artifact state
```

---

# 50. Connection Pool

Use a bounded asynchronous pool.

```rust
pub struct DatabaseConfig {
    pub url: SecretString,
    pub max_connections: u32,
    pub min_connections: u32,
}
```

---

# 51. Transactions

Operations that change multiple authoritative records SHOULD use database transactions.

---

# Part XVIII — Qdrant Runtime

# 52. Qdrant Responsibilities

Qdrant owns retrieval projections:

```text
text embeddings
image embeddings
SearchDocument vectors
retrieval payload
```

---

# 53. Qdrant Is Rebuildable

Durable repository/USDM data SHOULD be sufficient to reconstruct indexes where practical.

---

# 54. Index Jobs

Embedding/indexing occurs asynchronously.

```text
USDM Ready
  ↓
Index Job
  ↓
Embedding Model
  ↓
Qdrant Upsert
  ↓
IndexReady Event
```

---

# Part XIX — Object Storage Runtime

# 55. Initial Object Store

The first deployment MAY use local filesystem storage.

---

# 56. Object Store Evolution

```text
Filesystem
    ↓
MinIO / S3-compatible
    ↓
enterprise object store / cloud
```

---

# 57. Atomic Writes

Object writes SHOULD use:

```text
temporary object
checksum
atomic finalize/rename
```

where supported.

---

# Part XX — Model Runtime Deployment

# 58. Model Control Plane vs Model Worker

```text
Model Fabric Control Plane
    registry/routing/policy
             │
             ▼
        Model Worker
    actual model execution
```

---

# 59. Local Model Worker

A local worker may expose:

```text
Unix socket
localhost HTTP
gRPC
native process bridge
```

---

# 60. Runtime Isolation

Heavy model runtimes SHOULD be isolatable into separate processes so:

```text
OOM
CUDA failure
runtime crash
```

does not terminate the API/control plane.

---

# 61. GPU Worker Registration

```rust
pub struct GpuWorkerRegistration {
    pub worker_id: WorkerId,
    pub device_name: String,
    pub vram_total: u64,
    pub vram_available: u64,
    pub capabilities: Vec<ModelCapability>,
}
```

---

# Part XXI — GPU Scheduling

# 62. GPU Scheduler

The GPU scheduler coordinates:

```text
LLM
vision
image generation
video generation
training
```

---

# 63. GPU Priority

Suggested initial order:

```text
1. Interactive voice/chat
2. User-visible agent execution
3. Artifact generation
4. Ingestion/vision indexing
5. Background re-indexing
6. Training
```

---

# 64. VRAM Reservation

Workers SHOULD report estimated and actual VRAM use.

---

# 65. Model Eviction

The scheduler cooperates with Model Fabric to unload models when a higher-priority workload needs VRAM.

---

# Part XXII — Parser Runtime

# 66. Parser Workers

Universal parsing can include third-party libraries and potentially unsafe/complex formats.

Parser workers SHOULD be isolatable.

---

# 67. Parser Job

```rust
pub struct ParseJob {
    pub source: RepositoryVersionReference,
    pub parser_profile: ParserProfile,
}
```

---

# 68. Parser Output

```text
USDM Elements
Representations
Extracted Media
Processing Events
Warnings
```

---

# 69. Parser Sandbox

Production deployments SHOULD consider:

```text
container isolation
resource limits
temporary filesystem
network disabled by default
```

for untrusted documents.

---

# Part XXIII — Artifact Runtime

# 70. Artifact Jobs

```text
document rendering
PPTX rendering
PDF generation
image composition
audio generation
video composition
export package
```

---

# 71. Artifact Render Worker

```rust
pub struct ArtifactRenderJob {
    pub artifact_uri: UsdmUri,
    pub artifact_version: ArtifactVersionId,
    pub target: RepresentationFormat,
}
```

---

# 72. Deterministic Render

Given:

```text
artifact version
template version
renderer version
assets
```

the platform SHOULD strive for reproducible output.

---

# Part XXIV — Media Runtime

# 73. Media Worker

Media workloads include:

```text
video transcoding
scene extraction
thumbnail generation
audio extraction
waveform generation
frame sampling
```

---

# 74. FFmpeg Boundary

A media worker MAY invoke FFmpeg or equivalent tooling behind a controlled process wrapper.

External binaries remain implementation details.

---

# Part XXV — Python Worker Boundary

# 75. Why Python Remains

Selected workloads may depend on mature Python ecosystems:

```text
fine-tuning
specialized vision
diffusion
voice cloning
experimental model pipelines
```

---

# 76. Python Worker Contract

```text
Rust Control Plane
      ↓
Typed Job
      ↓
Worker Protocol
      ↓
Python Process
      ↓
Structured Result / Artifact
```

---

# 77. No Python Domain Authority

Python workers SHOULD NOT directly own:

```text
authorization
workspace state
project membership
canonical USDM identity
artifact lifecycle
```

They execute bounded computational tasks.

---

# Part XXVI — MCP Runtime

# 78. MCP Host

The MCP Host manages:

```text
server registry
connections
tool discovery
tool invocation
timeouts
security context
normalization
```

---

# 79. MCP Process Modes

Servers may run:

```text
in-process
local child process
local container
remote network endpoint
```

---

# 80. MCP Supervision

Local MCP processes SHOULD be supervised for:

```text
startup
health
restart
shutdown
```

---

# Part XXVII — Runtime Configuration

# 81. Configuration Sources

Recommended precedence:

```text
defaults
configuration file
environment variables
secret store
command-line override
```

---

# 82. RuntimeConfig

```rust
pub struct RuntimeConfig {
    pub server: ServerConfig,
    pub database: DatabaseConfig,
    pub qdrant: QdrantConfig,
    pub object_store: ObjectStoreConfig,
    pub models: ModelRuntimeConfig,
    pub workers: WorkerConfig,
    pub telemetry: TelemetryConfig,
    pub security: SecurityRuntimeConfig,
}
```

---

# 83. Environment Profiles

```text
development
test
demo
production
```

---

# 84. Secrets Are Not Configuration Files

Secret values should be referenced, not committed into source-controlled configuration.

---

# Part XXVIII — Feature Flags

# 85. Feature Flags

Optional capabilities MAY be gated:

```text
external_models
video_generation
voice_cloning
collaboration
distributed_workers
experimental_agent
```

---

# 86. Feature Flags vs Authorization

Feature flag:

```text
is capability deployed/enabled?
```

Authorization:

```text
may this user perform it?
```

They are separate.

---

# Part XXIX — Health

# 87. Liveness

Liveness answers:

```text
Is the process alive?
```

---

# 88. Readiness

Readiness answers:

```text
Can this process safely serve requests?
```

---

# 89. Dependency Health

Readiness may depend on:

```text
PostgreSQL
Repository
Qdrant
required model runtime
```

Optional services should not necessarily make the entire platform unready.

---

# 90. Health Endpoint

```text
/health/live
/health/ready
```

---

# Part XXX — Graceful Shutdown

# 91. Shutdown Sequence

```text
Stop accepting new work
      ↓
Mark not ready
      ↓
Drain interactive requests
      ↓
Stop acquiring new jobs
      ↓
Finish/cancel jobs by policy
      ↓
Release leases
      ↓
Flush telemetry
      ↓
Close database pools
      ↓
Exit
```

---

# 92. Cancellation

Long-running operations SHOULD accept cancellation tokens.

---

# Part XXXI — Observability

# 93. Three Pillars

```text
Logs
Metrics
Traces
```

---

# 94. OpenTelemetry

BrahmiOS SHOULD use OpenTelemetry-compatible instrumentation where practical.

---

# 95. Trace Context

A user request should preserve correlation across:

```text
request
task
agent
MCP
model
job
artifact
```

---

# 96. Trace IDs

```rust
pub struct TraceContext {
    pub trace_id: TraceId,
    pub span_id: SpanId,
    pub parent_span_id: Option<SpanId>,
}
```

---

# Part XXXII — Logging

# 97. Structured Logs

Prefer structured fields:

```text
timestamp
level
service
request_id
trace_id
organization_id
project_id
job_id
agent_id
model_id
event
```

---

# 98. Sensitive Data

Logs MUST avoid:

```text
passwords
API keys
full secrets
unnecessary document content
raw prompts by default
```

---

# Part XXXIII — Metrics

# 99. Platform Metrics

```text
HTTP request rate
HTTP latency
error rate
active sessions
job queue depth
job latency
worker utilization
DB pool utilization
Qdrant latency
object-store latency
GPU utilization
VRAM
model load latency
tokens/sec
artifact render latency
```

---

# 100. Project Metrics

Project-level metrics may exist, but must respect authorization/privacy.

---

# Part XXXIV — Runtime Audit

# 101. Operational Logs vs Audit

Runtime logs are not a substitute for the security Audit Event system defined in Volume V.

---

# Part XXXV — Error Model

# 102. Error Classes

```rust
pub enum PlatformErrorClass {
    Validation,
    Authentication,
    Authorization,
    NotFound,
    Conflict,
    ResourceExhausted,
    DependencyUnavailable,
    Timeout,
    Cancelled,
    Internal,
}
```

---

# 103. External Errors

Internal stack traces SHOULD NOT be returned to normal clients.

---

# 104. Correlation

User-facing errors SHOULD include a request/correlation identifier.

---

# Part XXXVI — Retry

# 105. Retryable Failures

Potential retry:

```text
temporary network failure
worker crash
provider timeout
database serialization conflict
temporary model load failure
```

---

# 106. Non-Retryable Failures

Do not blindly retry:

```text
authorization denial
invalid input
unsupported format
policy violation
deterministic validation failure
```

---

# 107. Retry Policy

```rust
pub struct RetryPolicy {
    pub max_attempts: u32,
    pub initial_delay_ms: u64,
    pub max_delay_ms: u64,
    pub backoff_multiplier: f32,
    pub jitter: bool,
}
```

---

# Part XXXVII — Idempotency

# 108. Idempotent APIs

Creation/side-effect APIs SHOULD support idempotency where retries could duplicate work.

---

# 109. Idempotency Key

```text
Idempotency-Key: ...
```

---

# 110. Job Idempotency

Workers SHOULD design around:

```text
at-least-once execution
```

where possible.

---

# Part XXXVIII — Deployment Packaging

# 111. Local Development

Possible developer command:

```text
brahmios dev
```

which starts required local services or validates their availability.

---

# 112. Binary Packaging

Rust services can be distributed as native binaries.

---

# 113. Container Packaging

Production components SHOULD also support OCI containers.

---

# 114. Container Images

Potential images:

```text
brahmios-server
brahmios-worker
brahmios-model-worker
brahmios-parser-worker
brahmios-training-worker
```

---

# Part XXXIX — Docker Compose Profile

# 115. Initial Compose Topology

```yaml
services:
  postgres:
    image: postgres

  qdrant:
    image: qdrant/qdrant

  brahmios:
    image: brahmios/server

  model-worker:
    image: brahmios/model-worker
```

Object storage may initially be a mounted host volume.

---

# 116. Why Compose First

For a single-node demo/on-prem installation, Compose provides:

```text
repeatable startup
service isolation
volume management
simple networking
low operational burden
```

without Kubernetes complexity.

---

# Part XL — NVIDIA Container Runtime

# 117. GPU Containers

GPU workers MAY run in NVIDIA-enabled containers.

---

# 118. Device Access

Only GPU workloads should receive GPU device access.

The database/API containers do not require it.

---

# Part XLI — Kubernetes Evolution

# 119. Kubernetes Is Not Required for v1

Kubernetes becomes useful when BrahmiOS needs:

```text
multiple nodes
worker autoscaling
high availability
rolling deployment
GPU node pools
service discovery
```

---

# 120. Kubernetes Mapping

```text
brahmios-server          Deployment
worker                   Deployment
gpu-worker               Deployment / node selector
postgres                 managed/external or StatefulSet
qdrant                   StatefulSet/cluster
object storage           external/cluster service
MCP servers              Deployment
```

---

# 121. GPU Scheduling

Kubernetes GPU resources can later map to Model Fabric worker registration and runtime scheduling.

---

# Part XLII — On-Prem Installation

# 122. Installation Package

An on-prem installation SHOULD provide:

```text
installer/bootstrap script
configuration template
container definitions
database migrations
health checks
backup utility
upgrade utility
diagnostics command
```

---

# 123. Offline Installation

BrahmiOS SHOULD support an offline package for environments without internet access.

Package may include:

```text
container images
Rust binaries
database images/packages
model artifacts
migration files
frontend assets
```

---

# 124. Model Package

Large model artifacts may be distributed separately from the core runtime.

---

# Part XLIII — Runtime Security

# 125. Network Exposure

Default single-node deployment SHOULD expose only required ports.

Database and Qdrant SHOULD not be publicly reachable.

---

# 126. Internal Network

Containers/services should use a private internal network.

---

# 127. TLS

External/client-facing production endpoints SHOULD use TLS.

---

# 128. Process Identity

Distributed deployments SHOULD use service identities for service-to-service authentication.

---

# 129. Least Privilege

Workers receive only:

```text
required filesystem mounts
required secrets
required network access
required GPU access
```

---

# Part XLIV — Resource Limits

# 130. CPU Limits

Parser/media workers may require CPU quotas to protect interactive workloads.

---

# 131. Memory Limits

Workers SHOULD have memory ceilings where process isolation permits.

---

# 132. Disk Limits

Temporary processing directories require quotas and cleanup.

---

# 133. Upload Limits

Configurable:

```text
max document size
max image size
max audio duration
max video duration
max archive expansion
```

---

# Part XLV — Temporary Storage

# 134. Scratch Space

Processing workers may use scratch directories.

---

# 135. Cleanup

Scratch content SHOULD be:

```text
job-scoped
automatically cleaned
excluded from canonical repository
```

---

# Part XLVI — Cache Runtime

# 136. Initial Cache

Use process-local bounded caches where appropriate.

Examples:

```text
authorization decisions
model metadata
tokenizer
small repository metadata
```

---

# 137. Distributed Cache

A distributed cache may be added later if actual multi-node behavior requires it.

Redis remains optional, not foundational.

---

# Part XLVII — Database Migration

# 138. Schema Versioning

Database schema changes MUST be versioned.

---

# 139. Migration Rule

Runtime startup SHOULD:

```text
detect schema version
validate compatibility
run approved migrations or refuse startup
```

---

# 140. Destructive Migration

Destructive production migrations SHOULD require explicit administrative action.

---

# Part XLVIII — USDM Schema Evolution

# 141. Semantic Versioning

USDM evolution requires compatibility handling independent of database schema.

---

# 142. Migration Strategy

Older USDM objects may be:

```text
read through compatibility adapter
migrated lazily
migrated in background
```

depending on change type.

---

# Part XLIX — API Versioning

# 143. API Version

Public API:

```text
/api/v1/...
```

---

# 144. Compatibility

Breaking changes require a new API version or compatibility layer.

---

# Part L — Backup

# 145. Backup Coordinator

```rust
pub trait BackupCoordinator {
    async fn create_backup(
        &self,
        request: BackupRequest,
    ) -> Result<BackupManifest, BackupError>;
}
```

---

# 146. Backup Order

A coordinated backup should preserve a recoverable point across:

```text
PostgreSQL
Object Store
Qdrant or rebuild metadata
configuration
```

---

# 147. Search Index Backup

Because Qdrant is a projection, the system MAY choose:

```text
snapshot Qdrant
```

or:

```text
rebuild after restore
```

depending on recovery-time objectives.

---

# Part LI — Restore

# 148. Restore Sequence

```text
Stop Writes
   ↓
Restore Database
   ↓
Restore Object Store
   ↓
Restore/Rebuild Qdrant
   ↓
Verify Digests
   ↓
Verify URI Resolution
   ↓
Run Integrity Check
   ↓
Start Platform
```

---

# Part LII — Disaster Recovery

# 149. Recovery Objectives

Production deployments SHOULD define:

```text
RPO — Recovery Point Objective
RTO — Recovery Time Objective
```

---

# 150. Initial Single-Node Reality

The first workstation deployment is not highly available.

This is acceptable for development/demo, but backups remain important.

---

# Part LIII — High Availability

# 151. HA Control Plane

Future:

```text
multiple stateless BrahmiOS API instances
load balancer
shared PostgreSQL
shared object storage
shared Qdrant
distributed workers
```

---

# 152. Session State

Security sessions SHOULD be durable/shared before introducing multiple API replicas.

---

# 153. Job State

Durable PostgreSQL-backed jobs allow workers/API processes to scale independently.

---

# Part LIV — Horizontal Scaling

# 154. CPU Worker Scaling

Add parser/index/artifact workers.

---

# 155. GPU Worker Scaling

Add GPU nodes and register their capabilities.

Model Fabric routes to eligible workers.

---

# 156. Project Affinity

Large deployments MAY use project/data affinity to reduce transfer cost.

---

# Part LV — Autoscaling

# 157. Autoscaling Signals

Potential signals:

```text
job queue depth
request latency
GPU queue
CPU utilization
model queue
```

---

# 158. On-Prem Constraint

Autoscaling on-prem may mean starting/stopping worker processes rather than provisioning new machines.

---

# Part LVI — Capacity Planning

# 159. Capacity Dimensions

```text
users
projects
repository bytes
documents
SearchDocuments
embedding vectors
concurrent chats
agent tasks
GPU requests
video minutes
artifact renders
```

---

# 160. Capacity Telemetry

Runtime metrics should enable empirical sizing rather than static guesses.

---

# Part LVII — Data Locality

# 161. Locality

Distributed workers should consider where data resides.

Avoid moving large video/model assets unnecessarily.

---

# 162. Signed/Scoped Object Access

Future workers MAY receive short-lived scoped object access rather than direct filesystem paths.

---

# Part LVIII — Model Artifact Distribution

# 163. Model Cache per Worker

GPU workers may cache models locally.

---

# 164. Model Distribution

```text
Model Registry
   ↓
Object Store
   ↓
Worker Cache
   ↓
Digest Verification
   ↓
Load
```

---

# 165. Cache Eviction

Workers evict model artifacts based on:

```text
disk pressure
usage
production pinning
```

---

# Part LIX — Deployment Update

# 166. Upgrade Flow

```text
Backup
   ↓
Compatibility Check
   ↓
Database Migration
   ↓
Deploy New Runtime
   ↓
Health Check
   ↓
Smoke Test
   ↓
Enable Traffic
```

---

# 167. Rollback

Runtime release rollback must consider database compatibility.

---

# Part LX — Release Artifact

# 168. Release Manifest

```rust
pub struct ReleaseManifest {
    pub platform_version: String,
    pub api_version: String,
    pub database_schema_version: String,
    pub usdm_version: String,
    pub components: Vec<ComponentVersion>,
}
```

---

# Part LXI — Runtime Administration

# 169. Administrative Commands

Potential CLI:

```text
brahmios status
brahmios doctor
brahmios migrate
brahmios backup
brahmios restore
brahmios models list
brahmios workers list
brahmios jobs list
brahmios integrity check
```

---

# 170. Doctor Command

`brahmios doctor` SHOULD verify:

```text
database
Qdrant
object store
GPU
model runtime
disk space
configuration
permissions
```

---

# Part LXII — Diagnostics

# 171. Support Bundle

An administrator MAY generate a support bundle containing:

```text
version manifest
sanitized logs
health status
configuration metadata
resource metrics
```

No project content/secrets by default.

---

# Part LXIII — Development Workflow

# 172. Developer Environment

Developers SHOULD be able to run:

```text
PostgreSQL
Qdrant
BrahmiOS
```

locally with optional model runtime.

---

# 173. Mock Services

Interfaces SHOULD permit mock implementations for:

```text
Model Fabric
Object Store
MCP
Artifact Renderer
```

---

# 174. Test Containers

Integration tests MAY start isolated database/vector dependencies.

---

# Part LXIV — Testing Runtime Behavior

# 175. Restart Tests

Verify:

```text
pending durable jobs survive restart
running leased jobs recover
sessions behave as designed
repository remains consistent
```

---

# 176. Failure Injection

Test:

```text
Qdrant unavailable
model worker crash
GPU OOM
database connection interruption
object-store failure
MCP timeout
```

---

# 177. Load Tests

Measure:

```text
chat latency
retrieval latency
ingestion throughput
embedding throughput
artifact render latency
job queue behavior
```

---

# Part LXV — Performance Budgets

# 178. Interactive Work

Interactive paths should minimize:

```text
network hops
serialization
model reloads
unbounded agent loops
```

---

# 179. Background Work

Expensive enrichment should move out of request path where possible.

---

# 180. Progressive Results

For long operations, expose:

```text
accepted
planning
retrieving
generating
rendering
completed
```

rather than blocking silently.

---

# Part LXVI — Agent Runtime

# 181. Agent Execution State

```rust
pub struct AgentExecutionRuntime {
    pub task_id: TaskId,
    pub status: AgentExecutionStatus,
    pub active_nodes: Vec<TaskNodeId>,
    pub cancellation: CancellationToken,
}
```

---

# 182. Durable Agent State

Long-running swarm state SHOULD be checkpointable if it must survive restart.

---

# 183. Agent Timeouts

Every task/node requires bounded execution policy.

---

# 184. Agent Concurrency

Swarm DAG parallelism is constrained by runtime resource limits.

A DAG may express parallel work, but the runtime decides how much can execute simultaneously.

---

# Part LXVII — Context Runtime

# 185. Context Assembly Is Request-Scoped

Context heaps are normally ephemeral.

Durable memory and summaries live in the Memory Fabric.

---

# 186. Token Budget Telemetry

Track:

```text
reserved system tokens
user tokens
history tokens
memory tokens
RAG tokens
multimodal tokens
output reservation
truncation
```

for debugging and tuning.

---

# Part LXVIII — Repository Ingestion Runtime

# 187. Ingestion DAG

```text
Upload
  ↓
Validate
  ↓
Store
  ↓
Parse
  ↓
USDM
  ├── Text Embedding
  ├── Image Understanding
  ├── Entity Extraction
  └── SearchDocument Build
        ↓
      Index
```

Independent enrichment steps can execute concurrently.

---

# 188. Partial Failure

If object detection fails but text parsing succeeds:

```text
repository object = PartiallyReady
```

rather than discarding successful work.

---

# Part LXIX — Eventual Consistency

# 189. Projection Consistency

Repository state may become durable before all search projections finish.

---

# 190. User Experience

The UI/API SHOULD expose readiness:

```text
Uploaded
Parsing
Searchable
Enrichment Pending
Ready
```

---

# Part LXX — Runtime Data Flow Example

# 191. "Create a proposal from my project"

```text
User
 ↓
API
 ↓
Authentication / AccessContext
 ↓
Task Router
 ↓
Swarm Coordinator
 ↓
Knowledge Retrieval
 ↓
Context Assembly
 ↓
Model Fabric
 ↓
Artifact Studio
 ↓
Render Job
 ↓
Repository
 ↓
Artifact Event
 ↓
UI
```

Each stage uses the same trace/correlation context.

---

# Part LXXI — Voice Runtime Example

# 192. Interactive Voice

```text
Browser/Desktop Mic
     ↓
WebSocket Audio Stream
     ↓
ASR Worker
     ↓
Partial Transcript
     ↓
Task Router
     ↓
Model Worker
     ↓
Streaming Response
     ↓
TTS Worker
     ↓
Audio Stream
```

---

# Part LXXII — Deployment Security Example

# 193. Restricted Project

```text
Project Classification = Restricted
         ↓
Model Fabric LocalOnly
         ↓
External MCP disabled for project data
         ↓
local object storage
         ↓
local retrieval
         ↓
local inference
```

The runtime enforces the policy even if external endpoints are configured globally.

---

# Part LXXIII — Suggested v1 Directory Layout

# 194. Repository

```text
brahmios/
├── Cargo.toml
├── crates/
│   ├── api/
│   ├── runtime/
│   ├── workspace/
│   ├── authorization/
│   ├── repository/
│   ├── usdm/
│   ├── knowledge/
│   ├── memory/
│   ├── context/
│   ├── agents/
│   ├── capability/
│   ├── mcp-host/
│   ├── artifact-studio/
│   ├── model-fabric/
│   ├── jobs/
│   ├── events/
│   ├── telemetry/
│   └── common/
│
├── workers/
│   ├── parser-worker/
│   ├── model-worker/
│   ├── media-worker/
│   └── training-worker/
│
├── migrations/
├── config/
├── deploy/
│   ├── compose/
│   ├── kubernetes/
│   └── onprem/
│
└── scripts/
```

---

# Part LXXIV — Suggested Runtime Dependencies

# 195. Rust Ecosystem

Representative technologies:

```text
Tokio                 async runtime
Axum                  HTTP/API
Serde                 serialization
SQLx                  PostgreSQL
Tracing               structured instrumentation
OpenTelemetry         distributed telemetry
Tower                 middleware
Reqwest               HTTP clients
Tonic                 optional gRPC
UUID / ULID            identifiers
Argon2                 local credential hashing
```

Exact crates remain implementation choices and should be pinned/version-reviewed.

---

# Part LXXV — Platform Topology v1

# 196. Recommended Five-Week/Demo Topology

```text
┌────────────────────────── SINGLE HOST ──────────────────────────┐
│                                                                │
│ Browser / Desktop UI                                           │
│          │                                                     │
│          ▼                                                     │
│     BrahmiOS Server                                            │
│     Rust + Axum + Tokio                                        │
│          │                                                     │
│   ┌──────┼─────────────┬──────────────┐                        │
│   ▼      ▼             ▼              ▼                        │
│ Postgres Qdrant   Object Storage   Job Runtime                  │
│                      │              │                           │
│                      │        ┌─────┴────────────┐              │
│                      │        ▼                  ▼              │
│                      │   Parser/CPU Worker   GPU Model Worker   │
│                      │                           │              │
│                      │                      NVIDIA RTX           │
│                      │                                          │
│                      └── generated/uploaded assets              │
│                                                                │
│ Optional Python Worker                                         │
│ for specialized ML/training                                    │
└────────────────────────────────────────────────────────────────┘
```

---

# Part LXXVI — What Not to Build Yet

# 197. Avoid Premature Infrastructure

The architecture does NOT require the initial implementation to include:

```text
Kubernetes
Kafka
Redis
service mesh
distributed tracing backend cluster
multi-region replication
autoscaling GPU fleet
complex microservice discovery
```

These become justified by operational need.

---

# Part LXXVII — What Must Be Designed Now

# 198. Preserve These Boundaries

Even in the single-node implementation, build stable boundaries for:

```text
ObjectStore
ModelRuntime
JobScheduler
Worker
RepositoryService
KnowledgeService
ArtifactStudioService
ModelFabricService
MCP Host
AuthorizationService
Telemetry
```

These are the seams that allow future distribution.

---

# Part LXXVIII — Conformance Requirements

# 199. Runtime Requirements

A conforming implementation MUST:

1. support asynchronous execution;
2. separate durable state from ephemeral process state;
3. provide durable background jobs for restart-sensitive work;
4. implement bounded concurrency/backpressure;
5. provide health/readiness;
6. support graceful shutdown;
7. expose structured telemetry;
8. isolate heavy worker failures where practical.

---

# 200. Deployment Requirements

The v1 implementation MUST:

1. run on a single on-prem host;
2. operate without mandatory cloud dependencies;
3. support PostgreSQL;
4. support Qdrant;
5. support local object storage;
6. support local GPU model execution;
7. permit optional Python workers;
8. provide repeatable startup/deployment.

---

# 201. Scalability Requirements

The architecture MUST allow:

```text
worker separation
GPU worker expansion
shared object storage
shared database
multiple API instances
distributed queue
Kubernetes deployment
```

without changing core domain contracts.

---

# 202. Security Requirements

Runtime deployment MUST:

1. preserve AccessContext across service boundaries;
2. keep internal databases off public interfaces;
3. protect secrets;
4. support TLS for exposed production endpoints;
5. enforce resource limits for untrusted/heavy workers;
6. retain audit correlation.

---

# Part LXXIX — Architecture Decisions

# 203. ADR-PRD-001 — Modular Monolith First

**Decision:** Start BrahmiOS as a modular Rust runtime with selectively separated heavy workers.

**Reason:** This maximizes development speed and debuggability while preserving service boundaries.

---

# 204. ADR-PRD-002 — Tokio Is the Primary Async Runtime

**Decision:** Use Tokio for asynchronous platform execution.

**Reason:** BrahmiOS requires concurrent I/O, streaming, workers, cancellation, and network services.

---

# 205. ADR-PRD-003 — Axum Is the Initial API Host

**Decision:** Use a Rust-native asynchronous HTTP layer such as Axum.

**Reason:** It integrates cleanly with Tokio/Tower and keeps the API control plane Rust-first.

---

# 206. ADR-PRD-004 — PostgreSQL Is the Durable Coordination Store

**Decision:** Durable jobs/events/control state may use PostgreSQL initially.

**Reason:** It avoids introducing Redis/message-broker dependencies before multi-node scale requires them.

---

# 207. ADR-PRD-005 — Redis Is Optional

**Decision:** Redis is not a foundational runtime dependency.

**Reason:** Rust in-memory structures handle ephemeral single-node state; PostgreSQL handles durable coordination.

---

# 208. ADR-PRD-006 — Transactional Outbox Before Event Broker

**Decision:** Use a database outbox for reliable domain-event dispatch initially.

**Reason:** It provides consistency with low operational complexity.

---

# 209. ADR-PRD-007 — Heavy Compute Is Isolatable

**Decision:** Models, parsers, media, and training can execute in supervised worker processes.

**Reason:** OOM/native-library failures must not destabilize the control plane.

---

# 210. ADR-PRD-008 — GPU Is Centrally Scheduled

**Decision:** GPU workloads cooperate through Model Fabric/runtime scheduling.

**Reason:** The initial workstation has one constrained GPU resource.

---

# 211. ADR-PRD-009 — Python Workers Are Compute Adapters

**Decision:** Python may execute specialized ML tasks but does not own BrahmiOS domain state.

**Reason:** This combines ecosystem maturity with a Rust-first control plane.

---

# 212. ADR-PRD-010 — Compose Before Kubernetes

**Decision:** Use native processes or Docker Compose for initial on-prem deployment.

**Reason:** Kubernetes does not improve a one-host five-week demo enough to justify the operational cost.

---

# 213. ADR-PRD-011 — Kubernetes Is a Deployment Evolution

**Decision:** Preserve interfaces that map naturally to Kubernetes later.

**Reason:** Multi-node scaling should not require redesigning BrahmiOS.

---

# 214. ADR-PRD-012 — Qdrant Is a Projection

**Decision:** Vector indexes are rebuildable from durable repository/USDM data.

**Reason:** This reduces coupling and simplifies recovery.

---

# 215. ADR-PRD-013 — Filesystem Object Storage Is Valid v1

**Decision:** Local filesystem storage behind ObjectStore is sufficient initially.

**Reason:** The abstraction permits later MinIO/S3 migration without domain changes.

---

# 216. ADR-PRD-014 — Durable Jobs Use Leasing

**Decision:** Distributed-ready job execution uses worker leases.

**Reason:** It allows recovery after worker failure and future horizontal scaling.

---

# 217. ADR-PRD-015 — Domain Events and Jobs Are Distinct

**Decision:** Jobs request execution; Events record facts.

**Reason:** Combining them leads to unclear retry and historical semantics.

---

# 218. ADR-PRD-016 — Observability Is Cross-Cutting

**Decision:** Request/task/agent/model/job correlation is built into runtime contracts.

**Reason:** Agentic multimodal systems are otherwise difficult to debug and tune.

---

# 219. ADR-PRD-017 — Distribution Is Not Exposed to Domain Logic

**Decision:** Domain services operate against traits/contracts independent of process placement.

**Reason:** Deployment topology must remain replaceable.

---

# Part LXXX — Deployment Evolution

# 220. Stage A — Development

```text
Rust Server
PostgreSQL
Qdrant
Filesystem
Local Models
```

---

# 221. Stage B — Stable Single Node

```text
Reverse Proxy
BrahmiOS Server
PostgreSQL
Qdrant
Object Store
Parser Worker
GPU Worker
Backup
Monitoring
```

---

# 222. Stage C — Multi-GPU / Multi-Worker

```text
Control Plane
Shared DB
Shared Object Store
CPU Workers
GPU Worker 1
GPU Worker 2
```

---

# 223. Stage D — On-Prem Cluster

```text
Load Balancer
Multiple API Nodes
PostgreSQL HA
Qdrant Cluster
S3-Compatible Storage
Distributed Job Broker
CPU/GPU Worker Pools
```

---

# 224. Stage E — Hybrid

```text
On-Prem Core
    +
Policy-controlled Cloud Models
    +
Cloud Media Generation
    +
Enterprise SaaS MCP
```

---

# Part LXXXI — Consolidated Platform Runtime

# 225. Full Runtime View

```text
                                  CLIENTS
                                     │
                                     ▼
                              API / Streaming
                                     │
                                     ▼
                            BRAHMIOS CONTROL PLANE
 ┌────────────────────────────────────────────────────────────────────────┐
 │ Identity │ Workspace │ Repository │ USDM │ Knowledge │ Memory          │
 │ Context  │ Router    │ Agents     │ MCP  │ Artifact  │ Model Fabric   │
 └────────────────────────────────────────────────────────────────────────┘
                                     │
                        ┌────────────┼─────────────┐
                        ▼            ▼             ▼
                    Job Fabric   Event/Outbox   Telemetry
                        │
          ┌─────────────┼───────────────────────────────────────┐
          ▼             ▼                ▼                      ▼
      CPU Workers   GPU Workers      Media Workers         Python Workers
          │             │                │                      │
          └─────────────┼────────────────┼──────────────────────┘
                        ▼
 ┌────────────────────────────────────────────────────────────────────────┐
 │ PostgreSQL │ Qdrant │ Object Store │ Model Artifacts │ Backup         │
 └────────────────────────────────────────────────────────────────────────┘
```

---

# 226. Relationship to the Complete BrahmiOS Architecture

```text
Volume I
USDM
    defines what knowledge/artifacts mean.

Volume II
Knowledge Retrieval & Memory
    defines how knowledge is found and context is assembled.

Volume III
Agent Fabric, Swarm & MCP
    defines how complex work is reasoned about and orchestrated.

Volume IV
Artifact Studio
    defines how new multimodal artifacts are created and evolved.

Volume V
Workspace, Repository & Security
    defines ownership, access, storage identity, and governance.

Volume VI
Model Fabric
    defines how cognitive/model capabilities are selected and executed.

Volume VII
Platform Runtime & Deployment
    defines how all of the above actually run.
```

---

# 227. Conclusion

BrahmiOS should not begin as a distributed-systems project.

It should begin as a well-structured AI operating system whose boundaries make distribution possible when needed.

The initial implementation can therefore remain:

```text
one host
one Rust control plane
PostgreSQL
Qdrant
filesystem object storage
one NVIDIA GPU
a small set of supervised workers
optional Python compute workers
```

while already preserving the interfaces needed for:

```text
multiple workers
multiple GPUs
distributed object storage
high availability
enterprise identity
Kubernetes
hybrid cloud
```

The runtime architecture deliberately avoids infrastructure that does not yet solve a demonstrated problem.

Most importantly:

> **BrahmiOS does not need microservices to have service boundaries.**

> **It does not need Redis to have fast ephemeral state.**

> **It does not need Kafka to have reliable events.**

> **It does not need Kubernetes to be deployable.**

> **It does not need Python as the platform control plane to use the Python ML ecosystem.**

> **It does not need a cloud dependency to remain cloud-capable.**

The initial runtime can therefore optimize for the five-week on-prem implementation while the architecture remains capable of evolving into a distributed enterprise platform.

The complete execution path becomes:

```text
User
 ↓
API Runtime
 ↓
Workspace / AccessContext
 ↓
Task Router
 ↓
Knowledge / Memory / Context
 ↓
Direct / Agent / Swarm
 ↓
Capability Gateway / MCP
 ↓
Model Fabric
 ↓
Artifact Studio
 ↓
Jobs / Workers
 ↓
Repository / USDM
 ↓
Events / Lineage / Audit
 ↓
Persistent Platform State
```

This is the operational foundation on which BrahmiOS can move from a single-machine prototype to a scalable multimodal AI project operating system without discarding its original architecture.

---

# Appendix A — Requirement Families

```text
PRD-BOOT-*       Bootstrap/runtime startup
PRD-API-*        API runtime
PRD-SVC-*        Service boundaries
PRD-JOB-*        Jobs
PRD-WORKER-*     Workers
PRD-SCHED-*      Scheduling
PRD-EVENT-*      Events/outbox
PRD-DB-*         PostgreSQL
PRD-VECTOR-*     Qdrant
PRD-STORE-*      Object storage
PRD-GPU-*        GPU runtime
PRD-PARSER-*     Parser workers
PRD-ARTIFACT-*   Artifact workers
PRD-MEDIA-*      Media workers
PRD-PY-*         Python worker boundary
PRD-MCP-*        MCP runtime
PRD-CONFIG-*     Configuration
PRD-HEALTH-*     Health/readiness
PRD-OBS-*        Observability
PRD-DEPLOY-*     Deployment
PRD-BACKUP-*     Backup/restore
PRD-HA-*         High availability
PRD-SCALE-*      Scaling
PRD-SEC-*        Runtime security
```

---

# Appendix B — Example Runtime Configuration

```toml
[server]
bind = "0.0.0.0:8080"
environment = "demo"

[database]
max_connections = 20

[qdrant]
endpoint = "http://qdrant:6333"

[object_store]
provider = "filesystem"
root = "/var/lib/brahmios/objects"

[workers]
parser_concurrency = 4
background_concurrency = 4

[gpu]
enabled = true
max_interactive_jobs = 1
max_generation_jobs = 1

[models]
locality_default = "LocalPreferred"

[telemetry]
structured_logs = true
metrics = true
tracing = true
```

Secrets such as database passwords are intentionally omitted.

---

# Appendix C — Example Job

```json
{
  "id": "job-01JXYZ",
  "organization_id": "org-001",
  "project_id": "P-DOT-001",
  "job_type": "ParseDocument",
  "priority": "Normal",
  "status": "Queued",
  "payload": {
    "repository_version": "rv-77"
  },
  "retry": {
    "attempt": 0,
    "max_attempts": 3
  }
}
```

---

# Appendix D — Example Worker Registration

```json
{
  "worker_id": "gpu-worker-01",
  "capabilities": {
    "job_types": [
      "ModelInference",
      "VisionInference",
      "ImageGeneration"
    ],
    "gpu": true,
    "labels": [
      "nvidia",
      "local"
    ]
  },
  "resources": {
    "vram_total_bytes": 17179869184,
    "vram_available_bytes": 12884901888
  }
}
```

---

# Appendix E — Example Release Manifest

```json
{
  "platform_version": "0.1.0",
  "api_version": "v1",
  "database_schema_version": "12",
  "usdm_version": "1.0",
  "components": [
    {
      "name": "brahmios-server",
      "version": "0.1.0"
    },
    {
      "name": "parser-worker",
      "version": "0.1.0"
    },
    {
      "name": "model-worker",
      "version": "0.1.0"
    }
  ]
}
```

---

# Appendix F — Example Health Response

```json
{
  "status": "ready",
  "components": {
    "postgres": "healthy",
    "qdrant": "healthy",
    "object_store": "healthy",
    "model_runtime": "healthy",
    "job_runtime": "healthy"
  }
}
```

---

# Appendix G — Example Runtime Trace

```text
trace_id: tr-9921

HTTP Request
  └── TaskRouter
      └── SwarmCoordinator
          ├── KnowledgeSearch
          │   ├── Qdrant
          │   └── Reranker
          ├── ModelInference
          │   └── GPUWorker
          └── ArtifactCompile
              └── RenderJob
```

---

**End of Volume VII — Platform Runtime & Deployment Specification v1.0**
