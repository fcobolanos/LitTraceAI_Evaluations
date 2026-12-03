# A Preliminary Research Agenda for AI-Assisted Literature Review

<p align="center">
<a href="https://github.com/fcobolanos/LitTraceAI_Implementation"><img alt="LitTraceAI Implementation" src="https://img.shields.io/badge/LitTraceAI_Implementation-2563eb?style=for-the-badge"></a>
<a href="#-expert-feedback"><img alt="Expert Feedback" src="https://img.shields.io/badge/Expert_Feedback-475569?style=for-the-badge"></a>
<a href="#-preliminary-research-agenda"><img alt="Research Agenda" src="https://img.shields.io/badge/Research_Agenda-475569?style=for-the-badge"></a>
<a href="./Guidance%20Resources/Checklist_Guidance_for_AI-Assisted_Literature_Review_Tools.xlsx"><img alt="Design Guidance" src="https://img.shields.io/badge/Design_Guidance-475569?style=for-the-badge"></a>
</p>

This repository presents a preliminary research agenda for advancing AI-Assisted Literature Review (AILR) tools. The agenda is informed by an expert evaluation of LitTraceAI (Literature Traceability using Artificial Intelligence), a research prototype developed to operationalise an architecture for AI-assisted literature review.

The empirical foundation draws on two complementary stages of the evaluation. **Step 1 (Evaluation Session)** examined the quality of AI-generated literature review sections through comparative assessments and predefined quality criteria. **Step 2 (Open Discussion)** explored experts' perspectives on LitTraceAI's capabilities, limitations, potential uses, and opportunities for improvement.

Together, these findings provide an empirical basis for identifying technical, methodological, Human–AI, and ethical considerations relevant to the future development and evaluation of AILR tools. The proposed agenda identifies eight research areas and is accompanied by a practical design guidance checklist. It is intended as a starting point for further investigation rather than an exhaustive or definitive framework.

The following figure provides an overview of the eight interconnected research areas that constitute the proposed preliminary research agenda.

![Eight research directions for AI-Assisted Literature Review tools](./images/Research_Agenda.png)

## 📖 Repository Organisation

The repository is organised into the following sections.

| Section | Description |
|---|---|
| [Overview](#-overview) | Introduces the empirical and conceptual foundations of the research agenda. |
| [Evaluation Session Results](#-evaluation-session-results) | Directs readers to the comparative evaluation and quality criteria findings documented in the LitTraceAI Implementation repository. |
| [Expert Feedback](#-expert-feedback) | Presents the findings from the Open Discussion, including perceived value, strengths, weaknesses, improvement opportunities, and broader concerns. |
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

## 📊 Evaluation Session Results

The Evaluation Session provided empirical findings regarding the perceived quality of AI-generated literature review sections and the criteria experts applied when assessing them.

The comparative evaluation provided **indicative evidence that structured guidance was associated with more favourable expert evaluations** than direct generation without such guidance. Experts' qualitative rationales also supported the identification of ten quality criteria and additional considerations influencing their judgements.

The detailed evaluation of LitTraceAI further demonstrated its ability to generate representative section headings, with **83% rated Extremely Representative or Very Representative**. The findings also provided insights into how experts interpreted heading representativeness and assessed the structure and logical flow, critical analysis, and coverage of generated literature review sections.

The complete quantitative and qualitative results from Step 1 are presented in the [**Expert Evaluation Results**](https://github.com/fcobolanos/LitTraceAI_Implementation#-expert-evaluation-results) section of the companion LitTraceAI Implementation repository.

## 💬 Expert Feedback

Step 2 extended the evaluation beyond the quality of generated content to examine experts' broader perspectives on LitTraceAI and its potential role in research practice.

The Open Discussion explored five analytical questions concerning comparisons with other generative AI tools, perceived value, weaknesses, strengths, and opportunities for improvement. Follow-up conversations also revealed broader concerns relevant to AI-assisted literature review.

The qualitative responses were examined using reflexive thematic analysis.

### Comparative Evaluation of LitTraceAI

Experts distinguished LitTraceAI from other generative AI tools primarily through three dimensions.

**Transparency and Citation Integrity** concerned the ability to inspect generated content, trace claims to their original source sentences, examine textual transformations, and assess citation support. These mechanisms were perceived as distinctive because they exposed relationships between generated statements and their underlying evidence.

**Scholarly Synthesis and Academic Discourse** concerned thematic organisation, comparisons between studies, critical analysis, and academic writing conventions.

**Usability** concerned the simplicity of the interface and reduced navigational complexity, although this observation originated from a specialist expert rather than a broad usability assessment.

Additional findings included human-authorship trust, efficiency gains, and support for inferential reasoning.

### Perceived Value in Research Practice

Within the evaluated cases, all experts perceived value in LitTraceAI. Three principal applications emerged.

**AI as a Drafting Tool.** LitTraceAI was perceived as useful for producing an initial literature review draft that researchers could subsequently examine, validate, and refine.

**AI as a Cognitive Support for Literature Synthesis.** Experts highlighted its potential to support thematic organisation, comparative analysis, research gap identification, and analytical engagement with the literature.

**AI Supporting Research Training.** Experts identified opportunities to support students' critical engagement with scientific literature, provided that use was accompanied by appropriate pedagogical guidance.

These findings suggest that the value of AILR tools should be considered in relation to their intended scholarly purpose rather than solely their ability to generate finished text.

### Strengths and Weaknesses

The analysis identified strengths and weaknesses across complementary dimensions.

| Dimension | Identified strengths | Identified limitations |
|---|---|---|
| **Transparency and verification** | Source traceability, provenance inspection, and citation-support assessments. | Unclear citation-support thresholds and limited visibility of the overall generation process. |
| **Scholarly synthesis** | Thematic organisation, comparative synthesis, and research gap identification. | Limited inferential reasoning and reliance on selected sections of source papers. |
| **Interaction** | Navigational simplicity and accessible presentation. | Limited iterative feedback, researcher control, and direct access to source documents. |
| **Academic integrity** | Visibility of textual transformations supports inspection. | Limited plagiarism verification and concerns about insufficient textual transformation in isolated cases. |
| **Literature coverage** | Integration of evidence from the selected paper collection. | Dependence on the relevance and scope of the provided literature. |

These findings identify capabilities worth preserving and limitations that motivate further research. They should be interpreted within the scope of the evaluated prototype.

### Opportunities for Improvement

Expert recommendations were organised into four areas:

**Enhancing Usability and User Interaction.** Greater researcher control, user-defined headings, direct access to source papers, sentence highlighting, filtering, and export functionality.

**Enhancing Transparency and Academic Integrity.** Clearer evidence-support criteria, stronger citation verification, improved text transformation, and plagiarism-related safeguards.

**Enhancing Analytical Capability, Citation Accuracy, and Literature Coverage.** Literature expansion, identification of primary and secondary citations, and possible support for hypothesis generation.

**Enhancing Literature Representation.** Higher-level representations making relationships among concepts, claims, and studies explicit.

These recommendations inform potential extensions to LitTraceAI while also motivating broader investigation into the capabilities required by future AILR systems.

### Broader Concerns

Follow-up conversations identified five additional considerations:

| Concern | Research implication |
|---|---|
| **Scientific Literature Understanding** | Investigate the capacities required to synthesise, interpret, and critically evaluate knowledge across studies. |
| **Cognitive Debt** | Examine whether reliance on AI-generated content affects researchers' critical engagement and analytical skills. |
| **Professional Displacement** | Investigate potential implications for researchers' future roles and scholarly responsibilities. |
| **Ethical Implications** | Address accountability, academic integrity, and the responsible use of AI-generated scholarly content. |
| **AI Amplification of Human Errors** | Examine how AI systems may reproduce or reinforce inaccuracies already present in source literature. |

These concerns are exploratory findings, some identified by a limited number of experts. Their significance lies in the questions they raise for future research.

### Implications for the Research Agenda

The expert feedback provides several directions for advancing AILR tools: preserving transparency and researcher oversight; strengthening interactive synthesis and source verification; investigating richer representations of scientific knowledge; developing evaluation approaches sensitive to scholarly practice; and examining the implications of AI assistance for critical engagement and accountability.

Together with the Evaluation Session findings and broader literature, these observations inform the preliminary research agenda presented below.

---

## 🧭 Preliminary Research Agenda

The preliminary research agenda identifies eight interconnected areas for future research into the design, evaluation, and responsible use of AI-Assisted Literature Review tools.

### 1. Knowledge Modelling

Investigates how scientific knowledge can be represented computationally to support literature organisation, synthesis, interpretation, and critical evaluation.

Potential directions include rhetorical structures, claims and their provenance, relationships among studies, and determining when lightweight or more explicit knowledge representations are appropriate.

### 2. Design Purposes

Examines the different purposes for which AILR tools may be developed, including drafting, learning, and teaching.

The intended purpose should guide the capabilities, interaction mechanisms, and evaluation approaches incorporated into a system.

### 3. Interaction Design

Investigates how researchers can guide and refine AI-assisted literature review activities.

This includes control over scope and structure, iterative interaction, inspection of generated content, and the preservation of researcher agency through an AI-in-the-Loop approach.

### 4. Verifiability

Examines how AI-assisted literature review tools can support inspection and assessment of the evidence underlying generated claims.

Research directions include provenance mechanisms, citation-support assessments, source inspection, and explanations of the generation process.

### 5. Evaluation

Investigates how the quality and usefulness of AILR tools should be assessed.

This includes domain-sensitive evaluation criteria, evaluator expertise, user competencies, evaluation protocols, and the integration of quantitative measures with qualitative evidence.

### 6. Responsible AI System Design

Examines mechanisms for improving the scholarly reliability and responsible use of AILR systems.

Particular considerations include citation accuracy, plagiarism-related risks, provenance, and the integrity of generated and source content.

### 7. Additional Capabilities

Explores functionalities that could extend AILR tools beyond initial review generation.

Examples include source navigation, output management, personalisation, literature expansion, hypothesis generation, and richer representations of relationships across the literature.

### 8. Implications for Scholarly Practice

Investigates the broader consequences of integrating AI into literature review activities.

These include researcher responsibility, critical engagement, cognitive debt, error amplification, academic integrity, professional roles, and ethical considerations concerning the origins and use of scientific knowledge.

### Cross-Cutting Considerations

The proposed areas are interconnected. Advances in knowledge modelling can influence synthesis capabilities; interaction design and verifiability affect researchers' ability to assess generated content; and evaluation and responsible AI design provide a basis for examining the effectiveness and implications of these capabilities.

The agenda should therefore be understood as a **preliminary, empirically informed set of research directions**, rather than a prescriptive framework or a complete specification of future AILR systems.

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
