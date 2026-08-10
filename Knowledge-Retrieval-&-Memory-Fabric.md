# BrahmiOS — Knowledge Retrieval & Memory Fabric v1

## Philosophy
Retrieval is evidence-driven, not vector-only RAG.

## Retrieval Pipeline
Query
→ Authorization
→ Metadata Filters
→ Dense Retrieval
→ Sparse Retrieval
→ Keyword Search
→ Graph Traversal
→ Event Queries
→ Candidate Fusion
→ Reranking
→ Evidence Package

## Storage Roles
- PostgreSQL: canonical truth
- Qdrant: semantic index
- Object Store: binaries
- Graph abstraction: lineage & relationships

## Memory Layers
1. Session Memory
2. Agent Working Memory
3. Semantic (Middle-Term) Memory
4. Durable Memory
5. Event History

## Context Assembly
- Reserve system instructions
- Reserve user prompt
- Reserve output budget
- Compute residual
- Budget retrieval dynamically
- Partial truncation
- Reverse history eviction
- Rolling summarization
- Multimodal token accounting

## Promotion Pipeline
Session
→ Candidate
→ Semantic
→ Durable
→ Knowledge Object

## Goal
Every answer should be explainable through evidence, provenance and citations.
