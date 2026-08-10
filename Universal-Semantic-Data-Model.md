# BrahmiOS
# Volume I — Universal Semantic Document Model (USDM)
## Specification Version 1.0

**Document Status:** Architecture Baseline / Engineering Specification  
**Platform:** BrahmiOS — Local-First Multimodal AI Project Operating System  
**Canonical Model:** USDM — Universal Semantic Document Model  
**Primary Implementation Language:** Rust  
**Specification Version:** 1.0  
**Date:** 2026-08-10

---

## Abstract

The Universal Semantic Document Model (USDM) defines the canonical representation of knowledge within BrahmiOS. It establishes a parser-independent, storage-independent, model-independent semantic contract for documents, presentations, spreadsheets, images, audio, video, generated artifacts, and future multimodal content.

USDM is founded on a simple but far-reaching principle:

> **Every meaningful knowledge asset is an Object. Every addressable structural part of an Object is an Element. Objects and Elements may have multiple Representations. Semantic meaning is expressed through Entities, Knowledge Objects, Semantic Tags, Relationships, Events, and Lineage. Search operates over derived SearchDocuments rather than arbitrary parser output.**

USDM is not a vector schema, file format, database schema, parser output, or LLM prompt format. It is the semantic ABI of BrahmiOS: the common contract used by ingestion, repository services, retrieval, memory, agents, MCP capabilities, artifact generation, collaboration, model training, evaluation, and future platform extensions.

Every source entering BrahmiOS is normalized into USDM. Every meaningful artifact produced by BrahmiOS returns to USDM with provenance, lineage, version, lifecycle, and event history. This creates a circular knowledge system in which enterprise content can be understood, transformed, generated, reused, audited, and continuously evolved.

---

## Normative Language

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** are used normatively.

A conforming BrahmiOS implementation MAY use different physical databases, parsers, AI models, storage engines, or programming languages for individual providers, but it MUST preserve the semantic behaviors and invariants established by this specification.

---

## Document Organization

This volume is organized into seven parts:

**Part I — Foundations** defines the problem, philosophy, terminology, conformance model, and conceptual architecture.

**Part II — Structural Model** defines Organization/Project scope, Object, SourceDescriptor, Element, Localization, Representation, and multimodal structural rules.

**Part III — Semantic Model** defines Entities, Knowledge Objects, Semantic Tags, Relationships, Evidence, Confidence, and optional Temporal Context.

**Part IV — Evolution and Provenance** defines Events, Lineage, versions, artifact lifecycle, frozen/production states, and pipeline execution history.

**Part V — Search Projection and Interoperability** defines SearchDocument, index projection rules, parser normalization contracts, enrichment, and the boundary between USDM and the Knowledge & Retrieval Engine.

**Part VI — Rust and JSON Contracts** provides implementation-level structures, traits, payloads, error contracts, and persistence mappings.

**Part VII — Worked Examples, Conformance, and Evolution** applies USDM to documents, PowerPoint, images, video, generated collateral, lineage impact, and future extension.

---


# Part I — Foundations

# 1. Introduction

## 1.1 Purpose

The purpose of USDM is to provide one canonical semantic representation for every knowledge object entering or created by BrahmiOS.

Modern AI systems often ingest heterogeneous files and immediately reduce them to text chunks and embeddings. That approach is useful for basic semantic search, but it discards essential information:

- document structure;
- page and slide boundaries;
- tables and cells;
- image localization;
- charts and diagrams;
- audio timestamps;
- video scenes and object tracks;
- relationships between derived artifacts and their sources;
- lifecycle states such as approved, submitted, production, and frozen;
- provenance of AI-generated interpretations;
- canonical entities and reusable project knowledge.

USDM preserves these dimensions.

The model is intended to support a system where a user can upload a drone specification, derive a DOT proposal from it, reuse an image in a university presentation, generate a PDF executive summary, create a short video from the presentation, freeze the submitted version, and later ask which artifacts are affected when a technical specification changes.

A conventional RAG chunk store cannot answer those questions reliably. USDM is designed to.

## 1.2 The Core Knowledge Loop

```text
EXTERNAL OR GENERATED CONTENT
          │
          ▼
    UNIVERSAL PARSING
          │
          ▼
        USDM
          │
          ├──────────────► SEARCH PROJECTIONS
          │
          ├──────────────► ENTITIES / KNOWLEDGE OBJECTS
          │
          ├──────────────► EVENTS / LINEAGE
          │
          ▼
   KNOWLEDGE & RETRIEVAL
          │
          ▼
   AGENT / USER REASONING
          │
          ▼
   ARTIFACT GENERATION
          │
          ▼
      NEW USDM OBJECT
          │
          └──────────────► reusable knowledge
```

This circularity is foundational. AI output is not treated as transient chat text when it becomes a project artifact. It becomes governed project knowledge.

## 1.3 Architectural Position

USDM sits between the physical world of files/models and the logical world of knowledge/reasoning.

```text
Physical Sources
PDF / DOCX / PPTX / XLSX / Images / Audio / Video
                         │
                         ▼
                Parser / Enrichment Providers
                         │
                         ▼
                 Semantic Normalization
                         │
                         ▼
                        USDM
                         │
          ┌──────────────┼───────────────┐
          ▼              ▼               ▼
      Repository      Knowledge        Memory
          │              │               │
          └──────────────┼───────────────┘
                         ▼
              Context / Agent Fabric
                         │
                         ▼
                 Artifact Studio
                         │
                         ▼
                 New USDM Objects
```

## 1.4 What USDM Is Not

USDM is not:

- a replacement for the original binary file;
- a specific JSON serialization;
- a PostgreSQL schema;
- a Qdrant schema;
- an embedding model;
- a knowledge graph database;
- a parser;
- an LLM context format;
- an agent protocol;
- an MCP protocol definition.

Those systems implement or consume USDM.

## 1.5 Core Normative Requirements

**USDM-001:** Every canonical project asset managed by BrahmiOS MUST be represented as a USDM Object.

**USDM-002:** Parser-specific output MUST NOT become the canonical downstream platform contract.

**USDM-003:** Generated project artifacts that are retained by the user or workflow MUST be normalized into USDM.

**USDM-004:** Original source assets MUST remain traceable from the USDM representation.

**USDM-005:** Derived indexes MAY be discarded and rebuilt without loss of canonical knowledge.

**USDM-006:** Semantic relationships MUST NOT be encoded by corrupting the structural parent-child hierarchy.

---


# 2. Scope, Goals, and Non-Goals

## 2.1 In Scope

USDM defines:

- semantic identity;
- organization/project scope;
- object classification;
- source provenance;
- structural decomposition;
- multimodal localization;
- multiple representations;
- entities;
- knowledge objects;
- semantic tags;
- relationships;
- evidence;
- optional temporal context;
- events;
- lineage;
- versioning;
- artifact lifecycle;
- processing pipeline provenance;
- search projections;
- parser normalization boundaries;
- canonical Rust interfaces;
- JSON interchange examples;
- storage mapping guidelines.

## 2.2 Goals

USDM SHOULD enable:

1. **Parser independence.**
2. **Storage independence.**
3. **Model independence.**
4. **Multimodal fidelity.**
5. **Grounded citations.**
6. **Artifact reuse.**
7. **Lineage traversal.**
8. **Version-aware reasoning.**
9. **Semantic knowledge abstraction.**
10. **Efficient search projection.**
11. **Incremental enrichment.**
12. **Future compatibility.**

## 2.3 Non-Goals

USDM does not define:

- how an LLM generates prose;
- how a detector computes boxes;
- how Qdrant performs nearest-neighbor search;
- how a swarm decomposes tasks;
- how the Context Budget Manager allocates tokens;
- how OAuth/SSO works;
- how a PDF renderer lays out pages;
- how a video generator synthesizes frames.

Those are separate fabrics.

## 2.4 Technology Independence

A valid implementation could use:

```text
PostgreSQL + Qdrant + local filesystem
```

or:

```text
another relational store + another vector store + S3
```

and still remain USDM compliant.

The semantic contract is intentionally separated from physical technology.

---


# 3. Design Philosophy and Invariants

## 3.1 Object-Centric Knowledge

A knowledge asset is modeled first as an Object, not as chunks.

Chunks are projections for search, not canonical truth.

## 3.2 Structure Is a Tree; Meaning Is a Graph

The Element hierarchy answers:

> Where does this thing structurally belong?

The semantic layer answers:

> What does this thing mean, mention, support, contradict, derive from, or relate to?

This separation prevents structural maintenance from turning into arbitrary graph maintenance.

## 3.3 Stable Identity Before Semantics

Everything that may be referenced by lineage, MCP, a user, or another artifact SHOULD receive stable identity.

A stable URI permits later linking without copying content.

## 3.4 Preserve Source, Enrich Incrementally

The original asset remains authoritative.

A PDF can later receive:

- improved OCR;
- new embeddings;
- entity extraction;
- VLM descriptions;
- new table understanding;

without replacing the original object.

## 3.5 Representations Are Additive

A Representation is an interpretation or alternate form, not a destructive replacement.

## 3.6 Semantic Promotion Is Controlled

Not every noun becomes an Entity. Not every repeated phrase becomes a Knowledge Object.

Promotion requires evidence, confidence, repetition, explicit rules, or user confirmation.

## 3.7 Time Is Optional

Temporal information is represented where it has semantic meaning. USDM does not force every entity/fact into artificial validity intervals.

## 3.8 Generation Is Knowledge Creation

If a generated artifact is persisted in a project, it becomes a first-class Object.

## 3.9 Search Is Derived

Qdrant points, keyword indexes, graph projections, and SearchDocuments are replaceable.

## 3.10 Provenance Is Mandatory for Derived Knowledge

An AI-created summary, detection, entity, Knowledge Object, or artifact SHOULD identify the evidence and provider that produced it.

---


# 4. Terminology

## Object
A top-level semantic asset such as a document, presentation, image, audio recording, video, spreadsheet, generated report, generated image, or generated short video.

## Element
The smallest addressable structural semantic unit within an Object.

## Representation
A particular machine- or human-oriented representation of an Object, Element, or Knowledge Object.

## Localization
A coordinate, range, page, slide, time interval, or other locator showing where an Element originated in its source.

## Entity
A canonical identified thing or concept that may be referenced across multiple Objects.

## Knowledge Object
A reusable semantic unit that represents canonical project knowledge synthesized above individual source passages.

## Semantic Tag
A lightweight classification label used for flexible semantics and retrieval.

## Relationship
A semantic edge among canonical addressable nodes.

## Lineage
A provenance relationship explaining how one Object or Element was derived from another.

## Event
A first-class record of something that occurred, such as upload, approval, submission, generation, freeze, or productionalization.

## SearchDocument
A derived search projection optimized for retrieval systems.

## Artifact
An Object created or modified by users, agents, or generative models for consumption or delivery.

## Frozen Version
An immutable version protected from modification.

## Production Version
The version designated as the official active artifact; not necessarily the latest editable version.

---


# Part II — Structural Model

# 5. Organization and Project Scope

USDM does not attempt to model enterprise identity in detail, but every canonical Object MUST exist within an authorization scope.

```text
ORGANIZATION
    │
    └── PROJECT
          │
          └── OBJECT
```

An Organization provides tenant isolation.

A Project provides a bounded collaborative knowledge scope.

```rust
pub struct OrganizationId(pub String);
pub struct ProjectId(pub uuid::Uuid);
pub struct UserId(pub String);
```

## 5.1 Rules

**USDM-SCOPE-001:** Every Object MUST belong to exactly one Organization.

**USDM-SCOPE-002:** Every Object MUST belong to exactly one Project in USDM v1.

**USDM-SCOPE-003:** Cross-project reuse MUST use explicit references/lineage and MUST NOT silently duplicate or leak content.

**USDM-SCOPE-004:** Search projections MUST preserve authorization metadata sufficient for pre-filtering.

---


# 6. Stable Identity and USDM URIs

Stable identity is necessary for reuse, lineage, MCP resources, citations, and artifact inheritance.

## 6.1 URI Scheme

Recommended logical forms:

```text
usdm://{org}/{project}/object/{object-id}
usdm://{org}/{project}/object/{object-id}/element/{element-id}
usdm://{org}/{project}/representation/{representation-id}
usdm://{org}/{project}/entity/{entity-id}
usdm://{org}/{project}/knowledge/{knowledge-id}
usdm://{org}/{project}/event/{event-id}
usdm://{org}/{project}/artifact/{artifact-id}/version/{version}
```

The URI is a logical identity, not a physical filesystem path.

```rust
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct UsdmUri(pub String);

pub struct UsdmIdentity<T> {
    pub id: T,
    pub uri: UsdmUri,
}
```

## 6.2 URI Rules

**USDM-ID-001:** Every canonical Object MUST have an immutable ID.

**USDM-ID-002:** Every addressable canonical node SHOULD have a stable `usdm://` URI.

**USDM-ID-003:** A URI MUST NOT expose secret physical filesystem paths.

**USDM-ID-004:** Derived artifacts MUST receive new identity; they MUST NOT reuse the source Object's identity.

**USDM-ID-005:** A frozen version MUST remain referenceable after newer versions are created.

---


# 7. Object Model

An Object is the top-level knowledge asset.

Examples include:

```text
Document
Presentation
Spreadsheet
Image
Video
Audio
Website
Dataset
Generated text artifact
Generated image
Generated PDF
Generated short video
```

## 7.1 Canonical Rust Model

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

    pub permissions: AccessDescriptor,

    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,

    pub schema_version: String,
}
```

## 7.2 ObjectType

```rust
pub enum ObjectType {
    Document,
    Presentation,
    Spreadsheet,
    Image,
    Video,
    Audio,
    Website,
    Dataset,

    GeneratedText,
    GeneratedDocument,
    GeneratedPresentation,
    GeneratedImage,
    GeneratedVideo,
    GeneratedAudio,

    Unknown,
}
```

Physical file format is intentionally separate.

```text
ObjectType = Document
mime_type = application/pdf
```

and:

```text
ObjectType = Presentation
mime_type = application/vnd.openxmlformats-officedocument.presentationml.presentation
```

## 7.3 Why Generated Types Exist

A generated PDF may semantically be a `GeneratedDocument` even if its physical format is PDF. A generated short video remains distinct from imported source video for policy, provenance, and lifecycle.

Implementations MAY collapse generated/imported semantics into source metadata if desired internally, but the canonical model SHOULD preserve origin.

## 7.4 Object Requirements

**USDM-OBJ-001:** An Object MUST be independently addressable.

**USDM-OBJ-002:** An Object MUST retain source provenance.

**USDM-OBJ-003:** File MIME type MUST NOT be used as the sole semantic Object type.

**USDM-OBJ-004:** Objects MUST support versioning without destructive overwrite.

**USDM-OBJ-005:** Generated Objects MUST retain lineage to known source Objects.

---


# 8. SourceDescriptor

The original source asset MUST remain traceable.

```rust
pub struct SourceDescriptor {
    pub source_type: SourceType,

    pub original_name: Option<String>,
    pub original_uri: String,

    pub mime_type: Option<String>,
    pub extension: Option<String>,

    pub checksum_sha256: String,
    pub size_bytes: u64,

    pub created_at: Option<DateTime<Utc>>,
    pub modified_at: Option<DateTime<Utc>>,
    pub ingested_at: DateTime<Utc>,
}
```

```rust
pub enum SourceType {
    Upload,
    Website,
    Generated,
    Email,
    Api,
    Mcp,
    Database,
    Scanner,
    Camera,
    Microphone,
    ExternalRepository,
    Unknown,
}
```

A source URI may refer to an object-store location or logical provider identifier. It SHOULD NOT become the stable semantic identity; that is the role of the USDM URI.

Checksums serve deduplication and integrity.

## 8.1 Deduplication

If two uploads have the same checksum, implementations MAY deduplicate the physical binary. They MUST NOT automatically assume the semantic Objects are identical, because the same file may exist in different projects, contexts, or lifecycle states.

---


# 9. Element Model

An Element is the smallest **addressable semantic structural component**.

It is not necessarily the smallest physical unit.

A sentence may be an Element when separately addressable; individual words normally are not.

## 9.1 Rust Model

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

## 9.2 ElementType

```rust
pub enum ElementType {
    // structural
    Root,
    Section,
    Page,
    Slide,
    Sheet,

    // textual
    Title,
    Heading,
    Paragraph,
    Sentence,
    List,
    ListItem,
    Footnote,
    Citation,
    Caption,
    Callout,
    SpeakerNote,

    // structured
    Table,
    TableRow,
    TableCell,
    Form,
    KeyValue,

    // visual
    Image,
    Figure,
    Diagram,
    Chart,
    Region,
    DetectedObject,

    // audio
    AudioSegment,
    Transcript,
    SpeakerTurn,

    // video
    Scene,
    Keyframe,
    ObjectTrack,

    // technical
    Formula,
    Code,

    // miscellaneous
    Link,
    Attachment,
    Unknown,
}
```

Specific domain meaning SHOULD usually use metadata, Entities, or Semantic Tags rather than permanently expanding the enum.

For example:

```text
ElementType = DetectedObject
tag = vehicle
tag = emergency_vehicle
```

is preferable to adding `PoliceCar`, `FireTruck`, `Bus`, `Drone`, etc. as permanent core enum members.

## 9.3 Tree Invariant

The Element hierarchy is intentionally a tree/forest per Object.

It represents containment and source structure.

```text
Document
 └── Page
      ├── Heading
      ├── Paragraph
      └── Image
```

Semantic dependencies MUST live outside the tree.

**USDM-EL-001:** `parent_id` relationships MUST be acyclic.

**USDM-EL-002:** An Element MUST belong to one Object.

**USDM-EL-003:** Semantic references MUST NOT be encoded by assigning false parent-child relationships.

**USDM-EL-004:** Element ordering SHOULD preserve source reading/order semantics where available.

---


# 10. Example Structural Hierarchies

## 10.1 Document

```text
OBJ-DOC
Document
│
├── Page 1
│    ├── Title
│    ├── Paragraph
│    └── Image
│
└── Page 2
     ├── Heading
     ├── Paragraph
     └── Table
          ├── Row
          │    ├── Cell
          │    └── Cell
          └── Row
```

## 10.2 Presentation

```text
OBJ-PPT
Drone Architecture.pptx
│
├── Slide 1
│    ├── Title
│    ├── Paragraph
│    └── Diagram
│         ├── Region: Drone
│         ├── Region: Dock
│         └── Region: Router
│
└── Slide 2
     ├── Title
     └── Chart
```

## 10.3 Spreadsheet

```text
OBJ-XLSX
Cost Model.xlsx
│
├── Sheet: Pricing
│    ├── Table
│    │    ├── Row
│    │    └── Row
│    └── Chart
│
└── Sheet: Assumptions
     └── KeyValue
```

## 10.4 Video

```text
OBJ-VIDEO
Drone Demo.mp4
│
├── Scene
│    ├── Keyframe
│    ├── Transcript
│    └── ObjectTrack
│
├── Scene
│    ├── Keyframe
│    └── Transcript
│
└── AudioSegment
```

The same structural abstraction supports all modalities.

---


# 11. Localization

Every addressable Element SHOULD answer:

> Where exactly did this information come from?

```rust
pub enum Localization {
    Document {
        page: Option<u32>,
        block: Option<u32>,
        char_start: Option<u32>,
        char_end: Option<u32>,
        bbox: Option<BoundingBox>,
    },

    Presentation {
        slide: u32,
        shape_id: Option<String>,
        bbox: Option<BoundingBox>,
        z_index: Option<i32>,
    },

    Spreadsheet {
        sheet: String,
        range: Option<String>,
        row: Option<u32>,
        column: Option<u32>,
    },

    Image {
        bbox: Option<BoundingBox>,
        polygon: Option<Vec<Point>>,
    },

    Audio {
        start_ms: u64,
        end_ms: u64,
        speaker_id: Option<String>,
    },

    Video {
        start_ms: u64,
        end_ms: u64,
        keyframe_ms: Option<u64>,
        bbox: Option<BoundingBox>,
        track_id: Option<String>,
    },

    Website {
        url: String,
        css_selector: Option<String>,
        xpath: Option<String>,
    },
}
```

## 11.1 Normalized Geometry

```rust
pub struct BoundingBox {
    pub x: f32,
    pub y: f32,
    pub width: f32,
    pub height: f32,
}
```

Coordinates SHOULD normally be normalized to `[0.0, 1.0]`.

Benefits:

- independence from source resolution;
- stable localization after preview scaling;
- easy browser overlay;
- consistent vision representation.

Implementations MAY additionally retain pixel coordinates in metadata.

## 11.2 Localization Requirements

**USDM-LOC-001:** Localization MUST remain relative to the authoritative source/version.

**USDM-LOC-002:** Video/audio ranges MUST use a deterministic time unit; v1 standardizes milliseconds.

**USDM-LOC-003:** A citation system SHOULD be able to translate Localization into a user-visible source pointer.

---


# 12. Representation Model

A Representation is an alternate or derived form of canonical content.

An image may have:

```text
raw asset
OCR
caption
detections
visual embedding
text embedding
VLM interpretation
```

A paragraph may have:

```text
raw text
normalized text
summary
entities
dense embedding
sparse embedding
translation
```

Representations allow enrichment without destroying source truth.

## 12.1 Multi-Source Representation

A key v1 refinement is that a Representation is not forced to belong to exactly one Element.

A summary may derive from several paragraphs, slides, or sources.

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

## 12.2 RepresentationType

```rust
pub enum RepresentationType {
    Raw,
    Normalized,

    Text,
    OcrText,
    Transcript,

    Structured,
    Visual,

    Description,
    Summary,
    Translation,

    Detection,
    Track,

    DenseEmbedding,
    SparseEmbedding,
    VisualEmbedding,
    MultimodalEmbedding,

    Interpretation,
}
```

## 12.3 RepresentationPayload

```rust
pub enum RepresentationPayload {
    Text(TextRepresentation),
    Structured(serde_json::Value),
    Asset(AssetReference),
    Detection(DetectionRepresentation),
    Track(TrackRepresentation),
    Embedding(EmbeddingReference),
    Temporal(TemporalRepresentation),
}
```

```rust
pub struct TextRepresentation {
    pub raw: Option<String>,
    pub normalized: String,
    pub language: Option<String>,
}
```

## 12.4 SourceReference

```rust
pub struct SourceReference {
    pub uri: UsdmUri,
    pub role: SourceRole,
    pub localization: Option<Localization>,
}

pub enum SourceRole {
    Primary,
    Supporting,
    DerivedFrom,
    Context,
    Example,
}
```

## 12.5 Requirements

**USDM-REP-001:** Representations MUST NOT replace canonical source provenance.

**USDM-REP-002:** Machine-generated representations SHOULD record model/provider metadata.

**USDM-REP-003:** Composite representations MUST preserve all known contributing sources.

**USDM-REP-004:** Embeddings SHOULD be referenced rather than stored inline in large canonical payloads.

---


# 13. Images, Regions, Detections, and Virtual Crops

An image remains one source asset unless an explicit derived artifact is created.

Object detections or semantic regions refer to portions of that image.

```text
Image Object
│
├── Region / Person
├── Region / Drone
└── Region / Vehicle
```

## 13.1 DetectionRepresentation

```rust
pub struct DetectionRepresentation {
    pub label: String,
    pub confidence: f32,
    pub bbox: BoundingBox,
    pub attributes: HashMap<String, AttributeValue>,
    pub detector: ModelDescriptor,
}
```

Example:

```json
{
  "label": "person",
  "confidence": 0.96,
  "bbox": {
    "x": 0.18,
    "y": 0.12,
    "width": 0.21,
    "height": 0.74
  },
  "attributes": {
    "upper_body_color": "blue"
  }
}
```

USDM does not depend upon DETR, RF-DETR, YOLO, grounding models, or any future detector. They are providers of canonical DetectionRepresentations.

## 13.2 Virtual Crops

Crops SHOULD normally be virtual:

```text
source image URI
+
bounding box/polygon
```

Actual crop binaries SHOULD only be persisted when:

- the user explicitly saves the crop;
- the crop becomes a generated artifact;
- a training dataset requires a fixed binary;
- recreating the crop is expensive;
- the crop becomes independently referenced.

This prevents massive proliferation of nearly duplicate image files.

## 13.3 Image Inheritance

If a generated image uses an existing image or multiple regions:

```text
Generated Image
   ├── DERIVED_FROM Image A
   └── USES Region B of Image C
```

stable URIs and Lineage preserve the connection.

---


# 14. Video, Scenes, Keyframes, and Object Tracks

Video is treated as one authoritative source binary plus semantic indexing.

```text
Video Object
│
├── Scene
│    ├── Keyframe
│    ├── Transcript
│    └── ObjectTrack
│
├── Scene
│    ├── Keyframe
│    └── Transcript
│
└── AudioSegment
```

## 14.1 Track Representation

```rust
pub struct TrackRepresentation {
    pub track_id: String,
    pub label: String,
    pub start_ms: u64,
    pub end_ms: u64,
    pub observations: Vec<TrackObservation>,
}

pub struct TrackObservation {
    pub timestamp_ms: u64,
    pub bbox: BoundingBox,
    pub confidence: f32,
}
```

One car visible for ten seconds SHOULD generally become one track, not hundreds of independent canonical DetectedObject Elements.

## 14.2 Keyframe Policy

For a scene:

```text
Scene 14
00:45 → 01:02
```

a parser/enrichment pipeline MAY create multiple keyframe elements.

Recommended persistence:

```text
Original video        persistent
Scene boundaries      persistent
Transcript            persistent
Keyframe metadata     persistent
Embeddings            persistent

Rendered keyframe JPG cache
Virtual crop cache
Every decoded frame   never canonical
```

## 14.3 Video Semantics

Short-video processing MAY include:

- scene change detection;
- transcript extraction;
- speaker turns;
- selected frame embeddings;
- object tracks;
- VLM scene descriptions;
- event extraction.

These are additive enrichments.

---


# 15. Tables and Structured Content

Tables are canonical structured elements, not flattened text.

Example source:

```text
Site       Units    Status
Atlanta      25     Active
Miami        15     Planned
```

Structural form:

```text
Table
├── Row
│    ├── Cell "Atlanta"
│    ├── Cell 25
│    └── Cell "Active"
└── Row
     ├── Cell "Miami"
     ├── Cell 15
     └── Cell "Planned"
```

Structured representation:

```json
{
  "headers": ["Site", "Units", "Status"],
  "rows": [
    ["Atlanta", 25, "Active"],
    ["Miami", 15, "Planned"]
  ]
}
```

A derived SearchDocument MAY contain:

```text
Atlanta has 25 active units.
Miami has 15 planned units.
```

but that text is not the canonical table.

## 15.1 Requirements

**USDM-TBL-001:** Parsers SHOULD preserve table structure where technically feasible.

**USDM-TBL-002:** Search-friendly textualization MUST be considered a derived representation/projection.

**USDM-TBL-003:** Cell-level localization SHOULD be retained where available.

---


# Part III — Semantic Model

# 16. Entity Layer

Entities provide canonical identity for things referenced across multiple Objects.

Examples:

```text
Georgia Department of Transportation
GDOT
Georgia DOT
```

should be resolvable to one canonical Entity when sufficient evidence exists.

## 16.1 Entity Model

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

    pub provenance: Vec<EvidenceReference>,

    pub status: EntityStatus,
}
```

```rust
pub enum EntityType {
    Person,
    Organization,
    Location,
    Product,
    Technology,
    Agency,
    Regulation,
    Asset,
    Concept,
    Unknown,
}
```

## 16.2 Entity Promotion

Not every mention becomes a canonical entity.

```text
Mention
   ↓
Candidate
   ↓
Resolution / Confidence / Repetition
   ↓
Canonical Entity
```

Canonicalization may use:

- aliases;
- exact identifiers;
- source metadata;
- embeddings;
- model resolution;
- user confirmation;
- organization-specific dictionaries.

## 16.3 Requirements

**USDM-ENT-001:** Entity aliases MUST NOT create duplicate canonical identity after successful resolution.

**USDM-ENT-002:** An uncertain extraction MAY remain a Candidate and SHOULD NOT be promoted solely because an LLM produced it.

**USDM-ENT-003:** Entity provenance SHOULD reference evidence elements.

---


# 17. Knowledge Objects

A Knowledge Object represents reusable canonical project knowledge synthesized above individual source elements.

Example Entity:

```text
Apollo Drone
```

Possible Knowledge Objects:

```text
Apollo Endurance
Apollo Maximum Speed
Apollo Deployment Architecture
Apollo Pricing Model
Apollo DOT Positioning
```

A Knowledge Object does not replace evidence. It aggregates and organizes it.

## 17.1 Model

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

    pub related_entities: Vec<EntityId>,
    pub semantic_tags: Vec<SemanticTag>,

    pub temporal_context: Option<TemporalContext>,

    pub status: KnowledgeStatus,

    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}
```

## 17.2 Example

```json
{
  "uri": "usdm://acme/apollo/knowledge/drone-endurance",
  "name": "Apollo Drone Endurance",
  "knowledge_type": "Specification",
  "values": [
    {
      "value": 42,
      "unit": "minutes"
    }
  ],
  "evidence": [
    {
      "uri": "usdm://acme/apollo/object/spec-v4/element/table-3"
    },
    {
      "uri": "usdm://acme/apollo/artifact/dot-deck/v7/element/slide-12"
    }
  ]
}
```

## 17.3 Knowledge Object Benefits

They allow the system to retrieve:

```text
Apollo endurance = 42 minutes
```

instead of repeatedly sending multiple paragraphs that state the same fact.

They also provide a locus for:

- conflict detection;
- temporal context;
- canonical status;
- supporting evidence;
- reusable project semantics.

## 17.4 Requirements

**USDM-KO-001:** Knowledge Objects MUST retain evidence.

**USDM-KO-002:** A Knowledge Object MUST NOT silently overwrite conflicting evidence.

**USDM-KO-003:** Knowledge Objects MAY be generated automatically but SHOULD have confidence/status reflecting their origin.

**USDM-KO-004:** Canonical Knowledge Objects SHOULD be reused by search/context rather than duplicating equivalent semantic facts.

---


# 18. Semantic Tags

Semantic Tags provide lightweight extensibility without schema explosion.

Examples:

```text
dot
public-safety
drone
bvlos
proposal
customer-facing

domain:transportation
asset:drone
use_case:incident_verification
region:georgia
```

## 18.1 Model

```rust
pub struct SemanticTag {
    pub namespace: Option<String>,
    pub value: String,
    pub source: TagSource,
    pub confidence: Option<f32>,
}
```

```rust
pub enum TagSource {
    User,
    Parser,
    Model,
    Agent,
    Rule,
    Imported,
}
```

## 18.2 Rules

Tags SHOULD be used when domain-specific meaning does not require a first-class core schema concept.

Tags are appropriate for:

- domain classification;
- product categories;
- customer sectors;
- use cases;
- themes;
- workflow labels.

Tags are not a substitute for canonical Entities when stable identity matters.

---


# 19. Relationships

Relationships represent semantic connections outside structural containment.

## 19.1 NodeReference

```rust
pub enum NodeReference {
    Object(ObjectId),
    Element(ElementId),
    Entity(EntityId),
    KnowledgeObject(KnowledgeObjectId),
    Event(EventId),
}
```

## 19.2 Relationship Model

```rust
pub struct UsdmRelationship {
    pub id: RelationshipId,
    pub uri: UsdmUri,

    pub source: NodeReference,
    pub target: NodeReference,

    pub relationship_type: RelationshipType,

    pub confidence: Option<f32>,
    pub evidence: Vec<EvidenceReference>,

    pub generated_by: RelationshipOrigin,
}
```

## 19.3 Relationship Types

```rust
pub enum RelationshipType {
    References,
    Mentions,

    Describes,
    Supports,
    Contradicts,

    CaptionOf,

    RelatedTo,
    SameAs,

    Precedes,
    Follows,

    Uses,
    About,
    AssociatedWith,
}
```

`Contains` SHOULD generally remain structural and need not be duplicated as a semantic relationship unless a graph projection specifically requires it.

## 19.4 Why Relationships Are Separate

A Figure can:

- structurally belong to Page 7;
- describe Apollo;
- support a Knowledge Object;
- be reused by a generated presentation.

Those are different relationships and SHOULD NOT be represented by multiple parent pointers.

---


# 20. Evidence and Confidence

Evidence is a cross-cutting concept.

```rust
pub struct EvidenceReference {
    pub uri: UsdmUri,
    pub localization: Option<Localization>,
    pub evidence_type: EvidenceType,
    pub weight: Option<f32>,
}
```

Evidence may support:

- a Knowledge Object;
- a Relationship;
- an Entity resolution;
- a generated claim;
- a summary;
- an event annotation.

Confidence SHOULD be interpreted as provider/model confidence, not objective truth.

Different confidence types MAY be introduced:

```text
parser confidence
OCR confidence
detector confidence
entity resolution confidence
knowledge synthesis confidence
```

Implementations SHOULD avoid merging fundamentally different confidence semantics into one global score without calibration.

---


# 21. Temporal Context

Time is an optional semantic dimension.

USDM does not require every item to have `valid_from` and `valid_to`.

Instead:

```rust
pub struct TemporalContext {
    pub kind: TemporalKind,
    pub timestamp: Option<DateTime<Utc>>,
    pub interval: Option<TimeInterval>,
    pub confidence: Option<f32>,
}
```

Possible kinds:

```rust
pub enum TemporalKind {
    ObservedAt,
    SpecifiedAsOf,
    EffectiveAt,
    PublishedAt,
    SubmittedAt,
    ApplicableDuring,
    HistoricalReference,
    Unknown,
}
```

Example:

```json
{
  "knowledge": "Apollo endurance",
  "value": "42 minutes",
  "temporal_context": {
    "kind": "SpecifiedAsOf",
    "timestamp": "2026-03-15T00:00:00Z"
  }
}
```

If a later source says 48 minutes, the earlier evidence need not be artificially end-dated. Query logic can evaluate source authority, version, lifecycle, event timing, and explicit temporal intent.

---


# Part IV — Evolution and Provenance

# 22. Event Model

Events represent things that happened.

Examples:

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

## 22.1 Model

```rust
pub struct UsdmEvent {
    pub id: EventId,
    pub uri: UsdmUri,

    pub organization_id: OrganizationId,
    pub project_id: ProjectId,

    pub event_type: EventType,

    pub actor: Option<ActorReference>,
    pub subjects: Vec<NodeReference>,
    pub target: Option<NodeReference>,

    pub timestamp: DateTime<Utc>,

    pub metadata: EventMetadata,
}
```

## 22.2 Example

```json
{
  "event_type": "Submitted",
  "subject": "usdm://acme/apollo/artifact/dot-proposal/version/4",
  "target": "usdm://acme/apollo/entity/gdot",
  "timestamp": "2026-07-21T15:20:00Z"
}
```

This makes queries such as:

```text
Show me all proposals submitted to DOT.
Show me the last frozen artifact sent to RTA.
What was approved before the July submission?
```

deterministic event retrieval problems rather than fuzzy search problems.

## 22.3 Requirements

**USDM-EVT-001:** Events MUST be append-oriented historical records.

**USDM-EVT-002:** An artifact state change SHOULD emit a corresponding Event.

**USDM-EVT-003:** Events SHOULD reference stable subject URIs.

---


# 23. Lineage

Lineage explains how knowledge and collateral evolve.

Relationships answer broad semantic connection.

Lineage specifically answers provenance/evolution.

## 23.1 Model

```rust
pub struct LineageEdge {
    pub id: LineageId,
    pub uri: UsdmUri,

    pub source_uri: UsdmUri,
    pub target_uri: UsdmUri,

    pub lineage_type: LineageType,

    pub source_version: Option<u32>,
    pub target_version: Option<u32>,

    pub element_mappings: Vec<ElementLineage>,

    pub created_at: DateTime<Utc>,
}
```

```rust
pub enum LineageType {
    DerivedFrom,
    Summarizes,
    Extends,
    Transforms,
    Composes,
    References,
    Uses,
    VersionOf,
    Supersedes,
    Translates,
    Extracts,
}
```

## 23.2 Element-Level Lineage

```rust
pub struct ElementLineage {
    pub target_element_uri: UsdmUri,
    pub source_element_uris: Vec<UsdmUri>,
}
```

Example:

```text
DOT Deck v4 / Slide 7 / endurance claim
      ↓ DERIVED_FROM
Drone Technical Spec / Page 8 / Table 3
```

## 23.3 Impact Analysis

If a technical specification changes:

```text
Source Knowledge
42 → 48 minutes
     ↓
Lineage Descendants
     ↓
DOT Deck
Police Deck
University Deck
     ↓
Staleness Evaluation
```

Lineage therefore supports proactive maintenance of derived collateral.

---


# 24. Versioning

Knowledge and artifacts MUST NOT be silently overwritten.

```rust
pub struct ObjectVersion {
    pub version_number: u32,
    pub parent_version: Option<u32>,
    pub is_latest: bool,
    pub change_summary: Option<String>,
    pub created_at: DateTime<Utc>,
}
```

## 24.1 Version Semantics

The platform distinguishes:

```text
latest editable version
approved version
production version
frozen version
submitted version
```

These are not synonymous.

An Object may have:

```text
v1 Draft
v2 Draft
v3 Approved
v4 Production + Frozen
v5 Draft
```

v5 is latest. v4 remains current production.

## 24.2 Requirements

**USDM-VER-001:** Updating an Object MUST NOT mutate a frozen historical version.

**USDM-VER-002:** Version identity MUST be stable.

**USDM-VER-003:** Lineage SHOULD be version-specific when the source version is known.

---


# 25. Artifact Lifecycle and Freeze

```rust
pub enum ArtifactLifecycle {
    Draft,
    Review,
    Approved,
    Production,
    Archived,
}
```

Frozen is independent:

```rust
pub struct ArtifactState {
    pub lifecycle: ArtifactLifecycle,
    pub frozen: bool,
}
```

## 25.1 Why Separate Lifecycle and Freeze

A production artifact may remain editable in some organizations. A frozen artifact is immutable regardless of lifecycle.

Similarly, a submitted version may be frozen even if later versions continue development.

## 25.2 Productionalization

"Productionalize this artifact" means designate a specific version as the official active artifact according to project policy.

The operation SHOULD:

1. identify exact version;
2. validate permissions;
3. update lifecycle;
4. emit a `Productionalized` Event;
5. preserve prior production history;
6. optionally freeze under policy.

## 25.3 Freeze

"Freeze this version" SHOULD:

1. mark the exact version immutable;
2. emit a `Frozen` Event;
3. preserve retrieval/searchability;
4. allow new descendant versions without modifying the frozen version.

---


# 26. Processing Pipelines

The baseline `ProcessingHistory` evolves into a first-class Pipeline model.

Processing is not just audit; it supports tuning, evaluation, and reproducibility.

## 26.1 Pipeline Definition

```rust
pub struct PipelineDefinition {
    pub id: PipelineId,
    pub name: String,
    pub version: u32,
    pub stages: Vec<PipelineStageDefinition>,
}
```

## 26.2 Pipeline Run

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

A document enrichment pipeline may be:

```text
Parse
 → OCR
 → Layout Understanding
 → VLM Description
 → Entity Extraction
 → Embedding
 → Index
```

A later experiment may replace only the embedding model and compare Recall@K, latency, memory, and answerability.

## 26.3 Pipeline Provenance

Representations SHOULD reference the PipelineRun or provider that produced them where available.

---


# Part V — Search Projection and Interoperability

# 27. SearchDocument

USDM is canonical. Search indexes are derived.

The baseline `SearchProjection` is renamed **SearchDocument** to emphasize that it is an indexable, retrieval-oriented projection.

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

Possible search types:

```rust
pub enum SearchDocumentType {
    ObjectSummary,
    ElementText,
    StructuredContent,
    VisualContent,
    Entity,
    KnowledgeObject,
    Event,
    Relationship,
    Lineage,
}
```

## 27.1 Projection Principle

A table may become a SearchDocument with natural-language text for retrieval, but the canonical table remains structured USDM.

An image may create:

- OCR SearchDocument;
- visual vector SearchDocument;
- VLM description SearchDocument.

A Knowledge Object may create a compact highly dense SearchDocument representing canonical knowledge.

## 27.2 Requirements

**USDM-SRCH-001:** SearchDocuments MUST preserve `source_uri`.

**USDM-SRCH-002:** Search indexes MUST be rebuildable from canonical data and representations.

**USDM-SRCH-003:** SearchDocuments MUST preserve project/organization filter fields.

**USDM-SRCH-004:** Search payloads SHOULD strip unnecessary internal metadata when passed into model context.

---


# 28. Storage Architecture

USDM is a logical model mapped across several physical stores.

```text
                         USDM
                          │
       ┌──────────────────┼────────────────────┐
       ▼                  ▼                    ▼
   PostgreSQL           Qdrant             Object Store
       │                  │                    │
 Objects              SearchDocuments       source binaries
 Elements             dense vectors         images
 Entities             sparse vectors        audio/video
 KnowledgeObjects     visual vectors        generated assets
 Events
 Lineage
 Versions
 Memory references
 Pipeline runs
```

A graph store MAY be introduced behind a `KnowledgeGraphRepository`.

## 28.1 PostgreSQL

PostgreSQL SHOULD store authoritative structured metadata.

## 28.2 Qdrant

Qdrant or another vector system stores derived indexes.

Changing embedding models SHOULD NOT require rewriting canonical USDM.

## 28.3 Object Store

The Object Store retains:

- source files;
- generated binary artifacts;
- explicitly persisted crops;
- rendered assets.

USDM references them using logical asset references.

---


# 29. Knowledge Graph Projection

Knowledge Graph capability is logically first-class, but USDM does not require Neo4j or any specific engine.

Graph nodes may include:

```text
Object
Entity
KnowledgeObject
Event
```

Graph edges may include:

```text
Relationship
Lineage
```

Structural Element containment remains separately queryable and may be projected to a graph only when useful.

```rust
#[async_trait]
pub trait KnowledgeGraphRepository: Send + Sync {
    async fn neighbors(
        &self,
        node: &UsdmUri,
        filter: GraphFilter,
    ) -> Result<Vec<GraphEdge>, GraphError>;

    async fn traverse(
        &self,
        start: &UsdmUri,
        query: TraversalQuery,
    ) -> Result<TraversalResult, GraphError>;

    async fn find_paths(
        &self,
        source: &UsdmUri,
        target: &UsdmUri,
    ) -> Result<Vec<GraphPath>, GraphError>;
}
```

Initial implementations MAY use PostgreSQL adjacency tables. Later alternatives may include Apache AGE, Neo4j, or other graph engines.

---


# 30. Parser Contract

Every parser provider MUST normalize output into USDM-compatible structures.

```text
                  ParseRequest
                       │
       ┌───────────────┼────────────────┐
       ▼               ▼                ▼
    Docling          FFmpeg            VLM
    OCR engine       Media parser      Detector
       │               │                │
       └───────────────┼────────────────┘
                       ▼
                Semantic Normalizer
                       ▼
                      USDM
```

## 30.1 Parser Trait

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

## 30.2 Parser Independence

Downstream services MUST NOT assume Docling-specific JSON, YOLO labels, Whisper response structures, or FFmpeg metadata layouts.

Providers adapt into canonical structures.

---


# 31. Parsing vs. Enrichment

Parsing answers:

> What physically/structurally exists?

Enrichment answers:

> What does it mean?

Example:

```text
PDF Parser
  ↓
Image Element
```

Then:

```text
Image Element
 ├── OCR Representation
 ├── Detection Representation
 ├── VLM Description
 ├── Embedding
 ├── Entity Mentions
 └── Knowledge Candidates
```

This separation permits repeated enrichment without repeated physical parsing.

## 31.1 Lifecycle

```text
UPLOADED
  ↓
REGISTERED
  ↓
PARSED
  ↓
NORMALIZED
  ↓
ENRICHED
  ↓
INDEXED
  ↓
READY
```

If the source changes:

```text
SOURCE UPDATED
  ↓
NEW VERSION
  ↓
REPROCESS
  ↓
LINEAGE IMPACT ANALYSIS
```

---


# 32. Boundary with Knowledge & Retrieval

USDM defines canonical structure and searchable projections.

It does not define the complete retrieval algorithm.

A Knowledge & Retrieval Engine may perform:

```text
Metadata filtering
Keyword/BM25
Dense vector
Sparse vector
Visual retrieval
Structured retrieval
Entity retrieval
Knowledge Object retrieval
Graph traversal
Event queries
Lineage queries
Temporal reasoning
Reranking
Evidence assembly
```

USDM provides the normalized source material and evidence anchors for these mechanisms.

## 32.1 Query Compatibility Types

For interoperability, a platform may define:

```rust
pub enum QueryInput {
    Text(String),
    Voice(AudioReference),
    Image(AssetReference),
    Multimodal(Vec<QueryPart>),
}
```

but query planning belongs to Volume II.

---


# Part VI — Rust and JSON Contracts

# 33. Core Identifier Types

```rust
use chrono::{DateTime, Utc};
use serde::{Deserialize, Serialize};
use uuid::Uuid;

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct ObjectId(pub Uuid);

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct ElementId(pub Uuid);

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct RepresentationId(pub Uuid);

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct EntityId(pub Uuid);

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct KnowledgeObjectId(pub Uuid);

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct EventId(pub Uuid);

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct RelationshipId(pub Uuid);

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct LineageId(pub Uuid);

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct UsdmUri(pub String);
```

ULID MAY be used instead of UUID if sortable identifiers are desired. The semantic contract does not require a specific binary ID algorithm.

---


# 34. Repository Interfaces

```rust
#[async_trait]
pub trait UsdmRepository: Send + Sync {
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

    async fn get_representation(
        &self,
        access: &AccessContext,
        uri: &UsdmUri,
    ) -> Result<UsdmRepresentation, RepositoryError>;

    async fn save_object_bundle(
        &self,
        access: &AccessContext,
        bundle: UsdmObjectBundle,
    ) -> Result<(), RepositoryError>;

    async fn list_versions(
        &self,
        access: &AccessContext,
        object_uri: &UsdmUri,
    ) -> Result<Vec<ObjectVersion>, RepositoryError>;
}
```

```rust
pub struct UsdmObjectBundle {
    pub object: UsdmObject,
    pub elements: Vec<UsdmElement>,
    pub representations: Vec<UsdmRepresentation>,
    pub relationships: Vec<UsdmRelationship>,
    pub lineage: Vec<LineageEdge>,
    pub events: Vec<UsdmEvent>,
}
```

The bundle structure makes atomic normalization/persistence easier, although implementations MAY stream large Objects.

---


# 35. Example Object JSON

```json
{
  "id": "f35592f9-f32f-46e0-a0bc-eebae4ab3cf2",
  "uri": "usdm://acme/apollo/object/drone-spec-v4",
  "organization_id": "ORG001",
  "project_id": "5a88c028-cc88-4145-967b-6e228ab04368",
  "object_type": "Document",
  "name": "Apollo Drone Technical Specification",
  "description": "Current technical specification",
  "source": {
    "source_type": "Upload",
    "original_name": "Apollo_Drone_Spec_v4.pdf",
    "original_uri": "asset://ORG001/P001/drone-spec-v4.pdf",
    "mime_type": "application/pdf",
    "extension": "pdf",
    "checksum_sha256": "9e7d...",
    "size_bytes": 4873312,
    "ingested_at": "2026-08-10T12:00:00Z"
  },
  "version": {
    "version_number": 4,
    "parent_version": 3,
    "is_latest": true,
    "change_summary": "Updated endurance specification"
  },
  "lifecycle": "Production",
  "frozen": false,
  "semantic_tags": [
    {
      "namespace": "asset",
      "value": "drone",
      "source": "User"
    }
  ],
  "schema_version": "1.0"
}
```

---


# 36. Example Element and Representation JSON

```json
{
  "element": {
    "id": "1d50f174-a65f-4c8d-a2c8-c88ebc794fc9",
    "uri": "usdm://acme/apollo/object/drone-spec-v4/element/table-3",
    "object_id": "f35592f9-f32f-46e0-a0bc-eebae4ab3cf2",
    "parent_id": "page-8",
    "children": [],
    "element_type": "Table",
    "order": 3,
    "localization": {
      "Document": {
        "page": 8,
        "block": 3,
        "bbox": {
          "x": 0.09,
          "y": 0.33,
          "width": 0.82,
          "height": 0.21
        }
      }
    }
  },
  "representation": {
    "id": "rep-structured-table-3",
    "uri": "usdm://acme/apollo/representation/table-3-structured",
    "owner": {
      "Element": "1d50f174-a65f-4c8d-a2c8-c88ebc794fc9"
    },
    "representation_type": "Structured",
    "payload": {
      "Structured": {
        "headers": ["Attribute", "Value"],
        "rows": [
          ["Flight endurance", "42 minutes"],
          ["Top speed", "35 mph"]
        ]
      }
    },
    "sources": [
      {
        "uri": "usdm://acme/apollo/object/drone-spec-v4/element/table-3",
        "role": "Primary"
      }
    ]
  }
}
```

---


# 37. Example Entity and Knowledge Object JSON

```json
{
  "entity": {
    "uri": "usdm://acme/apollo/entity/gdot",
    "entity_type": "Agency",
    "canonical_name": "Georgia Department of Transportation",
    "aliases": ["GDOT", "Georgia DOT"],
    "status": "Canonical"
  },
  "knowledge_object": {
    "uri": "usdm://acme/apollo/knowledge/drone-endurance",
    "name": "Apollo Drone Endurance",
    "knowledge_type": "Specification",
    "values": [
      {
        "number": 42,
        "unit": "minute"
      }
    ],
    "evidence": [
      {
        "uri": "usdm://acme/apollo/object/drone-spec-v4/element/table-3",
        "evidence_type": "Direct"
      }
    ],
    "status": "Canonical"
  }
}
```

---


# 38. Example Event and Lineage JSON

```json
{
  "event": {
    "uri": "usdm://acme/apollo/event/dot-submission-2026-07-21",
    "event_type": "Submitted",
    "subjects": [
      {
        "Object": "dot-proposal-object-id"
      }
    ],
    "target": {
      "Entity": "gdot-entity-id"
    },
    "timestamp": "2026-07-21T15:20:00Z"
  },
  "lineage": {
    "uri": "usdm://acme/apollo/lineage/dot-proposal-v4",
    "source_uri": "usdm://acme/apollo/object/drone-spec-v4",
    "target_uri": "usdm://acme/apollo/artifact/dot-proposal/version/4",
    "lineage_type": "Extends",
    "element_mappings": [
      {
        "target_element_uri": "usdm://acme/apollo/artifact/dot-proposal/version/4/element/slide-7",
        "source_element_uris": [
          "usdm://acme/apollo/object/drone-spec-v4/element/table-3"
        ]
      }
    ]
  }
}
```

---


# 39. Error Model

USDM-facing services SHOULD expose typed errors.

```rust
pub enum UsdmError {
    InvalidUri(String),
    SchemaViolation(String),
    ObjectNotFound(UsdmUri),
    ElementNotFound(UsdmUri),
    Unauthorized,
    FrozenObjectModification(UsdmUri),
    InvalidParentRelationship,
    LineageCycleDetected,
    SourceUnavailable(String),
    VersionConflict,
    Serialization(String),
    Provider(String),
}
```

Structural lineage may include cycles only where semantically valid relationship types permit it; derivation lineage SHOULD generally remain acyclic for impact analysis.

---


# 40. Schema Evolution

Every Object carries `schema_version`.

USDM v1 expects backward-compatible evolution where feasible.

Rules:

1. New OPTIONAL fields MAY be added in minor versions.
2. Existing field semantics MUST NOT change silently.
3. New enum members SHOULD be handled by `Unknown`/forward-compatible deserialization strategies where appropriate.
4. Breaking changes require a new major schema version.
5. Migration tooling SHOULD operate on canonical USDM, not vector indexes.
6. SearchDocuments SHOULD be regenerated after semantic migration.

Example:

```text
USDM 1.0
 → USDM 1.1 additive fields
 → USDM 1.2 new representation type
 → USDM 2.0 breaking structural revision
```

---


# Part VII — Worked Examples and Conformance

# 41. Worked Example — Police Handbook

Source:

```text
Police Handbook.pdf
```

USDM:

```text
Object: Police Handbook
│
├── Section 1
├── Section 2
├── ...
└── Section 90210
```

A user asks:

```text
Create an executive summary of the operational procedures.
```

Artifact Studio creates:

```text
Object: Police Handbook Executive Summary
```

Lineage:

```text
Executive Summary
  SUMMARIZES
Police Handbook
```

Element mappings:

```text
Summary Paragraph 7
  derived from:
    Section 12
    Section 13
    Section 18
```

The user can later ask:

```text
What supports paragraph 7?
```

The system follows ElementLineage rather than semantically searching from scratch.

The user can also ask:

```text
Show me all collateral derived from the handbook.
```

The graph/lineage engine returns descendants.

---


# 42. Worked Example — Drone Knowledge Reuse

Source Object:

```text
Drone Technical Specification
│
├── Battery
├── Endurance
├── Camera
├── Range
├── Dock
└── Telemetry
```

Derived Objects:

```text
DOT Scene Analysis Proposal
Perimeter Security Solution
Police DFR Presentation
University Safety Presentation
```

Lineage:

```text
Drone Technical Specification
      ├── EXTENDS → DOT Proposal
      ├── EXTENDS → Perimeter Security
      ├── EXTENDS → Police DFR
      └── EXTENDS → University Safety
```

Knowledge Objects:

```text
Apollo Endurance
Apollo Top Speed
Apollo Camera Capability
Apollo Dock Architecture
```

Query:

```text
How has our drone technology been positioned differently across markets?
```

The retrieval system can:

1. resolve Apollo-related Knowledge Objects;
2. traverse lineage descendants;
3. retrieve market-specific derived artifacts;
4. compare relevant sections;
5. cite source evidence.

This avoids relying only on vector similarity.

---


# 43. Worked Example — Image Reuse and Extension

Source image:

```text
usdm://acme/apollo/object/drone-product-photo
```

A university presentation reuses the full image.

A DOT brochure uses a virtual crop.

A generated marketing image composites the drone region with a generated roadway background.

Lineage:

```text
Marketing Image
   ├── USES → Drone Product Photo / Region
   └── DERIVED_FROM → Generated Background
```

Because the region is addressable through localization and URI, BrahmiOS does not need to duplicate the original crop as a permanent binary unless required.

Query:

```text
Where else is this drone image used?
```

The Lineage/Relationship graph can return all dependent artifacts.

---


# 44. Worked Example — Video Understanding

Source:

```text
Drone Demo.mp4
```

USDM:

```text
Video
├── Scene 1
│    ├── Transcript
│    ├── Keyframe
│    └── Track: Drone
├── Scene 2
│    ├── Transcript
│    └── Track: Vehicle
└── AudioSegment
```

A query:

```text
Where does the video show the drone leaving the dock?
```

Retrieval may locate:

- transcript text;
- visual SearchDocument;
- track interval;
- VLM scene description.

Result localization:

```text
00:18.4 → 00:26.1
```

The UI can seek directly to the evidence.

A later short marketing video can use:

```text
source clip 00:18.4 → 00:22.0
```

with lineage back to the original scene.

---


# 45. Worked Example — Conflicting Technical Facts

Source A:

```text
Technical Specification v4
Endurance = 42 minutes
```

Source B:

```text
Old DOT Deck v2
Endurance = 45 minutes
```

USDM retains both.

Knowledge Object:

```text
Apollo Endurance
canonical/current candidate = 42 minutes
```

Evidence includes the specification and conflicting deck claim.

The deck has lineage to an earlier spec/version.

A system can therefore answer:

```text
Current production technical specification states 42 minutes.
DOT Deck v2 contains a conflicting 45-minute claim and may be stale.
```

without deleting historical content.

---


# 46. Worked Example — Generated PDF Lifecycle

User asks:

```text
Create a two-page executive PDF using the current DOT proposal and drone specification.
```

The system produces a generated Document Object:

```text
DOT Technical Validation.pdf
```

The artifact has:

- Object identity;
- Elements for cover/sections/tables/images;
- Representations;
- Lineage to source artifacts;
- Generated Event;
- Draft lifecycle.

User:

```text
Freeze this version.
```

The platform:

1. resolves exact version;
2. marks it frozen;
3. emits `Frozen`;
4. prevents mutation.

User later edits the draft descendant:

```text
v2
```

The frozen v1 remains addressable and searchable.

---


# 47. Conformance Requirements Summary

A conforming USDM v1 implementation MUST satisfy at least these invariants:

1. Canonical assets are Objects.
2. Objects have stable IDs and source provenance.
3. Addressable knowledge uses stable logical identity.
4. Elements represent structural hierarchy.
5. Structural hierarchy remains acyclic.
6. Semantic relationships do not corrupt structural hierarchy.
7. Localization identifies source position/time where available.
8. Multiple Representations may coexist.
9. Composite Representations preserve multiple sources.
10. Images and video remain source-authoritative; derivatives reference source regions/times.
11. Entities are promoted rather than blindly created.
12. Knowledge Objects retain evidence.
13. Semantic Tags remain lightweight and extensible.
14. Temporal Context is optional.
15. Events record significant lifecycle/activity history.
16. Lineage records derivation/evolution.
17. Frozen versions are immutable.
18. Production is distinct from latest.
19. Processing history is represented by reproducible pipelines/runs.
20. SearchDocument is derived, not canonical.
21. Vector stores are rebuildable indexes.
22. Parser/provider output is normalized before downstream platform use.
23. Generated retained artifacts re-enter USDM.
24. Schema versions are explicit.
25. Authorization scope is preserved in canonical/search metadata.

---


# 48. Recommended PostgreSQL Logical Mapping

The exact DDL belongs to implementation design, but the following logical tables are recommended:

```text
usdm_objects
usdm_object_versions
usdm_elements
usdm_representations
usdm_representation_sources
usdm_entities
usdm_entity_aliases
usdm_knowledge_objects
usdm_knowledge_values
usdm_semantic_tags
usdm_node_tags
usdm_relationships
usdm_events
usdm_lineage
usdm_element_lineage
usdm_pipeline_definitions
usdm_pipeline_runs
usdm_evidence
```

Large representation payloads MAY be stored externally and referenced.

JSONB MAY be used for flexible metadata, but high-value filter fields SHOULD use indexed relational columns.

---


# 49. Recommended Qdrant Projection

A Qdrant point SHOULD correspond to a SearchDocument rather than directly to a parser chunk.

Example payload:

```json
{
  "search_document_id": "sd-123",
  "source_uri": "usdm://acme/apollo/object/drone-spec-v4/element/table-3",
  "organization_id": "ORG001",
  "project_id": "P001",
  "search_type": "StructuredContent",
  "object_type": "Document",
  "lifecycle": "Production",
  "frozen": false,
  "tags": [
    "asset:drone",
    "domain:transportation"
  ],
  "text": "Apollo drone flight endurance is 42 minutes and top speed is 35 mph."
}
```

Vectors may include:

```text
dense
sparse
visual
multimodal
```

The projection can be destroyed and regenerated from USDM.

---


# 50. MCP Resource Mapping

Stable USDM URIs map naturally to MCP resources.

Examples:

```text
usdm://acme/apollo/object/drone-spec-v4
usdm://acme/apollo/object/drone-spec-v4/element/table-3
usdm://acme/apollo/knowledge/drone-endurance
```

Repository MCP may expose resources without requiring agents to know physical storage.

Example capability:

```text
repository.get_element(
  uri = usdm://acme/apollo/object/drone-spec-v4/element/table-3
)
```

USDM therefore serves as a semantic bridge between repository, agents, MCP, and generated artifacts.

---


# 51. Security and Authorization Considerations

USDM itself carries scope/permissions metadata but does not define the authentication protocol.

Rules:

- authorization MUST be evaluated before restricted Object/Element content is returned;
- search projection MUST retain enough metadata for pre-filtering;
- lineage traversal MUST not leak unauthorized source identifiers/content;
- generated artifacts MUST inherit or explicitly define access scope;
- freeze/production lifecycle changes SHOULD require stronger permission than ordinary edits;
- provenance may contain sensitive source identifiers and SHOULD be protected accordingly.

A user should never retrieve an unauthorized Project's content merely because its embedding is semantically close.

---


# 52. Performance Considerations

USDM favors semantic completeness, but implementations should avoid naïve materialization.

Recommended patterns:

## 52.1 Lazy Large Payloads
Binary assets and large embeddings should be referenced.

## 52.2 Virtual Derivatives
Image crops and video clips should remain virtual until persisted intentionally.

## 52.3 Incremental Enrichment
Do not rerun parsing to add embeddings.

## 52.4 Projection-Based Search
Keep search-specific text and vectors outside canonical Element payloads where useful.

## 52.5 Batch Persistence
Large parsed objects may persist Elements/Representations in batches.

## 52.6 Selective Granularity
Do not generate sentence-level Elements for every document if no use case requires addressability at that level.

## 52.7 Graph Abstraction
Do not introduce expensive graph infrastructure until traversal workload justifies it.

---


# 53. Extension Points

USDM v1 deliberately supports extension through:

- `Unknown` enum values;
- namespaced Semantic Tags;
- flexible metadata;
- new RepresentationTypes;
- new SourceTypes;
- new RelationshipTypes;
- new EventTypes;
- new KnowledgeTypes;
- parser/enrichment provider contracts;
- graph repository abstraction;
- SearchDocument projection strategies.

Extensions MUST preserve core invariants.

---


# 54. Open Design Areas for Future USDM Versions

The following are intentionally not over-specified in v1:

1. cross-project canonical Entity sharing;
2. organization-wide Knowledge Objects;
3. formal ontology/SHACL-like constraints;
4. distributed graph partitioning;
5. CRDT representation of actively edited Elements;
6. signed artifact provenance;
7. immutable content-addressed version trees;
8. standards mapping to external semantic-web formats;
9. fine-grained policy inheritance;
10. very-large-video archival index partitioning.

These MAY be addressed by later specifications without invalidating the v1 conceptual model.

---


# 55. Final Model

The complete conceptual model is:

```text
USDM
│
├── SCOPE
│    ├── Organization
│    └── Project
│
├── OBJECT
│    ├── stable identity / URI
│    ├── semantic type
│    ├── source
│    ├── metadata
│    ├── version
│    ├── lifecycle
│    └── permissions
│
├── ELEMENT
│    ├── structural type
│    ├── parent / children
│    ├── ordering
│    └── localization
│
├── REPRESENTATION
│    ├── raw / normalized
│    ├── text / OCR / transcript
│    ├── structured
│    ├── visual
│    ├── detection / track
│    ├── summary / interpretation
│    └── embedding references
│
├── SEMANTIC LAYER
│    ├── Entity
│    ├── Knowledge Object
│    ├── Semantic Tag
│    ├── Relationship
│    ├── Evidence
│    └── Temporal Context
│
├── EVOLUTION
│    ├── Event
│    ├── Lineage
│    ├── Version
│    ├── Lifecycle
│    └── Frozen state
│
├── PROCESSING
│    ├── Pipeline Definition
│    ├── Pipeline Run
│    ├── Model / Provider
│    └── Metrics
│
└── SEARCH DOCUMENT
     ├── metadata
     ├── text
     ├── dense
     ├── sparse
     ├── visual
     ├── entity / knowledge
     ├── event
     └── lineage
```

---


# 56. Conclusion — USDM as BrahmiOS Knowledge ABI

USDM is the central semantic contract of BrahmiOS.

It deliberately places a durable, multimodal, provenance-aware knowledge model beneath the LLM rather than making the LLM or vector database the center of the architecture.

```text
Parsers
   ↓
USDM
   ↓
Knowledge
   ↓
Memory
   ↓
Context
   ↓
Agents
   ↓
Generation
   ↓
New USDM Objects
   ↓
Events + Lineage
   ↓
Search / Reuse / Generate Again
```

This architecture enables BrahmiOS to evolve individual technologies—parsers, detectors, embedding models, vector stores, graph engines, LLMs, artifact generators—without losing the coherence of project knowledge.

The fundamental Version 1 commitment is therefore:

> **Everything important entering BrahmiOS becomes addressable semantic knowledge. Everything important BrahmiOS creates returns to the same knowledge model with identity, evidence, provenance, lifecycle, and lineage.**

That circular knowledge model is the foundation upon which the Knowledge & Retrieval Fabric, Memory Fabric, Context Budget Manager, Swarm/MCP Fabric, Artifact Studio, Model Fabric, and runtime architecture are built.

---

# Appendix A — Recommended Requirement Identifier Families

```text
USDM-SCOPE-*   Organization / Project scope
USDM-ID-*      Identity / URI
USDM-OBJ-*     Object
USDM-SRC-*     Source provenance
USDM-EL-*      Element
USDM-LOC-*     Localization
USDM-REP-*     Representation
USDM-IMG-*     Image / crop
USDM-VID-*     Video
USDM-TBL-*     Table / structured content
USDM-ENT-*     Entity
USDM-KO-*      Knowledge Object
USDM-TAG-*     Semantic Tags
USDM-REL-*     Relationship
USDM-TIME-*    Temporal Context
USDM-EVT-*     Event
USDM-LIN-*     Lineage
USDM-VER-*     Version
USDM-ART-*     Artifact Lifecycle
USDM-PIPE-*    Pipelines
USDM-SRCH-*    SearchDocument
USDM-SEC-*     Security / authorization
```

---

# Appendix B — Representative Crate Organization

```text
crates/usdm/
├── src/
│   ├── lib.rs
│   ├── ids.rs
│   ├── uri.rs
│   ├── object.rs
│   ├── source.rs
│   ├── element.rs
│   ├── localization.rs
│   ├── representation.rs
│   ├── entity.rs
│   ├── knowledge.rs
│   ├── tags.rs
│   ├── relationship.rs
│   ├── event.rs
│   ├── lineage.rs
│   ├── version.rs
│   ├── lifecycle.rs
│   ├── pipeline.rs
│   ├── search_document.rs
│   ├── evidence.rs
│   ├── repository.rs
│   ├── validation.rs
│   └── error.rs
└── tests/
    ├── object_validation.rs
    ├── hierarchy_validation.rs
    ├── uri_validation.rs
    ├── frozen_version.rs
    ├── lineage_validation.rs
    └── serialization.rs
```

---

# Appendix C — Minimum Conformance Test Ideas

A USDM v1 implementation SHOULD include automated tests proving that:

```text
- Element cycles are rejected.
- Frozen versions cannot be mutated.
- Stable URIs survive storage migration.
- SearchDocuments preserve source URI.
- SearchDocuments can be rebuilt.
- Generated artifacts retain lineage.
- Composite representations retain all sources.
- Unauthorized search scope is rejected before retrieval.
- Version history remains queryable.
- Submitted/frozen events reference exact versions.
- Virtual image crops resolve correctly.
- Video time localizations reconstruct source segments.
- Entity aliases resolve deterministically once canonicalized.
- Knowledge Objects retain evidence.
- Pipeline runs preserve provider/model version.
```

---

**End of Volume I — Universal Semantic Document Model (USDM) Specification v1.0**