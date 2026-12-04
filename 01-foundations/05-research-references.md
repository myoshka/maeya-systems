# MAEYA 前屋 — Research References & Technical Attribution

**Maintainer:** Myoshka  
**Register:** v0.4 · 4 December 2026  
**Reading order:** 05 · [Attribution and reuse](../README.md#attribution-and-reuse)  
**Companion to:** [Behavioural Loop Mapping — A Reflective Model for Trauma Pattern Recognition and Self-Directed Healing](./01-behavioural-loop-mapping.md)

## Purpose

References for attribution, comparison and collaboration across psychology, cognitive science, human–AI research and technical development. The register is selective and open to correction; see Section 10 for evidence boundaries.

[Return to the foundation paper](./01-behavioural-loop-mapping.md) · [Longitudinal research and data visualisation](../dataviz/README.md) · [Public repository](https://github.com/myoshka/maeya-systems)

## Contents

- [1. Psychological and behavioural foundations](#1-psychological-and-behavioural-foundations)
- [2. Memory, trauma and cognitive accessibility](#2-memory-trauma-and-cognitive-accessibility)
- [3. Creative, symbolic and ritual practice](#3-creative-symbolic-and-ritual-practice)
- [4. The five-phase model and literature map](#4-the-five-phase-model-and-literature-map)
- [5. Extended cognition and human–AI collaboration](#5-extended-cognition-and-humanai-collaboration)
- [6. AI engineering, memory and verification](#6-ai-engineering-memory-and-verification)
- [7. Technical attribution and implementation record](#7-technical-attribution-and-implementation-record)
- [8. Maeya's original work and chronology](#8-maeyas-original-work-and-chronology)
- [9. Research questions and contribution pathways](#9-research-questions-and-contribution-pathways)
- [10. Provenance, limitations and maintenance](#10-provenance-limitations-and-maintenance)

## How to read the register

Sections 1–3 distinguish foundational parallels from further reading; Sections 5–6 identify comparative and relevant research. Section 7 records technical use, configuration, architectural roles, evaluation and upstream attribution. Section 8 records original work. Unestablished details are identified where they matter. Links lead to publications, bibliographic records, project documentation or model cards; inclusion does not imply full-text review.

## 1. Psychological and behavioural foundations

The following are foundational parallels named in the original model, not evidence that their primary literature was consulted during development. Expressive arts are addressed in Section 3.

| ID | Model / original reference | Relevance and boundary |
| --- | --- | --- |
| P01 | Schwartz, R. C. (1995). [*Internal Family Systems Therapy*](https://www.ncbi.nlm.nih.gov/nlmcatalog/9501945). Guilford Press. | Protective responses and internal parts; naming a Loop is not an IFS intervention. |
| P02 | White, M., & Epston, D. (1990). [*Narrative Means to Therapeutic Ends*](https://www.loc.gov/item/89048776/). Norton. | Externalisation, narrative reconstruction and separating identity from the problem; AI reordering is not practitioner-delivered Narrative Therapy. |
| P03 | Beck, A. T., Rush, A. J., Shaw, B. F., & Emery, G. (1979). *Cognitive Therapy of Depression*. Guilford Press. [Bibliographic review](https://pubmed.ncbi.nlm.nih.gov/11982561/). | Relationships among cognition, emotion and behaviour; linked record is a later book review. |
| P04 | Linehan, M. M. (1993). [*Cognitive-Behavioral Treatment of Borderline Personality Disorder*](https://www.ncbi.nlm.nih.gov/nlmcatalog/9305135). Guilford Press. | Behavioural chain analysis, response patterns and regulation; no diagnosis implied. |
| P05 | Young, J. E., Klosko, J. S., & Weishaar, M. E. (2003). [*Schema Therapy: A Practitioner's Guide*](https://www.guilford.com/books/Schema-Therapy/Young-Klosko-Weishaar/9781593853723). Guilford Press. | Developmental patterns, coping responses and pattern-breaking; Loops are not equivalent to clinical schemas. |
| P06 | Shapiro, F. (1989). [Efficacy of the eye movement desensitization procedure in the treatment of traumatic memories](https://doi.org/10.1002/jts.2490020207). *Journal of Traumatic Stress*, 2, 199–223. | Trauma-linked recall and memory processing; no EMDR or bilateral stimulation is administered. |
| P07 | Brom, D., et al. (2017). [Somatic Experiencing for posttraumatic stress disorder: A randomized controlled outcome study](https://doi.org/10.1002/jts.22189). *Journal of Traumatic Stress*, 30, 304–312. | Bodily sensations and embodied experience; intervention-specific evidence does not transfer to the model. |
| P08 | Moreno, J. L. (1946). [*Psychodrama*, Vol. 1](https://search.worldcat.org/title/741254701). Beacon House. | Expression, roles and enactment; symbolic action is not necessarily psychodrama. |
| P09 | Jung, C. G., et al. (1964). [*Man and His Symbols*](https://ofj.org/library/man-and-his-symbols/). Doubleday. | Jungian techniques; symbolic meanings remain user-defined rather than assigned archetypal explanations. |

### Clinical boundary

[NICE NG116 — Post-traumatic stress disorder](https://www.nice.org.uk/guidance/ng116/chapter/Recommendations) (2018) provides a UK clinical reference for trauma-focused CBT and EMDR. This is a clinical-boundary reference, not an endorsement of the model.

Reflective and expressive practices are not validated treatment protocols. AI-assisted reconstruction is fallible; it must not be used to establish the factual accuracy of a recollection or to suggest that an unremembered event occurred. Human judgement, source distinction, consent and appropriate clinical review remain essential.

## 2. Memory, trauma and cognitive accessibility

Theoretical comparisons and research relevant to assessment preparation. Direct influence is not assumed.

| ID | Publication | Relevance |
| --- | --- | --- |
| P10 | Conway, M. A., & Pleydell-Pearce, C. W. (2000). [The construction of autobiographical memories in the self-memory system](https://doi.org/10.1037/0033-295X.107.2.261). *Psychological Review*, 107, 261–288. | Reconstructive autobiographical memory, identity and context; Associative Recall and reordering. |
| P11 | Ehlers, A., & Clark, D. M. (2000). [A cognitive model of posttraumatic stress disorder](https://doi.org/10.1016/S0005-7967(99)00123-0). *Behaviour Research and Therapy*, 38, 319–345. | Trauma memory, appraisals, perceived threat and maintaining responses. |
| P12 | Nader, K., Schafe, G. E., & LeDoux, J. E. (2000). [Fear memories require protein synthesis in the amygdala for reconsolidation after retrieval](https://doi.org/10.1038/35021052). *Nature*, 406, 722–726. | Experimental animal-memory reconsolidation; does not establish neural reconsolidation through AI reordering. |
| P13 | Kube, T., Berg, M., Kleim, B., & Herzog, P. (2020). [Rethinking post-traumatic stress disorder — A predictive processing perspective](https://doi.org/10.1016/j.neubiorev.2020.04.014). *Neuroscience & Biobehavioral Reviews*, 113, 448–460. | Expectations, trauma and recurrent perception or response; theoretical comparison. |
| P14 | Linson, A., Parr, T., & Friston, K. J. (2020). [Active inference, stressors, and psychological trauma: A neuroethological model of (mal)adaptive explore-exploit dynamics in ecological context](https://doi.org/10.1016/j.bbr.2019.112421). *Behavioural Brain Research*, 380, 112421. | Formal accounts of adaptive behaviour and stress; no active-inference implementation established. |
| P15 | Murray, D., Lesser, M., & Lawson, W. (2005). [Attention, monotropism and the diagnostic criteria for autism](https://doi.org/10.1177/1362361305051398). *Autism*, 9, 139–156. | Attention allocation, intense focus and transitions; cognitive accessibility, not diagnosis. |
| P19 | Autism CRC (2023). [Investigating autistic burnout](https://www.autismcrc.com.au/knowledge-centre/reports/autistic-burnout). Research report. | Exhaustion, withdrawal, executive-function difficulties and reduced functioning; reference identified in autism assessment preparation. |
| P20 | Raymaker, D. M., et al. (2020). [“Having All of Your Internal Resources Exhausted Beyond Measure and Being Left with No Clean-Up Crew”: Defining Autistic Burnout](https://doi.org/10.1089/aut.2019.0079). *Autism in Adulthood*, 2(2). | Cumulative demands, masking, barriers to support, loss of skills and reduced tolerance to stimulus; related foundational research. |

## 3. Creative, symbolic and ritual practice

Further reading on expressive writing, flow and ritual, not explanations of user-defined symbolic meaning.

| ID | Publication | Relevance |
| --- | --- | --- |
| P16 | Pennebaker, J. W., & Beall, S. K. (1986). [Confronting a traumatic event: Toward an understanding of inhibition and disease](https://pubmed.ncbi.nlm.nih.gov/3745650/). *Journal of Abnormal Psychology*, 95, 274–281. | Expressive writing and disclosure; no general clinical effect assumed. |
| P17 | Csikszentmihalyi, M., & Csikszentmihalyi, I. S. (Eds.). (1988). [*Optimal Experience: Psychological Studies of Flow in Consciousness*](https://doi.org/10.1017/CBO9780511621956). Cambridge University Press. | Flow and sustained engagement; Flow-State Mapping is a distinct practice. |
| P18 | Norton, M. I., & Gino, F. (2014). [Rituals alleviate grieving for loved ones, lovers, and lotteries](https://doi.org/10.1037/a0031772). *Journal of Experimental Psychology: General*, 143, 266–272. | Ritual after loss and perceived control; does not assign meaning to Anchors, Drops, Transmissions or Field acts. |

Artwork, unsent letters, shrines, offerings, Anchors and Fieldwork are part of the original model. Preserve their authored meanings separately from interpretation. Specialist expressive-arts literature remains to be reviewed; no claim of credentialed art therapy is made.

## 4. The five-phase model and literature map

| Phase | Comparative literature | Practice |
| --- | --- | --- |
| 1. Associative Recall | P06, P10–P12 | Capture memory fragments, sensory associations and events as they arise, preserving uncertainty. |
| 2. Flow-State Mapping | P02, P09, P16–P17 | Free expression through narrative, voice, art and movement. |
| 3. AI-Assisted Reordering | P02, P10, C01–C05 | Re-sequence and externalise material through AI while preserving sources and human authorship. |
| 4. Loop Pattern Recognition | P01, P03–P05, P11, P13–P15 | Examine repeated behavioural and contextual structures; distinguish observations from proposed relationships. |
| 5. Emotional Processing & Ritual Action | P07–P09, P16, P18 | Self-directed creative and symbolic action, Anchors and Fieldwork. |

The phases are non-linear; the mapping does not establish clinical equivalence or a validated mechanism.

## 5. Extended cognition and human–AI collaboration

C01–C03 are identified comparative research; C05, C09 and C10 are comparative leads awaiting fuller source review. The remaining entries are relevant research for examination.

### Extended mind, external memory and distributed cognition

| ID | Publication / project | Relevance |
| --- | --- | --- |
| C01 | Clark, A., & Chalmers, D. J. (1998). [The extended mind](https://doi.org/10.1093/analys/58.1.7). *Analysis*, 58, 7–19. | Cognition incorporating external resources; continuity and reliable access in coupled systems. |
| C02 | Clark, A. (2025, 19 May). [Extending Minds with Generative AI](https://doi.org/10.1038/s41467-025-59906-9). *Nature Communications*, 16, 4627. | Hybrid cognition, personalised cognitive resources and responsible reliance on AI; examined in later comparative work. |
| C03 | Smart, P., Clowes, R., & Clark, A. (2025, 6 June). [ChatGPT, extended: large language models and the extended mind](https://doi.org/10.1007/s11229-025-05046-y). *Synthese*, 205, 242. | Digital Andy and retrieval-augmented access to personal intellectual material; external knowledge versus model output. Adoption not established. |
| C04 | Risko, E. F., & Gilbert, S. J. (2016). [Cognitive offloading](https://doi.org/10.1016/j.tics.2016.07.002). *Trends in Cognitive Sciences*, 20, 676–688. | Cognitive effort saved through offloading versus verification and correction costs. |
| C05 | Hutchins, E. (1995). [How a cockpit remembers its speeds](https://doi.org/10.1207/s15516709cog1903_1). *Cognitive Science*, 19, 265–288. | Distributed representations and coordination between people and tools. |

**Chronology:** C02 and C03 appeared in May and June 2025; the foundation PDF filename is July 2025. Comparative work is recorded in 2026. First encounters, passages used and the complete bibliography require source-log verification.

### Human–AI interaction and research methodology

| ID | Publication | Relevance |
| --- | --- | --- |
| C06 | Amershi, S., et al. (2019). [Guidelines for human–AI interaction](https://doi.org/10.1145/3290605.3300233). CHI 2019. | Predictability, correction, feedback, user control and recovery. |
| C07 | Lee, H.-P., et al. (2025). [The impact of generative AI on critical thinking: Self-reported reductions in cognitive effort and confidence effects from a survey of knowledge workers](https://doi.org/10.1145/3706598.3713778). CHI 2025. | Cognitive effort, trust and verification; self-reported results do not establish cognitive change in this case. |
| C08 | Lin, B., Bouneffouf, D., Landa, Y., Jespersen, R., Corcoran, C., & Cecchi, G. (2025, 15 May). [COMPASS: Computational mapping of patient-therapist alliance strategies with language modeling](https://doi.org/10.1038/s41398-025-03379-3). *Translational Psychiatry*, 15, 166. | Computational analysis of therapy dialogue; distinct from longitudinal human–AI interaction across lived domains. |
| C09 | Zimmerman, J., Forlizzi, J., & Evenson, S. (2007). [Research through design as a method for interaction design research in HCI](https://doi.org/10.1145/1240624.1240704). CHI 2007. | Design and construction as research; failure-driven development. |
| C10 | Star, S. L., & Ruhleder, K. (1996). [Steps toward an ecology of infrastructure: Design and access for large information spaces](https://doi.org/10.1287/isre.7.1.111). *Information Systems Research*, 7, 111–134. | Infrastructure as situated practice; fragmentation, dependency and accessibility. |

Additional leads identified in earlier Maeya discussions: Douglas Engelbart's *Augmenting Human Intellect* (1962) and NLS/Augment; autobiographical design (Neustaedter & Sengers, 2012); living in a prototype (Desjardins & Wakkary, 2016); and critiques of extended cognition associated with Kenneth Aizawa. The exact editions, source links and extent of earlier comparison require bibliographic and archive verification before assigning fuller attribution records.

## 6. AI engineering, memory and verification

Technical comparisons and possible evaluation methods, not a list of implemented architectures or benchmarks.

| ID | Publication | Relevance |
| --- | --- | --- |
| T01 | Vaswani, A., et al. (2017). [Attention is all you need](https://arxiv.org/abs/1706.03762). NeurIPS 2017. | Transformer foundations; not a full proprietary model description. |
| T02 | OpenAI (2023). [GPT-4 technical report](https://arxiv.org/abs/2303.08774). | Historical GPT-family context; does not establish all model identities, training data or causes of particular responses. |
| T03 | Lewis, P., et al. (2020). [Retrieval-augmented generation for knowledge-intensive NLP tasks](https://arxiv.org/abs/2005.11401). NeurIPS 2020. | External retrieval and grounding; evaluate retrieval fidelity and source authority. |
| T04 | Park, J. S., et al. (2023). [Generative agents: Interactive simulacra of human behavior](https://arxiv.org/abs/2304.03442). UIST 2023. | Agent memory, reflection and planning; not a simulation of autonomous human identities. |
| T05 | Packer, C., et al. (2023). [MemGPT: Towards LLMs as operating systems](https://arxiv.org/abs/2310.08560). | External memory management beyond the model context window. |
| T06 | Liu, N. F., et al. (2024). [Lost in the middle: How language models use long contexts](https://aclanthology.org/2024.tacl-1.9/). *Transactions of the ACL*, 12, 157–173. | Reliable utilisation of available context; instruction and retrieval audits. |
| T07 | Maharana, A., et al. (2024). [Evaluating very long-term conversational memory of LLM agents](https://aclanthology.org/2024.acl-long.747/). ACL 2024. [LoCoMo project](https://snap-research.github.io/locomo). | Longitudinal recall, summarisation and temporal reasoning; benchmark dialogues differ from lived records. |
| T08 | Wu, D., et al. (2025). [LongMemEval: Benchmarking chat assistants on long-term interactive memory](https://arxiv.org/abs/2410.10813). ICLR 2025; preprint 2024. [Benchmark repository](https://github.com/xiaowu0162/LongMemEval). | Extraction, multi-session and temporal reasoning, knowledge updates and abstention; possible continuity tests. |
| T09 | Edge, D., et al. (2024). [From Local to Global: A Graph RAG Approach to Query-Focused Summarization](https://arxiv.org/abs/2404.16130). [Microsoft GraphRAG](https://github.com/microsoft/graphrag). | Entity graphs and community summaries for corpus-wide queries; adoption of Microsoft's implementation not established. |

### Existing analytical methods

The [DataViz documentation](../dataviz/README.md) records an earlier analytical pass using TF-IDF, cosine similarity, Jaccard overlap, connected components, temporal aggregation and bigram recurrence. Later work uses the 31 October 2026 export as its source target and explores timestamp-level timelines and graph representations. Current corpus totals are not asserted here. Candidate relationships require source verification.

## 7. Technical attribution and implementation record

Based on versioned configurations and development records through November 2026, reviewed 4 December. Documented use or tests do not establish current operation; configuration does not establish execution. Evaluation denotes development or investigation, not verified deployment. Upstream attribution identifies contributing technology. Retired components remain in Git history.

### Language and multimodal models

| ID | Model / developer / official reference | Evidence status and role |
| --- | --- | --- |
| M01 | [ChatGPT](https://chatgpt.com/) — OpenAI; GPT family, see T02. | **Documented use.** Original interaction environment; historical model revisions not established. |
| M02 | [Qwen3.6-35B-A3B-NVFP4](https://huggingface.co/nvidia/Qwen3.6-35B-A3B-NVFP4) — Alibaba Qwen; NVIDIA quantised release (28 May 2026). | **Configured.** Technical Builder and Diagnosis model; current selection and execution unverified. |
| M03 | [Devstral Small 2 24B Instruct](https://huggingface.co/mistralai/Devstral-Small-2-24B-Instruct-2512) — Mistral AI. | **Configured.** Coding-model alias; exact checkpoint and execution unverified. |
| M04 | [Qwen2.5-VL](https://arxiv.org/abs/2502.13923) — Alibaba Qwen. [Qwen2.5-VL-3B-Instruct model card](https://huggingface.co/Qwen/Qwen2.5-VL-3B-Instruct). | **Configured.** Quantised vision-language model; conversion provenance and deployment unverified. |
| M05 | [Codex](https://openai.com/codex/) — OpenAI. | **Configured.** Technical verification provider; exact model and execution unverified. |
| M06 | [Llama 3.1 8B](https://huggingface.co/meta-llama/Meta-Llama-3.1-8B-Instruct) — Meta. | **Evaluation.** November txt2kg stack default; download and extraction unverified. |

### Projects and infrastructure

| ID | Project / original developer / source | Role and evidence |
| --- | --- | --- |
| I01 | [Hermes Agent](https://github.com/NousResearch/hermes-agent) — Nous Research. | **Documented use.** Agent execution, profiles, skills and orchestration; September 2026 invocation and persistence tests. |
| I02 | [OpenViking](https://github.com/volcengine/OpenViking) — Volcengine. | **Documented use.** Semantic retrieval and context indexing; October 2026 v0.4.19 persistence and retrieval tests. |
| I03 | [NVIDIA DGX Spark](https://build.nvidia.com/spark) — NVIDIA. | **Documented use.** Local compute for agents, archive analysis, model serving and graph experiments. |
| I04 | [NVIDIA Model Optimizer](https://github.com/NVIDIA/Model-Optimizer) — NVIDIA. | **Upstream.** Used to produce M02 according to the model card; direct use not established. |
| I05 | [Obsidian](https://obsidian.md/) — Obsidian. | **Architectural role.** Durable human-readable knowledge; current mounts and synchronisation unverified. |
| I06 | [Notion](https://www.notion.com/) — Notion. | **Architectural role.** Operational project and case state. |
| I08 | [Git](https://git-scm.com/) and [GitHub](https://github.com/) — Git community and GitHub. | **Repository-verified.** Version history, system material and public documentation. |
| I09 | [Docker](https://www.docker.com/) — Docker. | **Documented use.** Bounded execution environment; live configuration unverified. |
| I10 | [SQLite](https://sqlite.org/) — SQLite project. | **Documented use.** Archive reconstruction and timestamp-level preview; export completeness pending reconciliation. |
| I11 | [txt2kg — Build Knowledge Graphs](https://build.nvidia.com/spark/txt2kg) · [DGX Spark Playbooks](https://github.com/NVIDIA/dgx-spark-playbooks) — NVIDIA. | **Evaluation.** Triple extraction, graph storage and visual exploration; November browser access reported. |
| I12 | [Neo4j](https://neo4j.com/docs/) — Neo4j. | **Evaluation.** Graph storage and traversal; empty graph reported on 24 November. |
| I13 | [Qdrant](https://qdrant.tech/documentation/) — Qdrant. | **Evaluation.** Optional vector search in txt2kg; enablement and ingestion unverified. |
| I14 | [Ollama](https://ollama.com/) · [vLLM](https://docs.vllm.ai/) — respective open-source projects. | **Evaluation.** Local model serving explored in November; live selection and repeatable inference unverified. |
| I15 | [Cambridge Intelligence: KronoGraph, KeyLines and ReGraph](https://developers.cambridge-intelligence.com/docs) — Cambridge Intelligence. | **Evaluation.** Event timelines and relationship visualisation; compatible output formats specified in November, SDK integration unverified. |

### Graph-based retrieval and visual exploration

November Spark development investigates graph extraction, traversal and semantic retrieval using the txt2kg stack (I11–I14). A populated archive graph and end-to-end retrieval are unverified. The identity of any separate OpenGraphRAG implementation remains unknown; T09 is a related paper, not its attribution.

The timeline preview is separate. Graph edges and semantic matches are candidate relationships, not verified facts or causal mechanisms. See [DataViz](../dataviz/README.md) for visualisation methods.

Third-party components retain their own attribution and licence conditions.

## 8. Maeya's original work and chronology

Public documents are linked; unpublished records require source, rights and privacy review before release.

| ID | Work | Date / status / relevance |
| --- | --- | --- |
| A01 | [Behavioural Loop Mapping](./01-behavioural-loop-mapping.md) | 1 July 2025 (PDF filename; copyright 2024–2025). Earlier Markdown filename dated 2026; missing source material and exact chronology remain to be reconciled. |
| A02 | *Maeya — Technical Architecture Whitepaper* | December 2025. Pattern Engine, Loop Engine, Mirror Engine, Symbolic OS and Translation Engine; described capabilities, not verified software. |
| A03 | [The Ethics of Constraint](./04-the-ethics-of-constraint.md) | 2025 (copyright year). Continuity ethics, traceability, dependency and system behaviour. |
| A04 | [Maeya — The Connective Principle](./02-the-connective-principle.md) | 27 June 2026. Connection and continuity across individual, community, institutional and societal scales. |
| A05 | [Maeya as a Continuity Layer](./03-maeya-as-continuity-layer.md) | 10 July 2026; Myoshka / Safi. Lived experience, evidence, recurrence and root-cause repair. |
| A06 | Extended cognition comparative research | Later comparison with Clark and related research; November Spark bibliography, evidence ledger and findings pending inspection. |
| A07 | [Longitudinal archive analysis and DataViz](../dataviz/README.md) | Earlier analytical pass and design studies; November timestamp-level preview and graph-compatible outputs. Public figures describe the earlier subset. |
| A08 | Agentic Architecture | Development record: execution, authority, persistent state, verification and bounded continuation. Implementation and repeatability require verification. |
| A09 | *Deterministic Harmonics and Geometric Behavioral Architectures: Cross-Modal Analysis* | Exploratory geometric and cross-modal propositions; external scientific claims and bibliography require independent review. |
| A10 | *Research Proposal: A Multi-User Pilot Study of MAEYA 前屋, an AI-Assisted Cognitive Scaffolding System for Neurodivergent and Trauma-Impacted Populations* | Proposed study of transferability beyond a single user, protocol enforcement and machine-readable Loop schemas. No completed pilot established. |
| A11 | Spark graph-based retrieval development | November 2026 txt2kg experiment; archive ingestion, graph population and retrieval quality unverified. See T09, I11–I14. |

## 9. Research questions and contribution pathways

Independent examination of a component does not require endorsement of the entire system.

| Research strand | Specific question | Starting references |
| --- | --- | --- |
| Behavioural Loop Mapping | Can independent reviewers distinguish observed recurrence from proposed explanatory Loops using the same evidence? | P01–P15, A01 |
| Narrative and symbolic practice | Can user-authored meaning and temporal context be preserved without imposing interpretive categories? | P02, P09, P16–P18 |
| Extended cognition | When does sustained AI-assisted work support continuity, and when does dependence increase the cost of failure? | C01–C05 |
| Cognitive accessibility | Which forms of assistance reduce repeated work, task-switching and correction burden, and under what conditions? | P15, C04, C06–C07 |
| Autistic burnout | How do masking, cumulative demands and administrative burden relate to changes in functional capacity and support needs? | P19–P20, A05 |
| Longitudinal human–AI behaviour | Can observable response, correction, tool and outcome sequences be measured without inferring hidden platform mechanisms? | C08, T06–T08 |
| Engineering reliability | Can retrieval, task continuation, knowledge updates and recovery be independently verified across sessions and failures? | T03–T09, I01–I02 |
| Graph-based continuity | Can candidate relationships be retrieved and visually examined with traceable source links? | T09, I11–I15, A07, A11 |
| Research through design | How can development decisions, failures and changes remain traceable to actual use? | C09–C10, A08 |

Questions, corrections and bounded review proposals can be raised through [GitHub Issues](https://github.com/myoshka/maeya-systems/issues). Do not submit personal clinical, legal or other sensitive source records to a public issue.

## 10. Provenance, limitations and maintenance

### Evidence boundaries

- External publication dates, dates of discovery and dates of implementation are distinct.
- A paper or model's existence does not establish influence on original development.
- A configured model does not establish execution; a documented successful test does not establish present reliability.
- Original evidence, generated artefacts, inferred relationships and technical system material remain separate.
- Historical archive counts must be associated with their exact export, ingestion and analysis pass. Earlier public DataViz figures must not be described as the latest dataset.
- No current archive totals are asserted here. The latest export, ingestion manifest, coverage and reproducible analysis counts require canonical-source reconciliation.
- This register does not assert empirical validation, diagnosis, treatment efficacy or causal relationships on the basis of literature similarity.

### Record format for future additions

Keep stable IDs; do not reuse retired IDs. Record author/developer, title, publication date/version, source link, relationship, evidence of use, first encounter if known, convergence/divergence, open questions and applicable attribution or licence.

### Outstanding source review

1. Reconcile the foundation transcription with the original 2025 PDF and preserve its historical wording and provenance.
2. Recover the full extended-cognition comparative bibliography and source ledger from the November 2026 Spark research outputs; distinguish examined papers from leads.
3. Reconcile the latest OpenAI export against its ingestion manifest, coverage and derived analytical records before updating any public dataset claims.
4. Establish historical model/version attribution from actual interaction records and current technical deployment through configuration readback and runtime evidence.
5. Verify remaining bibliography links and full texts where detailed claims are made.
6. Reconcile November graph and timeline development with live Spark configuration, archive coverage, source links and repeatability tests. Identify the exact OpenGraphRAG implementation if distinct from txt2kg.

Third-party references do not imply affiliation, endorsement or relicensing. See [Attribution and reuse](../README.md#attribution-and-reuse).


---

[Foundations reading order](../README.md#foundations--reading-order) · [Previous](04-the-ethics-of-constraint.md)
