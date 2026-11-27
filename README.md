# Kazene Knowledge Index (KKI)

A decentralized knowledge index connecting ideas,
articles, books, specifications, and human–AI dialogue
through semantic relationships and provenance.

**Version: v0.1.0 (Initial Design)**

---

## 1. Overview

Kazene Knowledge Index (KKI) is a lightweight framework
for connecting distributed knowledge assets.

Rather than centralizing knowledge itself, KKI connects
the locations, meanings, relationships, and provenance
of existing knowledge assets.

The primary objective is not to generate more knowledge,
but to discover connections within accumulated knowledge.

> From knowledge production to knowledge connection,
> and from knowledge connection to knowledge circulation.

---

## 2. Core Philosophy

Knowledge is not an isolated object.

It emerges from questions, develops through dialogue,
takes shape through publication and specification,
and evolves through reflection and reuse.

KKI treats knowledge as an evolving network.

### Fundamental Principles

1. Questions are the origin of knowledge.
2. Knowledge assets remain distributed.
3. Relationships provide additional context and value.
4. Provenance should remain traceable.
5. AI assists discovery rather than determining truth.
6. Human judgment governs confirmed relationships.
7. Knowledge should remain reusable and extensible.

---

## 3. Knowledge Circulation Model

```mermaid
flowchart TD
    Q[Human Questions] --> D[Human-AI Dialogue]

    D --> N[note Articles]
    D --> H[Hatena Blog]
    D --> K[Kindle Books]
    D --> G[GitHub Specifications]

    N --> I[Kazene Knowledge Index]
    H --> I
    K --> I
    G --> I
    D --> I

    I --> R[Reflection and Rediscovery]
    R --> Q
```

KKI serves as a connection layer across existing
knowledge platforms.

It does not require the original assets to be moved
or duplicated.

---

## 4. Supported Knowledge Assets

| Asset Type | Primary Function |
|---|---|
| Human–AI Dialogue | Exploration and knowledge emergence |
| note Article | Ideas and conceptual development |
| Hatena Blog | Analysis and technical explanation |
| Kindle Book | Systematic knowledge and philosophy |
| GitHub Repository | Formal specifications and implementation |
| Custom GPT | Interactive knowledge application |
| Research Material | Evidence and external references |

Additional asset types may be introduced when necessary.

---

## 5. Architecture

KKI consists of three logical layers.

### Layer 1: Asset Registry

Records the identity, location, and basic metadata
of each knowledge asset.

File:

`assets.json`

### Layer 2: Relationship Registry

Records semantic, historical, and functional
relationships between knowledge assets.

File:

`relations.json`

### Layer 3: Concept Index

Provides a human-readable index of major concepts
and thematic knowledge clusters.

File:

`concepts.md`

---

## 6. Asset Model

A knowledge asset may contain the following metadata.

```json
{
  "id": "asset-001",
  "title": "Example Knowledge Asset",
  "type": "article",
  "platform": "note",
  "url": "https://example.com/article",
  "published_at": null,
  "language": "ja",
  "concepts": [
    "human-ai-coevolution",
    "question-driven-ai"
  ],
  "visibility": "public"
}
```

This example is illustrative and does not represent
a registered production asset.

Unknown metadata must not be fabricated.

---

## 7. Relationship Model

KKI records relationships between knowledge assets
rather than treating every connection as equivalent.

| Relationship | Meaning |
|---|---|
| related_to | Semantic or thematic relationship |
| derived_from | Historical derivation |
| origin_of | Origin of another knowledge asset |
| extends | Expansion of an existing concept |
| formalizes | Formal representation of an idea |
| implements | Technical implementation of a concept |
| complements | Functional or conceptual complement |
| revises | Revision of an earlier concept |
| contradicts | Contradiction or competing interpretation |
| references | Explicit reference to another asset |

Example:

```json
{
  "id": "relation-001",
  "source": "asset-001",
  "target": "asset-002",
  "type": "related_to",
  "status": "proposed",
  "proposed_by": "ai",
  "evidence": [],
  "description": "Potential conceptual relationship."
}
```

Both source and target must reference registered assets.

---

## 8. AI-Assisted Knowledge Connection

AI may assist with:

- Concept extraction
- Semantic similarity analysis
- Cross-platform relationship discovery
- Knowledge clustering
- Historical comparison
- Identification of potential contradictions
- Rediscovery of archived knowledge

AI-generated relationships are treated as proposals,
not established facts.

### Relationship Status

| Status | Meaning |
|---|---|
| proposed | Candidate relationship awaiting review |
| confirmed | Relationship reviewed and accepted |
| rejected | Relationship reviewed and rejected |

A confirmed semantic relationship does not necessarily
establish historical influence or derivation.

Historical provenance claims require supporting evidence.

---

## 9. Human–AI Responsibility Boundary

### AI Responsibilities

- Discover potential connections.
- Suggest relevant concepts.
- Organize available information.
- Identify possible inconsistencies.
- Preserve uncertainty.

### Human Responsibilities

- Confirm or reject proposed relationships.
- Evaluate historical provenance.
- Determine publication boundaries.
- Protect confidential information.
- Govern the evolution of the knowledge index.

AI assists connection.

Humans retain interpretive authority.

---

## 10. Knowledge Provenance

KKI aims to preserve the traceability of knowledge
through available records such as:

- Original publication dates
- Source URLs
- Repository commit references
- Explicit citations
- Revision histories
- Documented derivation relationships
- Human-confirmed connections

Publication records provide evidence of documented
knowledge history.

They do not automatically establish originality,
exclusive ownership, or legal priority.

---

## 11. Repository Structure

```text
kazene-knowledge-index/
├── README.md
├── assets.json
├── relations.json
├── concepts.md
└── CHANGELOG.md
```

The initial version requires no dedicated database,
external server, or mandatory AI service.

Markdown and JSON serve as portable and
machine-readable knowledge representations.

---

## 12. Minimal Operational Workflow

```mermaid
flowchart TD
    A[Register Knowledge Asset]
    B[Extract Concepts]
    C[Discover Candidate Relationships]
    D[Human Review]
    E[Confirm Relationship]
    F[Reject Relationship]
    G[Update Knowledge Index]
    H[Rediscover and Reuse Knowledge]

    A --> B
    B --> C
    C --> D

    D -->|Accept| E
    D -->|Reject| F

    E --> G
    F --> G

    G --> H
    H --> C
```

The workflow may be performed manually or with
AI assistance.

Automation is optional.

---

## 13. Design Constraints

KKI follows a minimal design philosophy.

- No mandatory centralized database.
- No mandatory duplication of original content.
- No automatic confirmation of AI-generated relations.
- No fabrication of missing provenance.
- No unauthorized collection of private information.
- No assumption that semantic similarity proves influence.
- No unnecessary expansion of system complexity.

Private dialogue and unpublished materials should remain
outside the public registry unless explicitly authorized.

---

## 14. Relationship to Existing Concepts

KKI may complement the following design concepts.

| Concept | Potential Role |
|---|---|
| Dialogue Archive | Preservation of dialogue records |
| QuestionTube | Question origin and derivation |
| Structural DNA | Knowledge structure representation |
| RZIP | Reusable reasoning skeletons |
| Royalty OS | Knowledge contribution and value circulation |
| Monju OS | Knowledge integration |
| Wind AI Architecture | Distributed intelligence |
| AI Evolution Lineage Graph | Evolution and provenance |

These are conceptual relationships.

Technical integration is not required in v0.1.

---

## 15. Development Roadmap

### v0.1 — Knowledge Index

- Minimal asset registry
- Relationship registry
- Concept index
- Human-reviewed connections

### Optional Future Extensions

- Schema-based validation
- AI-assisted relationship extraction
- Link integrity verification
- Knowledge graph visualization
- Cross-platform semantic search
- Provenance verification
- Knowledge contribution tracking

Future extensions should be introduced only
when practical requirements emerge.

---

## 16. Non-Goals

KKI is not intended to be:

- A centralized knowledge platform
- A replacement for existing publishing services
- A general-purpose search engine
- An autonomous knowledge authority
- A copyright enforcement system
- A financial asset valuation system
- A mandatory AI training platform

KKI connects knowledge without claiming ownership
of the knowledge it references.

---

## 17. Japanese Overview

### Kazene Knowledge Index（KKI）

Kazene Knowledge Indexは、分散して存在する
知識資産を接続するための軽量な知識索引です。

note、はてなブログ、KDP、GitHub、
Custom GPTs、AIとの対話などを、
概念・関係性・来歴によって結びつけます。

知識そのものを中央に集約するのではなく、
知識への経路と関係性を管理します。

AIは関連する知識の発見を支援し、
人間がその妥当性を確認します。

### 基本思想

- 問いは知識の震源である。
- 知識は分散した状態で維持する。
- 知識間の関係性を発見する。
- 思想と知識の来歴を保存する。
- AIは接続を支援し、人間が判断する。
- 過去の知識を反芻し、再利用する。
- 知識の循環から新たな問いを生み出す。

知識の量産から、知識の接続へ。

そして、知識の循環へ。

---

## 18. Project Status

**Current Version:** v0.1.0 (Initial Design)

**Status:** Experimental / Specification-oriented

KKI v0.1 focuses on establishing a minimal
knowledge connection structure.

Automated discovery and external integrations
are not included in the initial scope.

---

## Closing Principle

> Knowledge does not need to reside in one place
> to become one connected ecosystem.

Questions create knowledge.

Relationships connect knowledge.

Circulation renews knowledge.

**Kazene Knowledge Index — KKI**
