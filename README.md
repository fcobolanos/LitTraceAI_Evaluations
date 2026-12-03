# A Preliminary Research Agenda for AI-Assisted Literature Review

<p align="center">
<a href="https://github.com/fcobolanos/LitTraceAI_Implementation"><img alt="LitTraceAI Implementation" src="https://img.shields.io/badge/LitTraceAI_Implementation-2563eb?style=for-the-badge"></a>
<a href="#-expert-evaluation-results"><img alt="Expert Evaluation Results" src="https://img.shields.io/badge/Expert_Evaluation_Results-475569?style=for-the-badge"></a>
<a href="#-preliminary-research-agenda"><img alt="Research Agenda" src="https://img.shields.io/badge/Research_Agenda-475569?style=for-the-badge"></a>
<a href="./Guidance%20Resources/Checklist_Guidance_for_AI-Assisted_Literature_Review_Tools.xlsx"><img alt="Design Guidance" src="https://img.shields.io/badge/Design_Guidance-475569?style=for-the-badge"></a>
</p>

This repository presents a preliminary research agenda for advancing AI-Assisted Literature Review (AILR) tools. The agenda is informed by an expert evaluation of LitTraceAI (Literature Traceability using Artificial Intelligence), a research prototype developed to operationalise an architecture for AI-assisted literature review.

The empirical foundation draws on two complementary stages of the evaluation. **Step 1 (Evaluation Session)** examined the quality of AI-generated literature review sections through comparative assessments and predefined quality criteria. **Step 2 (Open Discussion)** explored experts' perspectives on LitTraceAI's capabilities, limitations, potential uses, and opportunities for improvement.

Together, these findings provide an empirical basis for identifying technical, methodological, Human-AI, and ethical considerations relevant to the future development and evaluation of AILR tools. The proposed agenda identifies eight research areas and is accompanied by a practical design guidance checklist. It is intended as a starting point for further investigation rather than an exhaustive or definitive framework.

The following figure provides an overview of the eight interconnected research areas that constitute the proposed preliminary research agenda.

![Eight research directions for AI-Assisted Literature Review tools](./images/Research_Agenda.png)

## 📖 Repository Organisation

The repository is organised into the following sections.

| Section | Description |
|---|---|
| [Overview](#-overview) | Introduces the empirical and conceptual foundations of the research agenda. |
| [Expert Evaluation Results](#-expert-evaluation-results) | Presents the principal findings from the Evaluation Session (Step 1) and the detailed thematic findings from the Open Discussion (Step 2). |
| [Preliminary Research Agenda](#-preliminary-research-agenda) | Describes eight proposed areas for advancing AI-assisted literature review tools. |
| [Design Guidance Checklist](#-design-guidance-checklist) | Provides practical considerations derived from the research agenda. |
| [Repository Materials](#-repository-materials) | Identifies supporting analyses and resources. |

## 🔍 Overview

The proposed research agenda builds on an expert evaluation involving **26 experienced researchers who contributed 27 evaluations** of AI-generated literature review sections.

The evaluation employed a convergent mixed-methods design. Experts were asked to rate the quality of generated literature review sections and provide qualitative rationales explaining their judgements. The quantitative ratings were analysed using **descriptive statistics**, while the qualitative rationales and open-ended responses were examined using **reflexive thematic analysis**. This approach enabled the evaluation to investigate both experts' assessments of generated content and the reasoning underlying their judgements.

The evaluation followed a structured protocol comprising three steps:

- **Step 0 — Paper Collection:** Each expert provided a collection of research papers from their established area of expertise. These papers were used to generate the literature review sections subsequently evaluated.
- **Step 1 — Evaluation Session:** Experts participated in a blind comparison of literature reviews generated using different AI-assisted approaches, followed by a detailed evaluation of the full LitTraceAI output against predefined quality criteria.
- **Step 2 — Open Discussion:** Experts discussed LitTraceAI's distinctive capabilities, potential applications, strengths, limitations, and opportunities for improvement.

The complete protocol, including the procedures followed at each step, is described in the [**Expert Evaluation Protocol**](https://github.com/fcobolanos/LitTraceAI_Implementation#-expert-evaluation-protocol) section of the companion LitTraceAI Implementation repository.

The findings from Steps 1 and 2 were considered alongside the broader literature to identify research directions extending beyond LitTraceAI to the design, evaluation, and responsible use of AILR tools.

## 📊 Expert Evaluation Results

The expert evaluation findings are organised into two complementary steps: the Evaluation Session (Step 1) and the Open Discussion (Step 2). Together, these findings provide an empirical foundation for the proposed preliminary research agenda.

### Step 1 · Evaluation Session

The comparative evaluation provided **indicative evidence that structured guidance was associated with more favourable expert evaluations** than direct generation without such guidance. Experts' qualitative rationales also supported the identification of ten quality criteria and additional considerations influencing their judgements.

The detailed evaluation of LitTraceAI further demonstrated its ability to generate representative section headings, with **83% rated Extremely Representative or Very Representative**. The findings also provided insights into how experts interpreted heading representativeness and assessed the structure and logical flow, critical analysis, and coverage of generated literature review sections.

The complete quantitative and qualitative results from Step 1 are presented in the [**Expert Evaluation Results**](https://github.com/fcobolanos/LitTraceAI_Implementation#-expert-evaluation-results) section of the companion LitTraceAI Implementation repository.

---

### Step 2 · Open Discussion

The Open Discussion examined how expert feedback could inform the refinement of the proposed AI-assisted literature review workflow. The following subsections present the findings derived from reflexive thematic analysis, including additional insights emerging from follow-up conversations.

**Methodological note:** Frequencies represent coded instances rather than necessarily the number of individual experts. Frequency was not treated as the sole indicator of analytical significance.

#### Comparative Evaluation of LitTraceAI

The comparative evaluation identified three primary themes, with the distribution of their associated subthemes presented below.

| Theme | Subtheme | Frequency | Percentage within theme |
| ---|---|---:|---:|
| Transparency and Citation Integrity | Transparency Features | 28 | 84.85% |
|  | Citation Accuracy | 5 | 15.15% |
| Scholarly Synthesis and Academic Discourse | Logical Structure | 9 | 39.13% |
|  | Critical Analysis | 7 | 30.43% |
|  | Narrative Tone | 6 | 26.09% |
|  | Logical Flow | 1 | 4.35% |
| Usability | Not Applicable | 1 | 100% |

**Transparency was consistently described as a distinguishing feature of LitTraceAI**, particularly its ability to expose the provenance and construction of generated content. Experts also identified **automatic heading generation as a distinctive capability**, highlighting its alignment with the thematic organisation of scientific literature.

Furthermore, an expert specialising in usability and accessibility highlighted the reduced navigational complexity compared with other AI-based literature summarisation tools.

The following table synthesises the principal findings across the three themes.

| Theme | Key finding |
| ---|---|
| Transparency and Citation Integrity | Experts valued provenance visibility, source traceability, sentence-level explanations, and verifiable citations, which increased trust and confidence in the reliability of generated literature reviews. |
| Scholarly Synthesis and Academic Discourse | Experts perceived LitTraceAI as producing structured, analytical, and academically appropriate literature reviews through thematic organisation, comparison of studies, and authentic scholarly writing. |
| Usability | Simplicity of navigation and reduced interaction complexity were identified as factors that may facilitate efficient engagement with generated content. |

Beyond the primary thematic structure, three complementary findings further informed experts' evaluations. These were analytically relevant but were not represented as subthemes within the primary themes.

| Complementary finding | Description |
| ---|---|
| Human-Authorship Trust | Refers to the extent to which confidence in AI-generated outputs depends on the belief that the underlying source material was created by human authors rather than generated by AI systems. |
| Efficiency Gains | Refers to the perceived value of LitTraceAI’s ability to reduce the time and effort required to complete a task while still producing useful outputs. |
| Support for Inferential Reasoning | Refers to the ability of organised information to facilitate the identification or reconstruction of relationships that are implied rather than explicitly stated in the source material. |

---

#### Perceived Value and Use of LitTraceAI in Research Practice

Within the evaluated cases, all experts perceived value in LitTraceAI. The distribution of codes across the three identified themes is presented below.

| Theme | Code | Frequency | Percentage within theme |
| ---|---|---:|---:|
| AI as a Drafting Tool | Initial Draft Provision | 11 | 73.33% |
|  | Perceived Efficiency Gains | 4 | 26.67% |
| AI as a Cognitive Support for Literature Synthesis | Research Gap Identification | 7 | 38.89% |
|  | Comparative Analysis | 5 | 27.78% |
|  | Literature Structuring | 3 | 16.67% |
|  | Theme Identification | 2 | 11.11% |
|  | Paper Discovery | 1 | 5.56% |
| AI Supporting Research Training | Learning Support | 6 | 66.67% |
|  | Pedagogical Mediation | 3 | 33.33% |

Experts particularly valued **the provision of an initial draft rather than efficiency gains alone**. They also highlighted its potential to support analytical engagement with the literature, particularly through research gap identification and comparative analysis.

The following table summarises how experts conceptualised the potential role of LitTraceAI in research practice.

| Theme | Key finding |
| ---|---|
| AI as a Drafting Tool | Experts perceived LitTraceAI as a useful starting point for literature review writing by providing structure, preliminary synthesis, and draft content that could subsequently be refined through researcher judgement and validation. |
| AI as a Cognitive Support for Literature Synthesis | Experts associated LitTraceAI with supporting analytical engagement with the literature through research gap identification, comparative analysis, information organisation, thematic exploration, and synthesis-oriented reasoning. |
| AI Supporting Research Training | Experts viewed LitTraceAI as a resource that can support students’ engagement with literature analysis, critical reflection, and scholarly discussion when accompanied by pedagogical guidance and supervision. |

Collectively, these findings align with **AI-in-the-Loop**, whereby AI supports scholarly activities while researchers retain responsibility for interpretation, validation, decision-making, and accountability.

---

#### Weaknesses of LitTraceAI

The analysis of perceived weaknesses identified four primary themes. The following table presents the distribution of their associated codes.

| Theme | Code | Frequency | Percentage within theme |
| ---|---|---:|---:|
| Constraints in User Interaction | Lack of Interactive Feedback Mechanism | 4 | 28.57% |
|  | Loss of Provenance Visibility During Scrolling | 4 | 28.57% |
|  | Lack of Source Sentence Highlighting in Original Paper | 2 | 14.29% |
|  | Lack of Multiple Cues for Source Identification | 1 | 7.14% |
|  | Lack of Source Sentence Filtering Options | 1 | 7.14% |
|  | Lack of Stylistic Flexibility in Generated Text | 1 | 7.14% |
|  | No Direct Access to Source Papers | 1 | 7.14% |
| Constrained Engagement with Source Material | Weak Comparative Synthesis | 3 | 37.5% |
|  | Reliance on Related Work Sections Only | 2 | 25% |
|  | Reliance on Secondary Citations | 2 | 25% |
|  | Limited Inferential Reasoning | 1 | 12.5% |
| Constraints in Academic Integrity | Low Degree of Textual Paraphrasing | 2 | 66.67% |
|  | Lack of Plagiarism Verification of Source Content | 1 | 33.33% |
| Constraints in Transparency | Unclear Sentence Thresholds for Citation Support Levels | 2 | 50% |
|  | Absence of Confidence Level Citation | 1 | 25% |
|  | Lack of Generation Process Overview | 1 | 25% |

Experts particularly highlighted **limited opportunities for iterative interaction and difficulties maintaining provenance visibility** while navigating generated content. Furthermore, some experts questioned the reliance on background sections, noting that relevant analytical insights may appear in other sections of research papers.

The principal weaknesses identified through the thematic analysis are summarised below.

| Theme | Key finding |
| ---|---|
| Constraints in User Interaction | Experts identified opportunities to improve interaction, verification support, provenance accessibility, and iterative collaboration during literature review generation. |
| Constrained Engagement with Source Material | Experts highlighted limitations related to comparative synthesis, reliance on background sections and secondary citations, and the limited generation of inferential interpretations. |
| Constraints in Academic Integrity | Experts raised concerns regarding limited textual transformation and the absence of mechanisms to identify plagiarism-related issues in source content. |
| Constraints in Transparency | Experts emphasised the need for clearer evidence support criteria, enhanced interpretability mechanisms, and greater visibility of the workflow used to generate literature reviews. |

However, some expectations extended beyond the primary design goals of LitTraceAI, particularly regarding inferential reasoning and source validation. LitTraceAI was designed primarily to support **the verifiability of generated content rather than the factual validation of original sources**.

---

#### Strengths of LitTraceAI

The analysis of perceived strengths identified four primary themes, with the distribution of coded instances presented below.

| Theme | Subtheme | Frequency | Percentage within theme |
| ---|---|---:|---:|
| Transparency and Citation Integrity | Transparency Features | 51 | 94.44% |
|  | Citation Accuracy | 3 | 5.56% |
| Scholarly Synthesis and Academic Organisation | Logical Structure | 17 | 70.83% |
|  | Critical Analysis | 7 | 29.17% |
| Coverage | Not Applicable | 5 | 100% |
| Usability and Accessibility | Not Applicable | 2 | 100% |

Experts particularly valued **the ability to inspect how generated statements were constructed from source material**, rather than citation accuracy alone. They also highlighted **grounding the generated literature review in researcher-selected papers** as a distinctive capability that reduced the introduction of irrelevant information and fabricated references.

Building on these observations, the following table summarises the principal strengths.

| Theme | Key finding |
| ---|---|
| Transparency and Citation Integrity | Experts primarily valued LitTraceAI’s transparency mechanisms, including provenance visibility, source traceability, citation support indicators, and explanation features, which supported verification, interpretability, trust, and researcher oversight. |
| Scholarly Synthesis and Academic Organisation | Experts perceived LitTraceAI as supporting academically structured literature reviews through thematic organisation, logical sequencing, comparative synthesis, and research gap identification, thereby facilitating higher-order scholarly analysis. |
| Coverage | Experts valued LitTraceAI’s ability to generate comprehensive syntheses grounded in researcher-selected papers while supporting integration across multiple studies and maintaining fidelity to the source literature. |
| Usability and Accessibility | Experts perceived LitTraceAI as intuitive and accessible, highlighting ease of interaction, navigational simplicity, visual readability, and accessibility-related aspects of the interface. |

The usability and accessibility observations originated from a single specialist and should therefore be interpreted as relevant expert insights rather than broader conclusions.

---

#### Opportunities for Improving LitTraceAI

The analysis of expert recommendations identified four primary themes. The following table presents the distribution of their associated codes.

| Theme | Code | Frequency | Percentage within theme |
| ---|---|---:|---:|
| Enhancing Usability and User Interaction | Visual Synthesis of Literature | 6 | 27.27% |
|  | Source Sentence Highlighting in Original Paper | 4 | 18.18% |
|  | Direct Access to Source Papers | 2 | 9.09% |
|  | Flexible Citation Formatting | 2 | 9.09% |
|  | Source Sentence Filtering Options | 2 | 9.09% |
|  | Audio Functionality | 1 | 4.55% |
|  | Inclusion of Medical Images as Input | 1 | 4.55% |
|  | Inclusion of User-Defined Headings as Input | 1 | 4.55% |
|  | Language Customisation | 1 | 4.55% |
|  | Multiple Cues for Source Identification | 1 | 4.55% |
|  | Output Export Functionality | 1 | 4.55% |
| Enhancing Transparency and Academic Integrity | Sentence Thresholds for Citation Support Levels | 4 | 50% |
|  | Plagiarism Detection | 2 | 25% |
|  | Citation Precision | 1 | 12.5% |
|  | Improve Text Transformation | 1 | 12.5% |
| Enhancing Analytical Capability, Citation Accuracy, and Literature Coverage | Automated Literature Expansion | 3 | 60% |
|  | Automated Hypothesis Generation | 1 | 20% |
|  | Distinguishing Primary vs. Secondary Citations | 1 | 20% |
| Enhancing Literature Representation | Need for Higher-Level Knowledge Representation | 1 | 100% |

Experts particularly emphasised **visual representations of the literature, source sentence highlighting within original papers, and clearer criteria for determining citation support levels**. Moreover, one expert highlighted the need for **higher-level knowledge representations that expose the conceptual and argumentative structure of the literature**, extending beyond narrative synthesis.

The following table synthesises these recommendations into four directions for future development.

| Theme | Key finding |
| ---|---|
| Enhancing Usability and User Interaction | Experts recommended features aimed at improving accessibility, workflow integration, verification support, and flexibility in how generated literature reviews are explored, structured, and utilised within research activities. |
| Enhancing Transparency and Academic Integrity | Experts emphasised the need for stronger mechanisms to communicate evidential support, improve citation transparency, strengthen academic integrity safeguards, and facilitate assessment of the reliability of generated content. |
| Enhancing Analytical Capability, Citation Accuracy, and Literature Coverage | Experts highlighted opportunities to extend LitTraceAI beyond literature synthesis by supporting identification of additional relevant studies, hypothesis generation, and clearer attribution of evidence sources. |
| Enhancing Literature Representation | Experts highlighted the value of higher-level knowledge representations that make relationships between concepts, claims, and studies explicit, thereby supporting deeper interpretation, synthesis, and reasoning about the literature. |

---

#### Identified Concerns

Beyond the predefined evaluation questions, additional insights emerged from follow-up conversations. Although raised by a limited number of experts, these observations were considered analytically relevant because of their broader implications for AI-assisted literature review.

In particular, experts raised concerns regarding **the potential erosion of cognitive capacities traditionally developed through scientific writing** and the difficulty of reproducing certain expert-dependent capacities through AI-assisted literature review.

The following table summarises the emerging concerns.

| Theme | Key finding |
| ---|---|
| Scientific Literature Understanding | Involves the capacity to synthesise, interpret, and critically evaluate knowledge across multiple studies. This represents an exploratory conceptualisation derived from expert observations rather than a definitive definition. |
| Cognitive Debt | Reliance on AI-generated outputs may weaken critical thinking, analytical reasoning, source verification, and independent evaluation skills that are traditionally developed through engagement in scientific writing processes. |
| Professional Displacement | Increasingly capable AI may contribute to the future reduction, marginalisation, or replacement of researchers’ roles in academic and research-related activities. |
| Ethical Implications | The use of AI-generated scholarly content raises considerations regarding researcher responsibility, academic integrity, accountability, and appropriate use within scholarly communication and knowledge production. |
| AI Amplification of Human Errors | AI may reproduce, reinforce, or amplify inaccuracies, biases, conceptual misunderstandings, and citation-related distortions embedded within the scientific literature used for training. |

More specifically, the analysis of Scientific Literature Understanding identified potential expert-dependent capacities that some experts perceived as difficult to reproduce through AI-assisted literature review, as described below.

| Potential expert-dependent capacity | Description |
| ---|---|
| Literature Integration | Integrating knowledge across a sufficiently broad and representative range of studies, theories, and perspectives. |
| Disciplinary Understanding | Drawing on knowledge of the research domain to understand and situate findings within the broader disciplinary context. |
| Evaluation of Evidence and Bias | Applying scholarly judgement to assess the adequacy, limitations, and potential biases of evidence and conclusions. |
| Recognition of Missing Information | Identifying information or evidence that is absent but necessary for a sufficiently complete understanding of a topic. |
| Reasoning Beyond Explicit Information | Identifying implicit relationships and developing connections or explanations that are not directly stated in individual studies. |
| Conceptual and Theoretical Reasoning | Reasoning at higher levels of abstraction and evaluating competing or evolving theoretical perspectives, conceptual ambiguity, and complex constructs. |

These observations provide exploratory insights rather than definitive conclusions regarding scientific literature understanding or the limitations of AI systems.

---

## 🧭 Preliminary Research Agenda

Drawing on the expert evaluation findings and the broader scientific literature, the preliminary research agenda identifies eight interconnected areas for advancing AI-Assisted Literature Review (AILR) tools.

These areas identify technical, methodological, Human-AI, and ethical considerations that warrant further investigation rather than proposing definitive solutions.

### 1. Knowledge Modelling

Knowledge modelling refers to representing aspects of how researchers organise, relate, and synthesise scientific knowledge when conducting a literature review, with the aim of computationally approximating this process.

The following table outlines three complementary research directions.

| Research direction | Key considerations |
|---|---|
| **Conceptualising Knowledge Representations** | Investigate what scientific knowledge should be represented, including rhetorical structures, claims, provenance, and logical relationships within and across studies. |
| **Operationalising Knowledge Representations** | Investigate how knowledge representations can be operationalised computationally and the level of explicitness they require, distinguishing between lighter-weight and fully explicit representations. |
| **Augmenting Foundation Models** | Investigate which forms of augmentation are required to support literature review generation, complementary AILR activities, and capacities associated with scientific literature understanding. |

Regarding the operationalisation of knowledge representations, **lighter-weight representations**, as implemented in LitTraceAI, model selected aspects of knowledge organisation without explicitly representing individual claims, their provenance, and logical relationships. In contrast, **fully explicit representations** directly model these elements and their relationships, potentially through approaches such as GraphRAG.

The evaluation of LitTraceAI provides **indicative evidence that lighter-weight representations may be sufficient to support literature synthesis in certain contexts**. However, this does not establish that fully explicit representations are unnecessary.

Furthermore, augmentation should be investigated beyond literature review generation, as illustrated below.

| Activity | Potential focus of augmentation |
|---|---|
| Literature Review Generation | Knowledge organisation, comparative synthesis, planning, and structured generation. |
| User Interaction | Researcher-guided exploration and iterative refinement. |
| Verifiability | Provenance inspection and assessment of evidential support. |
| Citation Accuracy | Evidence attribution and citation-support classification. |
| Plagiarism Safeguards | Identification of potentially problematic source reuse. |
| Human-AI Considerations | Cognitive engagement, factuality assessment, and researcher oversight. |

An additional research direction concerns whether foundation model augmentation can support the **potential expert-dependent capacities** identified during the evaluation. These include literature integration, disciplinary understanding, evaluation of evidence and bias, recognition of missing information, reasoning beyond explicit information, and conceptual and theoretical reasoning. Their descriptions are presented in the [**Identified Concerns**](https://github.com/fcobolanos/LitTraceAI_Evaluations#identified-concerns) subsection of the Expert Evaluation Results.

These capacities represent exploratory observations from experts rather than established limitations of AI systems. Future research should investigate whether, to what extent, and through which mechanisms foundation model augmentation could support them.

**Questions for further research:**

- What scientific knowledge and relationships should be represented to support AILR?
- When are lighter-weight representations sufficient, and when are fully explicit representations required?
- How do knowledge representation requirements vary across research domains?
- Which AILR activities and expert-dependent capacities require foundation model augmentation?
- How might augmentation requirements change as foundation models become more capable?

---

### 2. Design Purposes

AILR tools should be designed according to an **AI-in-the-Loop approach**, whereby AI supports analysis, synthesis, and drafting while researchers retain responsibility for interpretation, validation, decision-making, and accountability.

The findings suggest three design purposes and an additional consideration regarding evaluation and technology adoption, as summarised below.

| Research direction | Objective | Evaluators and competencies |
|---|---|---|
| **Drafting Tool** | Support the production of an initial literature review draft through organisation, synthesis, and preliminary text generation. | Experienced researchers with research and domain expertise. |
| **Learning Tool** | Support the development of literature analysis, synthesis, critical thinking, and evaluation skills. | Novice researchers developing these competencies, with educational researchers and instructors assessing learning outcomes. |
| **Teaching Tool** | Support research training through guided discussion, critique, and reflection on AI-generated content. | Educators with research and domain expertise, alongside learners developing literature review competencies. |
| **Evaluation and Technology Adoption** | Investigate the relationship between those qualified to evaluate AILR tools and those most likely to adopt them. | User profiles and competencies should be considered according to the intended design purpose. |

Importantly, **the individuals best qualified to evaluate an AILR tool may not necessarily be its primary adopters**. Experienced researchers may be better positioned to assess scholarly quality, whereas novice researchers may perceive greater benefits from drafting assistance.

Furthermore, the educational value of learning and teaching tools may depend not only on the quality of generated outputs but also on opportunities for critical examination and pedagogical mediation.

**Questions for further research:**

- How does interaction with AILR tools influence the development of literature synthesis and critical thinking skills?
- How can educators integrate AI-generated literature reviews into research training?
- To what extent do qualified evaluators correspond to the users most likely to adopt these tools?
- How should success be evaluated across drafting, learning, and teaching purposes?

---

### 3. Interaction Design

Interaction design examines how researchers can guide literature review generation and subsequently inspect, verify, explore, and refine generated content.

The findings suggest two complementary interaction phases, summarised in the following table.

| Research direction | Objective | Potential interaction mechanisms |
|---|---|---|
| **Pre-generation Interaction** | Enable researchers to guide the generation process according to their research objectives. | User-defined headings, configurable presentation styles, and configurable source inputs. |
| **Post-generation Interaction** | Enable researchers to inspect, verify, question, and refine generated content. | Iterative feedback, targeted exploration, provenance inspection, and evidence verification. |

More specifically, post-generation interaction can operate at different levels of granularity, as illustrated below.

| Interaction level | Key considerations |
|---|---|
| **Overall Level** | Support exploration, questioning, evaluation, and iterative refinement of the generated literature review as a whole. |
| **Sentence Level** | Support provenance inspection, direct access to source papers, source sentence highlighting, and verification of individual claims. |

Although the findings primarily support overall-level and sentence-level interaction, paragraph-level and section-level interaction represent potential extensions requiring further investigation.

Importantly, **pre-generation interaction alone is insufficient to establish meaningful researcher oversight**. Researchers must also be able to engage critically with generated content after generation.

**Questions for further research:**

- How should post-generation interaction mechanisms be designed to support researchers in verifying, refining, and validating AI-assisted literature reviews?
- How can AI-in-the-Loop principles be incorporated into literature review generation workflows to ensure meaningful human oversight throughout the review process?

---

### 4. Verifiability

The expert evaluation identified **verifiability as a fundamental requirement for AILR tools**, enabling researchers to inspect the relationship between generated content and its supporting evidence.

The findings suggest two complementary levels of verifiability, summarised below.

| Research direction | Objective | Potential mechanisms |
|---|---|---|
| **Overall-level Verifiability** | Enable researchers to assess how the literature review was produced and how evidence is represented throughout the generated output. | Generation process overviews and aggregate citation-support indicators. |
| **Sentence-level Verifiability** | Enable researchers to inspect the relationship between individual generated statements and their supporting evidence. | Source sentence inspection, provenance explanations, citation-support classifications, and potential confidence-level indicators. |

For instance, the sentence-level citation-support classifications implemented in LitTraceAI (Full Support, Partial Support, and No Support) could be aggregated to provide an overview of evidential support across the generated literature review.

Furthermore, an expert from Engineering expressed a preference for quantitative confidence indicators, suggesting that **verifiability mechanisms may need to accommodate disciplinary and individual preferences**.

**Questions for further research:**

- Which mechanisms can support effective verification of an entire generated literature review?
- How should citation support be communicated to researchers?
- How do verifiability preferences vary across research domains and users?
- Which verification mechanisms are appropriate at intermediate levels, such as paragraphs and sections?

---

### 5. Evaluation

The findings suggest that evaluating AILR tools requires moving beyond lexical and semantic similarity measures towards a **multidimensional evaluation approach grounded in scholarly expectations and expert judgement**.

The following table synthesises five interrelated evaluation components.

| Research direction | Guiding question | Key considerations |
|---|---|---|
| **Research Domain** | Where is the tool being used? | Consider disciplinary conventions, research topic characteristics, literature review practices, and information availability. |
| **Evaluation Metrics** | What constitutes quality? | Assess scholarly quality using empirically grounded criteria and, where applicable, interaction-related metrics. |
| **User Types and Competencies** | Who can judge it? | Identify evaluator profiles and competencies according to the intended design purpose. |
| **Evaluation Approaches** | How should it be evaluated? | Employ mixed-methods or qualitative approaches according to the evaluation objectives and insights sought. |
| **Evaluation Protocols** | How should the evaluation study be conducted? | Align data collection with evaluation objectives while supporting methodological rigour through dependability and auditability. |

Regarding evaluation metrics, the expert evaluation identified ten quality criteria: **Coverage, Citation Accuracy, Citation Distribution, Crosschecking, Critical Analysis, Logical Flow, Logical Structure, Academic Language Usage, Language Quality, and Narrative Tone**. These criteria provide an empirically grounded basis for assessing scholarly quality and are defined in the [**Characterisation of literature review quality**](https://github.com/fcobolanos/LitTraceAI_Implementation#characterisation-of-literature-review-quality) subsection of the companion LitTraceAI Implementation repository.

Among these criteria, **Coverage, Critical Analysis, and Academic Language Usage** obtained the highest frequencies within their respective themes, providing a potential starting point for developing and validating evaluation approaches.

However, these criteria primarily address content inspection. Tools supporting content interaction may require additional metrics derived empirically or adapted from established Human-Computer Interaction frameworks.

**Questions for further research:**

- How do disciplinary conventions, topic characteristics, and information availability influence generated literature review quality?
- How can empirically grounded quality criteria be operationalised into reliable evaluation metrics and benchmarks?
- Which additional metrics are required to evaluate interactive AILR tools?
- Which evaluator competencies and evaluation approaches are appropriate for different design purposes?

The [**Expert Evaluation Protocol**](https://github.com/fcobolanos/LitTraceAI_Implementation#-expert-evaluation-protocol) of LitTraceAI provides an example of an evaluation protocol incorporating expert review, pilot testing, participant preparation, and methodological documentation.

---

### 6. Responsible AI System Design

Responsible AI system design examines safeguards that support the reliability, evidential grounding, and academic integrity of generated literature reviews. Two complementary research directions emerge. **Citation Accuracy** concerns the fidelity, validity, transparency, and traceability of relationships between generated claims and cited evidence. **Plagiarism**, meanwhile, concerns originality-related risks arising from both the source material used by AILR tools and the content they generate.

Regarding Citation Accuracy, experts identified two issues requiring further investigation, as summarised below.

| Identified issue | Potential research direction |
|---|---|
| **Distinguishing Primary and Secondary Citations** | Make indirect evidence attribution transparent and provide indicators of secondary citation use at different levels of granularity. |
| **Criteria for Citation Support Classification** | Refine existing support classifications to account for missing citations, insufficient evidence, secondary referencing, and alignment between claim wording and evidential support. |

Similarly, plagiarism-related safeguards should distinguish between two stages of the literature review generation process.

| Stage | Potential research direction |
|---|---|
| **Source-input Stage** | Investigate mechanisms for identifying potentially plagiarised or improperly reused content within source documents. |
| **Generated-output Stage** | Investigate mechanisms for identifying insufficient textual transformation, excessive similarity, and inadequate attribution in generated literature reviews. |

As a complementary direction, LitTraceAI's transformation taxonomy could support the identification of content relying heavily on low-transformation forms of source reuse. However, **transformation indicators should not be interpreted as direct evidence of plagiarism**.

**Questions for further research:**

- How should AILR tools distinguish between primary and secondary evidence?
- Which criteria should determine citation-support classifications in scientific literature?
- How can generated claim wording be aligned with the strength of supporting evidence?
- Which plagiarism safeguards are appropriate at the source-input and generated-output stages?
- To what extent can transformation taxonomies support plagiarism-risk assessment?

---

### 7. Additional Capabilities

The expert recommendations identified two complementary research directions. **Functional Features** concern capabilities that enhance usability, accessibility, literature exploration, and integration with existing research workflows. **Potential Extensions**, meanwhile, concern scholarly activities extending beyond literature review generation.

More specifically, the identified functional features can be organised into four categories, as presented below.

| Functional feature category | Examples |
|---|---|
| **Source Exploration Features** | Multiple cues for source identification and filtering source sentences by rhetorical role. |
| **Literature Representation Features** | Visual synthesis through diagrams, conceptual frameworks, and mental maps. |
| **Output Management Features** | Flexible citation formatting, output export, and reference management integration. |
| **Personalisation Features** | Audio functionality and language customisation. |

Beyond these functional features, some experts identified two potential extensions, summarised in the following table.

| Potential extension | Research direction |
|---|---|
| **Automated Literature Expansion** | Recommend relevant studies beyond the researcher-provided collection, drawing on scientific paper and citation recommendation research. |
| **Automated Hypothesis Generation** | Identify potentially novel relationships, contradictions, patterns, and research gaps, drawing on literature-based discovery and hypothesis generation research. |

These extensions were raised by a limited number of experts and should therefore be interpreted as **illustrative research opportunities rather than definitive development priorities**.

**Questions for further research:**

- Which functional features provide meaningful benefits across different research contexts and design purposes?
- How can literature expansion support coverage while preserving researcher control over source selection?
- How can hypothesis generation be grounded in scientific evidence and subjected to scholarly evaluation?

---

### 8. Implications for Scholarly Practice

The integration of AILR tools into research workflows raises two complementary research directions. **Human-AI Considerations** examine how AI assistance may influence researchers' cognitive engagement, critical judgement, efficiency, oversight, and professional roles. **Ethics**, meanwhile, addresses responsibility, accountability, human oversight, and trust in the origins of scientific knowledge.

Regarding Human-AI Considerations, the expert evaluation identified six aspects warranting further investigation, as summarised below.

| Consideration | Potential research direction |
|---|---|
| **Cognitive Debt** | Investigate how reliance on generated content may affect critical thinking, analytical reasoning, and independent evaluation. |
| **AI Amplification of Human Errors** | Investigate mechanisms for identifying inaccuracies, conflicting evidence, and uncertainty within generated syntheses. |
| **Pragmatic Utility** | Examine the usefulness of imperfect generated content within iterative scholarly workflows. |
| **Selective Acceptance** | Investigate mechanisms that support researchers in accepting, modifying, or rejecting generated interpretations according to their judgement. |
| **Efficiency Gains** | Determine which literature review activities benefit most from automation while maintaining scholarly quality. |
| **Professional Displacement** | Examine how increasingly capable AILR tools may influence researchers' roles and expertise. |

Complementing these considerations, the ethical implications can be examined from user and developer perspectives, alongside concerns regarding the origins of scientific knowledge, as illustrated below.

| Ethical consideration | Key consideration |
|---|---|
| **User Responsibility** | Researchers remain accountable for the interpretation, verification, refinement, and use of generated scholarly content. |
| **Developer Responsibility** | Developers should design systems that encourage critical engagement, verification, and meaningful researcher oversight through an AI-in-the-Loop approach. |
| **Trust in Knowledge Origins** | Investigate how confidence in generated literature reviews is affected when underlying source material is itself wholly or partially AI-generated. |

These findings emphasise that advancing AILR tools requires considering **not only what AI can automate, but also how automation may affect the capacities and responsibilities retained by researchers**.

**Questions for further research:**

- How can AILR tools encourage active cognitive engagement rather than passive acceptance?
- How can these tools support the identification and communication of inaccuracies and conflicting evidence?
- How can efficiency gains be achieved without undermining scholarly quality and researcher expertise?
- How might increasingly capable AILR tools influence future research practices and professional roles?
- How should AILR tools address situations in which the source material is itself generated wholly or partially by AI systems?

Collectively, the eight research areas provide a preliminary basis for advancing AILR tools while preserving researcher engagement, judgement, and accountability. To support their practical application, the following section presents design guidance that researchers and developers can adapt to their objectives and contexts.

---

## ✅ Design Guidance Checklist

The preliminary research agenda is accompanied by a practical checklist intended to support researchers and developers in identifying design considerations relevant to their systems.

The checklist translates the proposed research areas into guidance that can be adopted, adapted, and extended according to different design purposes, research domains, and implementation contexts.

[**Download the Design Guidance Checklist**](./Guidance%20Resources/Checklist_Guidance_for_AI-Assisted_Literature_Review_Tools.xlsx)

## 📂 Repository Materials

| Directory | Description |
|---|---|
| [Appendices](./Appendices) | Supporting thematic analyses, coding frameworks, and expert evidence. |
| [Guidance Resources](./Guidance%20Resources) | Practical checklist derived from the preliminary research agenda. |
| [Images](./images) | Illustrations of the evaluation protocol and research agenda. |
| [Code](./Code) | Reserved for analysis code. |
| [Data](./Data) | Reserved for research data. |
| [Results](./Results) | Reserved for supplementary findings. |

For details of LitTraceAI's architecture, prototype implementation, evaluation protocol, and Evaluation Session results, consult the [LitTraceAI Implementation repository](https://github.com/fcobolanos/LitTraceAI_Implementation).
