# BrahmiOS

# Volume VI --- Model Fabric Specification

## Specification Version 1.1

**Document Status:** Architecture Baseline / Engineering Specification\
**Platform:** BrahmiOS --- Local-First Enterprise Multimodal AI
Platform\
**Primary Implementation Language:** Rust\
**Specification Version:** 1.1\
**Date:** 2026-08-25

**Depends On:** - Volume I --- Universal Semantic Document Model (USDM)
Specification - Volume II --- Knowledge Retrieval & Memory Fabric
Specification - Volume III --- Agent Fabric, Swarm & MCP Specification -
Volume IV --- Artifact Studio Specification - Volume V --- Workspace,
Repository & Security Specification - Volume VII --- Platform Runtime &
Deployment Specification

------------------------------------------------------------------------

# Abstract

The BrahmiOS Model Fabric is the governed execution, routing,
adaptation, evaluation, resource-management, and lifecycle layer for
machine-learning models used by the platform.

BrahmiOS is not designed around a single large language model. A user
request may require language reasoning, embeddings, reranking, vision
understanding, object detection, OCR, speech recognition, speech
synthesis, image generation, image editing, video understanding, video
generation, classification, structured extraction, or specialized
fine-tuned models. These workloads have different capability, quality,
privacy, latency, context-window, hardware, and cost requirements.

The Model Fabric provides a stable abstraction between BrahmiOS
cognitive services and rapidly changing model runtimes and providers.

Version 1.1 preserves the capability-first, local-first,
model-independent architecture of Version 1.0 and adds four first-class
concepts:

1.  **Model Profiles** --- reusable definitions of desired AI behavior
    by capability.
2.  **Policy and Preference Resolution** --- explicit resolution of
    platform defaults, organization policy, project restrictions, user
    preferences, and task requirements.
3.  **Model Execution Plans** --- the governed, auditable translation
    from requested behavior to actual model/runtime parameters.
4.  **Platform Capability Registry** --- a dynamic representation of
    what a particular BrahmiOS server can currently execute.

The core principle is:

> Applications, agents, projects, and users request model behavior. The
> Model Fabric determines the permitted and feasible execution.

The fundamental execution path is:

``` text
Model Request
     ↓
Access / Project Context
     ↓
Task + Modality Requirements
     ↓
Organization AI Policy
     ↓
Project Model Profile
     ↓
User Preferences
     ↓
Profile / Policy Resolution
     ↓
Candidate Model Resolution
     ↓
Server Capability + Runtime Health
     ↓
Resource Feasibility
     ↓
Quality / Latency / Cost Ranking
     ↓
Model Execution Plan
     ↓
Runtime
     ↓
Normalized Result
     ↓
Telemetry / Evaluation / Provenance
```

The Model Fabric does not replace the Agent Fabric. The Agent Fabric
decides **what cognitive work must be done**; the Model Fabric decides
**which permitted model/runtime should perform that work**.

MCP does not replace the Model Fabric. MCP exposes tools and external
capabilities. High-frequency inference is a native BrahmiOS platform
service and does not require MCP traversal.

------------------------------------------------------------------------

# Part I --- Architectural Role

## 1. Purpose

The Model Fabric MUST provide a unified interface for:

-   model registration and discovery;
-   model capability declaration;
-   local and remote inference;
-   streaming;
-   structured output;
-   multimodal input;
-   capability-first routing;
-   model profiles;
-   organization model policy;
-   project model policy;
-   user model preferences;
-   execution-plan generation;
-   fallback;
-   model loading and unloading;
-   CPU/GPU placement;
-   quantization;
-   batching;
-   context-window reporting;
-   embeddings;
-   reranking;
-   vision;
-   object detection;
-   speech;
-   image generation and editing;
-   video understanding and generation;
-   fine-tuning and adapters;
-   evaluation and benchmarking;
-   promotion and rollback;
-   model observability;
-   server capability discovery;
-   data-egress policy;
-   reproducibility and provenance.

## 2. Position in BrahmiOS

``` text
                           USER
                            │
                            ▼
                       Task Router
                            │
             ┌──────────────┴──────────────┐
             ▼                             ▼
         Direct Path                  Agent / Swarm
             │                             │
             └──────────────┬──────────────┘
                            ▼
                     Context Assembly
                            │
                            ▼
                       MODEL FABRIC
                            │
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
          Local LLM     Local Multi-    External
                         modal Model      Provider
              │             │             │
              ▼             ▼             ▼
            GPU/CPU       GPU/CPU      Provider API
```

## 3. Responsibility Boundary

  Concern                          Agent Fabric       Model Fabric
  ------------------------------ -------------- ------------------
  Decompose business task                   Yes                 No
  Build task DAG                            Yes                 No
  Select specialist agent                   Yes                 No
  Invoke MCP capability                     Yes                 No
  Request reasoning capability              Yes           Receives
  Select LLM/VLM                             No                Yes
  Select embedding/reranker                  No                Yes
  Resolve model policy                       No                Yes
  Resolve user preference                    No                Yes
  Manage model runtime                       No                Yes
  Quantization                               No                Yes
  GPU scheduling                             No                Yes
  Fine-tuning                       Coordinates   Executes/manages
  Model evaluation                  May request                Yes
  Model lifecycle                            No                Yes

Agents SHOULD request logical capabilities such as `Reasoning.High`,
`Summarization.Fast`, `Vision.Document`, or `Embedding.Document`, rather
than hard-coding model brands.

------------------------------------------------------------------------

# Part II --- Core Principles

## 4. Capability-First Routing

Application code SHOULD request capabilities, not providers.

Bad:

``` rust
call_specific_model_32b(request).await?;
```

Preferred:

``` rust
model_fabric
    .infer(ModelCapability::Reasoning, request)
    .await?;
```

Model brands are implementation choices. Capability contracts are
platform contracts.

## 5. Local-First

For on-premises BrahmiOS, local execution is preferred where it meets
task requirements and policy.

``` text
Local Preferred Model
       ↓
Local Alternate
       ↓
External Model only if policy permits
```

Local-first does not imply that one model must perform every workload.

## 6. Model Independence

BrahmiOS domain services MUST NOT depend directly on a particular
inference server, provider API, model family, or model repository.
Runtime-specific behavior belongs behind adapters.

## 7. Models Are Versioned Assets

A materially executable model identity includes:

-   family;
-   weights/revision;
-   quantization;
-   adapter;
-   runtime compatibility;
-   configuration;
-   tokenizer where relevant.

A material change MAY create a distinct executable model version.

## 8. Reproducibility

Production inference SHOULD record sufficient model, prompt, adapter,
policy, and execution identity to reproduce or investigate an output.

## 9. Security Before Quality

A higher-quality model MUST NOT be selected if its use violates
organization policy, project classification, locality policy, or
data-egress restrictions.

## 10. Graceful Degradation

BrahmiOS SHOULD remain useful when:

-   the preferred GPU is full;
-   the preferred model is unavailable;
-   the server is disconnected from the internet;
-   an external provider fails;
-   a large model cannot be loaded;
-   a specialized capability is temporarily unavailable.

## 11. Preference Is Not Authority

A user preference is an input to model resolution, not an authorization
grant.

A user preference MUST NOT override:

-   organization security policy;
-   project restrictions;
-   data-egress restrictions;
-   required task capabilities;
-   model lifecycle restrictions;
-   runtime safety limits;
-   available hardware resources.

## 12. Behavior Is Separate From Execution

Normal callers express desired behavior:

``` text
Reasoning = High
Creativity = Conservative
Quality = BestAvailable
Model = Auto
Locality = OrganizationDefault
```

The Model Fabric translates that into executable parameters:

``` text
model = reasoning.local.production
runtime = local-gpu
temperature = 0.2
max_output_tokens = 8192
quantization = int4
device = gpu:0
```

The latter is normally not user-managed.

------------------------------------------------------------------------

# Part III --- Model Taxonomy

## 13. Model Families

BrahmiOS recognizes at least:

-   Language Models;
-   Multimodal Language Models;
-   Embedding Models;
-   Rerankers;
-   Vision Models;
-   Object Detection Models;
-   OCR Models;
-   Speech Recognition Models;
-   Speech Synthesis Models;
-   Image Generation Models;
-   Image Editing Models;
-   Video Understanding Models;
-   Video Generation Models;
-   Classification Models;
-   Specialized Fine-Tuned Models.

## 14. ModelCapability

``` rust
pub enum ModelCapability {
    Chat,
    Reasoning,
    Summarization,
    Extraction,
    Classification,
    StructuredGeneration,

    Embedding,
    Reranking,

    VisionUnderstanding,
    ObjectDetection,
    Ocr,
    ImageEmbedding,
    ImageGeneration,
    ImageEditing,

    SpeechRecognition,
    SpeechSynthesis,

    VideoUnderstanding,
    VideoGeneration,

    Custom(String),
}
```

## 15. Capability Profiles

Capabilities SHOULD support logical profiles:

``` text
Reasoning.Fast
Reasoning.Balanced
Reasoning.High
Summarization.Fast
Embedding.Document
Embedding.Query
Vision.Document
Vision.Scene
Speech.RealTime
Speech.HighAccuracy
Image.Fast
Image.HighQuality
Video.Understanding
```

------------------------------------------------------------------------

# Part IV --- Model Registry

## 16. Model Registry

The Model Registry is the authoritative catalog of executable models
known to BrahmiOS.

``` rust
pub struct ModelDescriptor {
    pub id: ModelId,
    pub version: ModelVersion,

    pub family: String,
    pub display_name: String,

    pub capabilities: Vec<ModelCapabilityDescriptor>,
    pub modality: ModelModality,

    pub runtime: RuntimeReference,
    pub artifact: ModelArtifactReference,

    pub resource_profile: ResourceProfile,
    pub context_profile: Option<ContextProfile>,

    pub security_profile: ModelSecurityProfile,
    pub lifecycle: ModelLifecycle,
    pub provenance: ModelProvenance,

    pub quality_profile: Option<ModelQualityProfile>,
}
```

## 17. Model Modality

``` rust
pub enum ModelModality {
    Text,
    Vision,
    Audio,
    Video,
    Multimodal,
    Embedding,
    Custom(String),
}
```

## 18. Model Version

``` rust
pub struct ModelVersion {
    pub revision: String,
    pub quantization: Option<Quantization>,
    pub adapter: Option<AdapterVersion>,
}
```

## 19. Model Lifecycle

``` rust
pub enum ModelLifecycle {
    Registered,
    Testing,
    Candidate,
    Production,
    Deprecated,
    Disabled,
    Archived,
}
```

Only lifecycle-eligible models MAY serve production requests.

## 20. Model Provenance

``` rust
pub struct ModelProvenance {
    pub source: String,
    pub license: Option<String>,
    pub source_revision: Option<String>,
    pub imported_at: DateTime<Utc>,
    pub checksum: Option<String>,
}
```

Model license and source metadata SHOULD be preserved.

------------------------------------------------------------------------

# Part V --- Runtime Abstraction

## 21. ModelRuntime

``` rust
#[async_trait]
pub trait ModelRuntime: Send + Sync {
    async fn health(&self) -> Result<RuntimeHealth, ModelError>;

    async fn load(
        &self,
        model: &ModelDescriptor,
    ) -> Result<LoadedModel, ModelError>;

    async fn unload(
        &self,
        model: &LoadedModel,
    ) -> Result<(), ModelError>;

    async fn infer(
        &self,
        model: &LoadedModel,
        request: RuntimeModelRequest,
    ) -> Result<ModelResponse, ModelError>;
}
```

## 22. Streaming Runtime

``` rust
#[async_trait]
pub trait StreamingModelRuntime: ModelRuntime {
    async fn infer_stream(
        &self,
        model: &LoadedModel,
        request: RuntimeModelRequest,
    ) -> Result<ModelStream, ModelError>;
}
```

## 23. Runtime Adapters

Potential adapters include:

-   Candle;
-   llama.cpp-compatible runtimes;
-   Ollama-compatible runtimes;
-   vLLM-compatible runtimes;
-   ONNX Runtime;
-   TensorRT;
-   ASR runtimes;
-   diffusion runtimes;
-   video runtimes;
-   external-provider adapters;
-   OpenAI-compatible endpoints.

The architecture does not require every adapter in the first release.

## 24. Rust-Native Runtime

BrahmiOS MAY use Rust-native inference where it is technically
appropriate. It MUST NOT force all useful model execution or training
into Rust.

Python/CUDA workers MAY coexist behind stable runtime contracts where
ecosystem maturity makes that more practical.

------------------------------------------------------------------------

# Part VI --- Model Request Contract

## 25. ModelRequest

Version 1.1 separates user-facing preferences from low-level generation
overrides.

``` rust
pub struct ModelRequest {
    pub request_id: RequestId,

    pub access: AccessContext,

    pub task: ModelTask,
    pub inputs: Vec<ModelInput>,

    pub requirements: ModelRequirements,

    pub preferences: Option<ModelPreferences>,

    // Advanced/internal callers only.
    pub generation_overrides: Option<GenerationParameters>,

    pub output: OutputContract,
    pub trace: TraceContext,
}
```

## 26. ModelTask

``` rust
pub struct ModelTask {
    pub capability: ModelCapability,
    pub profile: Option<String>,
    pub objective: Option<String>,
}
```

## 27. ModelInput

``` rust
pub enum ModelInput {
    Text(String),
    Image(MediaReference),
    Audio(MediaReference),
    Video(MediaReference),
    Structured(serde_json::Value),
    Embedding(Vec<f32>),
}
```

## 28. ModelRequirements

``` rust
pub struct ModelRequirements {
    pub locality: LocalityPolicy,

    pub max_latency_ms: Option<u64>,
    pub minimum_quality: Option<f32>,
    pub context_tokens_required: Option<u32>,

    pub modalities: Vec<ModelModality>,

    pub structured_output_required: bool,
    pub streaming_required: bool,

    pub preferred_models: Vec<ModelId>,
    pub excluded_models: Vec<ModelId>,
}
```

Requirements are task constraints. They are distinct from user
preferences.

## 29. GenerationParameters

``` rust
pub struct GenerationParameters {
    pub max_output_tokens: Option<u32>,
    pub temperature: Option<f32>,
    pub top_p: Option<f32>,
    pub seed: Option<u64>,
    pub stop: Vec<String>,
}
```

Deterministic tasks SHOULD use conservative parameters. These values
SHOULD normally be resolved by Model Fabric profiles rather than
manually selected by end users.

------------------------------------------------------------------------

# Part VII --- Model Profiles and User Preferences

## 30. ModelProfile

A Model Profile is a reusable declaration of desired model behavior for
one or more capabilities.

``` rust
pub struct ModelProfile {
    pub id: ModelProfileId,
    pub name: String,

    pub capability_profiles: Vec<CapabilityPreference>,

    pub default_reasoning: ReasoningPreference,
    pub default_creativity: CreativityPreference,
    pub default_quality: QualityPreference,

    pub generation_defaults: GenerationParameters,

    pub locality: LocalityPreference,

    pub lifecycle: ProfileLifecycle,
}
```

Profiles MAY be defined at platform, organization, or project scope.

## 31. UserModelPreferences

``` rust
pub struct UserModelPreferences {
    pub model_preference: ModelPreference,
    pub reasoning: ReasoningPreference,
    pub creativity: CreativityPreference,
    pub response_length: ResponseLengthPreference,
    pub quality: QualityPreference,
    pub locality: LocalityPreference,
}
```

``` rust
pub enum ModelPreference {
    Auto,
    Preferred(ModelId),
    PreferredFamily(String),
}

pub enum ReasoningPreference {
    Fast,
    Balanced,
    High,
}

pub enum CreativityPreference {
    Conservative,
    Balanced,
    Creative,
}

pub enum QualityPreference {
    Fastest,
    Balanced,
    BestAvailable,
}
```

The normal default SHOULD be `Auto`.

## 32. User Preference Example

``` json
{
  "model_preference": "Auto",
  "reasoning": "Balanced",
  "creativity": "Balanced",
  "response_length": "Auto",
  "quality": "Balanced",
  "locality": "OrganizationDefault"
}
```

## 33. Advanced User Controls

BrahmiOS MAY expose advanced model controls to authorized users,
developers, or administrators.

Advanced controls MAY include:

-   explicit model selection;
-   temperature;
-   top-p;
-   seed;
-   maximum output tokens;
-   deterministic mode;
-   quality profile.

BrahmiOS SHOULD NOT expose infrastructure parameters such as GPU layer
count, CUDA device, KV-cache format, tensor parallelism, quantization
loading strategy, or VRAM reservation as ordinary user preferences.

------------------------------------------------------------------------

# Part VIII --- Organization and Project Model Policy

## 34. OrganizationModelPolicy

``` rust
pub struct OrganizationModelPolicy {
    pub organization_id: OrganizationId,

    pub allowed_models: Option<Vec<ModelId>>,
    pub prohibited_models: Vec<ModelId>,

    pub external_models_allowed: bool,
    pub approved_external_providers: Vec<ProviderId>,

    pub maximum_context_tokens: Option<u32>,
    pub maximum_output_tokens: Option<u32>,

    pub training_allowed: bool,
    pub custom_models_allowed: bool,

    pub default_profile: ModelProfileId,
}
```

## 35. ProjectModelProfile

``` rust
pub struct ProjectModelProfile {
    pub project_id: ProjectId,

    pub locality: LocalityPolicy,

    pub preferred_reasoning_profile: Option<String>,
    pub preferred_vision_profile: Option<String>,
    pub preferred_image_profile: Option<String>,
    pub preferred_voice_profile: Option<String>,

    pub external_models_allowed: Option<bool>,

    pub minimum_quality: Option<f32>,

    pub overrides: Vec<ModelProfileOverride>,
}
```

Projects MAY further restrict organization policy. A project MUST NOT
broaden a hard organization restriction unless an explicit organization
policy mechanism authorizes such delegation.

## 36. Resolution Precedence

Policy resolution is not simple inheritance.

The effective precedence is:

``` text
Security / Compliance Constraints
             >
Organization Hard Policy
             >
Project Restrictions
             >
Task Capability Requirements
             >
User Preferences
             >
Platform Defaults
```

A lower level may specialize or narrow behavior but MUST NOT silently
violate a higher-level hard constraint.

## 37. Example --- Restricted Project

``` text
Organization:
    External models = allowed

Project:
    LocalOnly

User:
    Preferred model = ExternalModelX

Task:
    Summarize confidential proposal

Resolution:
    ExternalModelX rejected by project policy
        ↓
    Best permitted local summarization model selected
```

------------------------------------------------------------------------

# Part IX --- Profile and Policy Resolver

## 38. ModelProfileResolver

``` rust
#[async_trait]
pub trait ModelProfileResolver: Send + Sync {
    async fn resolve(
        &self,
        request: &ModelRequest,
        user: Option<&UserModelPreferences>,
        project: Option<&ProjectModelProfile>,
        organization: &OrganizationModelPolicy,
    ) -> Result<ResolvedModelProfile, ModelPolicyError>;
}
```

## 39. ResolvedModelProfile

``` rust
pub struct ResolvedModelProfile {
    pub capability: ModelCapability,
    pub profile: Option<String>,

    pub locality: LocalityPolicy,

    pub permitted_models: Option<Vec<ModelId>>,
    pub excluded_models: Vec<ModelId>,

    pub permitted_providers: Vec<ProviderId>,

    pub quality: QualityPreference,
    pub reasoning: ReasoningPreference,
    pub creativity: CreativityPreference,

    pub generation: ResolvedGenerationParameters,

    pub policy_decisions: Vec<PolicyDecision>,
}
```

## 40. Resolution Pipeline

``` text
ModelRequest
    ↓
AccessContext
    ↓
Load OrganizationModelPolicy
    ↓
Load ProjectModelProfile
    ↓
Load UserModelPreferences
    ↓
Apply security/compliance constraints
    ↓
Apply organization policy
    ↓
Apply project restrictions
    ↓
Apply task requirements
    ↓
Apply compatible user preferences
    ↓
Apply platform defaults
    ↓
ResolvedModelProfile
```

Every material override SHOULD be explainable through `PolicyDecision`.

------------------------------------------------------------------------

# Part X --- Output Contracts

## 41. OutputContract

``` rust
pub enum OutputContract {
    Text,
    Json,
    JsonSchema(serde_json::Value),
    Embedding,
    RankedItems,
    DetectionSet,
    Media,
    Custom(String),
}
```

## 42. Structured Output

Agents and platform services SHOULD prefer structured outputs when
another machine component consumes the result.

## 43. Validation

The Model Fabric SHOULD validate structured outputs before returning
them downstream. Bounded repair/retry MAY be attempted. Repeated failure
MUST return an explicit validation error.

------------------------------------------------------------------------

# Part XI --- Model Router

## 44. Routing Responsibility

The Model Router selects the best permitted executable model for a
resolved request.

## 45. Routing Inputs

Candidate selection considers:

-   required capability;
-   input modality;
-   context size;
-   structured-output support;
-   streaming requirement;
-   resolved organization/project policy;
-   locality;
-   runtime health;
-   model lifecycle;
-   server capability availability;
-   GPU/CPU capacity;
-   latency profile;
-   evaluated quality;
-   cost;
-   user preference where permitted;
-   fallback policy.

## 46. Routing Pipeline

``` text
ResolvedModelProfile
       ↓
Capability Filter
       ↓
Modality Filter
       ↓
Security / Egress Filter
       ↓
Context Compatibility
       ↓
Lifecycle Eligibility
       ↓
Server Capability Check
       ↓
Runtime Availability
       ↓
Resource Feasibility
       ↓
Quality / Latency / Cost Score
       ↓
Selected Model
       ↓
ModelExecutionPlan
```

## 47. ModelRouter Interface

``` rust
#[async_trait]
pub trait ModelRouter: Send + Sync {
    async fn route(
        &self,
        request: &ModelRequest,
        resolved: &ResolvedModelProfile,
    ) -> Result<ModelRoute, ModelRoutingError>;
}
```

## 48. ModelRoute

``` rust
pub struct ModelRoute {
    pub model: ModelDescriptor,
    pub runtime: RuntimeReference,
    pub score: f32,
    pub fallback_chain: Vec<ModelCandidate>,
    pub reasons: Vec<RouteReason>,
}
```

## 49. Weighted Routing

Eligible candidates MAY be scored using:

``` text
Score =
    wq × Quality
  + wl × LatencyFitness
  + wr × ResourceFitness
  + wc × CostFitness
  + wp × PolicyPreference
```

Security eligibility remains a hard filter and MUST NOT be represented
merely as a weighted score.

------------------------------------------------------------------------

# Part XII --- Model Execution Plan

## 50. Purpose

`ModelExecutionPlan` is the authoritative execution decision produced
before inference.

It captures not merely which model was selected, but how the request is
permitted and expected to execute.

## 51. ModelExecutionPlan

``` rust
pub struct ModelExecutionPlan {
    pub request_id: RequestId,

    pub model: ModelId,
    pub model_version: ModelVersion,
    pub runtime: RuntimeReference,

    pub generation: ResolvedGenerationParameters,

    pub placement: Option<ModelPlacement>,

    pub locality: ResolvedLocality,

    pub fallback_chain: Vec<ModelCandidate>,

    pub policy_decisions: Vec<PolicyDecision>,
    pub resolution_reasons: Vec<ResolutionReason>,

    pub trace: TraceContext,
}
```

## 52. Execution Plan Rules

Every production inference SHOULD produce an execution plan.

The plan SHOULD be sufficient to answer:

-   which model/version executed;
-   which runtime executed it;
-   why it was selected;
-   which policies constrained selection;
-   which user preferences were honored or rejected;
-   which generation parameters were resolved;
-   which device/placement was used where relevant;
-   what fallback candidates were permitted.

## 53. Example

User request:

``` json
{
  "model_preference": "Auto",
  "reasoning": "High",
  "creativity": "Conservative",
  "quality": "BestAvailable",
  "locality": "OrganizationDefault"
}
```

Resolved execution:

``` json
{
  "model": "reasoning.local.production",
  "version": "2026.08-q4",
  "runtime": "local-gpu",
  "temperature": 0.2,
  "max_output_tokens": 8192,
  "device": "gpu:0",
  "locality": "LocalOnly",
  "reasons": [
    "task requires Reasoning.High",
    "project policy resolved to LocalOnly",
    "model meets evaluated quality threshold",
    "model fits current GPU capacity"
  ]
}
```

------------------------------------------------------------------------

# Part XIII --- Fallback

## 54. Fallback Conditions

Fallback MAY occur when:

-   model unavailable;
-   runtime unhealthy;
-   out of memory;
-   timeout;
-   provider error;
-   context incompatible;
-   capacity exhausted.

## 55. Fallback Constraints

Fallback MUST preserve:

-   security policy;
-   locality policy;
-   required modality;
-   minimum capability;
-   structured-output requirement;
-   project restrictions.

A cloud model MUST NOT become fallback for a `LocalOnly` request.

## 56. Quality-Aware Fallback

If fallback materially reduces expected quality, the result SHOULD carry
a degradation indicator.

------------------------------------------------------------------------

# Part XIV --- Resource Manager

## 57. Resource Manager

Local inference must account for:

-   VRAM;
-   RAM;
-   CPU;
-   GPU compute;
-   model load time;
-   KV cache;
-   concurrent sessions;
-   media generation workload;
-   background training/evaluation workload.

## 58. ResourceProfile

``` rust
pub struct ResourceProfile {
    pub estimated_vram_bytes: Option<u64>,
    pub estimated_ram_bytes: Option<u64>,
    pub cpu_threads: Option<u16>,
    pub gpu_required: bool,
    pub supported_devices: Vec<DeviceClass>,
}
```

## 59. HardwareInventory

``` rust
pub struct HardwareInventory {
    pub cpus: Vec<CpuDevice>,
    pub gpus: Vec<GpuDevice>,
    pub system_ram_bytes: u64,
}
```

## 60. ModelPlacement

``` rust
pub struct ModelPlacement {
    pub model_id: ModelId,
    pub device: DeviceAssignment,
    pub memory_reservation: MemoryReservation,
}
```

## 61. Load Policy

Models MAY be:

``` text
Pinned
Warm
OnDemand
Evictable
```

## 62. Eviction

When VRAM is constrained:

1.  protect active requests;
2.  protect pinned models;
3.  evaluate least-recently-used evictable models;
4.  consider model reload cost;
5.  evict only when safe.

Model eviction is distinct from conversation-history eviction.

------------------------------------------------------------------------

# Part XV --- Platform Capability Registry

## 63. Purpose

A BrahmiOS server may have different hardware, models, runtimes,
licenses, policies, and optional capabilities. Other subsystems MUST NOT
assume that every deployment can perform every AI operation.

## 64. PlatformCapabilityRegistry

``` rust
pub struct PlatformCapabilityRegistry {
    pub node_id: NodeId,

    pub capabilities: Vec<PlatformCapability>,

    pub hardware: HardwareInventory,

    pub runtimes: Vec<RuntimeCapability>,

    pub models: Vec<AvailableModelCapability>,

    pub refreshed_at: DateTime<Utc>,
}
```

## 65. Capability State

A capability MAY be:

``` rust
pub enum CapabilityState {
    Available,
    Degraded,
    Unavailable,
    DisabledByPolicy,
}
```

## 66. Capability Derivation

Capability availability MUST be derived from the combination of:

-   registered eligible model;
-   healthy compatible runtime;
-   sufficient hardware/resource feasibility;
-   required license/configuration;
-   policy permission.

A static UI flag alone MUST NOT define actual capability availability.

## 67. Example

``` json
{
  "node_id": "brahmi-node-01",
  "capabilities": {
    "text_generation": "Available",
    "reasoning": "Available",
    "vision": "Available",
    "object_detection": "Available",
    "image_generation": "Available",
    "image_editing": "Available",
    "speech_recognition": "Available",
    "speech_synthesis": "Available",
    "video_understanding": "Available",
    "video_generation": "Unavailable",
    "training": "DisabledByPolicy",
    "external_models": "DisabledByPolicy"
  }
}
```

------------------------------------------------------------------------

# Part XVI --- Deployment Hardware Profiles

## 68. Development Profile

The initial BrahmiOS development environment MAY operate on
workstation/laptop-class hardware, including a multicore CPU, NVIDIA RTX
GPU, 32 GB system memory, and local NVMe storage.

Exact GPU memory MUST be detected at runtime rather than assumed.

The Development Profile exists for engineering and demonstration.
Production architecture MUST NOT depend on this profile.

## 69. Development Resource Strategy

On constrained development hardware, BrahmiOS SHOULD expect:

-   quantized LLMs;
-   selective model loading;
-   small/medium embedding models kept warm where practical;
-   CPU fallback for light workloads;
-   serialized/queued image and video generation;
-   no assumption that all large models remain resident simultaneously.

## 70. Enterprise Server Profile

Production BrahmiOS is server-first.

Enterprise deployments MAY contain:

-   one or more CPUs;
-   one or more GPUs;
-   larger shared memory;
-   local or network-backed storage;
-   multiple model workers;
-   multiple concurrent users;
-   dedicated inference resources;
-   specialized media workers;
-   optional training workers.

Model routing MUST be capability- and resource-driven rather than bound
to a fixed hardware SKU.

## 71. Future Multi-Node Profile

The Model Fabric SHOULD permit future expansion from one server to
multiple inference nodes without changing application-facing capability
contracts.

------------------------------------------------------------------------

# Part XVII --- Quantization

## 72. Quantization

``` rust
pub enum Quantization {
    Fp32,
    Fp16,
    Bf16,
    Int8,
    Int4,
    Gguf(String),
    Custom(String),
}
```

## 73. Executable Variants

Different quantizations SHOULD be separately represented when their
quality, latency, memory, or runtime behavior differs materially.

------------------------------------------------------------------------

# Part XVIII --- Context Integration

## 74. Context Assembly Boundary

The Knowledge & Memory Fabric owns context assembly and token budgeting.

The Model Fabric exposes model limits.

``` rust
pub struct ContextProfile {
    pub max_context_tokens: u32,
    pub max_output_tokens: u32,
    pub tokenizer: TokenizerReference,
    pub multimodal_cost_model: Option<MultimodalTokenCostModel>,
}
```

## 75. Budget Negotiation

``` text
Context Assembly asks:
    "What is the usable context for the resolved model?"

Model Fabric returns:
    ContextProfile

Context Assembly reserves:
    system instructions
    active user input
    output budget
    multimodal cost

Residual is allocated to:
    memory
    retrieved evidence
    recent history
```

## 76. Tokenizer Service

The Model Fabric SHOULD expose tokenizer-aware token estimation so the
Context Assembly service does not rely on generic character estimates
when an exact tokenizer is available.

------------------------------------------------------------------------

# Part XIX --- Language Model Service

## 77. LanguageModelService

``` rust
#[async_trait]
pub trait LanguageModelService: Send + Sync {
    async fn generate(
        &self,
        request: ModelRequest,
    ) -> Result<ModelResponse, ModelError>;

    async fn generate_stream(
        &self,
        request: ModelRequest,
    ) -> Result<ModelStream, ModelError>;
}
```

## 78. ModelResponse

A normalized response SHOULD contain output, model identity, usage,
execution-plan reference, warnings, and provenance.

------------------------------------------------------------------------

# Part XX --- Embedding Fabric

## 79. Embedding Is First-Class

Embedding is a versioned Model Fabric capability, not an implementation
detail of Qdrant or another vector store.

## 80. Embedding Service

``` rust
#[async_trait]
pub trait EmbeddingService: Send + Sync {
    async fn embed(
        &self,
        request: EmbeddingRequest,
    ) -> Result<EmbeddingResult, ModelError>;
}
```

## 81. Embedding Version Identity

Every persisted vector SHOULD retain the embedding model/version
identity used to produce it.

## 82. Embedding Migration

Changing production embedding models requires controlled re-indexing or
dual-index migration. Existing vectors MUST NOT be silently interpreted
as though they came from the new model.

------------------------------------------------------------------------

# Part XXI --- Reranking

## 83. Reranker

Reranking MUST remain independently selectable from vector retrieval.

``` rust
#[async_trait]
pub trait RerankingService: Send + Sync {
    async fn rerank(
        &self,
        request: RerankRequest,
    ) -> Result<RankedItems, ModelError>;
}
```

## 84. Retrieval Flow

``` text
Metadata Filters
     ↓
Candidate Retrieval
     ↓
Vector / Lexical / Graph Retrieval
     ↓
Reranker
     ↓
Token-Aware Evidence Selection
     ↓
Context Assembly
```

------------------------------------------------------------------------

# Part XXII --- Vision Fabric

## 85. Vision Capabilities

Vision MAY include:

-   document visual understanding;
-   scene understanding;
-   image captioning;
-   OCR;
-   object detection;
-   localization;
-   image embedding;
-   diagram understanding.

## 86. VisionModelService

``` rust
#[async_trait]
pub trait VisionModelService: Send + Sync {
    async fn analyze(
        &self,
        request: VisionRequest,
    ) -> Result<VisionResult, ModelError>;
}
```

## 87. Object Detection

DETR or another detector MAY be used as an implementation choice. USDM
MUST depend on normalized localization structures, not on a specific
detector family.

## 88. Vision Pipeline

``` text
Image
  ↓
Metadata
  ↓
OCR / Caption / Detection as required
  ↓
Normalized Regions + Semantics
  ↓
USDM Representations / Elements
```

------------------------------------------------------------------------

# Part XXIII --- Video Understanding

## 89. Avoid Full-Video Context

Short video may still be expensive. Preferred processing:

``` text
Video
  ↓
Metadata
  ↓
Scene Segmentation
  ↓
Keyframes / Selected Frames
  ↓
Audio Extraction
  ↓
Transcript
  ↓
Visual Understanding
  ↓
Object / Event Detection
  ↓
USDM Video Model
```

## 90. VideoUnderstandingService

``` rust
#[async_trait]
pub trait VideoUnderstandingService: Send + Sync {
    async fn analyze(
        &self,
        request: VideoUnderstandingRequest,
    ) -> Result<VideoUnderstandingResult, ModelError>;
}
```

------------------------------------------------------------------------

# Part XXIV --- Speech Recognition

## 91. Speech-to-Text

Voice interaction requires a dedicated ASR capability.

## 92. Streaming ASR

Interactive voice SHOULD support streaming partial transcription.

``` text
Microphone
   ↓
Voice Activity Detection
   ↓
Streaming ASR
   ↓
Partial Transcript
   ↓
Final Transcript
   ↓
Task Router
```

## 93. Transcript Provenance

Persisted transcripts SHOULD reference source audio, ASR model/version,
timestamps, and confidence where available.

------------------------------------------------------------------------

# Part XXV --- Speech Synthesis and Voice Profiles

## 94. Text-to-Speech

``` rust
#[async_trait]
pub trait SpeechSynthesisService: Send + Sync {
    async fn synthesize(
        &self,
        request: SpeechSynthesisRequest,
    ) -> Result<AudioRepresentation, ModelError>;
}
```

## 95. Interactive vs Artifact Voice

BrahmiOS distinguishes:

-   **Interactive Voice** --- optimized for low latency.
-   **Artifact Voice-over** --- optimized for quality and
    reproducibility.

Different models MAY be routed.

## 96. Voice Profile

Voice cloning is represented as a governed model/adapter asset.

``` rust
pub struct VoiceAdapter {
    pub id: VoiceProfileId,
    pub base_model: ModelId,
    pub owner: VoiceProfileOwner,
    pub training_dataset: DatasetReference,
    pub authorization: VoiceAuthorization,
    pub lifecycle: ModelLifecycle,
}
```

## 97. Voice Authorization

Voice cloning MUST require explicit authorization and provenance.

------------------------------------------------------------------------

# Part XXVI --- Image Generation and Editing

## 98. Image Generation

``` rust
#[async_trait]
pub trait ImageGenerationService: Send + Sync {
    async fn generate(
        &self,
        request: ImageGenerationRequest,
    ) -> Result<GeneratedImage, ModelError>;
}
```

## 99. Image Editing

Image editing MAY use a different model from text-to-image generation.

Capabilities MAY include:

-   image generation;
-   image editing;
-   inpainting;
-   outpainting;
-   reference-conditioned generation.

## 100. Artifact Studio Integration

Generated media SHOULD return to Artifact Studio and USDM with model
identity, source references, generation time, and lineage.

------------------------------------------------------------------------

# Part XXVII --- Video Generation

## 101. Specialized Capability

Video generation is a specialized capability behind the same Model
Fabric abstraction.

## 102. VideoGenerationService

``` rust
#[async_trait]
pub trait VideoGenerationService: Send + Sync {
    async fn generate(
        &self,
        request: VideoGenerationRequest,
    ) -> Result<GeneratedVideo, ModelError>;
}
```

## 103. Locality

Video generation MUST respect `LocalOnly`, `LocalPreferred`, and
permitted external execution. Lack of local capability MUST result in an
explicit unavailable/degraded state rather than silent policy violation.

## 104. Artifact Boundary

Artifact Studio owns script, storyboard, scene planning, timeline,
narration orchestration, and composition. Model Fabric provides
individual model capabilities.

------------------------------------------------------------------------

# Part XXVIII --- Prompt Profiles and Adapters

## 105. Prompt Profiles

Prompt profiles SHOULD be versioned configuration assets rather than
hidden strings embedded throughout application code.

## 106. Model Adapters

Adapters MAY include:

-   LoRA;
-   QLoRA;
-   prompt adapters;
-   voice adapters;
-   domain adapters;
-   vision adapters.

Adapters MUST be versioned and governed.

------------------------------------------------------------------------

# Part XXIX --- Fine-Tuning Fabric

## 107. Fine-Tuning Is a Pipeline

``` text
Dataset
  ↓
Dataset Validation
  ↓
Training Configuration
  ↓
Training Job
  ↓
Model / Adapter Artifact
  ↓
Evaluation
  ↓
Candidate
  ↓
Promotion
```

## 108. Training Dataset

Training datasets MUST have stable identity, version, provenance, and
authorization.

## 109. Dataset Governance

User feedback MUST NOT automatically become training data. Promotion to
training data requires filtering, provenance, and policy.

## 110. Training Job

``` rust
pub struct TrainingJob {
    pub id: TrainingJobId,
    pub base_model: ModelVersionReference,
    pub dataset: DatasetVersionReference,
    pub method: TrainingMethod,
    pub configuration: TrainingConfiguration,
    pub requested_by: UserId,
    pub status: TrainingJobStatus,
}
```

## 111. Training Runtime

Rust SHOULD own orchestration and governance. Specialized Python/CUDA
workers MAY perform training where appropriate.

------------------------------------------------------------------------

# Part XXX --- Evaluation and Promotion

## 112. Evaluation Is Mandatory

A model or adapter MUST pass required evaluation gates before production
promotion.

## 113. Evaluation Categories

Evaluation MAY include:

-   reasoning;
-   factuality;
-   structured output;
-   retrieval;
-   embedding;
-   reranking;
-   vision;
-   ASR;
-   TTS;
-   artifact generation;
-   latency;
-   memory consumption;
-   token throughput.

## 114. Domain Evaluation

BrahmiOS SHOULD support project/domain-specific evaluation suites such
as technical QA, proposal retrieval, artifact fact preservation, and
USDM extraction.

## 115. EvaluationRun

``` rust
pub struct EvaluationRun {
    pub id: EvaluationRunId,
    pub model: ModelVersionReference,
    pub prompt_profile: Option<PromptProfileId>,
    pub suite: EvaluationSuiteId,
    pub metrics: Vec<MetricResult>,
    pub created_at: DateTime<Utc>,
}
```

## 116. Promotion Pipeline

``` text
Registered
   ↓
Testing
   ↓
Candidate
   ↓
Evaluation Gate
   ↓
Production
```

## 117. Promotion Policy

``` rust
pub struct PromotionPolicy {
    pub required_suites: Vec<EvaluationSuiteId>,
    pub minimum_metrics: Vec<MetricThreshold>,
    pub require_human_approval: bool,
}
```

## 118. Rollback

Production aliases SHOULD support rapid rollback to a previously
approved version.

------------------------------------------------------------------------

# Part XXXI --- A/B, Shadow, and Feedback

## 119. Shadow Mode

Candidate models MAY receive eligible request copies without serving
user-visible output. Sensitive-data policy still applies.

## 120. A/B Routing

Controlled A/B routing MAY be used under explicit experiment policy.

## 121. Feedback Types

Feedback MAY include:

-   user approval/rejection;
-   correction;
-   accepted rewrite;
-   rejected rewrite;
-   retrieval selection;
-   artifact edits;
-   validator scores;
-   task success/failure.

## 122. Feedback Is Not Automatically Training Data

Feedback is initially an evaluation/learning signal. Training use
requires explicit governance.

------------------------------------------------------------------------

# Part XXXII --- Observability

## 123. ModelTelemetry

``` rust
pub struct ModelTelemetry {
    pub queue_ms: u64,
    pub load_ms: Option<u64>,
    pub inference_ms: u64,

    pub tokens_per_second: Option<f32>,

    pub device: Option<DeviceAssignment>,
    pub memory_peak_bytes: Option<u64>,

    pub fallback_used: bool,

    pub execution_plan_id: Option<ExecutionPlanId>,
}
```

## 124. Operational Metrics

Track at minimum:

-   request count;
-   success/failure rate;
-   timeout rate;
-   fallback rate;
-   latency;
-   time-to-first-token;
-   tokens/second;
-   input/output tokens;
-   GPU utilization;
-   VRAM;
-   model load time;
-   queue depth;
-   structured-output failures;
-   capability availability;
-   policy rejection count.

## 125. Quality Metrics

Signals MAY include validator failures, regeneration, user correction,
agent retry, artifact rejection, and retrieval miss.

------------------------------------------------------------------------

# Part XXXIII --- Model Cache and Batching

## 126. Cache Types

Possible caches include:

-   loaded-model cache;
-   tokenization cache;
-   embedding cache;
-   deterministic inference cache;
-   generated-media cache.

## 127. Cache Safety

Inference cache keys MUST include all semantically relevant inputs,
including model version, adapter, prompt version, input hash, generation
parameters, and security scope where required.

## 128. Embedding Batching

Embedding generation SHOULD support batching.

## 129. Continuous Batching

If a runtime supports continuous batching, the adapter MAY expose it
transparently.

## 130. Interactive Priority

Interactive user workloads SHOULD receive appropriate priority over
non-urgent background workloads while avoiding starvation.

------------------------------------------------------------------------

# Part XXXIV --- External Providers

## 131. Provider Abstraction

External models MUST be accessed through governed provider adapters.

## 132. Egress Policy

Before external execution, Model Fabric MUST verify:

-   organization permits external execution;
-   project permits external execution;
-   provider is approved;
-   data classification permits egress;
-   request content does not violate applicable policy.

## 133. Secrets

Provider secrets MUST be resolved outside prompts and MUST NOT be stored
in ordinary project content.

## 134. No Silent Cloud Fallback

A failed local request MUST NOT silently become an external request
unless the effective policy explicitly permits it.

------------------------------------------------------------------------

# Part XXXV --- Security and Access Context

## 135. AccessContext

Every inference request MUST carry or derive an `AccessContext`
sufficient to evaluate organization, user, project, role, and relevant
policy scope.

## 136. Policy Propagation

Agents, Artifact Studio, retrieval workflows, and background jobs MUST
preserve the effective access/policy context when invoking Model Fabric.

## 137. Output Trust

Model output MUST be treated as untrusted data until validated by the
consuming subsystem.

------------------------------------------------------------------------

# Part XXXVI --- Model Fabric API

## 138. High-Level Service

``` rust
#[async_trait]
pub trait ModelFabric: Send + Sync {
    async fn infer(
        &self,
        request: ModelRequest,
    ) -> Result<ModelResponse, ModelError>;

    async fn infer_stream(
        &self,
        request: ModelRequest,
    ) -> Result<ModelStream, ModelError>;

    async fn resolve_plan(
        &self,
        request: &ModelRequest,
    ) -> Result<ModelExecutionPlan, ModelError>;

    async fn capabilities(
        &self,
        context: &AccessContext,
    ) -> Result<EffectiveCapabilities, ModelError>;

    async fn list_models(
        &self,
        query: ModelQuery,
    ) -> Result<Vec<ModelDescriptor>, ModelError>;
}
```

------------------------------------------------------------------------

# Part XXXVII --- Recommended Rust Crate Layout

## 139. Crates

``` text
crates/
├── model-core/
│   ├── model.rs
│   ├── capability.rs
│   ├── request.rs
│   ├── response.rs
│   ├── profile.rs
│   ├── policy.rs
│   ├── execution_plan.rs
│   ├── lifecycle.rs
│   └── errors.rs
│
├── model-registry/
│   ├── registry.rs
│   ├── descriptor.rs
│   ├── artifact.rs
│   └── persistence.rs
│
├── model-policy/
│   ├── organization.rs
│   ├── project.rs
│   ├── user_preferences.rs
│   ├── resolver.rs
│   └── decisions.rs
│
├── model-router/
│   ├── router.rs
│   ├── candidate.rs
│   ├── scoring.rs
│   ├── fallback.rs
│   └── policy.rs
│
├── model-runtime/
│   ├── runtime.rs
│   ├── manager.rs
│   ├── scheduler.rs
│   ├── device.rs
│   └── cache.rs
│
├── model-capability-registry/
│   ├── registry.rs
│   ├── discovery.rs
│   └── health.rs
│
├── model-runtime-candle/
├── model-runtime-llamacpp/
├── model-runtime-ollama/
├── model-runtime-vllm/
├── model-runtime-onnx/
├── model-runtime-external/
│
├── embedding/
├── reranking/
├── vision/
├── speech/
├── image-generation/
├── video-generation/
│
├── training/
│   ├── dataset.rs
│   ├── job.rs
│   ├── adapter.rs
│   ├── orchestrator.rs
│   └── worker.rs
│
├── evaluation/
│   ├── suite.rs
│   ├── run.rs
│   ├── metrics.rs
│   └── promotion.rs
│
└── model-mcp/
    ├── server.rs
    ├── tools.rs
    └── schemas.rs
```

The crate layout represents code ownership boundaries, not mandatory
microservices.

------------------------------------------------------------------------

# Part XXXVIII --- Initial Runtime Strategy

## 140. Control Plane

Rust owns:

-   registry;
-   profile/policy resolution;
-   routing;
-   authorization;
-   resource management;
-   request contracts;
-   execution-plan creation;
-   capability registry;
-   telemetry;
-   evaluation orchestration;
-   training orchestration.

## 141. Inference Plane

A pragmatic initial implementation may combine:

``` text
Rust Model Fabric
    │
    ├── local LLM runtime
    ├── local embedding runtime
    ├── local reranker
    ├── local ASR
    ├── local TTS
    ├── vision runtime
    ├── image runtime
    └── optional approved external providers
```

## 142. Training Plane

``` text
Rust Orchestration
      ↓
Specialized ML Worker
      ↓
Versioned Model / Adapter Artifact
      ↓
Evaluation
      ↓
Rust Model Registry
```

------------------------------------------------------------------------

# Part XXXIX --- End-to-End Scenarios

## 143. Deterministic Summary

``` text
User: "Summarize this PDF."
      ↓
Task Router
      ↓
Summarization.Fast
      ↓
Profile / Policy Resolver
      ↓
Model Router
      ↓
Small permitted local LLM
      ↓
Streaming response
```

No swarm is required.

## 144. Complex Proposal Analysis

``` text
User Request
   ↓
Swarm Coordinator
   ↓
Research Agent / Technical Agent / Validation Agent
   ↓
Each requests capability, not model brand
   ↓
Model Fabric independently resolves each request
   ↓
Different agents MAY use different models
```

## 145. Repository Ingestion

``` text
Document
   ↓
Parser
   ↓
USDM
   ↓
SearchDocument
   ↓
Embedding Model
   ↓
Qdrant
```

Images MAY separately use vision, detection, OCR, and image embeddings.

## 146. Voice Interaction

``` text
Speech
 ↓
ASR.RealTime
 ↓
Task Router
 ↓
Reasoning / Chat
 ↓
TTS.Interactive
```

## 147. Artifact Creation

``` text
Artifact Studio
   ↓
Content → Language Model
Images  → Image Model
Voice   → TTS Model
Video   → Video Model
   ↓
Artifact Compiler
   ↓
Repository / USDM / Lineage
```

## 148. User Preference Conflict

``` text
User:
    Preferred = ExternalModelX

Project:
    LocalOnly

Resolution:
    Preference rejected
       ↓
    Approved local capability selected
       ↓
    Policy decision recorded
```

## 149. Capability Unavailable

``` text
User:
    "Generate a short video."

Server:
    video_generation = Unavailable

Policy:
    external providers = prohibited

Result:
    Explicit capability-unavailable response
```

BrahmiOS MUST NOT pretend the capability exists or silently violate
policy.

------------------------------------------------------------------------

# Part XL --- Failure Handling

## 150. Out of Memory

``` text
preferred model load fails
   ↓
Resource Manager
   ↓
safe eviction possible?
   ├── yes → retry
   └── no
        ↓
permitted fallback
```

## 151. External Provider Failure

Retry and fallback MUST remain within the resolved policy boundary.

## 152. Structured Output Failure

Bounded repair MAY occur. Repeated failure returns an explicit
validation error.

## 153. Runtime Crash

Runtime process failure SHOULD be isolated from the BrahmiOS control
plane.

## 154. Policy Resolution Failure

If effective policy cannot be safely resolved, inference MUST fail
closed rather than infer a permissive policy.

------------------------------------------------------------------------

# Part XLI --- Evaluation Metrics

## 155. LLM Metrics

-   task accuracy;
-   factuality;
-   structured-output validity;
-   hallucination rate;
-   latency;
-   TTFT;
-   tokens/sec;
-   memory.

## 156. Retrieval Metrics

-   Recall@K;
-   Precision@K;
-   MRR;
-   nDCG;
-   answer evidence coverage.

## 157. Embedding Metrics

Embedding evaluation SHOULD use real BrahmiOS retrieval tasks in
addition to generic benchmarks.

## 158. Speech Metrics

ASR: WER, latency, real-time factor, domain terminology accuracy.\
TTS: intelligibility, latency, voice consistency, pronunciation
accuracy.

## 159. Vision Metrics

-   classification accuracy;
-   localization quality;
-   object-detection precision/recall;
-   document extraction quality.

## 160. Routing Metrics

Version 1.1 SHOULD additionally measure:

-   user preference honored rate;
-   policy override rate;
-   capability-unavailable rate;
-   fallback rate by reason;
-   route quality by profile;
-   resource-induced downgrade rate.

------------------------------------------------------------------------

# Part XLII --- Model Governance

## 161. Production Model Set

The active production set SHOULD be explicit through stable logical
aliases such as:

``` text
reasoning.default
reasoning.high
summarization.fast
embedding.document
embedding.query
reranker.default
vision.document
asr.interactive
tts.interactive
tts.artifact
image.default
video.default
```

Each alias resolves to a versioned model.

## 162. Change Control

Changing a production alias MUST create an auditable lifecycle event.

## 163. Model Profile Governance

Organization and project Model Profiles SHOULD be versioned when used in
production workflows.

## 164. Policy Change Audit

Changes to external-provider permission, locality, allowed model sets,
or training permission SHOULD be auditable.

------------------------------------------------------------------------

# Part XLIII --- Conformance Requirements

## 165. Core Requirements

A conforming Model Fabric MUST:

1.  provide capability-based invocation;
2.  separate application logic from provider/runtime implementation;
3.  maintain a model registry;
4.  version executable model variants;
5.  support local execution;
6.  expose model context/resource profiles;
7.  enforce security/locality before routing;
8.  provide policy-safe fallback;
9.  normalize model responses;
10. record executed model identity;
11. support Model Profiles;
12. distinguish user preference from execution authority;
13. resolve organization/project/user/task inputs before routing;
14. produce a ModelExecutionPlan for production inference;
15. expose effective platform capabilities.

## 166. Preference Requirements

-   **MF-PREF-001:** BrahmiOS MUST support user-level model behavior
    preferences.
-   **MF-PREF-002:** User preferences MUST NOT override
    organization/project security policy.
-   **MF-PREF-003:** `Auto` SHOULD be the default model preference.
-   **MF-PREF-004:** Runtime infrastructure parameters SHOULD remain
    hidden from ordinary users.

## 167. Profile Requirements

-   **MF-PROFILE-001:** Projects MAY define a Model Profile.
-   **MF-PROFILE-002:** Organizations MUST be able to define a default
    Model Profile.
-   **MF-PROFILE-003:** Profiles SHOULD be versionable.
-   **MF-PROFILE-004:** Profile changes MUST NOT bypass hard policy.

## 168. Policy Requirements

-   **MF-POLICY-001:** Organization policy MUST be evaluated before
    candidate ranking.
-   **MF-POLICY-002:** Project policy MAY narrow organization
    permissions.
-   **MF-POLICY-003:** Policy resolution MUST fail closed when required
    security state is ambiguous.
-   **MF-POLICY-004:** External execution MUST require effective policy
    permission.

## 169. Resolution Requirements

-   **MF-RESOLVE-001:** Model Fabric MUST resolve platform defaults,
    organization policy, project profile, user preferences, and task
    requirements before routing.
-   **MF-RESOLVE-002:** Material preference rejection SHOULD produce an
    explainable resolution reason.
-   **MF-RESOLVE-003:** Task capability requirements MUST override
    incompatible user model preferences.

## 170. Execution Requirements

-   **MF-EXEC-001:** Production inference MUST generate or persist
    sufficient information to reconstruct the ModelExecutionPlan.
-   **MF-EXEC-002:** Execution plans MUST identify model/version and
    runtime.
-   **MF-EXEC-003:** Execution plans SHOULD identify policy decisions
    and resolution reasons.
-   **MF-EXEC-004:** Runtime-specific placement MUST remain governed by
    Model Fabric.

## 171. Capability Registry Requirements

-   **MF-CAPREG-001:** Every BrahmiOS server MUST expose its effective
    AI capabilities.
-   **MF-CAPREG-002:** Capability state MUST reflect models, runtime
    health, policy, and hardware.
-   **MF-CAPREG-003:** Unavailable capabilities MUST be reported
    explicitly.
-   **MF-CAPREG-004:** The UI and Agent Fabric SHOULD consume the
    registry rather than assume static capability availability.

## 172. Retrieval Requirements

A conforming implementation MUST:

1.  treat embedding as a versioned Model Fabric capability;
2.  record embedding identity on vectors;
3.  support controlled embedding migration;
4.  support reranking independently of vector retrieval.

## 173. Multimodal Requirements

The architecture MUST support extensible capabilities for text, vision,
audio, image generation/editing, video understanding, and video
generation even if some are unavailable in a particular deployment.

## 174. Training Requirements

The architecture MUST:

1.  support versioned training datasets;
2.  support adapters/fine-tuning;
3.  separate orchestration from training runtime;
4.  evaluate candidates before production;
5.  preserve provenance.

## 175. Security Requirements

Model Fabric MUST:

1.  receive or derive `AccessContext`;
2.  enforce locality;
3.  prevent restricted data from reaching unauthorized providers;
4.  resolve secrets outside prompts;
5.  treat model output as untrusted;
6.  audit production model changes where required;
7.  prevent user preferences from broadening effective permissions.

------------------------------------------------------------------------

# Part XLIV --- Architecture Decisions

## 176. ADR-MF-001 --- Capability-First Model Invocation

**Decision:** Services request capabilities rather than hard-coded model
names.\
**Reason:** Model technology changes faster than application contracts.

## 177. ADR-MF-002 --- Agent Fabric and Model Fabric Are Separate

**Decision:** Agents decide cognitive strategy; Model Fabric selects and
executes models.\
**Reason:** Agent topology and model lifecycle are independent concerns.

## 178. ADR-MF-003 --- Local-First, Policy-Governed External Execution

**Decision:** Local execution is preferred; external execution is
permitted only by effective policy.\
**Reason:** BrahmiOS is designed for private enterprise deployment
without preventing controlled use of external intelligence.

## 179. ADR-MF-004 --- Model Preference Is Not Authority

**Decision:** User preferences influence routing but cannot override
organization/project policy or task requirements.\
**Reason:** Usability and personalization must not weaken governance.

## 180. ADR-MF-005 --- Model Profiles Are First-Class

**Decision:** Reusable model behavior profiles are explicit platform
objects.\
**Reason:** Enterprise deployments need consistent behavior without
hard-coding model brands.

## 181. ADR-MF-006 --- Execution Plans Are Explicit

**Decision:** Model Fabric resolves requests into explicit execution
plans.\
**Reason:** Reproducibility, policy explainability, resource management,
and troubleshooting require more than a selected model name.

## 182. ADR-MF-007 --- Server Capability Is Discovered

**Decision:** Effective AI capabilities are dynamically derived.\
**Reason:** BrahmiOS deployments vary in hardware, models, runtime
health, and policy.

## 183. ADR-MF-008 --- Runtime Parameters Are Platform-Owned

**Decision:** GPU placement, quantization loading, KV-cache
configuration, and similar runtime parameters remain under Model Fabric
control.\
**Reason:** End-user preferences should describe intent, not
infrastructure.

## 184. ADR-MF-009 --- Context Assembly Owns Token Budgeting

**Decision:** Knowledge & Memory Fabric owns context construction; Model
Fabric exposes context/tokenizer limits.\
**Reason:** Context policy and model execution are related but separate
concerns.

## 185. ADR-MF-010 --- Embeddings Are Versioned Model Assets

**Decision:** Embedding identity is preserved with persisted vectors.\
**Reason:** Retrieval correctness depends on embedding compatibility.

## 186. ADR-MF-011 --- Production Uses Stable Aliases

**Decision:** Logical capability aliases resolve to versioned production
models.\
**Reason:** Models can be promoted or rolled back without changing
consuming code.

## 187. ADR-MF-012 --- Detection Technology Is Replaceable

**Decision:** Detector output is normalized into USDM localization
structures.\
**Reason:** DETR or any future detector is an implementation choice, not
a semantic dependency.

## 188. ADR-MF-013 --- Voice Has Interactive and Artifact Profiles

**Decision:** Real-time voice and high-quality narration may use
different models.\
**Reason:** Their latency and quality objectives differ.

## 189. ADR-MF-014 --- Model Fabric Is a Native Service First

**Decision:** High-frequency internal inference does not require MCP.\
**Reason:** MCP is an integration/tool protocol; inference is a core
platform service.

## 190. ADR-MF-015 --- Rust Owns the Control Plane, Not Necessarily Every Kernel

**Decision:** Registry, routing, policy, scheduling, and governance are
Rust-first; specialized inference/training may use external workers.\
**Reason:** Preserve platform coherence without sacrificing mature ML
ecosystems.

------------------------------------------------------------------------

# Part XLV --- Initial BrahmiOS Model Portfolio

## 191. Logical Portfolio

The initial deployment SHOULD define logical slots rather than
prematurely locking model brands:

``` text
LLM_FAST
LLM_REASONING
LLM_MULTIMODAL
EMBED_DOCUMENT
EMBED_QUERY
RERANK_DEFAULT
VISION_DOCUMENT
OBJECT_DETECTOR
ASR_INTERACTIVE
TTS_INTERACTIVE
TTS_ARTIFACT
IMAGE_GENERATOR
IMAGE_EDITOR
VIDEO_UNDERSTANDING
VIDEO_GENERATOR
```

## 192. Why Logical Slots

Logical slots allow implementation and benchmarking to proceed
independently. Production aliases can later point to whichever evaluated
models best satisfy each workload.

## 193. Initial Resource Strategy

Development workstation:

``` text
Keep warm where practical:
    embedding
    lightweight ASR

Load on demand:
    reasoning LLM
    multimodal LLM
    image generator

Queue / disable / external when policy permits:
    expensive video generation
    large training jobs
```

Enterprise server resource strategy is discovered dynamically and MUST
NOT assume the development workstation profile.

------------------------------------------------------------------------

# Part XLVI --- Consolidated Architecture

## 194. Model Fabric Architecture

``` text
                       BRAHMIOS COGNITIVE SERVICES
                                  │
             ┌────────────────────┼────────────────────┐
             ▼                    ▼                    ▼
         Direct Path         Agent Fabric        Artifact Studio
             │                    │                    │
             └────────────────────┼────────────────────┘
                                  ▼
                             Model Request
                                  │
                   ┌──────────────┼──────────────┐
                   ▼              ▼              ▼
              Org Policy     Project Profile   User Preference
                   │              │              │
                   └──────────────┼──────────────┘
                                  ▼
                       PROFILE / POLICY RESOLVER
                                  │
                                  ▼
                         ResolvedModelProfile
                                  │
             ┌────────────────────┼────────────────────┐
             ▼                    ▼                    ▼
        Model Registry       Model Router       Capability Registry
             │                    │                    │
             └────────────────────┼────────────────────┘
                                  ▼
                         Resource / Scheduler
                                  │
                                  ▼
                         ModelExecutionPlan
                                  │
              ┌───────────────────┼───────────────────┐
              ▼                   ▼                   ▼
       Language Runtime     Multimodal Runtime    External Adapter
              │                   │                   │
         ┌────┼────┐         ┌────┼─────┐        Provider APIs
         ▼    ▼    ▼         ▼    ▼     ▼
        LLM Embed Rerank   Vision ASR  Media
                                  │
                                  ▼
                           Normalized Result
                                  │
                    ┌─────────────┼─────────────┐
                    ▼             ▼             ▼
                 Telemetry     Evaluation    Provenance
```

## 195. Model Lifecycle Architecture

``` text
MODEL / ADAPTER SOURCE
          │
          ▼
       Registry
          │
          ▼
        Testing
          │
    ┌─────┴─────┐
    ▼           ▼
Evaluation    Rejected
    │
    ▼
 Candidate
    │
    ▼
Promotion Policy
    │
    ▼
 Production
    │
 ┌──┴──┐
 ▼     ▼
Monitor Rollback
 │
 ▼
Deprecated
```

## 196. Relationship to Other Volumes

**Volume I --- USDM**\
Stores normalized semantic results and model provenance.

**Volume II --- Knowledge Retrieval & Memory Fabric**\
Uses embeddings/rerankers, assembles context, and performs token
budgeting.

**Volume III --- Agent Fabric, Swarm & MCP**\
Requests cognitive capabilities and propagates access context.

**Volume IV --- Artifact Studio**\
Requests language, image, audio, and video generation and stores
generated outputs with lineage.

**Volume V --- Workspace, Repository & Security**\
Owns organization/project/user authority, authorization, security
classification, and policy inputs.

**Volume VI --- Model Fabric**\
Resolves desired behavior into permitted model execution.

**Volume VII --- Platform Runtime & Deployment**\
Owns process/container lifecycle, server deployment, release packaging,
infrastructure health, and operational runtime.

------------------------------------------------------------------------

# Part XLVII --- Implementation Guidance

## 197. First Vertical Slice

The first Model Fabric implementation SHOULD support:

``` text
Model Registry
    ↓
Organization Default Policy
    ↓
Project Locality
    ↓
User Preferences (Auto)
    ↓
Capability Request
    ↓
Model Router
    ↓
Local LLM Runtime
    ↓
ModelExecutionPlan
    ↓
Streaming Response
    ↓
Telemetry
```

This is sufficient to prove the v1.1 resolution architecture before
implementing every modality.

## 198. Recommended Implementation Sequence

1.  canonical model types;
2.  registry;
3.  runtime abstraction;
4.  development hardware discovery;
5.  organization policy;
6.  project profile;
7.  user preference;
8.  profile resolver;
9.  capability registry;
10. router;
11. execution plan;
12. local LLM adapter;
13. embeddings;
14. reranker;
15. vision;
16. speech;
17. image generation;
18. video capabilities;
19. training/evaluation expansion.

## 199. Do Not Block the First Release

The initial release MUST NOT be blocked by:

-   multi-node GPU scheduling;
-   every possible inference runtime;
-   custom model training;
-   local video generation;
-   full A/B infrastructure;
-   every cloud provider;
-   sophisticated end-user parameter screens.

Interfaces SHOULD support future expansion without requiring those
features immediately.

------------------------------------------------------------------------

# Appendix A --- Example Organization Policy

``` json
{
  "organization_id": "org-001",
  "allowed_models": null,
  "prohibited_models": [],
  "external_models_allowed": true,
  "approved_external_providers": [
    "provider-approved-1"
  ],
  "maximum_context_tokens": 131072,
  "maximum_output_tokens": 16384,
  "training_allowed": false,
  "custom_models_allowed": true,
  "default_profile": "enterprise-balanced"
}
```

# Appendix B --- Example Restricted Project Profile

``` json
{
  "project_id": "project-dot-confidential",
  "locality": "LocalOnly",
  "preferred_reasoning_profile": "High",
  "preferred_vision_profile": "Document",
  "preferred_image_profile": "HighQuality",
  "external_models_allowed": false,
  "minimum_quality": 0.80,
  "overrides": []
}
```

# Appendix C --- Example User Preferences

``` json
{
  "model_preference": "Auto",
  "reasoning": "High",
  "creativity": "Conservative",
  "response_length": "Detailed",
  "quality": "BestAvailable",
  "locality": "OrganizationDefault"
}
```

# Appendix D --- Example Routing Decision

``` json
{
  "request_id": "req-7721",
  "capability": "VisionUnderstanding",
  "resolved_profile": {
    "locality": "LocalOnly",
    "quality": "Balanced"
  },
  "selected": {
    "model": "vision.local.production",
    "version": "2026.08",
    "runtime": "local-gpu"
  },
  "candidate_count": 4,
  "filtered": {
    "security": 1,
    "context": 0,
    "resource": 1
  },
  "fallback": [
    "vision.local.small"
  ],
  "policy_decisions": [
    "external models excluded by project policy"
  ]
}
```

# Appendix E --- Example Capability Registry

``` json
{
  "node_id": "brahmi-node-01",
  "hardware": {
    "gpu_count": 1,
    "system_ram_bytes": 34359738368
  },
  "capabilities": [
    {
      "name": "Reasoning",
      "state": "Available",
      "production_alias": "reasoning.default"
    },
    {
      "name": "VisionUnderstanding",
      "state": "Available",
      "production_alias": "vision.document"
    },
    {
      "name": "VideoGeneration",
      "state": "Unavailable"
    }
  ]
}
```

# Appendix F --- Summary of Version 1.1 Changes

Version 1.1 retains the Version 1.0 Model Fabric architecture and adds:

1.  explicit user model preferences;
2.  organization model policy;
3.  project model profiles;
4.  policy/preference resolution precedence;
5.  `ModelProfileResolver`;
6.  `ResolvedModelProfile`;
7.  `ModelExecutionPlan`;
8.  server-level `PlatformCapabilityRegistry`;
9.  development vs enterprise hardware profiles;
10. explicit capability-unavailable behavior;
11. expanded conformance requirements;
12. additional ADRs governing preference, policy, execution, and server
    capability.

The architectural intent remains unchanged:

> BrahmiOS requests intelligence by capability and executes it through
> the best permitted, available, and resource-feasible model for the
> task.

------------------------------------------------------------------------

# Conclusion

The Model Fabric is the cognitive execution boundary of BrahmiOS.

BrahmiOS should not be designed as:

``` text
BrahmiOS
   ↓
One LLM
```

It should be designed as:

``` text
BrahmiOS
   ↓
Cognitive Capability
   ↓
Organization / Project / User / Task Resolution
   ↓
Model Fabric
   ↓
Best Permitted + Available + Feasible Model
   ↓
Auditable Execution Plan
```

This architecture allows BrahmiOS to remain Rust-first, local-first,
multimodal, model-independent, hardware-aware, security-governed,
evaluation-driven, and enterprise-ready while continuing to benefit from
new inference runtimes, model families, external providers, and future
hardware.

**End of Volume VI --- Model Fabric Specification v1.1**
