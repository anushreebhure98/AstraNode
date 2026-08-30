# AstraNode

A citation-grounded GraphRAG explorer that turns NASA bioscience publications into an inspectable knowledge graph.

**NASA Space Apps Challenge local winner, advanced to global judging**

[Read the full case study](https://anushreebhure98.github.io/case-studies/astranode.html) | [View the portfolio](https://anushreebhure98.github.io/)

## At a glance

| Scope | Result |
|---|---|
| Source corpus | 608 NASA publications |
| Build window | 48 hours |
| Retrieval model | Graph traversal plus grounded generation |
| Product surface | FastAPI service, React interface, D3.js graph exploration |

## Problem

Scientific publications contain relationships that are difficult to discover through keyword search alone. AstraNode was designed to expose connections among experiments, biological entities, missions, and findings while keeping the source evidence visible.

## Architecture

```mermaid
flowchart LR
    A[NASA publications] --> B[Ingestion and chunking]
    B --> C[Entity and relation extraction]
    C --> D[(Neo4j knowledge graph)]
    D --> E[Graph-aware retrieval]
    E --> F[FastAPI]
    F --> G[React and D3.js explorer]
    G --> H[Cited answer and evidence path]
```

## Engineering decisions

1. **Use a graph for connected questions.** Entities and relationships are represented explicitly so retrieval can traverse scientific context instead of returning isolated passages.
2. **Keep citations in the interaction.** Evidence is part of the answer experience, making generated output inspectable.
3. **Separate ingestion from exploration.** Corpus processing, graph construction, service APIs, and the interface can evolve independently.
4. **Prioritize one complete loop.** The challenge build focused on a demonstrable path from source publication to cited exploration.

## Public repository scope

This repository is the public engineering brief for the hackathon project. The architecture, decisions, outcomes, and product narrative are documented here and in the linked case study; the original challenge implementation is not distributed in this repository.

## Stack

Python, FastAPI, Neo4j, GraphRAG, React, D3.js, Gemini, and Llama.
