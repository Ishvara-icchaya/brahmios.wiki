# BrahmiOS — Universal Semantic Data Model (USDM) v1

## Purpose
USDM is the canonical knowledge representation for BrahmiOS. Every source artifact (PDF, DOCX, PPTX, image, audio, video) and every generated artifact is normalized into USDM before downstream processing.

## Design Principles
- Canonical semantic representation independent of parser.
- Stable `usdm://` URIs for every addressable object.
- Structural hierarchy separated from semantic relationships.
- First-class Entities, Knowledge Objects, Events, Lineage and Semantic Tags.
- Every generated artifact re-enters USDM.

## Core Layers
1. Organization / Workspace
2. Repository Objects
3. Elements (Page, Slide, Paragraph, Image, Scene...)
4. Representations (text, OCR, embeddings, detections, transcripts)
5. Entities
6. Knowledge Objects
7. Semantic Tags
8. Events
9. Lineage
10. SearchDocument projection

## Stable URI Examples
```
usdm://org/project/object/...
usdm://org/project/entity/...
usdm://org/project/knowledge/...
usdm://org/project/artifact/...
```

## Processing Flow
Source Asset
→ Parser Provider
→ USDM Normalizer
→ Enrichment
→ Repository
→ Search Projection
→ Knowledge Graph
→ Artifact Generation
→ New USDM Object

## Versioning
Artifacts support Draft, Review, Approved, Production, Archived and independent Frozen versions.

## Guiding Principle
USDM is the platform ABI. Parsers are replaceable; USDM is not.
