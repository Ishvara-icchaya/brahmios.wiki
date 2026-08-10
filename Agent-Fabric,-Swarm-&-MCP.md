# BrahmiOS
# Volume III — Agent Fabric, Swarm & MCP Specification
## Specification Version 1.0

**Document Status:** Architecture Baseline / Engineering Specification  
**Platform:** BrahmiOS — Local-First Multimodal AI Project Operating System  
**Depends On:**  
- Volume I — Universal Semantic Document Model (USDM) Specification v1.0  
- Volume II — Knowledge Retrieval & Memory Fabric Specification v1.0  

**Primary Implementation Language:** Rust  
**Specification Version:** 1.0  
**Date:** 2026-08-10

---

## Abstract

The BrahmiOS Agent Fabric, Swarm & Model Context Protocol (MCP) subsystem defines how the platform decides whether a user request should execute as a deterministic platform operation, a direct model interaction, a specialized single-agent task, or a coordinated multi-agent swarm.

The subsystem is designed around a critical separation of responsibilities:

> **Agents reason. Capabilities authorize. MCP standardizes tool access. Platform services own data and execution.**

BrahmiOS does not treat every prompt as an agent problem.

A simple request such as:

```text
"Open the latest frozen GDOT proposal."
```

should be resolved deterministically through project authorization, Event/Repository lookup, and artifact retrieval.

A request such as:

```text
"Summarize this PDF."
```

may require one specialized agent.

A request such as:

```text
"Compare the current drone specification against every production DOT proposal,
identify conflicting technical claims, determine which submitted artifacts are
affected, and prepare a corrected executive proposal."
```

may require a dynamically constructed swarm.

The Agent Fabric therefore introduces an execution-routing layer that minimizes unnecessary latency, model calls, context consumption, and tool sprawl while retaining the ability to perform complex non-linear reasoning.

MCP is not the orchestration system.

MCP is the standardized capability protocol through which agents and platform components can invoke authorized tools. The Swarm Coordinator is responsible for decomposition, dependency management, parallel execution, validation, and synthesis. The Capability Gateway is responsible for authorization, policy enforcement, rate/cost controls, and tool visibility. The MCP Host maintains protocol connections and translates normalized BrahmiOS capability requests into MCP operations.

The architecture supports both retrieval and creation.

A user may use existing artifacts, Knowledge Objects, memories, images, diagrams, presentations, video segments, and prior versions to create new artifacts. Generated artifacts return to the same USDM repository with full provenance and lineage, allowing BrahmiOS to behave as a project-native multimodal GPT rather than merely a document search engine.

Supported generation targets include:

```text
text
documents
presentations
PDF
images
diagrams
audio
voice-over
short video
multimodal artifact packages
```

---

## Normative Language

The terms **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** are normative.

---

# Part I — Architectural Foundations

# 1. Purpose

The Agent Fabric exists to answer one architectural question:

> **What is the least complex execution mechanism capable of correctly completing the user's task?**

The answer may be:

```text
Direct Platform Operation
Direct LLM
Single Agent
Swarm
```

This prevents the platform from creating agentic overhead for deterministic operations.

The subsystem also establishes the integration boundary between reasoning and enterprise capabilities.

Agents should not contain:

```text
Qdrant clients
PostgreSQL queries
filesystem paths
Docker registry SDKs
Slack clients
Jira clients
Git clients
rendering engines
authorization logic
```

Instead:

```text
Agent
  ↓
Capability Gateway
  ↓
MCP Host
  ↓
MCP Server / Native Capability Adapter
  ↓
Platform Service
```

This creates stable interfaces even as underlying implementations change.

---

# 2. Architectural Position

```text
                               USER
                                 │
                                 ▼
                         Interaction Layer
                    Text / Voice / Multimodal
                                 │
                                 ▼
                           TASK ROUTER
                                 │
            ┌────────────────────┼────────────────────┐
            │                    │                    │
            ▼                    ▼                    ▼
      DIRECT PATH          SINGLE AGENT          SWARM PATH
            │                    │                    │
            │                    │                    ▼
            │                    │             Swarm Coordinator
            │                    │                    │
            │                    │              Dynamic Task DAG
            │                    │                    │
            │                    │           Specialized Agents
            │                    │                    │
            └────────────────────┼────────────────────┘
                                 │
                                 ▼
                        CAPABILITY GATEWAY
                                 │
                                 ▼
                             MCP HOST
                                 │
           ┌────────────┬────────┼─────────┬────────────┐
           ▼            ▼        ▼         ▼            ▼
       Knowledge      Memory   Artifact  Repository   External
          MCP           MCP      MCP        MCP         MCP
           │            │        │          │            │
           └────────────┴────────┼──────────┴────────────┘
                                 ▼
                              PLATFORM
                                 │
           ┌─────────────────────┼─────────────────────┐
           ▼                     ▼                     ▼
          USDM          Knowledge & Memory       Model Fabric
           │                     │                     │
           └─────────────────────┼─────────────────────┘
                                 ▼
                       Artifact / Project Store
```

---

# 3. Core Design Principles

## 3.1 Direct Before Agentic

Deterministic work SHOULD bypass agents.

## 3.2 Single Agent Before Swarm

A swarm is justified only when decomposition or independent validation adds value.

## 3.3 Swarms Are Dynamic

BrahmiOS does not require one permanent fixed swarm topology.

## 3.4 Agents Are Reasoning Units

Agents are specialized context loops, not database/application integration containers.

## 3.5 Capabilities Are the Security Boundary

Tool availability is determined by identity, project scope, task policy, and capability policy.

## 3.6 MCP Is an Integration Protocol

MCP MUST NOT become the platform's business logic layer.

## 3.7 Context Is Budgeted Per Agent

Every agent has its own bounded context allocation.

## 3.8 Shared State Is Structured

Agents should exchange typed outputs and references rather than blindly forwarding entire prompts.

## 3.9 Evidence Must Survive Agent Handoffs

Claims produced by agents SHOULD retain evidence references.

## 3.10 Generated Artifacts Re-enter USDM

Creation is part of the knowledge lifecycle.

---

# 4. Scope

This specification defines:

- Task Router;
- execution classification;
- direct execution;
- single-agent execution;
- swarm execution;
- Agent Registry;
- Agent Definition;
- Agent Runtime;
- Swarm Coordinator;
- dynamic Task DAG;
- task dependency semantics;
- parallelism;
- validation loops;
- synthesis;
- agent-to-agent communication;
- shared task state;
- Capability Gateway;
- capability authorization;
- MCP Host;
- MCP server registry;
- MCP tool discovery;
- Repository MCP;
- Knowledge MCP;
- Memory MCP;
- Artifact MCP;
- External MCP;
- context-budget interfaces;
- model selection;
- artifact-generation orchestration;
- multimodal generation;
- provenance/lineage;
- failure handling;
- observability;
- Rust contracts;
- JSON contracts;
- conformance requirements.

---

# Part II — Execution Routing

# 5. Task Router

The Task Router is the first cognitive execution decision point.

```rust
#[async_trait]
pub trait TaskRouter: Send + Sync {
    async fn route(
        &self,
        request: TaskRequest,
    ) -> Result<ExecutionDecision, RoutingError>;
}
```

The router selects:

```rust
pub enum ExecutionPath {
    Direct,
    SingleAgent,
    Swarm,
}
```

The router MUST NOT default every natural-language request to a swarm.

---

# 6. TaskRequest

```rust
pub struct TaskRequest {
    pub task_id: TaskId,
    pub access: AccessContext,

    pub input: TaskInput,

    pub project_context: Option<ProjectContext>,

    pub requested_output: Option<OutputIntent>,

    pub constraints: TaskConstraints,

    pub conversation_context: Option<SessionContextReference>,
}
```

`TaskInput` may be:

```rust
pub enum TaskInput {
    Text(String),
    Voice(AudioReference),
    Image(AssetReference),
    Artifact(UsdmUri),
    Multimodal(Vec<TaskInputPart>),
}
```

---

# 7. Execution Decision

```rust
pub struct ExecutionDecision {
    pub path: ExecutionPath,

    pub confidence: f32,

    pub reason_codes: Vec<RoutingReason>,

    pub selected_agent: Option<AgentId>,

    pub swarm_profile: Option<SwarmProfile>,

    pub capability_hints: Vec<CapabilityId>,

    pub model_hint: Option<ModelClass>,
}
```

Reason codes may include:

```rust
pub enum RoutingReason {
    DeterministicOperation,
    SingleSourceReasoning,
    MultiSourceComparison,
    IndependentValidationRequired,
    MultiStepDependency,
    ArtifactGeneration,
    CrossDomainReasoning,
    HighAmbiguity,
    ToolHeavyWorkflow,
    ExplicitUserRequest,
}
```

---

# 8. Direct Path

The Direct Path handles tasks where agent reasoning adds little or no value.

Examples:

```text
Open artifact
List projects
Show latest submitted proposal
Retrieve known Knowledge Object
Find artifact by Event
Fetch exact table value
Convert supported file
Generate deterministic export
```

The Direct Path may include a simple LLM call when no agent loop is required.

Example:

```text
"Rewrite this paragraph professionally."
```

may use a direct model call with supplied context rather than instantiate an Agent.

---

# 9. Single Agent Path

The Single Agent Path is appropriate when one specialized reasoning loop can complete the task.

Examples:

```text
Summarize one PDF.
Explain this architecture diagram.
Review this proposal for technical consistency.
Create an executive summary from these retrieved sources.
```

The agent may invoke multiple MCP capabilities, but there is no need for multiple collaborating reasoning roles.

---

# 10. Swarm Path

The Swarm Path is used for tasks with one or more of the following:

```text
multiple independent workstreams
parallel investigation
cross-source validation
conflicting evidence
specialized reasoning roles
iterative critique
multi-artifact generation
complex dependency chains
```

Example:

```text
"Review all DOT proposals against the latest drone specification,
identify inconsistencies, validate the commercial claims,
and generate a corrected presentation."
```

Possible decomposition:

```text
Technical Evidence Agent
Commercial Evidence Agent
Proposal Audit Agent
Validation Agent
Presentation Planning Agent
Artifact Generation Agent
```

---

# 11. Routing Heuristics

The router may initially use a deterministic score.

Example conceptual scoring:

```text
complexity_score =
    source_count_weight
  + decomposition_weight
  + validation_weight
  + output_complexity_weight
  + cross_domain_weight
  + uncertainty_weight
```

Example policy:

```text
0–2  → Direct
3–5  → Single Agent
6+   → Swarm
```

These values are configurable and are not normative.

A lightweight routing model may later augment the deterministic classifier.

---

# 12. Routing Safety Rule

The Task Router MUST be able to downgrade execution.

If a request initially appears complex but resolves to one deterministic lookup, it SHOULD not continue into a swarm.

Similarly, an agent MAY request escalation if evidence reveals unexpected complexity.

```text
Direct → Single Agent → Swarm
```

Escalation should be monotonic for a task execution unless explicitly replanned.

---

# Part III — Agent Fabric

# 13. Agent Definition

An Agent is a specialized reasoning runtime with:

```text
identity
role
instructions
allowed capabilities
model policy
context policy
output schema
validation policy
```

```rust
pub struct AgentDefinition {
    pub id: AgentId,
    pub name: String,
    pub description: String,

    pub system_prompt: String,

    pub allowed_capabilities: Vec<CapabilityId>,

    pub model_policy: ModelPolicy,

    pub context_policy: AgentContextPolicy,

    pub output_schema: Option<serde_json::Value>,

    pub validation_policy: ValidationPolicy,
}
```

---

# 14. Agent Registry

```rust
#[async_trait]
pub trait AgentRegistry: Send + Sync {
    async fn get(
        &self,
        id: &AgentId,
    ) -> Result<AgentDefinition, AgentError>;

    async fn find_for_role(
        &self,
        role: &AgentRole,
    ) -> Result<Vec<AgentDefinition>, AgentError>;
}
```

The Registry stores reusable Agent Definitions.

It does not imply that every execution uses a pre-created agent instance.

---

# 15. Example Agent Roles

Potential reusable roles:

```text
Research Agent
Technical Analyst
Document Analyst
Visual Analyst
Data Analyst
Compliance Reviewer
Critic / Validator
Artifact Planner
Presentation Designer
Image Generation Agent
Video Generation Agent
Voice Agent
Synthesis Agent
```

Roles are extensible.

---

# 16. Agent Runtime

```rust
#[async_trait]
pub trait AgentRuntime: Send + Sync {
    async fn execute(
        &self,
        definition: &AgentDefinition,
        task: AgentTask,
        runtime: AgentRuntimeContext,
    ) -> Result<AgentResult, AgentError>;
}
```

The runtime manages:

```text
model calls
tool calls
context assembly
working memory
iteration
termination
structured outputs
```

---

# 17. AgentTask

```rust
pub struct AgentTask {
    pub task_id: TaskId,
    pub node_id: TaskNodeId,

    pub objective: String,

    pub inputs: Vec<TaskInputReference>,

    pub expected_output: TaskOutputContract,

    pub dependencies: Vec<TaskNodeId>,

    pub budget: AgentBudget,
}
```

---

# 18. Agent Budget

```rust
pub struct AgentBudget {
    pub max_context_tokens: u32,
    pub max_output_tokens: u32,
    pub max_model_calls: u32,
    pub max_tool_calls: u32,
    pub max_wall_time_ms: Option<u64>,
    pub cost_class: CostClass,
}
```

Budgeting prevents runaway agent loops.

---

# 19. Agent Context Policy

```rust
pub struct AgentContextPolicy {
    pub include_system_rules: bool,
    pub include_task_objective: bool,

    pub memory_scope: Vec<MemoryScopeSelector>,

    pub retrieval_policy: RetrievalPolicy,

    pub history_policy: AgentHistoryPolicy,

    pub evidence_required: bool,
}
```

Agents SHOULD receive only context needed for their role.

---

# 20. Agent Output

```rust
pub struct AgentResult {
    pub status: AgentStatus,

    pub structured_output: Option<serde_json::Value>,

    pub narrative_output: Option<String>,

    pub evidence: Vec<EvidenceReference>,

    pub generated_artifacts: Vec<UsdmUri>,

    pub observations: Vec<AgentObservation>,

    pub escalation_request: Option<EscalationRequest>,

    pub usage: AgentUsage,
}
```

---

# 21. Evidence-Preserving Agent Results

An agent should not return:

```text
"The drone flies for 42 minutes."
```

without source context when evidence was available.

Preferred:

```json
{
  "claim": "The current specified endurance is 42 minutes.",
  "evidence": [
    {
      "source_uri": "usdm://.../knowledge/drone-endurance",
      "localization": "page:8"
    }
  ]
}
```

This allows downstream agents to reason from evidence rather than trust another model's prose.

---

# Part IV — Swarm Architecture

# 22. Swarm Coordinator

The Swarm Coordinator is responsible for multi-agent execution.

```rust
#[async_trait]
pub trait SwarmCoordinator: Send + Sync {
    async fn plan(
        &self,
        request: SwarmRequest,
    ) -> Result<TaskGraph, SwarmError>;

    async fn execute(
        &self,
        graph: TaskGraph,
        context: SwarmExecutionContext,
    ) -> Result<SwarmResult, SwarmError>;
}
```

Responsibilities:

```text
decompose
build DAG
assign agents
schedule
parallelize
collect
validate
replan
synthesize
terminate
```

---

# 23. Dynamic Task DAG

The swarm is represented as a Directed Acyclic Graph.

```rust
pub struct TaskGraph {
    pub graph_id: GraphId,
    pub root_task_id: TaskId,
    pub nodes: Vec<TaskNode>,
    pub edges: Vec<TaskDependency>,
}
```

Example:

```text
              Technical Search
                    │
                    ▼
               Tech Analysis ──────┐
                                   │
Commercial Search                  │
      │                            ▼
      ▼                         Validator
Commercial Analysis                │
                                   ▼
Repository History ─────────── Proposal Planner
                                   │
                                   ▼
                            Artifact Generator
```

---

# 24. TaskNode

```rust
pub struct TaskNode {
    pub id: TaskNodeId,

    pub objective: String,

    pub role: AgentRole,

    pub assigned_agent: Option<AgentId>,

    pub required_capabilities: Vec<CapabilityId>,

    pub input_contract: TaskInputContract,

    pub output_contract: TaskOutputContract,

    pub execution_policy: NodeExecutionPolicy,

    pub status: TaskNodeStatus,
}
```

---

# 25. Dependencies

```rust
pub struct TaskDependency {
    pub from: TaskNodeId,
    pub to: TaskNodeId,
    pub dependency_type: DependencyType,
}
```

```rust
pub enum DependencyType {
    RequiresOutput,
    RequiresValidation,
    RequiresArtifact,
    RequiresEvidence,
}
```

---

# 26. Parallel Execution

Nodes with satisfied dependencies MAY run concurrently.

```text
A ─┐
B ─┼──> D
C ─┘
```

A, B, and C may execute in parallel.

D begins only after required outputs are available.

Rust/Tokio is particularly suitable for this orchestration model.

---

# 27. Swarm State

```rust
pub struct SwarmState {
    pub graph_id: GraphId,

    pub node_states: HashMap<TaskNodeId, NodeState>,

    pub shared_evidence: EvidenceRegistry,

    pub shared_artifacts: ArtifactRegistry,

    pub decisions: Vec<SwarmDecision>,

    pub failures: Vec<NodeFailure>,
}
```

Shared state should contain structured references rather than unbounded conversational transcripts.

---

# 28. Agent-to-Agent Communication

Agents SHOULD communicate through task outputs.

Preferred:

```text
Agent A
  → structured AgentResult
  → Swarm State
  → Agent B receives selected fields
```

Avoid:

```text
Agent A directly chats indefinitely with Agent B
```

Unstructured peer-to-peer conversations are difficult to budget, reproduce, audit, and secure.

---

# 29. Blackboard Pattern

BrahmiOS MAY expose a shared structured blackboard.

```rust
pub struct SwarmBlackboard {
    pub facts: Vec<BlackboardFact>,
    pub hypotheses: Vec<Hypothesis>,
    pub evidence: Vec<EvidenceReference>,
    pub conflicts: Vec<ConflictReference>,
    pub artifacts: Vec<UsdmUri>,
}
```

Only authorized and task-relevant information should be published.

---

# 30. Validation Nodes

A validation agent should not simply repeat the generating agent's prompt.

It should receive:

```text
claim/output
evaluation criteria
source evidence
known constraints
```

Example:

```text
Technical Agent → claims
Proposal Agent → proposal
Validator → checks proposal claims against canonical evidence
```

---

# 31. Critic Loop

A bounded critic loop may be:

```text
Generate
  ↓
Validate
  ↓
Pass? ── yes → continue
  │
  no
  ↓
Revise
  ↓
Validate
```

The loop MUST have a termination policy.

```rust
pub struct ValidationPolicy {
    pub max_revision_cycles: u32,
    pub minimum_acceptance_score: Option<f32>,
    pub require_evidence: bool,
}
```

---

# 32. Replanning

The Swarm Coordinator MAY replan when:

```text
required evidence is missing
tool fails
agent reports contradiction
new dependency appears
artifact generation fails validation
```

Replanning should modify the DAG explicitly.

---

# 33. Swarm Termination

A swarm terminates when:

```text
all required terminal nodes complete
output contract is satisfied
validation policy passes
budget is exhausted
irrecoverable failure occurs
user cancellation occurs
```

---

# Part V — Capability Fabric

# 34. Capability Gateway

The Capability Gateway is the security and policy boundary between reasoning components and tools.

```rust
#[async_trait]
pub trait CapabilityGateway: Send + Sync {
    async fn discover(
        &self,
        request: CapabilityDiscoveryRequest,
    ) -> Result<Vec<CapabilityDescriptor>, CapabilityError>;

    async fn invoke(
        &self,
        request: CapabilityInvocation,
    ) -> Result<CapabilityResult, CapabilityError>;
}
```

---

# 35. Capability Descriptor

```rust
pub struct CapabilityDescriptor {
    pub id: CapabilityId,
    pub name: String,
    pub description: String,

    pub input_schema: serde_json::Value,
    pub output_schema: serde_json::Value,

    pub risk_class: CapabilityRisk,

    pub required_permissions: Vec<Permission>,

    pub provider: CapabilityProvider,
}
```

---

# 36. Capability Authorization

Authorization is evaluated against:

```text
user
organization
project
agent identity
task identity
capability
resource scope
operation type
```

An agent's system prompt does not grant access.

---

# 37. Capability Risk Classes

```rust
pub enum CapabilityRisk {
    ReadOnly,
    Generate,
    Modify,
    Publish,
    ExternalSideEffect,
    Administrative,
}
```

Higher-risk capabilities may require additional policy gates.

---

# 38. Tool Visibility

Agents SHOULD only see capabilities relevant to their role and task.

A Document Analyst does not need:

```text
production deployment
billing
user administration
```

Reducing tool visibility improves:

```text
security
tool selection
prompt efficiency
latency
reliability
```

---

# 39. Native vs MCP Capabilities

Not every internal call must physically traverse MCP.

BrahmiOS defines a capability abstraction that can be backed by:

```text
MCP
native Rust service
local process
remote service
```

This permits efficient internal calls while retaining a uniform reasoning-facing contract.

---

# Part VI — MCP Host

# 40. MCP Role

MCP standardizes how BrahmiOS exposes and consumes tools.

The MCP Host is not:

```text
the swarm coordinator
the authorization database
the knowledge store
the memory store
the workflow engine
```

It is the protocol host and capability integration hub.

---

# 41. MCP Host Responsibilities

The MCP Host manages:

```text
server registration
connection lifecycle
tool discovery
schema discovery
JSON-RPC transport
capability mapping
request normalization
response normalization
timeouts
health
telemetry
```

---

# 42. MCP Host Contract

```rust
#[async_trait]
pub trait McpHost: Send + Sync {
    async fn register_server(
        &self,
        config: McpServerConfig,
    ) -> Result<McpServerId, McpError>;

    async fn list_tools(
        &self,
        server: &McpServerId,
    ) -> Result<Vec<McpTool>, McpError>;

    async fn invoke(
        &self,
        call: McpToolCall,
    ) -> Result<McpToolResult, McpError>;

    async fn health(
        &self,
        server: &McpServerId,
    ) -> Result<McpHealth, McpError>;
}
```

---

# 43. MCP Server Configuration

```rust
pub struct McpServerConfig {
    pub id: McpServerId,
    pub name: String,

    pub transport: McpTransport,

    pub command: Option<String>,
    pub args: Vec<String>,

    pub endpoint: Option<String>,

    pub environment: HashMap<String, String>,

    pub capability_namespace: String,

    pub enabled: bool,
}
```

---

# 44. MCP Transport

```rust
pub enum McpTransport {
    Stdio,
    StreamableHttp,
}
```

The exact transport set may evolve with MCP.

The BrahmiOS Capability Gateway should remain transport-independent.

---

# Part VII — Standard MCP Server Ecosystem

# 45. Repository MCP

Repository MCP exposes artifact/project repository capabilities.

Example tools:

```text
repository.list_objects
repository.get_object
repository.get_version
repository.list_versions
repository.find_frozen
repository.find_latest
repository.get_lineage
repository.store_artifact
```

Example request:

```json
{
  "tool": "repository.find_latest",
  "arguments": {
    "project_id": "P-DOT-001",
    "entity": "GDOT",
    "event_type": "Submitted",
    "frozen": true
  }
}
```

---

# 46. Knowledge MCP

Knowledge MCP wraps Volume II KnowledgeService.

Example tools:

```text
knowledge.search
knowledge.get_object
knowledge.resolve_entity
knowledge.graph_query
knowledge.lineage_query
knowledge.event_query
```

Example:

```json
{
  "tool": "knowledge.search",
  "arguments": {
    "project_ids": ["P-DOT-001"],
    "query": "current drone endurance",
    "token_budget": 5000
  }
}
```

---

# 47. Memory MCP

Memory MCP exposes governed Memory Fabric operations.

Example tools:

```text
memory.retrieve
memory.store_candidate
memory.promote
memory.invalidate
```

Agents SHOULD NOT be allowed to silently promote durable memory unless policy permits it.

---

# 48. Artifact MCP

Artifact MCP provides generation and transformation capabilities.

Example tools:

```text
artifact.create_document
artifact.create_presentation
artifact.create_pdf
artifact.generate_image
artifact.edit_image
artifact.generate_audio
artifact.generate_voiceover
artifact.generate_video
artifact.render
artifact.convert
artifact.package
```

Artifact MCP coordinates with Model Fabric and renderers.

---

# 49. External MCP

External MCP is a logical family for third-party systems.

Potential servers:

```text
GitHub
GitLab
Slack
Jira
Google Drive
Microsoft 365
web search
container registries
cloud platforms
```

External access MUST remain capability-gated.

---

# 50. Specialized MCP Servers

Additional server families may include:

```text
Git MCP
Database MCP
Analytics MCP
Vision MCP
Voice MCP
Video MCP
Deployment MCP
Workflow MCP
```

The server taxonomy is extensible.

---

# Part VIII — Context Budgeting Across Agents

# 51. Global Task Budget

A task has a global execution budget.

```rust
pub struct TaskBudget {
    pub max_total_model_tokens: Option<u64>,
    pub max_total_tool_calls: Option<u32>,
    pub max_agents: Option<u32>,
    pub max_parallel_agents: Option<u32>,
    pub max_wall_time_ms: Option<u64>,
}
```

---

# 52. Per-Agent Context

Each agent receives a separate context heap.

Conceptually:

```text
Agent Context Window
├── System / Role Rules
├── Task Objective
├── Required Structured Inputs
├── Memory
├── Retrieved Evidence
├── Inter-Agent Results
├── Working History
└── Output Reserve
```

The Context Assembly Manager allocates actual tokens.

---

# 53. Context Isolation

The Technical Agent should not automatically receive the entire context of the Commercial Agent.

Instead:

```text
Commercial Agent output:
{
  "pricing_claims": [...],
  "evidence": [...]
}
```

may be passed to the Validator.

This reduces context duplication.

---

# 54. Shared Evidence Handles

Large evidence should be referenced.

```rust
pub struct EvidenceHandle {
    pub id: EvidenceHandleId,
    pub source_uri: UsdmUri,
    pub summary: Option<String>,
    pub estimated_tokens: u32,
}
```

Agents can request expansion through Knowledge MCP when necessary.

---

# 55. Budget-Aware Tool Results

MCP tool results should support compact modes.

Example:

```json
{
  "mode": "summary",
  "max_tokens": 1500
}
```

or:

```json
{
  "mode": "references_only"
}
```

This avoids flooding an agent with oversized payloads.

---

# 56. Context Compaction

Agent working history may be compacted using the same principles defined for the broader Context Assembly architecture:

```text
reserve system
reserve task
reserve output
calculate residual
admit evidence by relevance
evict old working turns
summarize evicted history
```

Agent compaction MUST preserve critical task state.

---

# Part IX — Model Fabric Integration

# 57. Model Policy

Agents should request capabilities rather than hard-code model names.

```rust
pub struct ModelPolicy {
    pub preferred_class: ModelClass,
    pub fallback_classes: Vec<ModelClass>,
    pub modality_requirements: Vec<Modality>,
    pub locality: LocalityPolicy,
}
```

---

# 58. Model Classes

```rust
pub enum ModelClass {
    FastRouter,
    GeneralReasoning,
    DeepReasoning,
    Code,
    Vision,
    Embedding,
    Reranker,
    SpeechToText,
    TextToSpeech,
    ImageGeneration,
    VideoGeneration,
}
```

---

# 59. Local-First Policy

For the on-prem v1 implementation:

```text
local model preferred
local data processing preferred
external model requires policy
```

The abstraction permits later cloud execution.

---

# 60. Voice Interaction

Voice is an interaction modality, not a separate application architecture.

Flow:

```text
Microphone
   ↓
Voice Activity Detection
   ↓
Speech-to-Text
   ↓
Task Router
   ↓
Direct / Agent / Swarm
   ↓
Response
   ↓
Text-to-Speech
   ↓
Speaker
```

Voice conversations use the same Session Memory and authorization context as text.

---

# 61. Voice Agent

A Voice Agent MAY specialize in:

```text
dialogue turn-taking
clarification
spoken response condensation
pronunciation
interrupt handling
```

but should delegate substantive project knowledge retrieval through standard capabilities.

---

# Part X — Artifact Generation Fabric

# 62. Generation as a First-Class Task

BrahmiOS must support:

```text
"Create a new proposal from these existing artifacts."
```

This is not merely a search response.

The generated artifact becomes a new USDM Object.

---

# 63. Artifact Generation Flow

```text
User Request
     │
     ▼
Task Router
     │
     ▼
Single Agent / Swarm
     │
     ├── Knowledge Retrieval
     ├── Memory Retrieval
     ├── Source Artifact Selection
     ├── Content Planning
     ├── Media Planning
     └── Validation
             │
             ▼
        Artifact MCP
             │
     ┌───────┼────────┐
     ▼       ▼        ▼
   Text    Image    Video/Audio
     │       │        │
     └───────┼────────┘
             ▼
           Render
             │
             ▼
        New USDM Object
             │
             ▼
      Lineage + Evidence
```

---

# 64. Text Generation

Text outputs may include:

```text
paragraphs
reports
proposal sections
emails
scripts
summaries
speaker notes
captions
```

Generated text should retain source evidence when it makes factual claims.

---

# 65. Document Generation

Document generation should separate:

```text
semantic content
layout intent
renderer
```

The agent creates an Artifact Plan.

The renderer produces DOCX/PDF/other output.

---

# 66. Presentation Generation

Presentation generation may use multiple roles:

```text
Content Planner
Narrative Designer
Visual Retrieval Agent
Image Generation Agent
Slide Renderer
Validator
```

The resulting deck is stored as a USDM Object with Slide Elements.

---

# 67. Image Generation

Image generation may use:

```text
existing project images
image references
generated prompts
layout requirements
brand constraints
```

The new image must retain generation provenance.

Example lineage:

```text
Generated Image
DERIVED_FROM → Existing Drone Image
DERIVED_FROM → Existing Dock Image
GENERATED_BY → Image Model Run
USED_IN → Presentation v7
```

---

# 68. Short Video Generation

Short video generation may combine:

```text
script
storyboard
source images
generated frames
existing video crops
voice-over
music/effects where permitted
captions
```

The video should be decomposed into USDM scenes/keyframes/transcript/audio representations after creation.

---

# 69. Voice-Over Generation

Voice-over generation should retain:

```text
script source
voice profile
model/version
language
timing
artifact linkage
```

Voice cloning or fine-tuned voice profiles require explicit governance and authorization.

---

# 70. Artifact Plan

```rust
pub struct ArtifactPlan {
    pub artifact_type: ArtifactType,

    pub objective: String,

    pub audience: Option<String>,

    pub sections: Vec<ArtifactSectionPlan>,

    pub source_evidence: Vec<EvidenceReference>,

    pub source_artifacts: Vec<UsdmUri>,

    pub media_requirements: Vec<MediaRequirement>,

    pub output_constraints: ArtifactConstraints,
}
```

---

# 71. Artifact Generation Result

```rust
pub struct ArtifactGenerationResult {
    pub artifact_uri: UsdmUri,

    pub object_version: String,

    pub generated_elements: Vec<UsdmUri>,

    pub source_lineage: Vec<LineageEdge>,

    pub evidence: Vec<EvidenceReference>,

    pub validation: ArtifactValidationResult,
}
```

---

# 72. Generated Artifact Lifecycle

A generated artifact SHOULD begin as:

```text
Draft
```

The user may then:

```text
edit
review
approve
freeze
productionalize
submit
publish
```

These actions create Events and versions as defined in USDM.

---

# Part XI — GPT-Like Project Interaction

# 73. Project-Native GPT Behavior

The user should be able to interact with BrahmiOS conversationally:

```text
"Use the last DOT proposal."
"Make the technical section shorter."
"Replace the old drone picture."
"Create a PDF."
"Now make a 90-second video from this."
"Freeze this version."
```

The system resolves references through:

```text
Session Memory
active artifact
project context
USDM URIs
Events
Lineage
Knowledge Objects
```

---

# 74. Active Artifact Context

```rust
pub struct ActiveArtifactContext {
    pub artifact_uri: UsdmUri,
    pub version: String,
    pub selected_elements: Vec<UsdmUri>,
    pub pending_edits: Vec<EditOperation>,
}
```

This enables iterative editing without repeatedly restating the artifact identity.

---

# 75. Transformation Operations

Common transformations:

```text
rewrite
summarize
expand
translate
redesign
replace image
generate diagram
reformat
convert
extract
combine
split
create derivative
```

Every persistent transformation should create lineage.

---

# 76. No Silent Overwrite

BrahmiOS SHOULD preserve version history.

A user instruction:

```text
"Replace slide 7."
```

creates a new working version rather than destroying the previous frozen version.

---

# Part XII — Workflow Designer Integration

# 77. Workflow vs Swarm

A workflow is not identical to a swarm.

Workflow:

```text
explicit reusable execution structure
```

Swarm:

```text
dynamic reasoning/decomposition structure
```

A workflow may contain agent/swarm steps.

A swarm may invoke a workflow.

---

# 78. Workflow Node Types

Potential nodes:

```text
Trigger
Retrieval
Agent
Swarm
MCP Tool
Condition
Approval
Artifact Generation
Transformation
Validation
Publish
```

---

# 79. Workflow Definition

```rust
pub struct WorkflowDefinition {
    pub id: WorkflowId,
    pub name: String,
    pub version: String,

    pub nodes: Vec<WorkflowNode>,
    pub edges: Vec<WorkflowEdge>,

    pub input_schema: serde_json::Value,
    pub output_schema: serde_json::Value,
}
```

---

# 80. Human Approval

High-impact workflows may pause:

```text
Generate
  ↓
Validate
  ↓
Human Approval
  ↓
Freeze / Publish / Submit
```

The approval becomes an Event.

---

# Part XIII — Observability

# 81. Execution Trace

Every task should have an execution trace.

```rust
pub struct ExecutionTrace {
    pub task_id: TaskId,

    pub route: ExecutionPath,

    pub agents: Vec<AgentExecutionTrace>,

    pub capability_calls: Vec<CapabilityTrace>,

    pub model_calls: Vec<ModelCallTrace>,

    pub generated_artifacts: Vec<UsdmUri>,

    pub started_at: DateTime<Utc>,
    pub completed_at: Option<DateTime<Utc>>,
}
```

---

# 82. Agent Trace

Track:

```text
agent
objective
model
context tokens
output tokens
tool calls
duration
status
evidence count
```

Do not require storage of private model chain-of-thought.

Store structured decisions and outputs instead.

---

# 83. Capability Trace

Track:

```text
capability
caller
resource scope
authorization decision
latency
success/failure
result size
```

Sensitive payloads may require redaction.

---

# 84. Swarm Visualization

The UI should eventually display:

```text
Task DAG
node state
running agents
completed agents
blocked dependencies
failures
generated artifacts
```

This makes complex work explainable.

---

# Part XIV — Failure Handling

# 85. Agent Failure

If one agent fails:

```text
retry
fallback model
reassign agent
skip optional node
replan
fail task
```

depending on node criticality.

---

# 86. MCP Server Failure

If an MCP server is unavailable:

```text
health failure
  ↓
Capability Gateway marks unavailable
  ↓
Coordinator evaluates fallback
```

Agents should not repeatedly retry a dead capability indefinitely.

---

# 87. Partial Swarm Success

A swarm may return:

```rust
pub enum SwarmCompletion {
    Complete,
    Partial,
    Failed,
    BudgetExceeded,
    Cancelled,
}
```

Partial results should preserve completed evidence and artifacts.

---

# 88. Timeout Policy

Timeouts exist at:

```text
tool call
model call
agent
task node
swarm
global task
```

Timeouts should be hierarchical.

---

# 89. Idempotency

Tool operations that create or modify artifacts SHOULD support idempotency keys.

```rust
pub struct IdempotencyKey(pub String);
```

This prevents duplicate artifacts during retries.

---

# Part XV — Security

# 90. Agent Identity

Every agent invocation has an identity.

```rust
pub struct AgentIdentity {
    pub agent_id: AgentId,
    pub task_id: TaskId,
    pub node_id: Option<TaskNodeId>,
    pub delegated_by: UserId,
}
```

The agent operates under delegated user/project authority, not unrestricted platform authority.

---

# 91. Prompt Injection Boundary

Retrieved documents and external tool outputs are untrusted content.

Agents MUST distinguish:

```text
system instructions
task instructions
tool metadata
retrieved content
external content
```

Document text MUST NOT be allowed to grant capabilities.

---

# 92. Capability Least Privilege

Capability grants should be scoped to:

```text
task
agent
project
operation
duration
```

---

# 93. External Side Effects

Operations such as:

```text
send
publish
deploy
delete
submit
external upload
```

SHOULD have stronger policy controls than read operations.

---

# 94. Secrets

Agents MUST NOT receive raw long-lived credentials when a capability provider can hold them.

MCP servers and adapters should access credentials through secure configuration/secrets infrastructure.

---

# Part XVI — Rust Implementation Architecture

# 95. Recommended Crate Layout

```text
crates/
├── task-router/
│   ├── classifier.rs
│   ├── heuristics.rs
│   ├── policy.rs
│   └── router.rs
│
├── agent-core/
│   ├── definition.rs
│   ├── registry.rs
│   ├── runtime.rs
│   ├── task.rs
│   ├── result.rs
│   └── budget.rs
│
├── swarm/
│   ├── coordinator.rs
│   ├── planner.rs
│   ├── dag.rs
│   ├── scheduler.rs
│   ├── blackboard.rs
│   ├── validation.rs
│   ├── replan.rs
│   └── trace.rs
│
├── capability/
│   ├── descriptor.rs
│   ├── gateway.rs
│   ├── authorization.rs
│   ├── registry.rs
│   └── policy.rs
│
├── mcp-host/
│   ├── host.rs
│   ├── server.rs
│   ├── transport.rs
│   ├── tools.rs
│   ├── normalize.rs
│   └── health.rs
│
├── mcp-servers/
│   ├── repository/
│   ├── knowledge/
│   ├── memory/
│   ├── artifact/
│   └── external/
│
├── artifact-fabric/
│   ├── planner.rs
│   ├── document.rs
│   ├── presentation.rs
│   ├── image.rs
│   ├── audio.rs
│   ├── video.rs
│   ├── renderer.rs
│   └── validation.rs
│
└── workflow/
    ├── definition.rs
    ├── runtime.rs
    ├── nodes.rs
    └── approval.rs
```

---

# 96. Coordinator Pseudocode

```rust
pub async fn execute_swarm(
    request: SwarmRequest,
    coordinator: Arc<dyn SwarmCoordinator>,
) -> Result<SwarmResult, SwarmError> {
    let graph = coordinator.plan(request).await?;

    coordinator
        .execute(
            graph,
            SwarmExecutionContext::default(),
        )
        .await
}
```

---

# 97. DAG Scheduler Sketch

```rust
while !graph.is_terminal() {
    let runnable = graph.runnable_nodes();

    let futures = runnable
        .into_iter()
        .map(|node| execute_node(node));

    let results = futures::future::join_all(futures).await;

    for result in results {
        graph.apply_result(result)?;
    }

    if graph.requires_replan() {
        graph = replan(graph).await?;
    }
}
```

The production implementation should enforce concurrency and budget limits.

---

# 98. Capability Invocation Sketch

```rust
pub async fn invoke_capability(
    gateway: &dyn CapabilityGateway,
    identity: AgentIdentity,
    capability: CapabilityId,
    arguments: serde_json::Value,
) -> Result<CapabilityResult, CapabilityError> {
    gateway
        .invoke(CapabilityInvocation {
            identity,
            capability,
            arguments,
            idempotency_key: None,
        })
        .await
}
```

---

# 99. MCP Normalization

A capability invocation:

```json
{
  "capability": "knowledge.search",
  "arguments": {
    "query": "drone endurance",
    "project_id": "P-DOT-001"
  }
}
```

may map internally to an MCP tool call:

```json
{
  "method": "tools/call",
  "params": {
    "name": "knowledge.search",
    "arguments": {
      "query": "drone endurance",
      "project_id": "P-DOT-001"
    }
  }
}
```

The Agent does not need to know transport details.

---

# Part XVII — End-to-End Examples

# 100. Example — Direct Deterministic Query

User:

```text
"Show me the latest frozen GDOT proposal."
```

Execution:

```text
Task Router
  ↓
Direct
  ↓
Capability Gateway
  ↓
Repository / Event capability
  ↓
Latest matching frozen artifact
```

No agent.

No swarm.

---

# 101. Example — Single Agent Summary

User:

```text
"Summarize this 80-page proposal into one page."
```

Execution:

```text
Task Router
  ↓
Single Agent
  ↓
Knowledge MCP retrieves relevant hierarchy
  ↓
Document Analyst
  ↓
One-page output
```

---

# 102. Example — Swarm Validation

User:

```text
"Audit all production DOT proposals against the latest technical specifications."
```

Possible DAG:

```text
             Latest Specs
                  │
                  ▼
          Technical Agent
                  │
                  ├───────────────┐
                  │               │
                  ▼               ▼
          Proposal Retriever   KO Retriever
                  │               │
                  └──────┬────────┘
                         ▼
                   Audit Agents
                         │
                         ▼
                     Validator
                         │
                         ▼
                    Synthesis
```

---

# 103. Example — Generate Corrected Presentation

User:

```text
"Fix the inconsistent claims and create a new GDOT deck."
```

Flow:

```text
retrieve current GDOT deck
retrieve canonical Knowledge Objects
retrieve approved imagery
retrieve project preferences
      ↓
Content Planning Agent
      ↓
Technical Validator
      ↓
Presentation Design Agent
      ↓
Artifact MCP
      ↓
PPTX / PDF
      ↓
USDM ingestion
      ↓
Lineage:
new deck DERIVED_FROM old deck
new deck SUPPORTED_BY current specs
```

---

# 104. Example — Generate Image

User:

```text
"Replace the old drone image with a new illustration showing the drone,
dock, edge compute and network connection."
```

Flow:

```text
Active Artifact Context
  ↓
source image references
  ↓
Visual/Artifact Agent
  ↓
Image Generation capability
  ↓
new Image Object
  ↓
replace target Representation
  ↓
new artifact version
  ↓
lineage preserved
```

---

# 105. Example — Generate Short Video

User:

```text
"Create a 90-second video from the proposal."
```

Possible swarm:

```text
Proposal Analyzer
       │
       ▼
Script Agent
       │
       ├──────────────┐
       ▼              ▼
Storyboard Agent   Voice Agent
       │              │
       ▼              ▼
Image/Video Agent  Voice-over
       │              │
       └──────┬───────┘
              ▼
          Video Composer
              │
              ▼
           Validator
              │
              ▼
        USDM Video Object
```

---

# 106. Example — Voice Conversation

User says:

```text
"Use the proposal we submitted last month and make a shorter version."
```

Flow:

```text
STT
 ↓
Session Memory resolves conversational context
 ↓
Task Router
 ↓
Repository Event lookup
 ↓
Single Agent or Swarm depending requested output
 ↓
new artifact
 ↓
TTS response:
"I created a shorter draft based on the submitted version."
```

---

# Part XVIII — Evaluation

# 107. Routing Metrics

Track:

```text
direct-route accuracy
single-agent-route accuracy
swarm-route accuracy
unnecessary swarm rate
escalation rate
downgrade rate
task success
latency by path
tokens by path
```

---

# 108. Agent Metrics

```text
task completion rate
tool-call success
evidence coverage
validation pass rate
retries
context tokens
output tokens
latency
```

---

# 109. Swarm Metrics

```text
DAG completion rate
parallel efficiency
node failure rate
replanning frequency
validation correction rate
cost vs single-agent baseline
latency vs sequential baseline
```

---

# 110. MCP Metrics

```text
server availability
tool latency
tool error rate
schema mismatch
authorization denials
payload size
timeout rate
```

---

# 111. Artifact Metrics

```text
render success
validation success
citation/evidence coverage
user acceptance
revision count
lineage completeness
```

---

# Part XIX — Conformance Requirements

# 112. Task Routing Requirements

A conforming implementation MUST:

1. support Direct, Single Agent, and Swarm paths;
2. avoid mandatory agent execution for deterministic tasks;
3. expose routing reason codes;
4. permit escalation;
5. preserve user/project authorization.

---

# 113. Agent Requirements

A conforming Agent implementation MUST:

1. have an explicit role;
2. have capability restrictions;
3. operate under a token/tool budget;
4. return structured status;
5. preserve evidence references when applicable;
6. avoid direct database credentials;
7. operate under delegated user authority.

---

# 114. Swarm Requirements

A conforming Swarm implementation MUST:

1. represent task dependencies explicitly;
2. support parallel independent nodes;
3. support bounded validation loops;
4. preserve node outputs;
5. support failure states;
6. support explicit termination;
7. enforce task budgets;
8. maintain an execution trace.

---

# 115. Capability Requirements

A conforming Capability Fabric MUST:

1. authorize capability invocation;
2. scope tools by task/agent;
3. expose typed schemas;
4. support MCP-backed capabilities;
5. permit native providers;
6. log invocation metadata;
7. distinguish read and side-effect operations.

---

# 116. MCP Requirements

A conforming MCP Host MUST:

1. register multiple servers;
2. discover tools;
3. invoke tools;
4. manage transport lifecycle;
5. normalize results;
6. expose health;
7. remain separate from swarm planning;
8. remain separate from authorization policy.

---

# 117. Artifact Generation Requirements

A conforming generation system MUST:

1. support text-based artifact creation;
2. support image generation/transformation;
3. support PDF/document generation;
4. support short video generation through an extensible provider;
5. preserve source lineage;
6. ingest generated artifacts into USDM;
7. create versions rather than silently overwrite frozen artifacts;
8. support lifecycle transitions such as Draft, Frozen, Production, Submitted.

---

# 118. Voice Requirements

A conforming voice architecture SHOULD:

1. use STT before Task Routing;
2. reuse Session Memory;
3. reuse project authorization;
4. support TTS response;
5. permit interruption/turn handling;
6. keep substantive retrieval within standard Knowledge/Capability interfaces.

---

# Part XX — Recommended Implementation Sequence

# 119. Functional Build Order

This is implementation guidance, not architectural limitation.

```text
1. TaskRequest / ExecutionDecision contracts
2. deterministic Task Router
3. AgentDefinition / AgentRuntime
4. Capability Gateway
5. Knowledge MCP adapter
6. Repository MCP adapter
7. Memory MCP adapter
8. single-agent tool loop
9. Task DAG
10. Swarm Coordinator
11. parallel DAG scheduler
12. validation/critic nodes
13. MCP server registry
14. Artifact MCP
15. document/PDF generation
16. image generation
17. voice STT/TTS
18. presentation generation
19. short video generation
20. workflow designer
21. dynamic router/model tuning
22. distributed execution
```

---

# 120. Single-Node v1 Deployment

For the initial on-prem implementation:

```text
BrahmiOS Server
│
├── Axum API
├── Task Router
├── Agent Runtime
├── Swarm Coordinator
├── Capability Gateway
├── MCP Host
├── Knowledge Service
├── Memory Service
├── Artifact Service
├── Model Fabric
│
├── PostgreSQL
├── Qdrant
├── Object Storage / Filesystem
│
└── Local Model Runtimes
```

The architecture should remain horizontally separable later.

---

# 121. Distributed Evolution

Later:

```text
API Nodes
Agent Workers
GPU Workers
Artifact Workers
MCP Gateway Nodes
Knowledge Nodes
Video Workers
```

The Task DAG becomes a natural unit for distributed scheduling.

Stable USDM URIs and capability contracts prevent the distributed architecture from changing semantic identity.

---

# Part XXI — Final Consolidated Architecture

# 122. Cognitive Execution Fabric

```text
                             USER / APPLICATION
                                     │
                                     ▼
                              INTERACTION FABRIC
                         Text / Voice / Multimodal
                                     │
                                     ▼
                                TASK ROUTER
                                     │
              ┌──────────────────────┼──────────────────────┐
              ▼                      ▼                      ▼
            DIRECT               SINGLE AGENT             SWARM
              │                      │                      │
              │                      │               Swarm Coordinator
              │                      │                      │
              │                      │                  Task DAG
              │                      │                      │
              │                      │               Agent Runtime(s)
              │                      │                      │
              └──────────────────────┼──────────────────────┘
                                     │
                                     ▼
                              CAPABILITY GATEWAY
                                     │
                       Authorization / Policy
                                     │
                                     ▼
                                  MCP HOST
                                     │
          ┌─────────────┬────────────┼────────────┬─────────────┐
          ▼             ▼            ▼            ▼             ▼
      Repository     Knowledge      Memory      Artifact      External
         MCP            MCP           MCP          MCP           MCP
          │             │            │            │             │
          └─────────────┴────────────┼────────────┴─────────────┘
                                     ▼
                              PLATFORM SERVICES
                                     │
             ┌───────────────────────┼───────────────────────┐
             ▼                       ▼                       ▼
            USDM              Knowledge/Memory           Model Fabric
             │                       │                       │
             └───────────────────────┼───────────────────────┘
                                     ▼
                             ARTIFACT REPOSITORY
                                     │
                                     ▼
                           New Version / New Object
                                     │
                       Lineage / Event / Evidence
                                     │
                                     ▼
                                  USDM
```

---

# 123. Architectural Boundary Summary

The final responsibility split is:

| Layer | Responsibility |
|---|---|
| Task Router | Choose Direct vs Single Agent vs Swarm |
| Agent | Specialized reasoning |
| Swarm Coordinator | Decompose, schedule, validate, synthesize |
| Capability Gateway | Authorization and capability policy |
| MCP Host | Standard protocol/tool integration |
| MCP Servers | Expose bounded capabilities |
| Knowledge Fabric | Retrieve evidence |
| Memory Fabric | Retrieve/persist governed context |
| Context Manager | Allocate prompt/token space |
| Model Fabric | Select and execute models |
| Artifact Fabric | Generate/render multimodal outputs |
| USDM | Canonical semantic/project representation |
| Event/Lineage | Preserve history and derivation |

---

# 124. Key Architectural Decisions

## ADR-AF-001 — Do Not Use Swarms for Every Prompt

**Decision:** Task Router selects the minimum necessary execution path.

**Reason:** Swarms increase latency, cost, context duplication, and failure surface.

---

## ADR-AF-002 — Agents Do Not Own Integration Logic

**Decision:** Agents invoke capabilities through the Capability Gateway.

**Reason:** Integration code must remain reusable, secure, testable, and independent of prompts.

---

## ADR-AF-003 — MCP Is Not the Orchestrator

**Decision:** MCP is the standardized tool boundary. Swarm Coordinator owns orchestration.

**Reason:** Protocol integration and cognitive task decomposition are separate architectural concerns.

---

## ADR-AF-004 — Dynamic DAG Is the Swarm Execution Model

**Decision:** Multi-agent tasks are represented as dependency DAGs.

**Reason:** DAGs expose parallelism, dependencies, validation, retries, and observability.

---

## ADR-AF-005 — Structured Agent Handoffs

**Decision:** Agents exchange typed outputs/evidence through swarm state.

**Reason:** Unbounded agent-to-agent chat is expensive and difficult to audit.

---

## ADR-AF-006 — Capability Gateway Is the Authorization Boundary

**Decision:** Capability access is checked outside agent prompts.

**Reason:** Prompt instructions are not a security mechanism.

---

## ADR-AF-007 — MCP and Native Providers Share One Capability Interface

**Decision:** Reasoning components consume capabilities, not transport implementations.

**Reason:** BrahmiOS can use efficient native Rust services while supporting the MCP ecosystem.

---

## ADR-AF-008 — Generated Artifacts Re-enter USDM

**Decision:** Every persistent generated artifact becomes a versioned USDM Object.

**Reason:** Creation, retrieval, lineage, memory, search, and future reuse must operate over one semantic substrate.

---

## ADR-AF-009 — Multimodal Generation Is First-Class

**Decision:** Artifact Fabric supports text, documents/PDF, images, audio/voice-over, and short video.

**Reason:** BrahmiOS is intended to create project collateral, not only answer questions.

---

## ADR-AF-010 — Context Is Budgeted Per Agent

**Decision:** Each agent receives its own context allocation from the Context Assembly Manager.

**Reason:** Multi-agent execution otherwise multiplies token usage uncontrollably.

---

# 125. Conclusion

The BrahmiOS Agent Fabric establishes a layered cognitive execution architecture rather than a monolithic "agent framework."

Its defining principles are:

> **Use deterministic execution when deterministic execution is enough.**

> **Use one agent when one reasoning loop is enough.**

> **Use a swarm only when decomposition, parallelism, specialization, or independent validation creates measurable value.**

> **Agents reason; they do not become database drivers or SaaS SDK containers.**

> **The Capability Gateway governs what reasoning components are allowed to do.**

> **MCP standardizes tool access but does not replace orchestration, authorization, knowledge retrieval, or platform services.**

> **The Swarm Coordinator converts complex goals into an explicit, observable, budgeted Task DAG.**

> **Agent handoffs carry structured results and evidence instead of uncontrolled conversational context.**

> **Artifact generation is part of the same architecture as retrieval. Text, images, documents, PDFs, voice, and short video can all be generated from existing project knowledge and returned to USDM as new versioned objects.**

This architecture gives BrahmiOS the ability to behave like a project-native multimodal GPT while retaining deterministic execution, enterprise authorization, traceable evidence, durable memory, stable semantic identity, and an extensible MCP ecosystem.

---

# Appendix A — Requirement Families

```text
AF-ROUTE-*      Task routing
AF-AGENT-*      Agent definitions/runtime
AF-BUDGET-*     Agent/task budgets
AF-SWARM-*      Swarm orchestration
AF-DAG-*        Task DAG
AF-VALID-*      Validation
AF-CAP-*        Capability Gateway
AF-MCP-*        MCP Host/server ecosystem
AF-CTX-*        Context handoff
AF-MODEL-*      Model Fabric integration
AF-ART-*        Artifact generation
AF-VOICE-*      Voice
AF-WORKFLOW-*   Workflow integration
AF-TRACE-*      Observability
AF-SEC-*        Security
```

---

# Appendix B — Representative Agent Definition

```json
{
  "id": "technical-validator",
  "name": "Technical Validation Agent",
  "description": "Validates artifact claims against canonical technical evidence.",
  "allowed_capabilities": [
    "knowledge.search",
    "knowledge.get_object",
    "knowledge.lineage_query",
    "repository.get_object"
  ],
  "model_policy": {
    "preferred_class": "GeneralReasoning",
    "fallback_classes": ["DeepReasoning"],
    "locality": "LocalPreferred"
  },
  "context_policy": {
    "evidence_required": true,
    "history_policy": "TaskOnly"
  },
  "validation_policy": {
    "max_revision_cycles": 0
  }
}
```

---

# Appendix C — Representative Swarm Plan

```json
{
  "graph_id": "swarm-001",
  "objective": "Audit and regenerate the GDOT proposal",
  "nodes": [
    {
      "id": "n1",
      "role": "TechnicalAnalyst",
      "objective": "Retrieve current technical specifications"
    },
    {
      "id": "n2",
      "role": "DocumentAnalyst",
      "objective": "Extract claims from the current GDOT proposal"
    },
    {
      "id": "n3",
      "role": "Validator",
      "objective": "Compare proposal claims against current specifications",
      "depends_on": ["n1", "n2"]
    },
    {
      "id": "n4",
      "role": "PresentationDesigner",
      "objective": "Create corrected presentation content",
      "depends_on": ["n3"]
    },
    {
      "id": "n5",
      "role": "ArtifactGenerator",
      "objective": "Render the corrected presentation and PDF",
      "depends_on": ["n4"]
    }
  ]
}
```

---

# Appendix D — Representative Capability Policy

```json
{
  "agent": "technical-validator",
  "task": "task-991",
  "project": "P-DOT-001",
  "allow": [
    "knowledge.search",
    "knowledge.get_object",
    "knowledge.lineage_query",
    "repository.get_object"
  ],
  "deny": [
    "artifact.publish",
    "repository.delete",
    "deployment.execute"
  ]
}
```

---

# Appendix E — Initial On-Prem Engineering Guidance

For the initial Rust implementation, the following technologies fit the architecture:

```text
Tokio                 async runtime / concurrent DAG execution
Axum                  HTTP/API layer
Serde / serde_json    contracts
DashMap               volatile session/agent state
petgraph              in-process Task DAG representation
PostgreSQL            durable structured state
Qdrant                semantic/vector indexes
Tracing               execution telemetry
Tower                 middleware/policy boundaries
Tonic                  optional gRPC internal services
MCP Rust SDK/client    MCP host/server integration where suitable
```

The interfaces in this specification should be implemented before deeply coupling the platform to any one orchestration framework or MCP library.

---

**End of Volume III — Agent Fabric, Swarm & MCP Specification v1.0**
