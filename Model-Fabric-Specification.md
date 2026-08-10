# BrahmiOS
# Volume VI — Model Fabric Specification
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

---

## Abstract

The BrahmiOS Model Fabric is the governed execution, routing, adaptation, evaluation, and lifecycle layer for machine-learning models used by the platform.

BrahmiOS is intentionally not designed around one LLM.

A single user request may require several different forms of intelligence:

```text
language reasoning
embedding
reranking
vision understanding
object detection
OCR
speech recognition
speech synthesis
image generation
image editing
video understanding
video generation
classification
summarization
structured extraction
```

Different models are optimized for different tasks, hardware profiles, latency requirements, context windows, privacy boundaries, and cost envelopes.

The Model Fabric therefore provides a stable platform abstraction between:

```text
BrahmiOS cognitive services
```

and:

```text
specific model runtimes/providers
```

The architecture allows BrahmiOS to use local models first while retaining controlled access to cloud or specialized external models when organization policy permits.

The fundamental execution pattern is:

```text
Model Request
     ↓
Task / Modality Classification
     ↓
Capability Requirements
     ↓
Security + Locality Policy
     ↓
Candidate Model Resolution
     ↓
Hardware / Capacity Check
     ↓
Quality / Latency / Cost Ranking
     ↓
Model Runtime
     ↓
Normalized Result
     ↓
Evaluation / Telemetry
```

The Model Fabric does not replace the Agent Fabric.

The distinction is:

```text
Agent Fabric
    decides WHAT cognitive work must be done.

Model Fabric
    decides WHICH model/runtime should perform that work.
```

Likewise, MCP does not replace the Model Fabric:

```text
MCP
    provides tools and external capabilities.

Model Fabric
    provides inference and model execution.
```

The Model Fabric is also responsible for the path from a generic foundation model to BrahmiOS-specific intelligence through:

```text
prompt profiles
structured output contracts
retrieval augmentation
adapter fine-tuning
LoRA / QLoRA
embedding fine-tuning
reranker training
vision adaptation
voice profiles
model evaluation
model promotion
model rollback
```

This volume defines that architecture.

---

# Part I — Architectural Role

# 1. Purpose

The Model Fabric MUST provide a unified interface for:

- model registration;
- model discovery;
- model capability declaration;
- local and remote runtimes;
- inference;
- streaming;
- structured output;
- multimodal input;
- model routing;
- fallback;
- model loading/unloading;
- GPU/CPU placement;
- quantization;
- batching;
- context-window management;
- embeddings;
- reranking;
- vision;
- speech;
- image generation;
- video generation;
- fine-tuning;
- adapters;
- evaluation;
- benchmarking;
- promotion;
- rollback;
- observability;
- security;
- data egress policy.

---

# 2. Position in BrahmiOS

```text
                           USER
                             │
                             ▼
                        Task Router
                             │
              ┌──────────────┴──────────────┐
              ▼                             ▼
          Direct Path                 Agent / Swarm
              │                             │
              └──────────────┬──────────────┘
                             ▼
                     Context Assembly
                             │
                             ▼
                        MODEL FABRIC
                             │
         ┌───────────────────┼─────────────────────┐
         ▼                   ▼                     ▼
      Local LLM          Local Multimodal      External Model
         │                   │                     │
         ▼                   ▼                     ▼
       GPU/CPU             GPU/CPU              Provider API
```

---

# 3. Model Fabric vs Agent Fabric

The two systems have separate responsibilities.

| Concern | Agent Fabric | Model Fabric |
|---|---|---|
| Decompose task | Yes | No |
| Build task DAG | Yes | No |
| Select specialist agent | Yes | No |
| Invoke MCP capability | Yes | No |
| Select LLM | No | Yes |
| Select embedding model | No | Yes |
| Select vision model | No | Yes |
| Manage model runtime | No | Yes |
| Quantization | No | Yes |
| Fine-tuning | Coordinates | Executes/manages |
| Evaluate model | May request | Yes |
| GPU scheduling | No | Yes |

An Agent SHOULD request a capability such as:

```text
ReasoningHigh
SummarizationFast
VisionUnderstanding
EmbeddingDocument
```

rather than hard-coding a model name.

---

# Part II — Core Principles

# 4. Capability-First Routing

Application code SHOULD request capabilities, not providers.

Bad:

```rust
call_qwen_32b(...)
```

Preferred:

```rust
model_fabric.infer(
    ModelCapability::Reasoning,
    request
).await?;
```

---

# 5. Local-First

For on-prem BrahmiOS:

```text
Local Model
   ↓
Local Alternate
   ↓
External Model only if policy allows
```

Local-first is a policy preference, not a requirement that every workload must use the same local model.

---

# 6. Model Independence

BrahmiOS domain services MUST NOT depend directly on:

```text
Ollama
llama.cpp
vLLM
Transformers
OpenAI-compatible API
specific Hugging Face model
specific cloud model
```

These belong behind adapters.

---

# 7. Models Are Versioned Assets

A model identity includes:

```text
model family
weights
revision
quantization
adapter
runtime
configuration
```

Changing any material component may produce a new executable model version.

---

# 8. Reproducibility

Production inference SHOULD record sufficient model identity to reproduce or investigate an output.

---

# 9. Security Before Quality

A higher-quality cloud model MUST NOT be selected if policy prohibits data egress.

---

# 10. Graceful Degradation

The platform should remain useful when:

```text
GPU is full
preferred model is unavailable
internet is unavailable
external provider fails
large model cannot load
```

---

# Part III — Model Taxonomy

# 11. Model Families

BrahmiOS recognizes at least:

```text
Language Models
Multimodal Language Models
Embedding Models
Rerankers
Vision Models
Object Detection Models
Speech Recognition Models
Speech Synthesis Models
Image Generation Models
Image Editing Models
Video Understanding Models
Video Generation Models
Classification Models
Specialized Fine-Tuned Models
```

---

# 12. ModelCapability

```rust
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

---

# 13. Capability Profiles

Capabilities SHOULD support profiles.

Examples:

```text
Reasoning.Fast
Reasoning.High
Summarization.Fast
Embedding.Document
Embedding.Query
Vision.Document
Vision.Scene
Speech.RealTime
Speech.HighAccuracy
```

---

# Part IV — Model Registry

# 14. Model Registry

The Model Registry is the authoritative catalog of executable models known to BrahmiOS.

```rust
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
}
```

---

# 15. Model Modality

```rust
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

---

# 16. Model Version

```rust
pub struct ModelVersion {
    pub revision: String,
    pub quantization: Option<Quantization>,
    pub adapter: Option<AdapterVersion>,
}
```

---

# 17. Model Lifecycle

```rust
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

---

# 18. Model Provenance

```rust
pub struct ModelProvenance {
    pub source: String,
    pub license: Option<String>,
    pub source_revision: Option<String>,
    pub imported_at: DateTime<Utc>,
    pub checksum: Option<String>,
}
```

Model license metadata SHOULD be preserved.

---

# Part V — Runtime Abstraction

# 19. ModelRuntime

```rust
#[async_trait]
pub trait ModelRuntime: Send + Sync {
    async fn health(
        &self,
    ) -> Result<RuntimeHealth, ModelError>;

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
        request: ModelRequest,
    ) -> Result<ModelResponse, ModelError>;
}
```

---

# 20. Streaming Runtime

```rust
#[async_trait]
pub trait StreamingModelRuntime: ModelRuntime {
    async fn infer_stream(
        &self,
        model: &LoadedModel,
        request: ModelRequest,
    ) -> Result<ModelStream, ModelError>;
}
```

---

# 21. Runtime Adapters

Potential adapters include:

```text
llama.cpp
Ollama
vLLM
Candle
ONNX Runtime
TensorRT
Whisper-compatible runtime
Diffusion runtime
external provider adapter
OpenAI-compatible endpoint
```

The architecture does not require all adapters in v1.

---

# 22. Rust-Native Runtime

BrahmiOS MAY use Candle for selected Rust-native model execution.

However, the Model Fabric MUST NOT assume every useful model can or should be executed natively in Rust.

Python-backed training or specialized inference processes MAY coexist behind stable service/runtime interfaces.

---

# Part VI — Model Request

# 23. ModelRequest

```rust
pub struct ModelRequest {
    pub request_id: RequestId,

    pub access: AccessContext,

    pub task: ModelTask,

    pub inputs: Vec<ModelInput>,

    pub requirements: ModelRequirements,

    pub generation: GenerationParameters,

    pub output: OutputContract,

    pub trace: TraceContext,
}
```

---

# 24. ModelTask

```rust
pub struct ModelTask {
    pub capability: ModelCapability,

    pub profile: Option<String>,

    pub objective: Option<String>,
}
```

---

# 25. ModelInput

```rust
pub enum ModelInput {
    Text(String),
    Image(MediaReference),
    Audio(MediaReference),
    Video(MediaReference),
    Structured(serde_json::Value),
    Embedding(Vec<f32>),
}
```

---

# 26. ModelRequirements

```rust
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

---

# 27. Generation Parameters

```rust
pub struct GenerationParameters {
    pub max_output_tokens: Option<u32>,
    pub temperature: Option<f32>,
    pub top_p: Option<f32>,
    pub seed: Option<u64>,
    pub stop: Vec<String>,
}
```

Deterministic tasks SHOULD use appropriately conservative generation parameters.

---

# Part VII — Output Contracts

# 28. OutputContract

```rust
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

---

# 29. Structured Output

Agents and platform services SHOULD prefer structured outputs where a machine consumes the result.

Example:

```json
{
  "type": "object",
  "required": ["summary", "claims"],
  "properties": {
    "summary": {"type": "string"},
    "claims": {
      "type": "array",
      "items": {"type": "string"}
    }
  }
}
```

---

# 30. Validation

The Model Fabric SHOULD validate structured outputs before returning them to downstream services.

A malformed JSON response should not automatically become a valid Agent handoff.

---

# Part VIII — Model Router

# 31. Routing Responsibility

The Model Router selects the best permitted executable model for a request.

---

# 32. Routing Inputs

Candidate selection considers:

```text
required capability
input modality
context size
structured-output support
streaming requirement
organization policy
project security classification
locality policy
runtime health
model lifecycle
GPU/CPU capacity
latency profile
quality score
cost
preferred model
fallback policy
```

---

# 33. Routing Pipeline

```text
Model Request
   ↓
Capability Filter
   ↓
Modality Filter
   ↓
Security / Egress Filter
   ↓
Context Compatibility
   ↓
Runtime Availability
   ↓
Resource Feasibility
   ↓
Quality / Latency / Cost Score
   ↓
Selected Model
```

---

# 34. ModelRouter Interface

```rust
#[async_trait]
pub trait ModelRouter: Send + Sync {
    async fn route(
        &self,
        request: &ModelRequest,
    ) -> Result<ModelRoute, ModelRoutingError>;
}
```

---

# 35. ModelRoute

```rust
pub struct ModelRoute {
    pub model: ModelDescriptor,
    pub runtime: RuntimeReference,
    pub score: f32,
    pub fallback_chain: Vec<ModelCandidate>,
    pub reasons: Vec<RouteReason>,
}
```

---

# 36. Example Route

```json
{
  "selected_model": "local-reasoning-14b-q4",
  "runtime": "llama-cpp-local",
  "reasons": [
    "supports Reasoning",
    "fits available VRAM",
    "LocalOnly policy",
    "context requirement satisfied"
  ],
  "fallback_chain": [
    "local-general-8b-q4"
  ]
}
```

---

# Part IX — Routing Policies

# 37. Policy Examples

```text
FastChat
    prefer smallest acceptable local model

DeepReasoning
    prefer highest evaluated reasoning score that fits hardware

Embedding
    pin to active embedding model version

RestrictedProject
    LocalOnly

ArtifactImageGeneration
    local preferred; external only when organization permits
```

---

# 38. Weighted Routing

A candidate score MAY be:

```text
Score =
    wq × Quality
  + wl × LatencyFitness
  + wr × ResourceFitness
  + wc × CostFitness
  + wp × PolicyPreference
```

Security eligibility is a hard filter, not a weighted preference.

---

# Part X — Fallback

# 39. Fallback Chain

Fallback may occur when:

```text
model unavailable
runtime unhealthy
out of memory
timeout
provider error
context too large
```

---

# 40. Fallback Constraints

Fallback MUST preserve:

```text
security policy
required modality
minimum capability
structured output requirement
```

A cloud model cannot become a fallback for `LocalOnly`.

---

# 41. Quality-Aware Fallback

If fallback materially reduces quality, the response SHOULD carry a degradation indicator for downstream orchestration.

---

# Part XI — Model Resource Manager

# 42. Resource Manager

Local inference must account for limited:

```text
VRAM
RAM
CPU
GPU compute
model load time
KV cache
concurrent sessions
```

---

# 43. ResourceProfile

```rust
pub struct ResourceProfile {
    pub estimated_vram_bytes: Option<u64>,
    pub estimated_ram_bytes: Option<u64>,
    pub cpu_threads: Option<u16>,
    pub gpu_required: bool,
    pub supported_devices: Vec<DeviceClass>,
}
```

---

# 44. Hardware Inventory

```rust
pub struct HardwareInventory {
    pub cpus: Vec<CpuDevice>,
    pub gpus: Vec<GpuDevice>,
    pub system_ram_bytes: u64,
}
```

---

# 45. Model Placement

```rust
pub struct ModelPlacement {
    pub model_id: ModelId,
    pub device: DeviceAssignment,
    pub memory_reservation: MemoryReservation,
}
```

---

# 46. Load Policy

Models may be:

```text
Pinned
Warm
OnDemand
Evictable
```

---

# 47. Eviction

When VRAM is constrained:

```text
active requests protected
pinned models protected
least-recently-used evictable model considered
load cost considered
```

Model eviction is distinct from conversation-history eviction.

---

# Part XII — Initial Laptop Profile

# 48. Development Hardware

The initial BrahmiOS environment is designed to operate on a workstation/laptop class system with:

```text
24 CPU cores
NVIDIA RTX GPU
32 GB system RAM
```

Exact GPU VRAM must be detected at runtime rather than assumed.

---

# 49. Practical Consequence

The Model Fabric SHOULD expect:

```text
quantized LLMs
one major GPU-heavy workload at a time
small/medium embedding model kept warm
selective model loading
CPU fallback for lighter workloads
serialized or queued image/video generation
```

---

# 50. Avoid Permanent Multi-Model Residency

The v1 system SHOULD NOT assume that:

```text
large LLM
vision LLM
image generator
video generator
speech model
```

can all remain resident in VRAM simultaneously.

---

# Part XIII — Quantization

# 51. Quantization

```rust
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

---

# 52. Quantized Models Are Separate Executable Variants

A 4-bit model and full-precision model SHOULD have distinct registry variants because their:

```text
resource requirements
quality
latency
runtime
```

may differ.

---

# Part XIV — Context Integration

# 53. Context Assembly Boundary

The Knowledge & Memory Fabric owns context assembly/token budgeting.

The Model Fabric exposes model limits.

```rust
pub struct ContextProfile {
    pub max_context_tokens: u32,
    pub max_output_tokens: u32,
    pub tokenizer: TokenizerReference,
    pub multimodal_cost_model: Option<MultimodalTokenCostModel>,
}
```

---

# 54. Budget Negotiation

```text
Context Assembly asks:
"How much usable context does selected model have?"

Model Fabric returns:
context profile

Context Assembly reserves:
system
user prompt
output
multimodal cost

then allocates:
history
memory
RAG
```

---

# 55. Tokenizer Service

```rust
pub trait TokenizerService {
    fn count(
        &self,
        model: &ModelDescriptor,
        input: &ModelInput,
    ) -> Result<u32, TokenizationError>;
}
```

Token estimates SHOULD use the selected model's tokenizer when available.

---

# Part XV — LLM Service

# 56. LanguageModelService

```rust
#[async_trait]
pub trait LanguageModelService: Send + Sync {
    async fn generate(
        &self,
        request: ModelRequest,
    ) -> Result<ModelResponse, ModelError>;
}
```

---

# 57. ModelResponse

```rust
pub struct ModelResponse {
    pub request_id: RequestId,

    pub model: ExecutedModelIdentity,

    pub output: ModelOutput,

    pub usage: ModelUsage,

    pub finish_reason: FinishReason,

    pub telemetry: ModelTelemetry,
}
```

---

# 58. Usage

```rust
pub struct ModelUsage {
    pub input_tokens: Option<u64>,
    pub output_tokens: Option<u64>,
    pub duration_ms: u64,
}
```

---

# Part XVI — Embedding Fabric

# 59. Embedding Is a First-Class Model Capability

Embedding models MUST NOT be hidden inside the vector database adapter.

---

# 60. Embedding Service

```rust
#[async_trait]
pub trait EmbeddingService: Send + Sync {
    async fn embed(
        &self,
        request: EmbeddingRequest,
    ) -> Result<EmbeddingResponse, ModelError>;
}
```

---

# 61. Embedding Model Version

Every SearchDocument vector SHOULD record:

```text
embedding model ID
embedding version
vector dimension
generation timestamp
```

---

# 62. Embedding Migration

Changing the production embedding model requires controlled re-indexing.

```text
Embedding v1
    ↓
register v2
    ↓
benchmark
    ↓
dual index / staged rebuild
    ↓
activate v2
    ↓
retire v1
```

---

# Part XVII — Reranking

# 63. Reranker

Reranking is distinct from embedding similarity.

```rust
#[async_trait]
pub trait RerankerService: Send + Sync {
    async fn rerank(
        &self,
        request: RerankRequest,
    ) -> Result<RerankResponse, ModelError>;
}
```

---

# 64. Retrieval Flow

```text
Metadata Pre-Filter
      ↓
Vector / Lexical Retrieval
      ↓
Candidate Fusion
      ↓
Reranker
      ↓
Token-Aware Selection
      ↓
Context Assembly
```

---

# Part XVIII — Vision Fabric

# 65. Vision Capabilities

Vision workloads include:

```text
document image understanding
diagram understanding
scene understanding
image captioning
visual question answering
object detection
localization
image embedding
```

---

# 66. VisionModelService

```rust
#[async_trait]
pub trait VisionModelService: Send + Sync {
    async fn analyze(
        &self,
        request: VisionRequest,
    ) -> Result<VisionResponse, ModelError>;
}
```

---

# 67. DETR and Object Localization

DETR-family or other detector models MAY be used for object localization.

However, USDM should not encode a dependency on DETR.

USDM stores normalized detections:

```rust
pub struct Detection {
    pub label: String,
    pub confidence: f32,
    pub region: NormalizedRegion,
    pub model: ExecutedModelIdentity,
}
```

The detector is replaceable.

---

# 68. Vision Pipeline

```text
Image
  ↓
Vision Understanding
  ├── semantic description
  ├── objects
  ├── localization
  ├── relationships
  └── embeddings
       ↓
      USDM
```

---

# Part XIX — Video Understanding

# 69. Avoid Full-Video LLM Context

Short video can still be expensive.

The preferred pipeline is:

```text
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

---

# 70. Video Understanding Service

```rust
#[async_trait]
pub trait VideoUnderstandingService: Send + Sync {
    async fn analyze(
        &self,
        request: VideoUnderstandingRequest,
    ) -> Result<VideoUnderstandingResult, ModelError>;
}
```

---

# Part XX — Speech Recognition

# 71. Speech-to-Text

Voice interaction requires a dedicated ASR capability.

```rust
#[async_trait]
pub trait SpeechRecognitionService: Send + Sync {
    async fn transcribe(
        &self,
        request: SpeechRecognitionRequest,
    ) -> Result<Transcript, ModelError>;
}
```

---

# 72. Streaming ASR

Interactive voice SHOULD support streaming partial transcription.

```text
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

---

# 73. Transcript Provenance

Persisted transcripts SHOULD reference:

```text
audio source
ASR model
timestamps
confidence where available
```

---

# Part XXI — Speech Synthesis

# 74. Text-to-Speech

```rust
#[async_trait]
pub trait SpeechSynthesisService: Send + Sync {
    async fn synthesize(
        &self,
        request: SpeechSynthesisRequest,
    ) -> Result<AudioRepresentation, ModelError>;
}
```

---

# 75. Interactive vs Artifact Voice

BrahmiOS distinguishes:

```text
Interactive Voice
    optimized for low latency

Artifact Voice-over
    optimized for quality and reproducibility
```

Different models may be routed.

---

# Part XXII — Voice Profiles & Cloning

# 76. Voice Profile

Voice cloning is represented as a governed model/adapter asset.

```rust
pub struct VoiceAdapter {
    pub id: VoiceProfileId,
    pub base_model: ModelId,
    pub owner: VoiceProfileOwner,
    pub training_dataset: DatasetReference,
    pub authorization: VoiceAuthorization,
    pub lifecycle: ModelLifecycle,
}
```

---

# 77. Voice Authorization

Voice cloning MUST require explicit authorization and provenance.

The platform SHOULD preserve who authorized creation/use of the voice profile.

---

# Part XXIII — Image Generation

# 78. Image Generation Service

```rust
#[async_trait]
pub trait ImageGenerationService: Send + Sync {
    async fn generate(
        &self,
        request: ImageGenerationRequest,
    ) -> Result<GeneratedImage, ModelError>;
}
```

---

# 79. Image Editing

Image editing MAY require a different capability/model than text-to-image.

```text
ImageGeneration
ImageEditing
Inpainting
Outpainting
Reference-conditioned generation
```

---

# 80. Artifact Studio Integration

Generated images return to Artifact Studio and USDM with:

```text
model identity
source references
generation timestamp
lineage
```

---

# Part XXIV — Video Generation

# 81. Video Generation Is a Specialized Capability

The Model Fabric should expose video generation behind a provider/runtime abstraction.

---

# 82. VideoGenerationService

```rust
#[async_trait]
pub trait VideoGenerationService: Send + Sync {
    async fn generate(
        &self,
        request: VideoGenerationRequest,
    ) -> Result<GeneratedVideo, ModelError>;
}
```

---

# 83. Locality

On initial laptop hardware, high-quality video generation may not be practical locally.

The architecture therefore supports:

```text
LocalOnly
LocalPreferred
CloudAllowed
```

without making cloud video generation mandatory.

---

# 84. Artifact Pipeline

The Artifact Studio remains responsible for:

```text
script
storyboard
scene planning
timeline
voice-over
composition
```

The Model Fabric provides individual generative capabilities.

---

# Part XXV — Prompt Profiles

# 85. Prompt Profile

System prompts should be versioned configuration, not scattered string literals.

```rust
pub struct PromptProfile {
    pub id: PromptProfileId,
    pub version: String,
    pub purpose: String,
    pub template: String,
    pub compatible_capabilities: Vec<ModelCapability>,
}
```

---

# 86. Prompt Versioning

Evaluation results SHOULD reference prompt version as well as model version.

Often:

```text
model unchanged
prompt changed
quality changed
```

---

# Part XXVI — Model Adapters

# 87. Adapter

```rust
pub struct ModelAdapter {
    pub id: AdapterId,
    pub base_model: ModelId,
    pub adapter_type: AdapterType,
    pub artifact: ModelArtifactReference,
    pub lifecycle: ModelLifecycle,
}
```

---

# 88. Adapter Types

```rust
pub enum AdapterType {
    LoRA,
    QLoRA,
    Prefix,
    EmbeddingAdapter,
    Voice,
    Vision,
    Custom(String),
}
```

---

# 89. Why Adapters

Adapters allow BrahmiOS to specialize models without maintaining a full independent foundation-model checkpoint for every project.

---

# Part XXVII — Fine-Tuning Fabric

# 90. Fine-Tuning Is a Pipeline

```text
Dataset Definition
     ↓
Dataset Validation
     ↓
Train / Validation Split
     ↓
Training Configuration
     ↓
Training Run
     ↓
Evaluation
     ↓
Candidate Adapter/Model
     ↓
Promotion
```

---

# 91. Training Dataset

```rust
pub struct TrainingDataset {
    pub id: DatasetId,
    pub organization_id: OrganizationId,
    pub project_id: Option<ProjectId>,
    pub task_type: TrainingTaskType,
    pub examples: DatasetReference,
    pub version: String,
    pub provenance: DatasetProvenance,
}
```

---

# 92. Dataset Governance

Training data MUST obey:

```text
project authorization
classification
retention
external egress policy
license/provenance constraints
```

---

# 93. Training Job

```rust
pub struct TrainingJob {
    pub id: TrainingJobId,

    pub base_model: ModelId,

    pub dataset: DatasetId,

    pub method: TrainingMethod,

    pub hyperparameters: serde_json::Value,

    pub status: TrainingStatus,

    pub output: Option<ModelArtifactReference>,
}
```

---

# 94. Training Methods

```rust
pub enum TrainingMethod {
    LoRA,
    QLoRA,
    FullFineTune,
    EmbeddingFineTune,
    RerankerFineTune,
    VoiceFineTune,
    Custom(String),
}
```

---

# 95. Training Runtime

Training MAY be Python-backed even when the BrahmiOS control plane is Rust.

Preferred boundary:

```text
Rust Training Orchestrator
      ↓
Training Job Contract
      ↓
Python / CUDA Worker
      ↓
Model Artifact
      ↓
Model Registry
```

This preserves the Rust architecture without unnecessarily reimplementing the ML ecosystem.

---

# Part XXVIII — Custom Embedding Models

# 96. Embedding Fine-Tuning

Custom embeddings are a first-class training task.

Potential training sources:

```text
query ↔ relevant object
query ↔ irrelevant object
document ↔ related document
entity ↔ supporting evidence
user feedback
retrieval evaluation sets
```

---

# 97. Embedding Promotion

An embedding model MUST NOT become production merely because training completed.

It must beat the active model on agreed retrieval metrics.

---

# Part XXIX — Evaluation Fabric

# 98. Evaluation Is Mandatory for Model Promotion

```rust
pub struct EvaluationSuite {
    pub id: EvaluationSuiteId,
    pub name: String,
    pub tasks: Vec<EvaluationTask>,
    pub metrics: Vec<MetricDefinition>,
}
```

---

# 99. Evaluation Categories

```text
Reasoning
Factuality
Structured Output
Retrieval
Embedding
Reranking
Vision
ASR
TTS
Artifact Generation
Latency
Memory Consumption
Token Throughput
```

---

# 100. Project-Specific Evaluation

BrahmiOS SHOULD support domain evaluation suites.

Example:

```text
Drone Technical QA
DOT Proposal Retrieval
Artifact Fact Preservation
USDM Extraction
```

---

# 101. Evaluation Run

```rust
pub struct EvaluationRun {
    pub id: EvaluationRunId,

    pub model: ModelVersionReference,

    pub prompt_profile: Option<PromptProfileId>,

    pub suite: EvaluationSuiteId,

    pub metrics: Vec<MetricResult>,

    pub created_at: DateTime<Utc>,
}
```

---

# Part XXX — Model Promotion

# 102. Promotion Pipeline

```text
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

---

# 103. Promotion Policy

```rust
pub struct PromotionPolicy {
    pub required_suites: Vec<EvaluationSuiteId>,
    pub minimum_metrics: Vec<MetricThreshold>,
    pub require_human_approval: bool,
}
```

---

# 104. Rollback

Production model routing SHOULD support rapid rollback to a previous approved version.

---

# Part XXXI — A/B and Shadow Evaluation

# 105. Shadow Mode

A candidate model MAY receive a copy of selected requests without serving the user-visible result.

This enables real-world comparison.

Sensitive data rules still apply.

---

# 106. A/B Routing

Controlled A/B tests MAY route a percentage of eligible traffic to a candidate model.

Productionalized enterprise workflows SHOULD use explicit experiment policy rather than random uncontrolled routing.

---

# Part XXXII — Feedback Loop

# 107. Feedback Types

```text
thumbs up/down
user correction
accepted rewrite
rejected rewrite
retrieval selection
artifact edit after generation
validator score
task success/failure
```

---

# 108. Feedback Is Not Automatically Training Data

Feedback first becomes an evaluation/learning signal.

Promotion to training data requires filtering and provenance.

---

# Part XXXIII — Model Observability

# 109. Model Telemetry

```rust
pub struct ModelTelemetry {
    pub queue_ms: u64,
    pub load_ms: Option<u64>,
    pub inference_ms: u64,

    pub tokens_per_second: Option<f32>,

    pub device: Option<DeviceAssignment>,

    pub memory_peak_bytes: Option<u64>,

    pub fallback_used: bool,
}
```

---

# 110. Metrics

Track:

```text
request count
success rate
failure rate
timeout rate
fallback rate
latency
TTFT
tokens/sec
input tokens
output tokens
GPU utilization
VRAM
model load time
queue depth
structured-output failures
```

---

# 111. Quality Metrics

Operational quality signals include:

```text
validator failures
user regeneration
user correction
agent retry
artifact rejection
retrieval miss
```

---

# Part XXXIV — Model Cache

# 112. Cache Types

Possible caches:

```text
loaded model cache
tokenization cache
embedding cache
deterministic inference cache
generated media cache
```

---

# 113. Semantic Safety

Inference caching MUST include all relevant inputs:

```text
model version
adapter
prompt version
input hash
generation parameters
security scope where applicable
```

---

# Part XXXV — Batching

# 114. Embedding Batching

Embedding generation SHOULD support batching for ingestion throughput.

---

# 115. LLM Continuous Batching

If the selected runtime supports continuous batching, the runtime adapter MAY expose it transparently.

---

# 116. Interactive Priority

Voice/chat interactions may receive higher scheduling priority than background indexing.

---

# Part XXXVI — Workload Scheduler

# 117. Workload Classes

```rust
pub enum ModelWorkloadClass {
    Interactive,
    Agent,
    Retrieval,
    Ingestion,
    ArtifactGeneration,
    Training,
    Background,
}
```

---

# 118. Scheduling

A scheduler considers:

```text
priority
deadline
GPU requirement
estimated duration
memory
interactive latency
```

---

# 119. Prevent Training Starvation

Fine-tuning should not monopolize the only GPU when interactive users are active unless explicitly configured.

---

# Part XXXVII — Voice Interaction Pipeline

# 120. End-to-End Voice

```text
Microphone
   ↓
VAD
   ↓
Streaming ASR
   ↓
Transcript
   ↓
Task Router
   ↓
Direct / Agent / Swarm
   ↓
Context Assembly
   ↓
LLM
   ↓
Response Text
   ↓
Streaming TTS
   ↓
Speaker
```

---

# 121. Interruption

Future voice interaction SHOULD support:

```text
barge-in
cancel generation
cancel TTS
resume conversation
```

---

# Part XXXVIII — Multimodal Conversation

# 122. Multimodal Request

A user may combine:

```text
voice
text
selected document
image
active artifact
video frame
```

into one request.

The Model Fabric exposes modality compatibility so the Task Router/Context Assembly can decide whether to:

```text
send directly to multimodal model
```

or:

```text
preprocess modalities into semantic intermediate representations
```

---

# Part XXXIX — Model Security

# 123. Model Security Profile

```rust
pub struct ModelSecurityProfile {
    pub locality: ModelLocality,
    pub provider: Option<String>,
    pub sends_data_external: bool,
    pub allowed_classifications: Vec<SecurityClassification>,
}
```

---

# 124. External Provider

Before any external invocation:

```text
AccessContext
   ↓
Organization Policy
   ↓
Project Classification
   ↓
Input Classification
   ↓
Provider Policy
   ↓
Allow / Deny
```

---

# 125. Secrets

Provider API keys are resolved by the Secret Store at execution time.

They never enter:

```text
prompt
agent memory
USDM
SearchDocument
```

---

# 126. Model Output Is Untrusted

Model output is data.

It does not gain security authority because it came from a trusted local model.

---

# Part XL — Model Artifact Storage

# 127. ModelArtifactReference

```rust
pub struct ModelArtifactReference {
    pub repository_uri: UsdmUri,
    pub digest: String,
    pub format: ModelArtifactFormat,
}
```

---

# 128. Model Formats

```rust
pub enum ModelArtifactFormat {
    Safetensors,
    Gguf,
    Onnx,
    TensorRt,
    PyTorch,
    Custom(String),
}
```

---

# 129. Large Model Storage

Model files should use Repository/Object Store infrastructure but may be excluded from normal project semantic search.

---

# Part XLI — Model MCP

# 130. Model Fabric Is Primarily a Native Platform Service

Core inference SHOULD use direct internal service interfaces rather than requiring MCP for every token-generation call.

---

# 131. Model MCP

MCP MAY expose selected Model Fabric operations to agents or external BrahmiOS-compatible tools.

Examples:

```text
model.list_capabilities
model.infer
model.embed
model.rerank
model.evaluate
model.training.status
```

High-frequency internal inference should avoid unnecessary protocol overhead.

---

# Part XLII — API Examples

# 132. Reasoning Request

```json
{
  "task": {
    "capability": "Reasoning",
    "profile": "High"
  },
  "requirements": {
    "locality": "LocalPreferred",
    "context_tokens_required": 18000,
    "structured_output_required": true
  },
  "inputs": [
    {
      "type": "Text",
      "value": "Evaluate the proposal against the technical requirements."
    }
  ],
  "output": {
    "type": "JsonSchema",
    "schema": {
      "type": "object",
      "required": ["status", "findings"]
    }
  }
}
```

---

# 133. Embedding Request

```json
{
  "task": {
    "capability": "Embedding",
    "profile": "Document"
  },
  "inputs": [
    {
      "type": "Text",
      "value": "Autonomous incident verification using drone-based aerial response."
    }
  ]
}
```

---

# 134. Vision Request

```json
{
  "task": {
    "capability": "VisionUnderstanding",
    "profile": "Document"
  },
  "inputs": [
    {
      "type": "Image",
      "uri": "usdm://org-001/project-001/image/01JXYZ"
    }
  ],
  "output": {
    "type": "Json"
  }
}
```

---

# Part XLIII — Model Fabric Service

# 135. Service Contract

```rust
#[async_trait]
pub trait ModelFabricService: Send + Sync {
    async fn infer(
        &self,
        request: ModelRequest,
    ) -> Result<ModelResponse, ModelError>;

    async fn stream(
        &self,
        request: ModelRequest,
    ) -> Result<ModelStream, ModelError>;

    async fn register(
        &self,
        descriptor: ModelDescriptor,
    ) -> Result<ModelDescriptor, ModelError>;

    async fn evaluate(
        &self,
        request: EvaluationRequest,
    ) -> Result<EvaluationRun, ModelError>;

    async fn list_models(
        &self,
        query: ModelQuery,
    ) -> Result<Vec<ModelDescriptor>, ModelError>;
}
```

---

# Part XLIV — Recommended Rust Crate Layout

# 136. Crates

```text
crates/
├── model-core/
│   ├── model.rs
│   ├── capability.rs
│   ├── request.rs
│   ├── response.rs
│   ├── lifecycle.rs
│   └── errors.rs
│
├── model-registry/
│   ├── registry.rs
│   ├── descriptor.rs
│   ├── artifact.rs
│   └── persistence.rs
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

---

# Part XLV — Suggested Initial Runtime Strategy

# 137. Control Plane

Rust owns:

```text
registry
routing
policy
authorization
resource management
request contracts
telemetry
evaluation orchestration
training orchestration
```

---

# 138. Inference Plane

Use interchangeable adapters.

A pragmatic v1 may combine:

```text
Rust Model Fabric
    │
    ├── llama.cpp / Ollama-compatible local LLM
    ├── local embedding runtime
    ├── local ASR
    ├── local TTS
    ├── vision runtime
    └── optional external generation providers
```

---

# 139. Training Plane

Do not force all training into Rust.

Use:

```text
Rust orchestration
     ↓
Python ML worker where ecosystem maturity matters
     ↓
versioned model/adapter artifact
     ↓
Rust Model Registry
```

This preserves BrahmiOS's Rust-first architecture without sacrificing access to the mature ML training ecosystem.

---

# Part XLVI — End-to-End Scenarios

# 140. Deterministic Summary

User:

```text
"Summarize this PDF."
```

Flow:

```text
Task Router → Single Agent or Direct LLM
Context Assembly
Model Request: Summarization.Fast
Model Router
Small local LLM
Streaming response
```

No swarm is necessary.

---

# 141. Complex Proposal Analysis

```text
User Request
   ↓
Swarm Coordinator
   ↓
Research Agent
Technical Agent
Validation Agent
   ↓
Each requests Reasoning/Summarization capabilities
   ↓
Model Fabric independently routes each request
```

Different agents may use different models.

---

# 142. Repository Ingestion

```text
Document
   ↓
Parser
   ↓
Text
   ↓
Embedding Model
   ↓
SearchDocument vectors
   ↓
Qdrant
```

Images may separately use:

```text
Vision Model
Object Detector
Image Embedding Model
```

---

# 143. Voice Interaction

```text
Speech
 ↓
ASR.Fast
 ↓
Task Router
 ↓
LLM
 ↓
TTS.Interactive
```

---

# 144. Artifact Creation

```text
Artifact Studio
   ↓
Content generation → Language Model
Image requirement → Image Model
Narration → TTS Model
Short scene → Video Model
   ↓
Artifact Compiler
   ↓
USDM / Repository
```

---

# 145. Fine-Tune a Retrieval Model

```text
User feedback + evaluation dataset
     ↓
Dataset Version
     ↓
Embedding Fine-Tune Job
     ↓
Candidate Embedding Model
     ↓
Retrieval Evaluation
     ↓
Production Promotion
     ↓
Controlled Re-index
```

---

# Part XLVII — Failure Handling

# 146. Out of Memory

```text
preferred model load fails
   ↓
Resource Manager
   ↓
evict safe model?
   ├── yes → retry
   └── no
        ↓
fallback candidate
```

---

# 147. External Provider Failure

```text
provider timeout
   ↓
retry policy
   ↓
permitted fallback?
   ↓
local/alternate provider
```

---

# 148. Structured Output Failure

The Model Fabric may perform bounded repair/retry.

Repeated failure returns an explicit validation error to the Agent Fabric.

---

# 149. Model Crash

Runtime process failure should not crash the BrahmiOS control plane.

Runtime adapters SHOULD isolate failure where practical.

---

# Part XLVIII — Evaluation Metrics

# 150. LLM Metrics

```text
task accuracy
factuality
structured-output validity
hallucination rate
latency
TTFT
tokens/sec
memory
```

---

# 151. Retrieval Metrics

```text
Recall@K
Precision@K
MRR
nDCG
answer evidence coverage
```

---

# 152. Embedding Metrics

Evaluate using actual BrahmiOS retrieval tasks rather than generic benchmarks alone.

---

# 153. ASR Metrics

```text
WER
latency
real-time factor
domain terminology accuracy
```

---

# 154. TTS Metrics

```text
intelligibility
latency
voice consistency
pronunciation accuracy
```

---

# 155. Vision Metrics

```text
classification accuracy
localization quality
object detection precision/recall
document extraction quality
```

---

# Part XLIX — Model Governance

# 156. Production Model Set

The active production set should be explicit.

Example:

```text
reasoning.default
summarization.fast
embedding.document
embedding.query
reranker.default
vision.document
asr.interactive
tts.interactive
image.default
```

Each alias resolves to a versioned model.

---

# 157. Alias Resolution

```rust
pub struct ModelAlias {
    pub alias: String,
    pub model: ModelVersionReference,
}
```

---

# 158. Change Control

Changing a production alias creates a model lifecycle Event and audit record.

---

# Part L — Conformance Requirements

# 159. Core Requirements

A conforming Model Fabric MUST:

1. provide capability-based model invocation;
2. separate application logic from provider/runtime implementation;
3. maintain a model registry;
4. version executable model variants;
5. support local model execution;
6. expose model context/resource profiles;
7. enforce locality/security before routing;
8. provide fallback without violating policy;
9. normalize model responses;
10. record executed model identity.

---

# 160. Retrieval Requirements

A conforming implementation MUST:

1. treat embedding as a versioned Model Fabric capability;
2. record embedding model identity on vectors;
3. support controlled embedding migration;
4. support reranking independently of vector retrieval.

---

# 161. Multimodal Requirements

The architecture MUST support extensible model capabilities for:

```text
text
vision
audio
image generation
video understanding
video generation
```

even when some are external or unavailable in the initial deployment.

---

# 162. Training Requirements

The architecture MUST:

1. support versioned training datasets;
2. support adapters/fine-tuning;
3. separate training orchestration from training runtime;
4. evaluate candidates before production promotion;
5. preserve model provenance.

---

# 163. Security Requirements

The Model Fabric MUST:

1. receive AccessContext;
2. enforce LocalityPolicy;
3. prevent restricted data from reaching unauthorized external models;
4. resolve secrets outside prompts;
5. treat model output as untrusted data;
6. audit production model changes and external execution where required.

---

# Part LI — Architecture Decisions

# 164. ADR-MF-001 — Capability-First Model Invocation

**Decision:** BrahmiOS services request capabilities rather than hard-coded model names.

**Reason:** Models will change faster than application contracts.

---

# 165. ADR-MF-002 — Agent Fabric and Model Fabric Are Separate

**Decision:** Agents decide cognitive strategy; Model Fabric selects/executes models.

**Reason:** Agent topology and model lifecycle are independent concerns.

---

# 166. ADR-MF-003 — Local-First, Not Local-Only by Architecture

**Decision:** Locality is policy-driven.

**Reason:** On-prem operation is primary, while specialized cloud capabilities may be useful when explicitly permitted.

---

# 167. ADR-MF-004 — Rust Owns the Control Plane

**Decision:** Registry, routing, policy, resource management, telemetry, and orchestration are Rust-first.

**Reason:** These are stable platform responsibilities well suited to BrahmiOS's Rust architecture.

---

# 168. ADR-MF-005 — Python May Remain in the ML Execution/Training Plane

**Decision:** Mature Python/CUDA tooling may run behind typed Rust interfaces.

**Reason:** Rewriting the entire ML ecosystem in Rust would add risk without improving BrahmiOS's architectural differentiation.

---

# 169. ADR-MF-006 — Embeddings Are Model Assets

**Decision:** Embedding generation belongs to Model Fabric, not Qdrant.

**Reason:** Embedding versioning, training, evaluation, and migration are model lifecycle concerns.

---

# 170. ADR-MF-007 — Reranking Is Independent

**Decision:** Reranking is modeled as a separate capability.

**Reason:** Retrieval quality should not be constrained to vector similarity alone.

---

# 171. ADR-MF-008 — Model Limits Feed Context Budgeting

**Decision:** Model Fabric exposes tokenizer/context/multimodal cost profiles to Context Assembly.

**Reason:** Token budgeting must be model-aware.

---

# 172. ADR-MF-009 — Quantized Variants Are Versioned Executables

**Decision:** Quantization is part of executable model identity.

**Reason:** It changes hardware requirements and may change quality.

---

# 173. ADR-MF-010 — Fine-Tuning Produces Candidate Assets, Not Automatic Production Models

**Decision:** Training output enters evaluation and promotion lifecycle.

**Reason:** Completion of training is not proof of improvement.

---

# 174. ADR-MF-011 — Production Uses Aliases

**Decision:** Platform capabilities resolve stable aliases to versioned production models.

**Reason:** Models can be promoted/rolled back without changing consuming code.

---

# 175. ADR-MF-012 — Video Is Preprocessed Semantically for Understanding

**Decision:** Video understanding primarily uses scenes, keyframes, transcript, and selected visual analysis.

**Reason:** Feeding entire video directly to a model is expensive and unnecessary for many project queries.

---

# 176. ADR-MF-013 — DETR Is an Implementation Choice, Not a USDM Dependency

**Decision:** Detection output is normalized into USDM localization structures.

**Reason:** Detector technology will evolve.

---

# 177. ADR-MF-014 — Voice Has Interactive and Artifact Profiles

**Decision:** Real-time voice and high-quality narration may route to different models.

**Reason:** Their latency and quality objectives differ.

---

# 178. ADR-MF-015 — Model Fabric Is a Native Service First

**Decision:** Internal high-frequency model execution does not require MCP.

**Reason:** MCP is an integration/tool protocol; inference is a core platform service.

---

# Part LII — Initial BrahmiOS Model Portfolio

# 179. Logical Portfolio

The initial deployment should define logical slots rather than prematurely lock model brands:

```text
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
VIDEO_GENERATOR
```

---

# 180. Why Logical Slots

This allows development to proceed while benchmark results determine the actual production model for each workload.

---

# 181. Initial Resource Strategy

On the current workstation:

```text
Keep:
    embedding model warm when practical
    ASR available for interactive use

Load on demand:
    large reasoning model
    multimodal model
    image generator

Queue / external when permitted:
    expensive video generation
    large fine-tuning jobs
```

---

# Part LIII — Consolidated Architecture

# 182. Model Fabric Architecture

```text
                     BRAHMIOS COGNITIVE SERVICES
                                  │
            ┌─────────────────────┼─────────────────────┐
            ▼                     ▼                     ▼
        Direct Path           Agent Fabric        Artifact Studio
            │                     │                     │
            └─────────────────────┼─────────────────────┘
                                  ▼
                             Model Request
                                  │
                                  ▼
                           MODEL FABRIC API
                                  │
             ┌────────────────────┼────────────────────┐
             ▼                    ▼                    ▼
        Model Registry        Model Router       Policy Engine
             │                    │                    │
             └────────────────────┼────────────────────┘
                                  ▼
                         Resource / Scheduler
                                  │
         ┌────────────────────────┼─────────────────────────┐
         ▼                        ▼                         ▼
   Language Runtime        Multimodal Runtime        External Adapter
         │                        │                         │
    ┌────┼────┐            ┌──────┼──────┐           Provider APIs
    ▼    ▼    ▼            ▼      ▼      ▼
   LLM Embed Rerank       Vision  ASR   Media
                                  │
                                  ▼
                            Normalized Result
                                  │
                    ┌─────────────┼─────────────┐
                    ▼             ▼             ▼
                 Telemetry     Evaluation     Provenance
```

---

# 183. Model Lifecycle Architecture

```text
                     MODEL / ADAPTER SOURCE
                              │
                              ▼
                           Registry
                              │
                              ▼
                            Testing
                              │
                    ┌─────────┴─────────┐
                    ▼                   ▼
                Evaluation          Rejected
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
             ┌──────┴──────┐
             ▼             ▼
          Monitor        Rollback
             │
             ▼
          Deprecated
```

---

# 184. Relationship to Other Volumes

```text
Volume I — USDM
    stores normalized semantic results and model provenance.

Volume II — Knowledge & Memory
    uses embeddings/rerankers and supplies context.

Volume III — Agent Fabric
    requests cognitive capabilities.

Volume IV — Artifact Studio
    requests language/image/audio/video generation.

Volume V — Workspace & Security
    supplies AccessContext, locality, authorization, and egress policy.

Volume VI — Model Fabric
    resolves and executes the appropriate model.
```

---

# 185. Conclusion

The Model Fabric completes the BrahmiOS cognitive execution layer.

The platform should not be designed as:

```text
BrahmiOS
   ↓
One LLM
```

Instead:

```text
BrahmiOS
   ↓
Cognitive Capability
   ↓
Model Fabric
   ↓
Best permitted model for the task
```

This distinction becomes increasingly important as BrahmiOS expands from document question-answering into:

```text
multimodal understanding
agentic reasoning
semantic retrieval
artifact generation
voice interaction
image creation
video creation
custom embeddings
domain fine-tuning
specialized local intelligence
```

The Model Fabric therefore provides a stable contract over a rapidly changing model ecosystem.

It allows BrahmiOS to remain:

```text
Rust-first
local-first
multimodal
model-independent
hardware-aware
security-governed
evaluation-driven
```

while still taking advantage of Python-based ML tooling, external model providers, new inference runtimes, new model families, and future hardware.

The resulting platform path is:

```text
User / Artifact / Agent
        ↓
Capability Request
        ↓
Security + Context Requirements
        ↓
Model Router
        ↓
Model / Adapter / Runtime
        ↓
Inference
        ↓
Normalized Result
        ↓
Evaluation + Telemetry + Provenance
        ↓
BrahmiOS
```

This makes models replaceable components of the operating system rather than the operating system itself.

---

# Appendix A — Requirement Families

```text
MF-CORE-*       Core model contracts
MF-REG-*        Model registry
MF-ROUTE-*      Routing
MF-RUNTIME-*    Runtime adapters
MF-RESOURCE-*   GPU/CPU/resource management
MF-CONTEXT-*    Context/token integration
MF-LLM-*        Language models
MF-EMBED-*      Embeddings
MF-RERANK-*     Reranking
MF-VISION-*     Vision
MF-VIDEO-*      Video understanding
MF-ASR-*        Speech recognition
MF-TTS-*        Speech synthesis
MF-IMAGE-*      Image generation/editing
MF-VIDGEN-*     Video generation
MF-ADAPTER-*    Model adapters
MF-TRAIN-*      Fine-tuning
MF-EVAL-*       Evaluation
MF-PROMOTE-*    Promotion/rollback
MF-OBS-*        Observability
MF-SEC-*        Security/egress
```

---

# Appendix B — Example Model Descriptor

```json
{
  "id": "local-reasoning-14b-q4",
  "version": {
    "revision": "2026-08-01",
    "quantization": "Int4"
  },
  "family": "local-reasoning",
  "display_name": "Local Reasoning 14B Q4",
  "capabilities": [
    {
      "capability": "Reasoning",
      "profiles": ["Default", "High"]
    },
    {
      "capability": "StructuredGeneration",
      "profiles": ["Default"]
    }
  ],
  "modality": "Text",
  "resource_profile": {
    "gpu_required": true
  },
  "context_profile": {
    "max_context_tokens": 32768,
    "max_output_tokens": 4096
  },
  "security_profile": {
    "locality": "Local",
    "sends_data_external": false
  },
  "lifecycle": "Production"
}
```

---

# Appendix C — Example Production Aliases

```json
{
  "aliases": {
    "reasoning.default": "local-reasoning-14b-q4@2026-08-01",
    "summarization.fast": "local-general-8b-q4@2026-07-20",
    "embedding.document": "embed-document-v1@1.0",
    "reranker.default": "reranker-v1@1.0",
    "asr.interactive": "asr-local-v1@1.0",
    "tts.interactive": "tts-local-fast-v1@1.0"
  }
}
```

---

# Appendix D — Example Evaluation Gate

```json
{
  "model": "embed-document-v2@2.0",
  "promotion_policy": {
    "required_suites": [
      "brahmios-project-retrieval",
      "drone-technical-retrieval"
    ],
    "minimum_metrics": {
      "Recall@10": 0.92,
      "MRR": 0.80
    },
    "require_human_approval": true
  }
}
```

---

# Appendix E — Example Training Job

```json
{
  "id": "train-embed-002",
  "base_model": "embed-document-v1",
  "dataset": "dataset-project-relevance-v3",
  "method": "EmbeddingFineTune",
  "hyperparameters": {
    "epochs": 3,
    "batch_size": 32,
    "learning_rate": 0.00002
  },
  "status": "Running"
}
```

---

# Appendix F — Example Routing Decision

```json
{
  "request_id": "req-7721",
  "capability": "VisionUnderstanding",
  "selected": {
    "model": "vision-local-v2",
    "runtime": "local-gpu"
  },
  "candidate_count": 4,
  "filtered": {
    "security": 1,
    "context": 0,
    "resource": 1
  },
  "fallback": [
    "vision-local-small-v1"
  ]
}
```

---

**End of Volume VI — Model Fabric Specification v1.0**
