# BrahmiOS
# Volume V — Workspace, Repository & Security Specification
## Specification Version 1.0

**Document Status:** Architecture Baseline / Engineering Specification  
**Platform:** BrahmiOS — Local-First Multimodal AI Project Operating System  
**Depends On:**  
- Volume I — Universal Semantic Document Model (USDM) Specification v1.0  
- Volume II — Knowledge Retrieval & Memory Fabric Specification v1.0  
- Volume III — Agent Fabric, Swarm & MCP Specification v1.0  
- Volume IV — Artifact Studio Specification v1.0  

**Primary Implementation Language:** Rust  
**Specification Version:** 1.0  
**Date:** 2026-08-10

---

## Abstract

The BrahmiOS Workspace, Repository & Security subsystem defines the enterprise boundary within which all project knowledge, users, artifacts, agents, memories, generated media, and automation execute.

The Workspace is not simply a folder hierarchy.

It is the governed operational context that answers:

```text
Who is the user?
Which organization do they belong to?
Which projects can they access?
What role do they have in each project?
Which objects, artifacts, tools, memories, and agents are visible?
What operations are they permitted to perform?
Where are the underlying bytes stored?
Which semantic objects represent those bytes?
Which version is current, frozen, submitted, or production?
Who accessed or changed something?
Can an agent perform the same action on the user's behalf?
```

The Repository is likewise not merely a filesystem.

BrahmiOS separates:

```text
Physical Storage
Semantic Repository
Search Indexes
Version / Event History
Artifact Representations
```

A PDF may physically exist once in object storage while being represented by a stable USDM Object, indexed in Qdrant, referenced by multiple Artifacts, connected to Entities and Knowledge Objects, and governed by organization/project authorization.

Security is designed as a platform fabric rather than a login feature.

The same authorization context must apply consistently across:

```text
UI
API
Repository
Knowledge Retrieval
Memory
Artifact Studio
Agent Runtime
Swarm
Capability Gateway
MCP
Model Fabric
Generation
Export
Publishing
```

Version 1 intentionally keeps identity simple enough for rapid on-prem deployment:

```text
organizations.csv
organization_users.csv
local credential store
```

However, the service interfaces are designed so that local authentication can later be replaced or supplemented by:

```text
OIDC
SAML
Google
Microsoft Entra ID
enterprise SSO
directory federation
```

without changing project ownership, authorization, repository identity, or USDM URIs.

---

# Part I — Architectural Foundations

# 1. Purpose

This specification defines:

- Organization;
- User;
- Organization membership;
- Project Workspace;
- project membership;
- role and permission model;
- local authentication;
- future federated identity;
- session management;
- AccessContext;
- repository namespace;
- stable URI ownership;
- physical object storage;
- semantic repository;
- artifact repository;
- version storage;
- checksum/content identity;
- deduplication;
- soft deletion and retention;
- project sharing;
- collaboration authorization;
- agent delegation;
- Capability Gateway security;
- MCP security;
- Knowledge/Memory security;
- encryption;
- secrets;
- audit;
- security events;
- backup and recovery;
- export/import;
- repository integrity;
- Rust interfaces;
- JSON contracts;
- conformance requirements.

---

# 2. Architectural Position

```text
                               USER
                                 │
                                 ▼
                         Authentication
                                 │
                                 ▼
                           Identity Context
                                 │
                                 ▼
                         WORKSPACE SERVICE
                                 │
                 Organization / Project / Role
                                 │
                                 ▼
                           AccessContext
                                 │
         ┌───────────────────────┼────────────────────────┐
         ▼                       ▼                        ▼
    Repository              Knowledge/Memory          Artifact Studio
         │                       │                        │
         └───────────────────────┼────────────────────────┘
                                 ▼
                         Agent / Capability
                                 │
                                 ▼
                              MCP Host
                                 │
                                 ▼
                        Platform Resources
```

Every resource operation is evaluated against an `AccessContext`.

---

# 3. Core Design Principles

## 3.1 Organization Is the Primary Tenant Boundary

All project resources MUST belong to an organization.

## 3.2 Project Is the Primary Working Boundary

Most content authorization is scoped through project membership.

## 3.3 Stable Identity Is Independent of Storage Path

Moving a file MUST NOT change its semantic identity.

## 3.4 Authentication and Authorization Are Separate

Authentication establishes identity.

Authorization determines allowed actions.

## 3.5 Local Authentication Is an Adapter

The initial password implementation MUST NOT become embedded into the project/domain model.

## 3.6 Agents Never Gain More Authority Than Their Delegator

Agent and swarm operations execute under delegated user authority plus explicit capability policy.

## 3.7 Repository Is Layered

BrahmiOS distinguishes:

```text
Object Store
Repository Metadata
USDM Semantic Model
Search Index
Artifact Representation
```

## 3.8 Content Is Immutable at the Blob Layer

Modification creates a new content object/version rather than mutating stored bytes in place.

## 3.9 Authorization Is Enforced Server-Side

UI hiding is not a security mechanism.

## 3.10 Audit Is First-Class

Sensitive reads and all meaningful mutations SHOULD be traceable.

## 3.11 Security Metadata Must Not Pollute LLM Context

Authorization and internal identifiers are enforced by services and stripped from model context unless needed.

## 3.12 On-Prem First Does Not Mean Single-User

The initial deployment should support multiple organizations/users/projects even on one machine.

---

# Part II — Organization Model

# 4. Organization

```rust
pub struct Organization {
    pub id: OrganizationId,

    pub slug: String,

    pub name: String,

    pub status: OrganizationStatus,

    pub settings: OrganizationSettings,

    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}
```

---

# 5. Organization Status

```rust
pub enum OrganizationStatus {
    Active,
    Suspended,
    Archived,
}
```

Archived organizations retain historical data but cannot normally create new resources.

---

# 6. Organization Settings

```rust
pub struct OrganizationSettings {
    pub default_project_role: Option<RoleId>,

    pub default_security_classification: SecurityClassification,

    pub allow_external_models: bool,

    pub allow_external_mcp: bool,

    pub retention_policy_id: Option<RetentionPolicyId>,

    pub design_system_id: Option<DesignSystemId>,
}
```

---

# 7. Initial organizations.csv

Version 1 may bootstrap organizations from:

```csv
organization_id,slug,name,status
org-001,brahmi-demo,BrahmiOS Demo,active
org-002,customer-a,Customer A,active
```

CSV is a bootstrap/administrative source for the demo, not the long-term domain contract.

The application SHOULD import these records into the repository metadata database at startup or through an administration command.

---

# Part III — User & Membership Model

# 8. User

A User is globally identifiable within the BrahmiOS deployment.

```rust
pub struct User {
    pub id: UserId,

    pub username: String,

    pub display_name: String,

    pub email: Option<String>,

    pub status: UserStatus,

    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}
```

---

# 9. User Status

```rust
pub enum UserStatus {
    Active,
    Disabled,
    Locked,
    Archived,
}
```

---

# 10. Organization Membership

Users are connected to organizations through membership records.

```rust
pub struct OrganizationMembership {
    pub organization_id: OrganizationId,
    pub user_id: UserId,

    pub role: OrganizationRole,

    pub status: MembershipStatus,

    pub joined_at: DateTime<Utc>,
}
```

---

# 11. Organization Roles

Initial organization roles:

```rust
pub enum OrganizationRole {
    Owner,
    Administrator,
    Member,
    Viewer,
}
```

These are organization-level roles, not project-specific roles.

---

# 12. Initial organization_users.csv

The second CSV may represent the organization-user mapping:

```csv
organization_id,user_id,username,display_name,email,organization_role,status
org-001,user-001,kiran,Kiran Kulkarni,kiran@example.com,owner,active
org-001,user-002,analyst1,Analyst One,analyst@example.com,member,active
```

Passwords MUST NOT be stored in this CSV.

---

# Part IV — Authentication

# 13. Authentication Architecture

```text
Credential Input
     │
     ▼
Authentication Provider
     │
     ▼
Authenticated Principal
     │
     ▼
Session Service
     │
     ▼
Access Token / Session
```

The Workspace Service consumes the authenticated principal.

---

# 14. Authentication Provider Interface

```rust
#[async_trait]
pub trait AuthenticationProvider: Send + Sync {
    async fn authenticate(
        &self,
        request: AuthenticationRequest,
    ) -> Result<AuthenticatedPrincipal, AuthenticationError>;
}
```

---

# 15. Local Password Provider

Version 1 uses a local password provider.

```rust
pub struct LocalCredential {
    pub user_id: UserId,

    pub password_hash: String,

    pub algorithm: PasswordHashAlgorithm,

    pub updated_at: DateTime<Utc>,

    pub failed_attempts: u32,

    pub locked_until: Option<DateTime<Utc>>,
}
```

---

# 16. Password Storage

Passwords MUST NOT be stored in plaintext.

Recommended:

```text
Argon2id
```

with:

```text
unique salt
memory-hard parameters
versioned hashing policy
```

Rust implementation may use an audited Argon2/password-hash crate.

---

# 17. Local Credential Store

For the initial on-prem deployment, credentials MAY be stored in:

```text
PostgreSQL
SQLite
encrypted local credential database
```

A separate local credential store is preferable to embedding password hashes in organization CSV files.

---

# 18. Authentication Request

```rust
pub struct AuthenticationRequest {
    pub username: String,
    pub secret: SecretString,
}
```

---

# 19. Authenticated Principal

```rust
pub struct AuthenticatedPrincipal {
    pub user_id: UserId,

    pub authentication_method: AuthenticationMethod,

    pub authenticated_at: DateTime<Utc>,

    pub assurance: AuthenticationAssurance,
}
```

---

# 20. Future Identity Providers

The same interface can support:

```rust
pub enum AuthenticationMethod {
    LocalPassword,
    Oidc,
    Saml,
    Google,
    MicrosoftEntra,
    ApiKey,
    ServiceIdentity,
}
```

Project permissions do not change when authentication provider changes.

---

# Part V — Session Security

# 21. Session

```rust
pub struct Session {
    pub id: SessionId,

    pub user_id: UserId,

    pub organization_id: OrganizationId,

    pub created_at: DateTime<Utc>,
    pub expires_at: DateTime<Utc>,

    pub last_activity_at: DateTime<Utc>,

    pub status: SessionStatus,
}
```

---

# 22. Session Status

```rust
pub enum SessionStatus {
    Active,
    Expired,
    Revoked,
}
```

---

# 23. Session Tokens

Session tokens SHOULD be:

```text
random
unpredictable
short-lived
revocable
```

Browser deployments SHOULD use secure cookie practices.

API deployments may use bearer tokens or signed access tokens with server-side revocation/refresh policy.

---

# 24. Session Memory vs Security Session

These are distinct concepts.

```text
Security Session
    = authentication lifecycle

Conversation Session
    = AI interaction/memory lifecycle
```

They may reference each other but MUST NOT be conflated.

---

# Part VI — Project Workspace

# 25. Project

```rust
pub struct Project {
    pub id: ProjectId,

    pub organization_id: OrganizationId,

    pub slug: String,

    pub name: String,

    pub description: Option<String>,

    pub status: ProjectStatus,

    pub security_classification: SecurityClassification,

    pub created_by: UserId,

    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}
```

---

# 26. Project Status

```rust
pub enum ProjectStatus {
    Active,
    ReadOnly,
    Archived,
}
```

---

# 27. Workspace

Workspace is the effective operational context surrounding a Project.

```rust
pub struct Workspace {
    pub organization: OrganizationSummary,
    pub project: Project,

    pub membership: ProjectMembership,

    pub capabilities: EffectivePermissions,

    pub active_artifact: Option<UsdmUri>,
    pub session_context: Option<SessionContextReference>,
}
```

---

# 28. Project Membership

```rust
pub struct ProjectMembership {
    pub project_id: ProjectId,
    pub user_id: UserId,

    pub role_id: RoleId,

    pub granted_by: UserId,

    pub created_at: DateTime<Utc>,
}
```

---

# 29. Project Roles

Initial roles SHOULD include:

```text
Project Owner
Project Administrator
Editor
Contributor
Reviewer
Viewer
```

---

# 30. Role Definition

```rust
pub struct RoleDefinition {
    pub id: RoleId,

    pub name: String,

    pub permissions: HashSet<Permission>,
}
```

---

# Part VII — Permission Model

# 31. Permissions

Permissions should describe operations rather than UI screens.

Representative permissions:

```text
project.view
project.manage

repository.read
repository.upload
repository.modify
repository.delete

artifact.view
artifact.create
artifact.edit
artifact.comment
artifact.approve
artifact.freeze
artifact.productionalize
artifact.submit
artifact.publish

knowledge.search
knowledge.manage

memory.read
memory.write
memory.promote

agent.execute
swarm.execute

capability.invoke.read
capability.invoke.generate
capability.invoke.external

mcp.external.use

security.audit.view
security.manage
```

---

# 32. Permission Type

```rust
pub struct Permission(pub String);
```

String namespaces allow the permission system to evolve without constantly expanding an enum.

---

# 33. Effective Permission

Effective permission is derived from:

```text
organization status
organization role
project membership
project role
resource ACL if present
resource classification
operation policy
session state
agent delegation
```

---

# 34. Authorization Service

```rust
#[async_trait]
pub trait AuthorizationService: Send + Sync {
    async fn authorize(
        &self,
        request: AuthorizationRequest,
    ) -> Result<AuthorizationDecision, AuthorizationError>;
}
```

---

# 35. Authorization Request

```rust
pub struct AuthorizationRequest {
    pub access: AccessContext,

    pub action: Permission,

    pub resource: ResourceReference,

    pub context: AuthorizationContext,
}
```

---

# 36. Authorization Decision

```rust
pub struct AuthorizationDecision {
    pub allowed: bool,

    pub reason_code: AuthorizationReason,

    pub applied_policies: Vec<PolicyId>,
}
```

---

# 37. Default Deny

Authorization MUST follow:

```text
deny unless explicitly allowed
```

for protected resources.

---

# Part VIII — AccessContext

# 38. AccessContext

`AccessContext` is the portable security envelope used throughout BrahmiOS.

```rust
pub struct AccessContext {
    pub principal: PrincipalReference,

    pub user_id: UserId,

    pub organization_id: OrganizationId,

    pub project_id: Option<ProjectId>,

    pub session_id: Option<SessionId>,

    pub delegated_execution: Option<DelegatedExecution>,

    pub effective_permissions: PermissionSet,

    pub security_attributes: SecurityAttributes,
}
```

---

# 39. Delegated Execution

Agent execution adds:

```rust
pub struct DelegatedExecution {
    pub task_id: TaskId,

    pub agent_id: Option<AgentId>,

    pub node_id: Option<TaskNodeId>,

    pub delegated_by: UserId,
}
```

---

# 40. Security Attributes

```rust
pub struct SecurityAttributes {
    pub clearance: Option<SecurityClassification>,

    pub network_zone: Option<String>,

    pub authentication_assurance: AuthenticationAssurance,
}
```

---

# 41. AccessContext Propagation

The AccessContext MUST propagate across:

```text
API
Workspace
Repository
Knowledge
Memory
Agent
Capability Gateway
MCP
Artifact Studio
Generation
```

Internal service calls MUST NOT silently drop tenant/project scope.

---

# Part IX — Resource Security

# 42. ResourceReference

```rust
pub enum ResourceReference {
    Organization(OrganizationId),
    Project(ProjectId),
    Usdm(UsdmUri),
    Artifact(UsdmUri),
    Representation(RepresentationId),
    KnowledgeObject(UsdmUri),
    Memory(MemoryId),
    Capability(CapabilityId),
    Workflow(WorkflowId),
}
```

---

# 43. Resource Ownership

Every persistent project resource MUST be resolvable to:

```text
organization_id
project_id
```

except explicitly organization-global resources.

---

# 44. Resource ACL

Most access should come from project roles.

Optional ACLs can handle exceptions.

```rust
pub struct ResourceAcl {
    pub resource: ResourceReference,

    pub entries: Vec<AclEntry>,
}
```

ACLs SHOULD NOT become the default for every object because this creates maintenance complexity.

---

# 45. ACL Entry

```rust
pub struct AclEntry {
    pub subject: SecuritySubject,

    pub permissions: PermissionSet,

    pub effect: AclEffect,
}
```

---

# 46. Security Classification

```rust
pub enum SecurityClassification {
    Public,
    Internal,
    Confidential,
    Restricted,
}
```

Organizations MAY define additional classifications later.

---

# 47. Classification Inheritance

Default:

```text
Organization Default
      ↓
Project
      ↓
Resource
```

Resource-level overrides are allowed when policy permits.

---

# Part X — Repository Architecture

# 48. Repository Is Not the Filesystem

BrahmiOS Repository consists of multiple layers:

```text
Repository
│
├── Namespace / Metadata
├── Physical Object Storage
├── USDM Objects
├── Artifact Versions
├── Events / Lineage
├── Search Indexes
└── Representations
```

---

# 49. Repository Service

```rust
#[async_trait]
pub trait RepositoryService: Send + Sync {
    async fn put(
        &self,
        request: PutObjectRequest,
    ) -> Result<RepositoryObject, RepositoryError>;

    async fn get(
        &self,
        request: GetObjectRequest,
    ) -> Result<RepositoryObject, RepositoryError>;

    async fn list(
        &self,
        request: ListObjectsRequest,
    ) -> Result<Vec<RepositoryObjectSummary>, RepositoryError>;

    async fn create_version(
        &self,
        request: CreateRepositoryVersionRequest,
    ) -> Result<RepositoryVersion, RepositoryError>;

    async fn delete(
        &self,
        request: DeleteObjectRequest,
    ) -> Result<(), RepositoryError>;
}
```

---

# 50. Repository Object

```rust
pub struct RepositoryObject {
    pub id: RepositoryObjectId,

    pub organization_id: OrganizationId,
    pub project_id: ProjectId,

    pub usdm_uri: UsdmUri,

    pub object_type: RepositoryObjectType,

    pub current_version: RepositoryVersionId,

    pub metadata: RepositoryMetadata,

    pub security: ResourceSecurity,

    pub created_at: DateTime<Utc>,
}
```

---

# 51. Repository Object Types

```rust
pub enum RepositoryObjectType {
    SourceUpload,
    Artifact,
    MediaAsset,
    Dataset,
    ModelAsset,
    ReusableComponent,
    ExportPackage,
    Custom(String),
}
```

---

# Part XI — Stable URI Namespace

# 52. Stable URI Requirement

All semantic resources require stable URIs.

Example:

```text
usdm://org-001/project-001/document/01J...
```

Human-readable names MAY be maintained separately.

---

# 53. URI Properties

Stable URIs MUST NOT depend on:

```text
filename
filesystem directory
display title
user-visible folder
storage provider
```

---

# 54. URI Resolver

```rust
#[async_trait]
pub trait UriResolver: Send + Sync {
    async fn resolve(
        &self,
        access: AccessContext,
        uri: &UsdmUri,
    ) -> Result<ResolvedResource, RepositoryError>;
}
```

Resolution includes authorization.

---

# 55. Friendly Paths

The UI may display:

```text
/DOT/GDOT/Proposals/Executive Proposal
```

but this is a navigational alias, not canonical identity.

---

# Part XII — Physical Object Storage

# 56. Object Store

Physical bytes are managed through an ObjectStore abstraction.

```rust
#[async_trait]
pub trait ObjectStore: Send + Sync {
    async fn put(
        &self,
        stream: ByteStream,
        options: PutOptions,
    ) -> Result<StorageObject, StorageError>;

    async fn get(
        &self,
        reference: &StorageReference,
    ) -> Result<ByteStream, StorageError>;

    async fn delete(
        &self,
        reference: &StorageReference,
    ) -> Result<(), StorageError>;
}
```

---

# 57. Initial On-Prem Storage

For the first local deployment, physical storage MAY use:

```text
local filesystem
```

behind the ObjectStore interface.

Recommended evolution:

```text
Filesystem → MinIO/S3-compatible → Cloud Object Store
```

without changing repository semantics.

---

# 58. Storage Layout

A possible internal physical layout:

```text
data/
└── objects/
    └── sha256/
        ├── ab/
        │   └── abcdef...
        └── ...
```

The physical path is implementation detail.

---

# 59. Content Addressing

Stored blobs SHOULD be hashed.

```rust
pub struct ContentDigest {
    pub algorithm: DigestAlgorithm,
    pub value: String,
}
```

Recommended:

```text
SHA-256
```

---

# 60. Benefits of Content Hashing

Content hashing supports:

```text
integrity
deduplication
cache keys
immutable version identity
backup verification
tamper detection
```

---

# Part XIII — Deduplication

# 61. Physical Deduplication

If two uploads have identical bytes:

```text
Blob A SHA-256 = X
Blob B SHA-256 = X
```

BrahmiOS MAY store the bytes once.

---

# 62. Semantic Deduplication

Physical equality does not imply semantic equality.

The same PDF uploaded into:

```text
Project A
Project B
```

may require distinct Repository Objects and authorization scopes while sharing the same physical blob.

---

# 63. Reference Count

Object storage deletion SHOULD account for references.

```rust
pub struct BlobReference {
    pub digest: ContentDigest,
    pub reference_count: u64,
}
```

---

# Part XIV — Upload & Ingestion

# 64. Upload Pipeline

```text
Upload
  ↓
Authentication
  ↓
Project Authorization
  ↓
Stream to Quarantine/Staging
  ↓
Checksum
  ↓
Security Validation
  ↓
Repository Object
  ↓
Universal Parser
  ↓
USDM
  ↓
Search Indexes
  ↓
Ready
```

---

# 65. Upload Request

```rust
pub struct UploadRequest {
    pub access: AccessContext,

    pub project_id: ProjectId,

    pub filename: String,

    pub mime_type: Option<String>,

    pub stream: ByteStream,

    pub metadata: UploadMetadata,
}
```

---

# 66. Upload Security

Uploads SHOULD validate:

```text
declared MIME type
detected file type
file size
supported format
archive safety
malware policy where deployed
parser sandbox policy
```

File extension alone MUST NOT be trusted.

---

# 67. Ingestion Status

```rust
pub enum IngestionStatus {
    Uploaded,
    Validating,
    Parsing,
    Indexing,
    Ready,
    PartiallyReady,
    Failed,
    Quarantined,
}
```

---

# 68. Partial Readiness

A large video may become usable incrementally.

Example:

```text
metadata ready
transcript ready
keyframes ready
object localization pending
```

Repository status should expose component readiness rather than block the entire object.

---

# Part XV — Repository Metadata

# 69. Repository Metadata

```rust
pub struct RepositoryMetadata {
    pub original_filename: Option<String>,

    pub media_type: String,

    pub size_bytes: u64,

    pub digest: ContentDigest,

    pub source: RepositorySource,

    pub tags: Vec<SemanticTag>,

    pub custom: serde_json::Value,
}
```

---

# 70. Repository Source

```rust
pub enum RepositorySource {
    Upload,
    Generated,
    Imported,
    ExternalConnector,
    Derived,
}
```

---

# 71. Metadata Separation

Do not push internal repository metadata into LLM context by default.

For example:

```text
storage path
database row ID
checksum
internal queue ID
```

normally provide no semantic value.

---

# Part XVI — Versioning

# 72. Immutable Versions

Repository versions are immutable snapshots.

```rust
pub struct RepositoryVersion {
    pub id: RepositoryVersionId,

    pub object_id: RepositoryObjectId,

    pub sequence: u64,

    pub parent: Option<RepositoryVersionId>,

    pub content: Option<StorageReference>,

    pub semantic_root: UsdmUri,

    pub created_by: ActorReference,

    pub created_at: DateTime<Utc>,
}
```

---

# 73. Source Upload Versioning

If a user uploads a revised file:

```text
proposal_v2.pptx
```

BrahmiOS may:

```text
create a new version of existing object
```

or:

```text
create a new object
```

depending on explicit user intent or version-resolution policy.

The system SHOULD NOT infer destructive replacement solely from filename similarity.

---

# 74. Artifact Versioning

Artifact Studio owns semantic edit versions.

Repository stores resulting representations and version references.

These two layers cooperate but are not identical.

---

# Part XVII — Events & Lineage

# 75. Repository Events

Representative Events:

```text
Uploaded
Parsed
Generated
Edited
Frozen
Productionalized
Submitted
Published
Exported
Archived
Deleted
Restored
```

---

# 76. Lineage

Repository operations SHOULD preserve USDM lineage.

Example:

```text
GDOT Executive Deck v7
    DERIVED_FROM → GDOT Proposal v4
    REUSES → Drone Architecture Diagram
    SUPPORTED_BY → Drone Spec KO
```

---

# 77. Historical Integrity

Submitted artifacts remain retrievable even if source Knowledge Objects later change.

The lineage points to the version that was used at generation/submission time.

---

# Part XVIII — Folder & Collection Semantics

# 78. Avoid Making Folders Canonical

Folders are useful for human navigation but insufficient for semantic organization.

An object may logically participate in:

```text
DOT
Drone
Proposal
Architecture
Production
```

simultaneously.

---

# 79. Collections

BrahmiOS SHOULD support logical Collections.

```rust
pub struct Collection {
    pub id: CollectionId,

    pub project_id: ProjectId,

    pub name: String,

    pub members: Vec<UsdmUri>,
}
```

---

# 80. Tags

Semantic Tags provide orthogonal organization.

Collections and Tags should reduce pressure to build complex nested folder structures.

---

# Part XIX — Repository Search Security

# 81. Authorization Before Retrieval

Knowledge retrieval MUST restrict candidate data to authorized scope before semantic ranking.

Preferred:

```text
AccessContext
   ↓
Project / Security Filter
   ↓
Metadata Filter
   ↓
Vector / Keyword / Graph Retrieval
```

Not:

```text
search everything
   ↓
remove unauthorized results later
```

---

# 82. Qdrant Security Filter

Vector payloads SHOULD carry enough scope metadata to enforce:

```text
organization_id
project_id
security classification
resource status
```

before similarity scoring.

---

# 83. SearchDocument Security

SearchDocument must retain its source security scope.

Search indexing MUST NOT flatten resources into a globally accessible corpus.

---

# Part XX — Memory Security

# 84. Memory Scope

Memory records require scope.

```rust
pub enum MemoryScope {
    Session(SessionId),
    User(UserId),
    Project(ProjectId),
    Organization(OrganizationId),
}
```

---

# 85. Memory Authorization

Project memory cannot be retrieved outside authorized project context.

User-specific memory SHOULD NOT automatically become organization-shared memory.

---

# 86. Memory Promotion

Promotion from:

```text
session → user
session → project
project → organization
```

requires explicit policy and provenance.

---

# Part XXI — Agent & Swarm Security

# 87. Delegated Authority

Agent execution inherits the user's authorized project scope.

```text
User Permission
      ∩
Agent Capability Allowlist
      ∩
Task Policy
      =
Effective Agent Authority
```

---

# 88. No Privilege Amplification

If a user cannot:

```text
publish artifact
```

their agent cannot publish it for them.

---

# 89. Agent Resource Isolation

A swarm node should receive only the resources required for its task.

The Coordinator does not grant broad project access merely because a swarm is complex.

---

# 90. Cross-Agent Leakage

Structured handoffs MUST retain security labels.

An agent result derived from Restricted content cannot be passed to an agent lacking access merely because it has been summarized.

---

# Part XXII — Capability Gateway Security

# 91. Capability Authorization

Every capability invocation is checked against:

```text
AccessContext
Agent Identity
Task
Capability
Operation
Resource
Risk Class
```

---

# 92. Side-Effect Capabilities

Capabilities such as:

```text
publish
submit
send
deploy
delete
external upload
```

SHOULD receive stronger policy checks.

---

# 93. Capability Tokens

Future distributed deployments MAY issue short-lived scoped capability tokens.

Example scope:

```json
{
  "task_id": "task-991",
  "agent_id": "proposal-agent",
  "project_id": "P-DOT-001",
  "capabilities": [
    "knowledge.search",
    "repository.read"
  ],
  "expires_at": "2026-08-10T17:15:00Z"
}
```

---

# Part XXIII — MCP Security

# 94. MCP Is Not Trusted by Default

An MCP server is an integration endpoint.

Its availability does not imply that every user or agent may invoke it.

---

# 95. MCP Server Registry

```rust
pub struct SecuredMcpServer {
    pub config: McpServerConfig,

    pub trust_level: McpTrustLevel,

    pub allowed_organizations: Vec<OrganizationId>,

    pub capability_policy: CapabilityPolicyId,
}
```

---

# 96. MCP Trust Level

```rust
pub enum McpTrustLevel {
    Internal,
    ApprovedExternal,
    RestrictedExternal,
    Untrusted,
}
```

---

# 97. MCP Output Is Untrusted Content

Tool output may contain malicious or misleading instructions.

MCP output MUST NOT be interpreted as system policy.

---

# 98. External MCP Data Egress

Before sending project content to an external MCP server, policy MUST determine whether that data is permitted to leave the local environment.

---

# Part XXIV — Model & Generation Security

# 99. Model Locality Policy

```rust
pub enum LocalityPolicy {
    LocalOnly,
    LocalPreferred,
    CloudAllowed,
    CloudRequired,
}
```

---

# 100. Data Egress Decision

External model invocation evaluates:

```text
organization policy
project classification
resource classification
model provider
requested modality
user permission
```

---

# 101. Generation Provenance

Generated content SHOULD retain:

```text
provider
model
version
timestamp
source artifact references
task/agent reference
```

---

# Part XXV — Secrets

# 102. Secrets Must Not Live in Prompts

Credentials for:

```text
MCP
cloud APIs
databases
model providers
connectors
```

MUST NOT be inserted into LLM prompts.

---

# 103. Secret Store Interface

```rust
#[async_trait]
pub trait SecretStore: Send + Sync {
    async fn get(
        &self,
        key: &SecretKey,
    ) -> Result<SecretValue, SecretError>;
}
```

---

# 104. Initial Secret Storage

For local v1:

```text
environment variables
protected local configuration
OS credential store
```

may be used.

Longer-term deployments SHOULD use a dedicated secrets manager.

---

# Part XXVI — Encryption

# 105. Encryption in Transit

Network service communication SHOULD use TLS when traffic leaves process-local boundaries.

---

# 106. Encryption at Rest

Sensitive production deployments SHOULD encrypt:

```text
object storage
database volumes
backup media
credential stores
```

At-rest encryption may initially rely on host/filesystem encryption for the single-node demo.

---

# 107. Key Separation

Encryption keys SHOULD remain separate from encrypted data.

---

# Part XXVII — Audit

# 108. Audit Event

```rust
pub struct AuditEvent {
    pub id: AuditEventId,

    pub timestamp: DateTime<Utc>,

    pub actor: ActorReference,

    pub organization_id: OrganizationId,

    pub project_id: Option<ProjectId>,

    pub action: String,

    pub resource: Option<ResourceReference>,

    pub outcome: AuditOutcome,

    pub correlation_id: Option<String>,

    pub metadata: serde_json::Value,
}
```

---

# 109. Audited Actions

At minimum audit:

```text
login success/failure
logout/revocation
project membership changes
role changes
uploads
downloads/exports
deletions
artifact freeze
productionalize
submission/publish
memory promotion
external model use
external MCP use
capability denial
administrative security changes
```

---

# 110. Agent Audit

Agent actions identify:

```text
delegating user
task
agent
node
capability
resource
outcome
```

This makes automated activity attributable.

---

# 111. Audit vs Application Logs

Audit logs are security/business records.

Application logs are operational diagnostics.

They SHOULD NOT be treated as the same stream.

---

# Part XXVIII — Security Events

# 112. Security Event Types

Examples:

```text
RepeatedLoginFailure
AccountLocked
UnauthorizedAccessAttempt
ExternalEgressDenied
McpInvocationDenied
RestrictedResourceAccess
IntegrityFailure
SuspiciousUpload
```

---

# 113. Security Event Handling

Version 1 may record and surface events.

Later deployments may integrate:

```text
SIEM
SOC tooling
alerting
webhooks
```

---

# Part XXIX — Deletion, Retention & Legal Integrity

# 114. Soft Delete

Default user deletion SHOULD be logical.

```rust
pub enum ResourceState {
    Active,
    Deleted,
    Purged,
}
```

---

# 115. Purge

Physical purge occurs only when:

```text
retention allows
no immutable/frozen dependency requires it
reference count permits
policy permits
```

---

# 116. Frozen Artifact Protection

A source used by a frozen/submitted artifact may require retention even if removed from normal project navigation.

---

# 117. Retention Policy

```rust
pub struct RetentionPolicy {
    pub id: RetentionPolicyId,

    pub deleted_resource_days: Option<u32>,

    pub audit_days: Option<u32>,

    pub preserve_frozen_artifacts: bool,

    pub preserve_submitted_artifacts: bool,
}
```

---

# Part XXX — Backup & Recovery

# 118. Backup Scope

Backups must account for coordinated state across:

```text
PostgreSQL
Object Store
Qdrant
configuration
secrets metadata where appropriate
```

---

# 119. Source of Truth

Search indexes such as Qdrant SHOULD be rebuildable from durable repository/USDM data where practical.

This reduces backup coupling.

---

# 120. Backup Manifest

```rust
pub struct BackupManifest {
    pub backup_id: BackupId,

    pub created_at: DateTime<Utc>,

    pub database_snapshot: String,

    pub object_store_snapshot: String,

    pub index_snapshot: Option<String>,

    pub schema_version: String,

    pub checksums: Vec<ContentDigest>,
}
```

---

# 121. Recovery Validation

Recovery is not complete until:

```text
repository metadata resolves
blobs verify
USDM links resolve
permissions work
critical indexes rebuild/restore
```

---

# Part XXXI — Export & Portability

# 122. Project Export

An organization may export a Project as a portable package.

Potential contents:

```text
repository manifest
USDM objects
artifact versions
source files
generated representations
lineage
events
tags
optional memory
```

Security-sensitive secrets are excluded.

---

# 123. Export Manifest

```rust
pub struct ProjectExportManifest {
    pub project_id: ProjectId,

    pub schema_version: String,

    pub exported_at: DateTime<Utc>,

    pub objects: Vec<ExportObjectEntry>,

    pub relationships: Vec<ExportRelationshipEntry>,

    pub checksums: Vec<ContentDigest>,
}
```

---

# 124. Import

Import MUST remap tenant-local identifiers safely while preserving semantic lineage.

Stable external identifiers may be retained as provenance.

---

# Part XXXII — Repository Integrity

# 125. Integrity Verification

Repository integrity checks should verify:

```text
metadata → blob exists
blob → checksum matches
version → semantic root resolves
artifact representation → storage exists
lineage target → valid or explicitly unresolved
```

---

# 126. Orphan Detection

Background maintenance MAY detect:

```text
orphan blobs
orphan metadata
broken lineage
stale index records
unreferenced representations
```

---

# Part XXXIII — Workspace Collaboration

# 127. Workspace Presence

Later versions may expose:

```text
who is currently in project
who is editing artifact
active artifact
cursor/presence
```

Presence is ephemeral and does not belong in durable USDM.

---

# 128. Comments & Review

Artifact comments follow Artifact Studio authorization.

A Viewer may not necessarily be a Reviewer.

---

# 129. Share Links

Version 1 SHOULD avoid anonymous public share links unless explicitly required.

If introduced later, share links must be:

```text
scoped
revocable
expiring
auditable
```

---

# Part XXXIV — Administrative Operations

# 130. Organization Administration

Administrators may:

```text
create/disable users
manage membership
create/archive projects
assign project owners
view audit
configure external AI policy
configure MCP policy
```

---

# 131. Project Administration

Project owners/admins may:

```text
manage project members
manage roles
manage collections
manage project settings
manage reusable components
manage production artifacts
```

---

# 132. Bootstrap Administration

For the five-week/demo implementation, CLI/admin scripts may manage:

```text
organizations.csv
organization_users.csv
password initialization
project creation
role assignment
```

A full enterprise administration UI is not required to preserve the architecture.

---

# Part XXXV — Workspace Service Interfaces

# 133. WorkspaceService

```rust
#[async_trait]
pub trait WorkspaceService: Send + Sync {
    async fn get_workspace(
        &self,
        access: AccessContext,
        project_id: ProjectId,
    ) -> Result<Workspace, WorkspaceError>;

    async fn list_projects(
        &self,
        access: AccessContext,
    ) -> Result<Vec<ProjectSummary>, WorkspaceError>;

    async fn create_project(
        &self,
        request: CreateProjectRequest,
    ) -> Result<Project, WorkspaceError>;

    async fn add_member(
        &self,
        request: AddProjectMemberRequest,
    ) -> Result<ProjectMembership, WorkspaceError>;

    async fn remove_member(
        &self,
        request: RemoveProjectMemberRequest,
    ) -> Result<(), WorkspaceError>;
}
```

---

# 134. Create Project Request

```rust
pub struct CreateProjectRequest {
    pub access: AccessContext,

    pub organization_id: OrganizationId,

    pub name: String,

    pub slug: String,

    pub description: Option<String>,

    pub security_classification: SecurityClassification,
}
```

---

# Part XXXVI — Repository API Examples

# 135. Upload Example

```json
{
  "project_id": "P-DOT-001",
  "filename": "GDOT_Proposal_v4.pptx",
  "classification": "Confidential",
  "tags": [
    "proposal",
    "DOT",
    "GDOT"
  ]
}
```

The actual binary content is streamed separately.

---

# 136. Repository Response

```json
{
  "repository_object_id": "repo-01JXYZ",
  "usdm_uri": "usdm://org-001/P-DOT-001/presentation/01JXYZ",
  "version": "v1",
  "ingestion_status": "Parsing",
  "digest": {
    "algorithm": "sha256",
    "value": "..."
  }
}
```

---

# 137. Authorization Example

```json
{
  "user_id": "user-001",
  "organization_id": "org-001",
  "project_id": "P-DOT-001",
  "action": "artifact.freeze",
  "resource": "usdm://org-001/P-DOT-001/artifact/gdot-exec-v7"
}
```

Response:

```json
{
  "allowed": true,
  "reason_code": "ProjectRolePermission",
  "applied_policies": [
    "project-editor-policy",
    "artifact-lifecycle-policy"
  ]
}
```

---

# Part XXXVII — Database Responsibilities

# 138. PostgreSQL

PostgreSQL SHOULD own durable structured platform state such as:

```text
organizations
users
memberships
projects
roles
permissions
sessions
repository objects
repository versions
artifact metadata
events
lineage metadata
audit records
security policy
```

---

# 139. Qdrant

Qdrant SHOULD own retrieval indexes, not authoritative authorization state.

Payloads contain security scope for filtering, but PostgreSQL remains the durable source of access policy.

---

# 140. Object Storage

Object storage owns immutable bytes:

```text
uploads
images
video
audio
rendered files
model assets
```

---

# 141. Graph Storage

If a dedicated graph database is later adopted, authorization still remains anchored to organization/project ownership and policy.

Graph traversal MUST not bypass resource security.

---

# Part XXXVIII — Rust Implementation Layout

# 142. Recommended Crates

```text
crates/
├── identity/
│   ├── user.rs
│   ├── principal.rs
│   ├── authentication.rs
│   ├── local_password.rs
│   └── session.rs
│
├── workspace/
│   ├── organization.rs
│   ├── project.rs
│   ├── membership.rs
│   ├── workspace.rs
│   └── service.rs
│
├── authorization/
│   ├── permission.rs
│   ├── role.rs
│   ├── policy.rs
│   ├── access_context.rs
│   ├── acl.rs
│   └── service.rs
│
├── repository/
│   ├── object.rs
│   ├── version.rs
│   ├── metadata.rs
│   ├── upload.rs
│   ├── collections.rs
│   ├── service.rs
│   └── integrity.rs
│
├── object-store/
│   ├── store.rs
│   ├── filesystem.rs
│   ├── s3.rs
│   ├── digest.rs
│   └── cache.rs
│
├── audit/
│   ├── event.rs
│   ├── writer.rs
│   └── query.rs
│
├── security/
│   ├── classification.rs
│   ├── secrets.rs
│   ├── retention.rs
│   ├── egress.rs
│   └── events.rs
│
└── repository-mcp/
    ├── server.rs
    ├── tools.rs
    └── schemas.rs
```

---

# Part XXXIX — End-to-End Examples

# 143. Login and Open Project

```text
User enters credentials
        ↓
Local Authentication Provider
        ↓
Authenticated Principal
        ↓
Session created
        ↓
Organization memberships loaded
        ↓
User selects Project
        ↓
Project membership / role resolved
        ↓
AccessContext built
        ↓
Workspace returned
```

---

# 144. Upload a PDF

```text
User
 ↓
repository.upload permission
 ↓
stream PDF
 ↓
validate / checksum
 ↓
object store
 ↓
Repository Object
 ↓
USDM ingestion
 ↓
SearchDocument indexing
 ↓
Ready
```

---

# 145. Search a Project

```text
User Query
   ↓
AccessContext
   ↓
Knowledge Retrieval
   ↓
organization/project filters
   ↓
metadata filters
   ↓
Qdrant / lexical / graph
   ↓
authorized evidence only
```

---

# 146. Agent Uses Repository

```text
User asks:
"Create an executive deck from the latest GDOT proposal."

Task Router
   ↓
Agent/Swarm
   ↓
Delegated AccessContext
   ↓
Capability Gateway
   ↓
Repository MCP
   ↓
authorization
   ↓
latest authorized proposal
```

The agent does not receive unrestricted repository access.

---

# 147. Cross-Project Denial

User belongs to:

```text
Project A
```

but not:

```text
Project B
```

A semantic search for content that happens to match Project B MUST not reveal:

```text
title
snippet
embedding match
existence
metadata
```

unless policy explicitly permits cross-project discovery.

---

# 148. Freeze and Submit

```text
Editor completes artifact
      ↓
artifact.freeze permission
      ↓
validation
      ↓
immutable frozen version
      ↓
Reviewer/authorized user
      ↓
artifact.submit permission
      ↓
Submitted Event
      ↓
audit event
```

---

# Part XL — Threat Model

# 149. Primary Threat Classes

The architecture should explicitly account for:

```text
credential theft
cross-tenant access
cross-project leakage
broken authorization
malicious uploads
parser exploitation
prompt injection
MCP tool abuse
agent privilege amplification
data exfiltration to cloud models
secret leakage
tampered artifacts
unauthorized publication
audit manipulation
```

---

# 150. Cross-Tenant Leakage

Mitigations:

```text
organization scope in every resource
AccessContext propagation
database query scoping
vector metadata pre-filtering
object-store indirection
authorization tests
```

---

# 151. Prompt Injection

Mitigations:

```text
retrieved content marked untrusted
capability access outside prompt
tool outputs treated as data
system policy isolated
side effects separately authorized
```

---

# 152. Malicious File

Mitigations:

```text
file-type detection
size limits
staging/quarantine
parser process isolation where practical
archive limits
no execution of embedded content
```

---

# 153. Agent Exfiltration

Mitigations:

```text
LocalityPolicy
Capability Gateway
external egress policy
resource classification
audited external calls
```

---

# Part XLI — Testing Requirements

# 154. Authorization Tests

Every protected service SHOULD have tests for:

```text
allowed user
denied user
wrong organization
wrong project
disabled user
revoked session
agent delegation
classification denial
```

---

# 155. Repository Integrity Tests

Test:

```text
checksum
dedup
version immutability
soft delete
restore
purge protection
broken blob detection
```

---

# 156. Search Isolation Tests

Create identical semantic content in two projects.

Verify a user authorized for only one project cannot discover the other through:

```text
vector search
keyword search
entity search
graph traversal
lineage
memory
```

---

# 157. Agent Security Tests

Verify:

```text
agent cannot invoke hidden capability
agent cannot exceed user permission
agent cannot access another project
agent cannot convert untrusted text into authorization
```

---

# Part XLII — Conformance Requirements

# 158. Workspace Requirements

A conforming implementation MUST:

1. support organizations;
2. support users;
3. support organization membership;
4. support projects;
5. support project membership;
6. provide project-scoped AccessContext;
7. enforce authorization server-side.

---

# 159. Authentication Requirements

A conforming v1 implementation MUST:

1. support local authentication;
2. hash passwords using a modern password hashing algorithm;
3. keep credentials separate from organization-user CSV mapping;
4. support session revocation;
5. abstract authentication provider for future SSO.

---

# 160. Repository Requirements

A conforming implementation MUST:

1. separate semantic identity from filesystem path;
2. use stable URIs;
3. preserve immutable versions;
4. support content integrity hashes;
5. maintain organization/project ownership;
6. preserve lineage;
7. support generated and uploaded content;
8. enforce authorization before content retrieval.

---

# 161. Security Requirements

A conforming implementation MUST:

1. default deny protected operations;
2. propagate AccessContext;
3. prevent agent privilege amplification;
4. capability-gate MCP access;
5. enforce search scope before semantic ranking;
6. protect credentials/secrets from prompts;
7. record critical audit events;
8. preserve frozen/submitted historical integrity.

---

# 162. On-Prem Requirements

The initial deployment MUST be capable of operating without external identity or cloud storage dependencies.

External AI/MCP access, if enabled, must be explicit and policy-controlled.

---

# Part XLIII — Architecture Decisions

# 163. ADR-WRS-001 — Organization Is the Tenant Boundary

**Decision:** Every project belongs to exactly one organization.

**Reason:** This provides a stable authorization, policy, and data ownership boundary.

---

# 164. ADR-WRS-002 — Project Is the Default Collaboration Boundary

**Decision:** Content access is primarily granted through project membership and role.

**Reason:** Per-object ACLs at scale create unnecessary maintenance complexity.

---

# 165. ADR-WRS-003 — Two CSV Files Are Bootstrap Inputs, Not the Final Identity Database

**Decision:** Retain the simple `organizations.csv` and `organization_users.csv` approach for initial setup while importing their data into structured platform state.

**Reason:** This preserves the rapid demo approach without hard-coding CSV semantics into the long-term architecture.

---

# 166. ADR-WRS-004 — Passwords Are Stored Separately

**Decision:** Password hashes do not live in the organization-user mapping CSV.

**Reason:** Identity mapping and credentials have different security lifecycles.

---

# 167. ADR-WRS-005 — Authentication Is Pluggable

**Decision:** Local password, OIDC, SAML, Google, and Entra can implement a common provider contract.

**Reason:** Future SSO should not require redesigning Workspace or Repository.

---

# 168. ADR-WRS-006 — Stable URI Is Independent of File Path

**Decision:** Canonical identity uses USDM URIs, not folders or filenames.

**Reason:** Files move, titles change, and objects are reused across artifacts.

---

# 169. ADR-WRS-007 — Blob Storage Is Content-Addressed and Immutable

**Decision:** Physical bytes are stored by digest where practical.

**Reason:** This provides integrity, deduplication, and reliable versioning.

---

# 170. ADR-WRS-008 — Physical Deduplication Does Not Collapse Semantic Objects

**Decision:** Identical bytes may share storage while retaining distinct project Repository Objects.

**Reason:** Security, provenance, and meaning differ even when bytes are identical.

---

# 171. ADR-WRS-009 — Folders Are Navigational, Not Semantic

**Decision:** Collections, Tags, Relationships, Events, and Lineage carry richer organization.

**Reason:** Strict folder trees cannot represent multi-dimensional reuse and dependency cleanly.

---

# 172. ADR-WRS-010 — Authorization Precedes Retrieval

**Decision:** Security filters are applied before vector similarity and graph traversal results are exposed.

**Reason:** Post-filtering can leak information and wastes retrieval resources.

---

# 173. ADR-WRS-011 — Agents Use Delegated Authority

**Decision:** Agent authority is the intersection of user permission, task policy, and capability allowlist.

**Reason:** AI must not become a privilege escalation path.

---

# 174. ADR-WRS-012 — MCP Availability Does Not Grant MCP Permission

**Decision:** MCP calls remain behind the Capability Gateway.

**Reason:** Protocol connectivity is not authorization.

---

# 175. ADR-WRS-013 — Qdrant Is Not the Authorization Source of Truth

**Decision:** Qdrant stores security filtering metadata, while durable access policy remains in PostgreSQL.

**Reason:** Retrieval indexes should remain rebuildable and not become the primary identity/policy database.

---

# 176. ADR-WRS-014 — Frozen and Submitted Artifacts Have Retention Protection

**Decision:** Historical artifacts and their required lineage cannot be silently purged.

**Reason:** BrahmiOS must preserve what was actually approved or delivered.

---

# 177. ADR-WRS-015 — Security Session and AI Memory Session Are Separate

**Decision:** Authentication state and conversational memory are distinct models.

**Reason:** Their lifecycles, privacy rules, and expiration semantics differ.

---

# Part XLIV — Initial On-Prem Deployment

# 178. Recommended v1 Topology

```text
┌──────────────────────────── BRAHMIOS HOST ─────────────────────────────┐
│                                                                       │
│  Web UI / Desktop                                                     │
│        │                                                              │
│        ▼                                                              │
│  Axum API                                                             │
│        │                                                              │
│  ┌─────┼───────────────────────────────────────────────────────────┐  │
│  │     ▼                                                           │  │
│  │ Identity / Session                                              │  │
│  │ Workspace / Authorization                                       │  │
│  │ Repository                                                      │  │
│  │ USDM                                                            │  │
│  │ Knowledge / Memory                                              │  │
│  │ Agent / Swarm                                                   │  │
│  │ Capability / MCP                                                │  │
│  │ Artifact Studio                                                 │  │
│  └─────┬───────────────────────────────────────────────────────────┘  │
│        │                                                              │
│  ┌─────┼─────────────────────┐                                        │
│  ▼     ▼                     ▼                                        │
│ PostgreSQL                Qdrant                              Filesystem│
│ structured state         retrieval                           object    │
│                                                             storage   │
│                                                                       │
│                     Local Model Runtime / GPU                         │
└───────────────────────────────────────────────────────────────────────┘
```

---

# 179. Initial Persistence

Recommended:

```text
PostgreSQL
    organizations
    users
    memberships
    projects
    roles
    sessions
    repository metadata
    versions
    events
    audit

Filesystem Object Store
    immutable source/generated bytes

Qdrant
    SearchDocument vectors and retrieval payloads
```

No Redis dependency is required for this architecture.

In-process Rust structures may manage short-lived state, with PostgreSQL used when durability or multi-process coordination becomes necessary.

---

# 180. Migration Path

```text
Single Host
   ↓
Separate Object Storage
   ↓
Separate Database
   ↓
Agent/GPU Workers
   ↓
Distributed Repository/Index Services
   ↓
Enterprise Identity
```

Stable service interfaces and URIs allow infrastructure evolution without changing project semantics.

---

# Part XLV — Consolidated Security Boundary

# 181. End-to-End Authorization

```text
                           Authenticated User
                                  │
                                  ▼
                              Session
                                  │
                                  ▼
                           AccessContext
                                  │
                 ┌────────────────┼─────────────────┐
                 ▼                ▼                 ▼
             Workspace        Repository        Knowledge
                 │                │                 │
                 └────────────────┼─────────────────┘
                                  ▼
                              Task Router
                                  │
                         Agent / Swarm?
                                  │
                                  ▼
                        Delegated AccessContext
                                  │
                                  ▼
                        Capability Gateway
                                  │
                         authorization again
                                  │
                                  ▼
                               MCP Host
                                  │
                                  ▼
                        MCP / Native Service
                                  │
                                  ▼
                              Resource
```

Authorization is not performed once at login and forgotten.

It is enforced at meaningful resource/capability boundaries.

---

# 182. Consolidated Repository Model

```text
                           PROJECT WORKSPACE
                                  │
                                  ▼
                         Repository Namespace
                                  │
              ┌───────────────────┼────────────────────┐
              ▼                   ▼                    ▼
        Repository Object      USDM Object          Artifact
              │                   │                    │
              │                   ├── Elements         ├── Composition
              │                   ├── Entities         ├── Versions
              │                   ├── Events           └── Representations
              │                   └── Lineage
              │
              ▼
        Repository Version
              │
              ▼
        Storage Reference
              │
              ▼
         Immutable Blob
```

Search and graph indexes are projections over this durable structure.

---

# 183. Conclusion

Workspace, Repository & Security provide the control plane that allows the rest of BrahmiOS to operate safely as one coherent AI project operating system.

Without this layer, the platform would merely contain:

```text
files
vectors
models
agents
```

with no durable answer to:

```text
who owns them
who can see them
who can change them
which project they belong to
which version is authoritative
where they came from
whether an agent may use them
whether data may leave the machine
what was actually submitted
```

The architecture therefore establishes:

> **Organization as the tenant boundary.**

> **Project Workspace as the default collaboration boundary.**

> **AccessContext as the security envelope carried through the platform.**

> **Stable USDM URIs as identity independent of physical storage.**

> **Repository Objects and immutable versions as the bridge between semantic knowledge and physical bytes.**

> **Project roles as the normal authorization mechanism, with ACLs reserved for exceptions.**

> **Authorization before retrieval so unauthorized content never becomes a candidate for semantic ranking.**

> **Delegated agent authority so AI cannot become a privilege escalation mechanism.**

> **Capability-gated MCP so tool connectivity never implies permission.**

> **Local authentication as an initial provider rather than a permanent architectural dependency.**

> **Frozen, production, and submitted artifacts as historically protected project records.**

Together with Volumes I–IV, this creates the complete path:

```text
Organization / User
        ↓
Project Workspace
        ↓
Repository
        ↓
USDM
        ↓
Knowledge & Memory
        ↓
Agent / Swarm / MCP
        ↓
Artifact Studio
        ↓
New Artifact
        ↓
Version / Lineage / Event
        ↓
Repository
```

BrahmiOS can therefore remain local-first and simple enough for an initial on-prem implementation while preserving the architectural boundaries required for enterprise identity, distributed deployment, cloud storage, large-scale collaboration, and governed multimodal AI.

---

# Appendix A — Requirement Families

```text
WRS-ORG-*        Organization
WRS-USER-*       User/membership
WRS-AUTHN-*      Authentication
WRS-SESSION-*    Security sessions
WRS-PROJECT-*    Project Workspace
WRS-AUTHZ-*      Authorization
WRS-ACCESS-*     AccessContext
WRS-REPO-*       Repository
WRS-URI-*        Stable URI
WRS-STORE-*      Object storage
WRS-VERSION-*    Versioning
WRS-INGEST-*     Upload/ingestion
WRS-SEARCH-*     Retrieval security
WRS-MEM-*        Memory security
WRS-AGENT-*      Agent delegation
WRS-MCP-*        MCP security
WRS-EGRESS-*     External data egress
WRS-SECRET-*     Secrets
WRS-CRYPT-*      Encryption
WRS-AUDIT-*      Audit
WRS-RETENTION-*  Retention/deletion
WRS-BACKUP-*     Backup/recovery
WRS-INTEGRITY-*  Repository integrity
```

---

# Appendix B — Example AccessContext

```json
{
  "principal": {
    "type": "User",
    "id": "user-001"
  },
  "user_id": "user-001",
  "organization_id": "org-001",
  "project_id": "P-DOT-001",
  "session_id": "session-9921",
  "effective_permissions": [
    "project.view",
    "repository.read",
    "repository.upload",
    "artifact.view",
    "artifact.create",
    "artifact.edit",
    "knowledge.search",
    "agent.execute"
  ],
  "security_attributes": {
    "clearance": "Confidential",
    "authentication_assurance": "Password"
  }
}
```

---

# Appendix C — Example Project Role

```json
{
  "id": "project-editor",
  "name": "Editor",
  "permissions": [
    "project.view",
    "repository.read",
    "repository.upload",
    "artifact.view",
    "artifact.create",
    "artifact.edit",
    "artifact.comment",
    "knowledge.search",
    "memory.read",
    "agent.execute",
    "swarm.execute"
  ]
}
```

---

# Appendix D — Example Repository Object

```json
{
  "id": "repo-01JXYZ",
  "organization_id": "org-001",
  "project_id": "P-DOT-001",
  "usdm_uri": "usdm://org-001/P-DOT-001/presentation/01JXYZ",
  "object_type": "SourceUpload",
  "current_version": "rv-4",
  "metadata": {
    "original_filename": "GDOT_Proposal_v4.pptx",
    "media_type": "application/vnd.openxmlformats-officedocument.presentationml.presentation",
    "size_bytes": 12888192,
    "digest": {
      "algorithm": "sha256",
      "value": "..."
    },
    "source": "Upload",
    "tags": [
      "DOT",
      "GDOT",
      "proposal"
    ]
  },
  "security": {
    "classification": "Confidential"
  }
}
```

---

# Appendix E — Example Delegated Agent Access

```json
{
  "user_id": "user-001",
  "organization_id": "org-001",
  "project_id": "P-DOT-001",
  "delegated_execution": {
    "task_id": "task-991",
    "agent_id": "technical-validator",
    "node_id": "node-3",
    "delegated_by": "user-001"
  },
  "effective_permissions": [
    "repository.read",
    "knowledge.search"
  ]
}
```

---

# Appendix F — Initial SQL Responsibility Sketch

```text
organizations
users
organization_memberships
local_credentials
sessions

projects
project_memberships
roles
role_permissions

repository_objects
repository_versions
storage_blobs
collections

artifact_records
artifact_versions

events
lineage_edges

audit_events
security_events
retention_policies
```

Exact relational schema is intentionally left to the implementation/database specification rather than hard-coded into this architectural volume.

---

**End of Volume V — Workspace, Repository & Security Specification v1.0**
