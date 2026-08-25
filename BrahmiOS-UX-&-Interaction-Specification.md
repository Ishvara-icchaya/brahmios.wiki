# BrahmiOS UX & Interaction Specification

**Control Center + Studio + Workspace | Version 1.0**

| **Field**              | **Value**                                                                                  |
|------------------------|--------------------------------------------------------------------------------------------|
| Document Status        | Architecture Baseline / Engineering Specification                                          |
| Platform               | BrahmiOS - Local-First Enterprise Multimodal AI Platform                                   |
| Primary Implementation | Rust control plane + web frontend                                                          |
| Specification Version  | 1.0                                                                                        |
| Date                   | 2026-08-25                                                                                 |
| Scope                  | Operational UX, project/knowledge administration, training, notes, and end-user experience |

## 1. Purpose

This specification defines the BrahmiOS user experience as an operational surface, an AI engineering and project administration surface, and an end-user knowledge-work surface. The objective is not merely to provide a polished frontend. The UX is part of the operating model of BrahmiOS: administrators should be able to start, stop, restart, monitor, configure, train, and troubleshoot the platform without routinely using backend commands, while enterprise users should receive a simple GPT-like project experience.

The design intentionally separates deployable services from logical software components. A logical architecture box does not automatically become a process, container, or microservice. This prevents BrahmiOS from becoming operationally fragmented while still providing visual observability.

## 2. UX Design Principles

- One frontend, three modes: Control Center, Studio, and Workspace.
- Project is the primary knowledge and authorization boundary for normal work.
- Hide infrastructure complexity from enterprise users; expose it to authorized operators.
- Start/stop/restart applies to deployable services, not every logical module.
- Every operational service exposes health, logs, metrics, dependencies, and lifecycle state.
- Notes are first-class project knowledge objects, not merely uploaded text files.
- AI actions should be available in-context rather than requiring copy/paste into chat.
- Generated artifacts become persistent, versioned project knowledge with lineage.
- Model behavior is user-configurable at an intent level; execution remains governed by Model Fabric.
- All privileged operations are role-gated and auditable.

## 3. Product Surfaces

| **Surface**    | **Primary Users**                     | **Purpose**                                                                                                      |
|----------------|---------------------------------------|------------------------------------------------------------------------------------------------------------------|
| Control Center | Platform Admin / Developer / Operator | Operate and observe BrahmiOS services, runtime, hardware, logs, health, and dependencies.                        |
| Studio         | AI Engineer / Project Owner / Admin   | Create projects, manage repository and knowledge, configure models, training, agents, MCP, and project settings. |
| Workspace      | Enterprise User                       | Chat, voice, notes, library search, research, artifact creation, versioning, and project knowledge work.         |

These are modes of one product and may share navigation, authentication, project context, design system, and APIs. Role and project authorization determine which modes and actions are visible.

## 4. Global Information Architecture

BrahmiOS provides a single, role-aware user experience organized into three primary operating surfaces:

1. **Workspace** — where enterprise users perform project-based knowledge work.
2. **Studio** — where authorized users configure projects, knowledge, models, training, agents, and integrations.
3. **Control Center** — where administrators and operators monitor and operate the BrahmiOS platform.

The same BrahmiOS deployment may expose one or more of these surfaces to a user based on organization membership, project authorization, and assigned roles.

### 4.1 Global Navigation Hierarchy

```text
BrahmiOS
│
├── Workspace
│   │
│   ├── Projects
│   │   │
│   │   ├── Work
│   │   │   ├── Conversations
│   │   │   ├── Voice Interaction
│   │   │   ├── Attached Context
│   │   │   └── AI Actions
│   │   │
│   │   ├── Library
│   │   │   ├── Documents
│   │   │   ├── Presentations
│   │   │   ├── Spreadsheets
│   │   │   ├── Images
│   │   │   ├── Audio
│   │   │   └── Video
│   │   │
│   │   ├── Notes
│   │   │   ├── Notes List
│   │   │   ├── Note Editor
│   │   │   ├── Version History
│   │   │   ├── References
│   │   │   └── AI Actions
│   │   │
│   │   ├── Artifacts
│   │   │   ├── Documents
│   │   │   ├── Presentations
│   │   │   ├── PDFs
│   │   │   ├── Images
│   │   │   ├── Diagrams
│   │   │   ├── Audio / Voice-over
│   │   │   └── Short Video
│   │   │
│   │   └── Activity
│   │       ├── Project Events
│   │       ├── Processing Activity
│   │       ├── Artifact Activity
│   │       └── Version / Freeze Events
│   │
│   └── Search
│       ├── Project Search
│       ├── Semantic Search
│       └── Source Navigation
│
├── Studio
│   │
│   ├── Organizations
│   │   ├── Organization Profile
│   │   ├── Users
│   │   ├── Roles
│   │   └── AI Policies
│   │
│   ├── Projects
│   │   ├── Project Configuration
│   │   ├── Membership
│   │   ├── Authorization
│   │   ├── Model Profile
│   │   └── Locality / Security Policy
│   │
│   ├── Repository
│   │   ├── Assets
│   │   ├── Uploads
│   │   ├── Ingestion Status
│   │   ├── Processing Pipeline
│   │   └── Reprocessing
│   │
│   ├── Knowledge
│   │   ├── SearchDocuments
│   │   ├── Semantic Tags
│   │   ├── Entities
│   │   ├── Relationships
│   │   ├── Embeddings
│   │   ├── Retrieval Inspection
│   │   └── Knowledge Graph
│   │
│   ├── Models
│   │   ├── Model Registry
│   │   ├── Production Models
│   │   ├── Model Profiles
│   │   ├── Model Capabilities
│   │   ├── Evaluation Results
│   │   └── Promotion / Rollback
│   │
│   ├── Training
│   │   ├── Datasets
│   │   ├── Training Jobs
│   │   ├── Fine-Tuning
│   │   ├── Evaluation
│   │   ├── Candidate Models
│   │   └── Promotion
│   │
│   ├── Agents
│   │   ├── Agent Definitions
│   │   ├── Agent Capabilities
│   │   ├── Swarm Configuration
│   │   └── Execution Traces
│   │
│   ├── MCP
│   │   ├── MCP Servers
│   │   ├── Capabilities
│   │   ├── Connections
│   │   ├── Permissions
│   │   └── Health
│   │
│   └── Settings
│       ├── Platform Defaults
│       ├── Organization Defaults
│       ├── Project Defaults
│       └── User Preferences
│
└── Control Center
    │
    ├── System Overview
    │   ├── Platform Status
    │   ├── Start BrahmiOS
    │   ├── Stop BrahmiOS
    │   ├── Restart BrahmiOS
    │   └── Maintenance Mode
    │
    ├── Services
    │   ├── Core Services
    │   ├── AI Runtime Services
    │   ├── Processing Workers
    │   └── Platform Dependencies
    │
    ├── Models & Compute
    │   ├── Loaded Models
    │   ├── Model Runtime
    │   ├── CPU
    │   ├── RAM
    │   ├── GPU
    │   ├── VRAM
    │   └── Model Queue
    │
    ├── Jobs
    │   ├── Ingestion Jobs
    │   ├── Processing Jobs
    │   ├── Generation Jobs
    │   ├── Training Jobs
    │   └── Evaluation Jobs
    │
    ├── Logs
    │   ├── Platform Logs
    │   ├── Service Logs
    │   ├── Worker Logs
    │   └── Model Runtime Logs
    │
    ├── Metrics
    │   ├── Service Metrics
    │   ├── Model Metrics
    │   ├── Request Metrics
    │   ├── Resource Metrics
    │   └── Queue Metrics
    │
    ├── Storage
    │   ├── Repository Storage
    │   ├── Object Storage
    │   ├── PostgreSQL
    │   ├── Vector Storage
    │   └── Model Storage
    │
    └── Diagnostics
        ├── Health Checks
        ├── Dependency Checks
        ├── Database Connectivity
        ├── Model Runtime Connectivity
        ├── MCP Connectivity
        ├── GPU Diagnostics
        └── Diagnostic Bundle
```

### 4.2 Surface Responsibilities

| Surface | Primary Purpose | Primary Users |
|---|---|---|
| **Workspace** | Consume BrahmiOS for project-based knowledge work, notes, research, conversations, and artifact creation | Enterprise users |
| **Studio** | Configure and manage projects, repositories, knowledge, models, training, agents, and MCP capabilities | Project owners, AI engineers, administrators |
| **Control Center** | Operate, monitor, troubleshoot, start, stop, and restart the BrahmiOS platform and deployable services | Platform operators, developers, administrators |

### 4.3 Project Information Architecture

The **Project** is the primary user-facing knowledge, collaboration, and authorization boundary within BrahmiOS.

```text
Project
│
├── Work
│   └── Human ↔ BrahmiOS interaction
│
├── Library
│   └── Imported and source knowledge
│
├── Notes
│   └── Human-authored evolving knowledge
│
├── Artifacts
│   └── Deliberately created work products
│
└── Activity
    └── Project history and operational events
```

### 4.4 Project Knowledge Model

```text
                       PROJECT KNOWLEDGE
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
          ▼                   ▼                   ▼
       Library              Notes               Work
   Imported Sources    Human Knowledge     Conversations
          │                   │                   │
          └───────────────────┼───────────────────┘
                              │
                              ▼
                   Knowledge & Memory Fabric
                              │
                              ▼
                          BrahmiOS
                              │
                              ▼
                          Artifacts
                              │
                              └──────────────┐
                                             │
                                             ▼
                                      Project Knowledge
```

Generated artifacts MAY become future sources of knowledge within the same project while retaining provenance and lineage.

### 4.5 Operational Information Architecture

The Control Center distinguishes between **deployable services** and **logical components**.

```text
BrahmiOS Component
        │
        ├── Deployable Service
        │       ├── Start
        │       ├── Stop
        │       ├── Restart
        │       ├── Health
        │       ├── Metrics
        │       └── Logs
        │
        └── Logical Component
                ├── Health
                ├── Metrics
                ├── Trace
                └── Diagnostics
```

A logical component MUST NOT become an independently deployable service solely because it appears as an architectural component.

### 4.6 Role-Aware Navigation

```text
Enterprise User
    └── Workspace

Project Owner
    ├── Workspace
    └── Project-scoped Studio

AI Engineer
    ├── Workspace
    └── Studio

Platform Operator
    └── Control Center

Organization Administrator
    ├── Workspace
    ├── Studio
    └── Control Center
        where explicitly authorized
```

Navigation visibility is a usability mechanism only. Backend authorization MUST independently enforce every protected operation.

### 4.7 Design Rule

> **Workspace is where users work. Studio is where BrahmiOS intelligence is configured. Control Center is where BrahmiOS is operated.**

The three surfaces SHOULD share a common application shell and design system, but they MUST NOT collapse operational complexity into the normal enterprise-user experience.

## 5. Control Center

### 5.1 Objective

The Control Center replaces routine terminal-based lifecycle operations with a governed UI backed by a Rust Control API. It is intended to become useful during development and remain useful in production.

### 5.2 Global Platform Controls

- Start BrahmiOS - starts the approved service dependency graph in order.
- Stop BrahmiOS - gracefully drains work and stops managed services.
- Restart BrahmiOS - coordinated restart with dependency awareness.
- Maintenance Mode - prevents new user work while permitting administration.
- System Health - summarizes overall readiness, degraded states, and blocking failures.

### 5.3 Service Categories

| **Category**                | **Examples**                                                                    | **Lifecycle Control**                                                           |
|-----------------------------|---------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| Core Services               | BrahmiOS API, Web Frontend, PostgreSQL, Qdrant, object storage                  | Start / Stop / Restart where managed                                            |
| AI Runtime Services         | LLM runtime, embedding runtime, reranker, vision, ASR, TTS, image/video workers | Start / Stop / Restart                                                          |
| Processing Services         | Parser workers, ingestion workers, media workers, training workers              | Start / Stop / Restart / Scale where supported                                  |
| Platform Logical Components | Task Router, Policy Resolver, Context Compiler, USDM libraries                  | Observe via parent service; no independent lifecycle unless deployed separately |

### 5.4 Service Card

```text
Model Runtime                                  RUNNING
------------------------------------------------------
Uptime: 03:42:11       Requests: 27       Queue: 2
CPU: 18%               RAM: 6.7 GB
GPU: 73%               VRAM: 9.2 / 12 GB

Loaded models:
  reasoning.default
  embedding.document

[Restart] [Stop] [Logs] [Metrics] [Dependencies]
```

### 5.5 Service Detail

- Current lifecycle state and readiness state.
- Process/container identity and version.
- Start time and uptime.
- CPU, RAM, GPU, VRAM, disk and queue metrics where applicable.
- Loaded model/runtime information.
- Dependency and dependent-service graph.
- Recent errors and warnings.
- Live/tail logs with search and severity filtering.
- Configuration summary with secret values redacted.
- Start, stop and restart controls where permitted.

### 5.6 Operational State Model

Stopped -\> Starting -\> Running -\> Degraded -\> Stopping -\> Stopped

\\\> Failed

Failed -\> Starting (retry)

Running -\> Restarting -\> Running

Health and lifecycle are separate. A process may be Running but Degraded because a dependency, model, index, GPU, or storage path is unavailable.

### 5.7 Dependency-Aware Operations

The Service Manager MUST understand dependencies. Starting a model worker may require storage and runtime availability. Stopping PostgreSQL while active platform services depend on it SHOULD require explicit confirmation or a coordinated stop.

### 5.8 Logs and Diagnostics

- Unified log viewer with service, severity, time, request ID, project ID, and trace filters.
- Download/export of diagnostic bundle for authorized administrators.
- Health check execution from UI.
- Connectivity checks for databases, object storage, model runtimes, MCP servers, and optional external providers.
- GPU and model-load diagnostics.

### 5.9 Rust Control API

\#[async_trait]

pub trait ServiceManager: Send + Sync {

async fn list(&self) -\> Result\<Vec\<ServiceStatus\>\>;

async fn status(&self, service: ServiceId) -\> Result\<ServiceStatus\>;

async fn start(&self, service: ServiceId) -\> Result\<OperationResult\>;

async fn stop(&self, service: ServiceId) -\> Result\<OperationResult\>;

async fn restart(&self, service: ServiceId) -\> Result\<OperationResult\>;

async fn logs(&self, service: ServiceId, query: LogQuery)

-\> Result\<Vec\<LogEntry\>\>;

}

The browser MUST call authenticated platform APIs. It MUST NOT directly spawn local processes or manipulate containers.

## 6. Studio

### 6.1 Objective

Studio is the configuration and AI engineering surface. It bridges platform administration and project work without exposing ordinary users to infrastructure detail.

### 6.2 Project Administration

- Create, archive, restore, and configure projects.
- Assign organization and project membership.
- Define project locality/security policy.
- Configure project Model Profile.
- View project storage, indexing, model usage, and activity.
- Manage project-level tags and optional templates.

### 6.3 Repository and Ingestion

Project Repository

Documents 42

Presentations 11

Images 87

Videos 6

Audio 3

Notes 18

[Upload] [Create Note]

DOT_RFP.pdf Indexed

Drone_Spec.pdf Indexed

Demo.mp4 Processing

Architecture.pptx Indexed

Meeting Notes Indexed

Every repository item SHOULD expose ingestion state, processing pipeline state, extracted representations, errors, version identity, and stable URI.

### 6.4 Knowledge Administration

- Search and inspect SearchDocuments.
- Inspect semantic tags, entities, relations, and provenance.
- View embedding/index state without requiring direct database access.
- Reprocess selected assets through an updated pipeline.
- Re-embed selected scopes when an embedding migration is approved.
- Inspect retrieval evidence for debugging and evaluation.

### 6.5 Models

- View production logical aliases and resolved model versions.
- View registered, candidate, deprecated, and disabled models.
- Inspect capability, context, quantization, runtime, resource, provenance, and evaluation profiles.
- Promote or roll back models subject to policy and authorization.
- View effective server capability registry.

## 7. Training UX

### 7.1 Training Workflow

Dataset Selection

↓

Dataset Validation

↓

Base Model / Adapter Method

↓

Training Configuration

↓

Training Job

↓

Evaluation

↓

Candidate

↓

Compare to Production

↓

Promote / Reject

### 7.2 Create Training Job

- Select training objective and capability.
- Select base model or logical model slot.
- Select governed dataset/version.
- Select supported training method such as LoRA/QLoRA where available.
- Select approved profile rather than exposing every low-level parameter by default.
- Estimate hardware/resource requirements before launch.
- Show policy restrictions before job submission.

### 7.3 Training Job Monitor

TRAINING JOB T-104

Dataset Validation Complete

Preparation Complete

Training 64%

Evaluation Pending

Candidate Pending

Promotion Pending

Epoch: 3 / 5

Loss: 0.428

GPU: 91%

VRAM: 10.8 GB

[Pause] [Cancel] [Logs]

### 7.4 Promotion

Training completion MUST NOT automatically replace a production model. The UI should guide the operator through evaluation results, comparison against the production baseline, candidate status, approval, and explicit promotion.

## 8. Workspace

### 8.1 Project-Centric Experience

Project: GDOT Drone Pilot

[Work] [Library] [Notes] [Artifacts] [Activity]

Ask BrahmiOS...

[Attach] [Voice] [Create] [Send]

Recent Work

Project Knowledge

Recent Notes

Recent Artifacts

### 8.2 Work

Work is the GPT-like conversational surface. It supports direct requests, project-grounded retrieval, agent/swarm execution when required, voice interaction, attachments, source citations, and creation of persistent artifacts.

### 8.3 Create

- Document
- Presentation
- PDF
- Image
- Diagram
- Audio / Voice-over
- Short Video

Creation remains conversational. The user describes the desired outcome; Artifact Studio and Model Fabric resolve the underlying generation pipeline.

### 8.4 Library

Library presents imported and project-owned source material. Users can filter by type, tag, date, processing state, author/owner where appropriate, and semantic relevance.

### 8.5 Artifacts

Artifacts are deliberate work products created by users or BrahmiOS. They are versioned, searchable, reusable, and participate in project knowledge according to policy.

### 8.6 Activity

Activity presents project-relevant events such as uploads, note changes, artifact creation, frozen versions, training events, processing failures, and selected AI operations. It is not a raw infrastructure log.

## 9. Notes - First-Class Project Knowledge

### 9.1 Definition

A Note is a human-authored, evolving knowledge object created directly inside a project. Notes are distinct from uploaded Sources, AI Conversations, and generated Artifacts.

| **Object**   | **Primary Purpose**                        |
|--------------|--------------------------------------------|
| Note         | Human-authored, evolving project knowledge |
| Conversation | Human-AI interaction and reasoning session |
| Source       | Imported/uploaded external knowledge       |
| Artifact     | Deliberately generated work product        |

### 9.2 Note Requirements

- Every Note MUST belong to a project and receive a stable URI.
- Notes MUST support project authorization.
- Notes SHOULD autosave.
- Notes SHOULD support Markdown or rich text without making formatting mandatory.
- Notes SHOULD support optional semantic tags.
- Notes SHOULD support links/references to other stable BrahmiOS objects.
- Notes MUST participate in project search and Knowledge & Retrieval after processing.
- Notes SHOULD retain revision history.
- Important revisions MAY be frozen.
- Notes SHOULD support attachments or embedded references.

### 9.3 Note Processing

User creates/edits Note

↓

Stable URI + Revision

↓

USDM representation

↓

Semantic Processing

↓

Tags / Entities / References

↓

SearchDocument

↓

Embedding / Graph Projection

↓

Knowledge & Retrieval

### 9.4 AI Actions in Notes

- Ask BrahmiOS about this note.
- Summarize.
- Improve or rewrite selected text.
- Find related project material.
- Find contradictions or conflicting requirements.
- Extract decisions.
- Extract action items.
- Create artifact from note.

### 9.5 Create From Note

Note

├── Create Document

├── Create Presentation

├── Create Diagram

├── Create Image

├── Create Voice-over

└── Create Short Video

The resulting artifact MUST preserve lineage to the source Note revision and any additional sources used.

### 9.6 Notes and Collaboration

Version 1.0 requires a durable single-user editing model with autosave and revision history. Real-time collaborative editing MAY be added later without changing the Note object identity or stable URI model.

## 10. Versioning, Freeze, and Lineage

### 10.1 Freeze This Version

Users need a simple semantic action for identifying an important immutable state, such as a submitted proposal, approved decision note, or production artifact.

DOT_Final_Proposal

Current version: 7

[Open] [Create From] [Freeze Version]

After freeze:

Version 7 - FROZEN

Used for: DOT Submission - Aug 25

### 10.2 Lineage

Artifact and Note detail views SHOULD expose a comprehensible lineage graph without requiring users to understand the underlying event or graph model.

Architecture Notes v3

│

Drone Spec v4 ─────┐

│ │

└──────┬─────┘

↓

Technical Presentation v1

↓

Submission Event

## 11. Source Navigation

Source citations should resolve to the most specific stable object location supported by USDM.

| **Source Type** | **Preferred Navigation**                              |
|-----------------|-------------------------------------------------------|
| PDF             | Document -\> Page -\> Heading/Paragraph/Table/Image   |
| Presentation    | Presentation -\> Slide -\> Element                    |
| Image           | Image -\> Region/Object where localization exists     |
| Video           | Video -\> Timestamp/Scene                             |
| Audio           | Audio -\> Timestamp/Transcript segment                |
| Note            | Note -\> Revision -\> Block/selection where available |

The UX SHOULD preserve the user's current task while opening source detail in a side panel or dedicated viewer.

## 12. Voice UX

### 12.1 Workspace Voice

- Push-to-talk or explicit microphone activation.
- Visible listening/transcribing state.
- Editable transcript before submission where configured.
- Streaming assistant response where supported.
- Optional TTS playback.

### 12.2 Artifact Voice

Voice-over creation is an Artifact Studio workflow and may use higher-quality TTS than interactive voice. Authorized voice profiles are selected through Model Fabric policy.

## 13. Model Preferences UX

Normal users should see intent-level controls, not infrastructure tuning.

AI Settings

Model Auto

Reasoning Balanced

Creativity Balanced

Quality Balanced

Response Length Auto

Use project knowledge On

Local AI Organization / Project Policy

If a user preference conflicts with policy, the UI SHOULD explain the effective outcome without exposing unnecessary internal details. Example: 'This project is restricted to local AI; an approved local model will be used.'

## 14. Agent and MCP Visibility

Agents and MCP are primarily implementation concepts. Workspace users SHOULD see task progress and meaningful stages rather than raw agent topology.

Analyzing request...

Retrieved project requirements

Comparing technical specifications

Validating findings

Preparing answer

Studio and Control Center MAY expose deeper agent traces, MCP server health, tool availability, and request diagnostics for authorized users.

## 15. Background Jobs

- Uploads and ingestion.
- Document parsing.
- Video processing.
- Embedding/re-embedding.
- Artifact rendering.
- Image/video generation.
- Training.
- Evaluation.
- Index migration.

Long-running jobs MUST expose queued/running/completed/failed/cancelled states and SHOULD allow navigation away without losing progress.

## 16. Roles and Permissions

| **Role**           | **Workspace** | **Studio**                           | **Control Center**  |
|--------------------|---------------|--------------------------------------|---------------------|
| Enterprise User    | Yes           | Limited/No                           | No                  |
| Project Owner      | Yes           | Project scope                        | No                  |
| AI Engineer        | Yes           | Models/Training/Knowledge as granted | Limited diagnostics |
| Platform Operator  | Optional      | Operational settings                 | Yes                 |
| Organization Admin | Yes           | Organization/project administration  | Policy-dependent    |

Exact role names may evolve. Authorization MUST be enforced by backend services, not merely hidden UI controls.

## 17. UX-to-API Contract

| **UX Action**        | **Primary Backend Capability**                |
|----------------------|-----------------------------------------------|
| Start service        | ServiceManager.start                          |
| Restart service      | ServiceManager.restart                        |
| View logs            | Log/Telemetry API                             |
| Create project       | Workspace/Project service                     |
| Upload collateral    | Repository/Ingestion service                  |
| Create note          | Note service + USDM pipeline                  |
| Ask project question | Task Router + Knowledge/Memory + Model Fabric |
| Create artifact      | Artifact Studio                               |
| Start training       | Training orchestrator                         |
| Promote model        | Model lifecycle/promotion service             |
| Freeze version       | Repository/Event/Version service              |

Every major UX action SHOULD map to an explicit backend contract. This keeps the frontend from accumulating business logic and provides a direct path from UX design to Rust interfaces.

## 18. Proposed Rust Interfaces

### 18.1 Note Service

\#[async_trait]

pub trait NoteService: Send + Sync {

async fn create(

&self,

access: &AccessContext,

project: ProjectId,

request: CreateNoteRequest,

) -\> Result\<Note\>;

async fn update(

&self,

access: &AccessContext,

note: NoteId,

request: UpdateNoteRequest,

) -\> Result\<NoteRevision\>;

async fn get(

&self,

access: &AccessContext,

note: NoteId,

) -\> Result\<Note\>;

async fn history(

&self,

access: &AccessContext,

note: NoteId,

) -\> Result\<Vec\<NoteRevision\>\>;

async fn freeze(

&self,

access: &AccessContext,

note: NoteId,

revision: RevisionId,

) -\> Result\<FrozenVersion\>;

}

### 18.2 Job Service

\#[async_trait]

pub trait JobService: Send + Sync {

async fn list(&self, query: JobQuery) -\> Result\<Vec\<JobStatus\>\>;

async fn status(&self, id: JobId) -\> Result\<JobStatus\>;

async fn cancel(&self, id: JobId) -\> Result\<OperationResult\>;

}

### 18.3 Health Service

\#[async_trait]

pub trait HealthService: Send + Sync {

async fn platform(&self) -\> Result\<PlatformHealth\>;

async fn component(&self, id: ComponentId) -\> Result\<ComponentHealth\>;

async fn dependencies(&self, id: ComponentId)

-\> Result\<Vec\<DependencyHealth\>\>;

}

## 19. Service Registry for Operability

Every deployable BrahmiOS service SHOULD register enough metadata for the Control Center to operate it consistently.

```rust
pub struct ServiceDescriptor {

pub id: ServiceId,

pub display_name: String,

pub category: ServiceCategory,

pub lifecycle_control: LifecycleControl,

pub dependencies: Vec\<ServiceId\>,

pub health_endpoint: Option\<String\>,

pub log_source: LogSource,

pub metrics_source: Option\<MetricsSource\>,

pub version: String,

}
```

Logical components that live inside another service SHOULD be represented as component health/telemetry rather than separate lifecycle-controlled services.

## 20. Screen Inventory - v1

| **\#** | **Screen**                         | **Mode**       |
|--------|------------------------------------|----------------|
| 1      | Login / Organization selection     | Shared         |
| 2      | Project list / home                | Workspace      |
| 3      | Project Work / Chat                | Workspace      |
| 4      | Project Library                    | Workspace      |
| 5      | Project Notes                      | Workspace      |
| 6      | Note Editor                        | Workspace      |
| 7      | Project Artifacts                  | Workspace      |
| 8      | Artifact detail / lineage / freeze | Workspace      |
| 9      | Project Activity                   | Workspace      |
| 10     | Studio Project Administration      | Studio         |
| 11     | Repository / Ingestion Monitor     | Studio         |
| 12     | Knowledge Inspector                | Studio         |
| 13     | Models / Model Profiles            | Studio         |
| 14     | Training Jobs                      | Studio         |
| 15     | Training Job Detail / Evaluation   | Studio         |
| 16     | Agents / MCP Configuration         | Studio         |
| 17     | Control Center Overview            | Control Center |
| 18     | Service Detail                     | Control Center |
| 19     | Models / GPU Runtime               | Control Center |
| 20     | Logs / Diagnostics                 | Control Center |

## 21. Recommended First Vertical Slice

The UX should be implemented early, but the first slice should validate operability and the end-user loop rather than attempt every screen.

1.  Control Center Overview with platform health and Start/Stop/Restart for a small set of real deployable services.

2.  Service Detail with logs and CPU/RAM/GPU/VRAM metrics.

3.  Project list and project creation.

4.  Project Library with upload and ingestion status.

5.  Project Notes with create/edit/autosave and search indexing.

6.  Project Work with GPT-like chat grounded in project knowledge.

7.  Basic Artifact creation and persistent artifact list.

8.  Model setting set to Auto with project locality indicator.

This slice proves the path from platform startup to project knowledge creation and user consumption without requiring backend terminal operation for normal development workflows.

## 22. Non-Goals for UX v1

- Pixel-perfect final branding.
- Mobile-first experience.
- Desktop/workstation operating shell.
- Visual swarm graph authoring.
- Full no-code workflow designer.
- Complex real-time collaborative editing.
- Exposing every model runtime parameter.
- Managing every logical architecture component as an independent microservice.
- Full multi-node cluster administration.

## 23. Cross-Volume Impact

| **Volume**                           | **Required Update**                                                                                                        |
|--------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| I - USDM                             | Add/confirm Note as first-class object, stable URI, revision, references, freeze semantics, and searchable representation. |
| II - Knowledge Retrieval & Memory    | Include Notes in ingestion/search/retrieval, semantic tags, entities, and evidence provenance.                             |
| III - Agent Fabric, Swarm & MCP      | Expose meaningful progress states and preserve access context; optional admin traces.                                      |
| IV - Artifact Studio                 | Support Create From Note and lineage back to Note revisions and other sources.                                             |
| V - Workspace, Repository & Security | Add Notes authorization, Studio/Control Center roles, project administration, and freeze permissions.                      |
| VI - Model Fabric                    | No structural redesign; surface Model Profiles, training lifecycle, capability registry, and user preferences through UX.  |
| VII - Platform Runtime & Deployment  | Add Control API, Service Registry, lifecycle manager, health/log/metrics contracts, and dependency-aware operations.       |

The largest specification changes are therefore Volume VII for operational control and Volume V/I/II for Notes and project knowledge. The Model Fabric changes already defined in v1.1 map naturally into Studio and Workspace.

## 24. Acceptance Criteria

- An authorized operator can start, stop, and restart BrahmiOS and selected deployable services from the UI.
- An operator can determine why the platform is degraded without first opening a terminal.
- An authorized user can create a project and upload collateral.
- A project user can create multiple Notes directly in the platform.
- Notes become searchable project knowledge after processing.
- A user can ask BrahmiOS questions grounded in project Sources, Notes, and eligible Artifacts.
- A user can create an Artifact and trace it back to its source objects.
- A user can freeze an important Note or Artifact version.
- An AI engineer can create and monitor a governed training job and inspect evaluation status.
- Normal enterprise users do not need to understand USDM, Qdrant, MCP, GPU placement, or ModelExecutionPlan to use BrahmiOS.
- Backend authorization protects all privileged lifecycle, training, project, and model operations.

## 25. Architecture Summary

BRAHMIOS WEB APPLICATION

│

┌──────────────────────┼──────────────────────┐

▼              ▼ ▼

CONTROL CENTER STUDIO WORKSPACE

Operate platform Configure/build AI Consume BrahmiOS

│ 					   │ 					  │

└──────────────────────┼──────────────────────┘

▼

AUTHENTICATED RUST APIs

│

┌──────────────────────┼──────────────────────┐

▼ ▼ ▼

Service/Runtime Project/Knowledge Task/Artifact

Control Plane Control Plane Control Plane

│ │ │

▼ ▼ ▼

Services/Models USDM/Repository/ Router/Agents/

DBs/Workers Notes/Training Model Fabric

The UX is therefore not a cosmetic layer added after BrahmiOS is built. It is the governed operating interface through which the platform is started, observed, configured, trained, populated with knowledge, and consumed by enterprise users.

## 26. Final Design Position

BrahmiOS should ship one coherent frontend with role-aware modes rather than separate unrelated administration products. Control Center provides operational control; Studio provides project and AI engineering control; Workspace provides the simple enterprise experience. Notes become the native human-authored knowledge layer inside every project. This design supports the current server-first development direction while leaving future workstation packaging and richer collaboration as incremental extensions rather than prerequisites.
