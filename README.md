<p align="center">
  <img src="assets/maeya-github.jpg" alt="Maeya 前屋" width="100%">
</p>

## A living human–AI system for continuity, evidence and pattern recognition

I began using AI to map recurring patterns in my life, reconstruct timelines and organise evidence. This developed into [Behavioural Loop Mapping](01-foundations/01-behavioural-loop-mapping.md).

The process helped me recognise masking and [autistic burnout](https://www.autismcrc.com.au/knowledge-centre/reports/autistic-burnout) and assemble clinical evidence for assessments and diagnoses of autism, ADHD and CPTSD at 47.

## Method and development

The system developed through use across health, legal and administrative work, creative practice and civic projects. Its requirements emerged from the consequences of failure: persistent context, source-linked evidence, recoverable workflows, clear task state and reduced repetition.

## Local build and personal data

The local build puts the individual at the centre, with greater control over their own data and how it is accessed and used.

The [connective principle](01-foundations/02-the-connective-principle.md) is to map relationships, reconnect fragmented information and restore continuity. By tracing problems back to their causes, the aim is to identify where intervention can prevent recurrence rather than repeatedly manage its consequences. Human judgement remains central.

## Human–AI collaboration

There are things within this work that people will recognise as AI-generated. I've intentionally not removed those traces simply to make the work appear exclusively human-authored.

Part of the research is reverse-engineering the collaboration: what came from me, what came from AI, what emerged through the interaction, and where the work of other researchers, engineers, artists and developers made it possible.

The papers acknowledge human–AI co-writing and development where appropriate. Original versions remain available alongside editorial revisions so the process itself can be examined. The [research references](01-foundations/05-research-references.md) trace connections to the people, ideas and technologies involved.

I started this work because I couldn't afford therapy or access legal support. It changed how I understood myself and helped me prepare evidence and navigate systems. The aim is to connect knowledge about trauma and neurodiversity with the support people need, not replace that support.

## Repository structure

### Public repository — intended layout

Numbering establishes the publication sequence. Planned folders are not yet created; the existing `dataviz/` path is retained until any move is verified. Assets support the content and sit outside the sequence.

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
├── 02-research/              [planned]
├── 03-architecture/          [planned]
├── 04-ethics-governance/     [planned, subject to distinct material]
├── 05-dataviz/               [target name; currently dataviz/]
│   ├── README.md
│   ├── maeya-dataviz-concept-library.md
│   ├── maeya-dataviz-concept-library.html
│   └── maeya_openai_temporal_dataviz.html
├── 06-system/                [proposed public release area]
├── 07-applied-and-creative/  [proposed]
└── assets/
    ├── maeya-behavioural-loop-spiral.png
    └── maeya-github.jpg
```

### Publication roadmap

| Area | Content and development |
| --- | --- |
| [01 Foundations](01-foundations/) | Original methodology, source reconciliation and research references. |
| 02 Research | Clark's *Extending Minds with Generative AI* comparison; autistic burnout research; multi-user pilot proposal. Link to original papers. |
| 03 Architecture | Technical Architecture Whitepaper v2.1, Data Integrity MVP Technical Plan, local AI, memory, retrieval and verification architecture. |
| 04 Ethics and governance | Accessibility, continuity ethics, data sovereignty, accountability and AI behaviour. Extend the existing foundation paper rather than duplicate it. |
| [05 DataViz](dataviz/) | Longitudinal analysis, timelines, graphs, research methods, provenance and reproducible results. Verify datasets before updating figures. |
| 06 System | Selected reusable agents, skills, Wiki material, schemas, tools, workflows, patches, documentation and tests; development findings, failures, corrections and upstream contributions. |
| 07 Applied and creative work | Between the Lines, civic repair, evidence and administrative continuity, artwork, symbolic practice and Fieldwork. |

The next publication is the existing Clark comparative research, linked from the reference register. Add other material when ready, subject to source, rights and privacy review. Public system releases require separate review; the technical repository remains the authoritative source, not a competing implementation.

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

## Foundations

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

I want this work to remain freely available, without a paywall, and for others to develop and improve it. That means acknowledging the people whose work made it possible and sharing what we learn in return.

I want AI we can inspect and trust, with our data under our control and used for our benefit. Systems should work for people, not extract value from them.

Independent research, corrections, references and collaboration are welcome through [GitHub Issues](https://github.com/myoshka/maeya-systems/issues). Please preserve source attribution and distinguish evidence from interpretation. Do not post private source material.

## Attribution and reuse

Please cite the original sources. Behavioural Loop Mapping, Continuity Layer and The Ethics of Constraint retain their existing [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/) terms: sharing with attribution, without distributing adaptations under that licence.

Other material has no blanket reuse licence. Third-party work retains its own terms.

[Original documents and rights notices](https://github.com/myoshka/maeya-systems/tree/6a69284158da2da6abeaa606a2e76c22368424de/01-foundations) · [Git history](https://github.com/myoshka/maeya-systems/commits/main/)
