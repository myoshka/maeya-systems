<p align="center">
  <img src="assets/maeya-github.jpg" alt="Maeya 前屋" width="100%">
</p>

## A living human–AI system for continuity, evidence and pattern recognition

I started using AI to understand recurring patterns in my life, reconstruct timelines and organise evidence. This became [Behavioural Loop Mapping](01-foundations/01-behavioural-loop-mapping.md).

Despite spending much of my adult life in therapy, it was not until the age of 47 that the full diagnostic picture emerged. The process helped me recognise longstanding patterns of masking and [autistic burnout](https://www.autismcrc.com.au/knowledge-centre/reports/autistic-burnout), and compile the documentation that informed formal clinical assessments for autism and CPTSD, alongside my existing ADHD diagnosis.

Understanding autistic burnout, its relationship to masking, cumulative demands and loss of functional capacity, remains an important part of the research.

I began applying the methodology to other areas of my life. The problem they shared was fragmentation. Information, responsibility and support are disconnected across services, organisations and tools. The work examines those relationships and the conditions that allow problems to recur.

## Method and development

I did not begin with an architecture and then apply it to my life. I built this because I needed it.

The system developed through use across health, legal and administrative work, creative practice and civic projects. Its requirements emerged from the consequences of failure: persistent context, source-linked evidence, recoverable workflows, clear task state and reduced repetition.

The local technical build explores how these functions can be made more reliable, accessible and private, with greater control over our own data. Human judgement remains central.

## Human–AI collaboration

There are things within this work that people will recognise as AI-generated. I've intentionally not removed those traces simply to make the work appear exclusively human-authored.

Part of the research is reverse-engineering the collaboration: what came from me, what came from AI, what emerged through the interaction, and where the work of other researchers, engineers, artists and developers made it possible.

The papers acknowledge human–AI co-writing and development where appropriate. Original versions remain available alongside editorial revisions so the process itself can be examined. The [research references](01-foundations/05-research-references.md) trace connections to the people, ideas and technologies involved.

This is about connecting minds, sharing information, learning and helping each other. Authorship records provenance; it is not a claim to ownership of the underlying principle.

## Repository structure

### Public research and documentation

[Foundations](01-foundations/) · [DataViz](dataviz/) · [Assets](assets/)

```text
maeya-systems/
├── README.md
├── 01-foundations/
│   ├── 01-behavioural-loop-mapping.md
│   ├── 02-the-connective-principle.md
│   ├── 03-maeya-as-continuity-layer.md
│   ├── 04-the-ethics-of-constraint.md
│   └── 05-research-references.md
├── 02-research/                 [planned]
├── 03-architecture/             [planned]
├── 04-ethics-governance/        [earlier proposal; review when needed]
├── dataviz/
│   ├── README.md
│   ├── maeya-dataviz-concept-library.md
│   ├── maeya-dataviz-concept-library.html
│   └── maeya_openai_temporal_dataviz.html
└── assets/
    ├── maeya-behavioural-loop-spiral.png
    └── maeya-github.jpg
```

### Publication roadmap

The numbered folders marked as planned recover the earlier public repository proposal from October 2026, alongside the foundations and visualisations now published. They describe intended destinations, not existing directories or a commitment to publish every candidate document.

| Area | Work to prepare or extend |
| --- | --- |
| [Foundations](01-foundations/) | Existing numbered reading sequence, original source reconciliation and maintained research references. |
| `02-research/` — planned | Andy Clark's *Extending Minds with Generative AI*: existing comparative work, source links, convergence, divergence and research questions. Further comparative studies, including autistic burnout, only where substantive work exists. Multi-user pilot study proposal for review. |
| `03-architecture/` — planned | Technical Architecture Whitepaper v2.1; Data Integrity MVP Technical Plan; selected local AI, memory, retrieval, agent execution and verification work suitable for public release. |
| `04-ethics-governance/` — earlier proposal | Further material on continuity ethics, accessibility, data sovereignty, accountability and AI behaviour. The existing Ethics of Constraint paper stays in Foundations; no duplicate or new directory is needed until distinct material is ready. |
| [DataViz](dataviz/) | Longitudinal interaction analysis, temporal and graph visualisation, research methods, source provenance and reproducible results. Update historical datasets only after verification. |
| Applied and creative work — destination to be decided from material | Selected Between the Lines, civic repair, evidence and administrative continuity applications; creative, symbolic and Fieldwork material. Retain source boundaries and review privacy before publication. |
| Development record — destination to be decided from material | Significant implementation decisions, failures, corrections, tests and upstream contributions. Git preserves revisions; publish substantive technical and research findings rather than duplicate the change history. |

The next comparative document is the Clark paper. Recover the existing analysis before preparing it for publication. Link it from the central reference register; do not duplicate external publications.

Add directories and files as substantive material is ready. This roadmap is the intended development view; the private technical repository and canonical source archives remain separate.

### Technical system — private repository

`maeya-system` (singular) contains the reusable, versioned technical layer. The structure below identifies the principal engineering components already present in that separate repository, not folders in the public repository.

```text
maeya-system/
├── Agents/                — agent definitions and profiles
├── Artefacts/             — generated outputs
├── Operations/            — operational workflows
├── Shared/                — shared configuration and resources
├── Wiki/                  — documentation
├── document-system/       — document production tools
├── documentation/         — technical documentation
├── openai-archive-tools/  — archive analysis
├── patches/               — patches and migrations
├── schemas/               — data schemas
├── scripts/               — executable scripts
├── skills/                — reusable agent capabilities
├── tests/                 — verification and regression tests
├── tools/                 — technical tooling
├── AGENTS.md              — machine/project instruction contract
├── SCHEMA.md              — repository schema
└── RUNTIME_BOUNDARY.md     — technical/private boundary
```

This is a repository-level inventory, not evidence that every component is operational.

### Source, artefact and system boundaries

The live continuity store and canonical evidence remain separate from the versioned technical system.

```text
Sources   = original records and evidence
Artefacts = outputs derived from sources
System    = reusable technical infrastructure
```

### For engineers

The technical repository's `AGENTS.md`, `SCHEMA.md` and `RUNTIME_BOUNDARY.md` define the instruction contract, schema and runtime boundary. The `skills/` and `tests/` directories contain reusable capabilities and verification material.

Technical changes should identify the exact problem, preserve source boundaries, use small reversible patches, add or update relevant tests, and report what has actually been verified. Access to the private repository is separate from public research contributions.

## Foundations — reading order

1. [Behavioural Loop Mapping](01-foundations/01-behavioural-loop-mapping.md) — original five-phase reflective model.
2. [The Connective Principle](01-foundations/02-the-connective-principle.md) — connecting existing resources and systems.
3. [Continuity Layer and Root-Cause Repair](01-foundations/03-maeya-as-continuity-layer.md) — practical method and applications.
4. [The Ethics of Constraint](01-foundations/04-the-ethics-of-constraint.md) — dependency, accessibility and accountability.
5. [Research References & Technical Attribution](01-foundations/05-research-references.md) — literature, contributors and implementation references.

## Research and technical development

[DataViz research](dataviz/README.md) · [Concept Library](dataviz/maeya-dataviz-concept-library.md) · [OpenAI longitudinal timeline prototype](dataviz/maeya_openai_temporal_dataviz.html)

The published visual studies use an earlier analytical subset, not the latest archive export. The technical register distinguishes documented implementation, configured components, development work and proposed research.

This repository contains public research and documentation. Reusable technical infrastructure and private source records are maintained separately.

## Contributions

Independent research, corrections, references and collaboration are welcome through [GitHub Issues](https://github.com/myoshka/maeya-systems/issues). Please preserve source attribution and distinguish evidence from interpretation. Do not post private source material.

The aim is to understand what works, where it fails and what can be shared or improved.

## Attribution and reuse

Please cite the original sources. Behavioural Loop Mapping, Continuity Layer and The Ethics of Constraint retain their existing [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/) terms: sharing with attribution, without distributing adaptations under that licence.

Other material has no blanket reuse licence. Third-party work retains its own terms.

[Original documents and rights notices](https://github.com/myoshka/maeya-systems/tree/6a69284158da2da6abeaa606a2e76c22368424de/01-foundations) · [Git history](https://github.com/myoshka/maeya-systems/commits/main/)
