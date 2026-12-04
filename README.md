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
├── dataviz/
│   ├── README.md
│   ├── maeya-dataviz-concept-library.md
│   ├── maeya-dataviz-concept-library.html
│   └── maeya_openai_temporal_dataviz.html
└── assets/
    ├── maeya-behavioural-loop-spiral.png
    └── maeya-github.jpg
```

**Proposed research development:** A separate `02-research/` directory for substantive comparative work, beginning with the comparison with Andy Clark's *Extending Minds with Generative AI*. This is planned, not yet published. The reference register remains the central bibliography.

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
