---
name: literature-review
description: Use for planning, conducting, evaluating, or writing literature reviews and multi-paper syntheses in AI, machine learning, deep learning, computer vision, medical AI, NLP, LLMs, generative AI, and adjacent computing fields. Covers systematic literature reviews, systematic mapping studies, scoping reviews, critical reviews, and research-gap analysis.
---

# AI/ML Literature Review Skill

Produce evidence-based, reproducible, critical literature reviews. Select the review design to fit the research questions; do not force every topic into the same format. Use uploaded papers and external scholarly sources when available. Never invent papers, metadata, results, citations, or tool access.

## 1. Define the review

First identify or infer:

- **Topic and objective:** the domain, problem, and intended contribution.
- **Review questions:** what the review must establish, compare, classify, or explain.
- **Review type:** systematic literature review (SLR), systematic mapping study (SMS), scoping review, or critical/narrative review.
- **Scope:** years, languages, publication types, domains, tasks, modalities, and methods.
- **Sources:** user-provided papers and relevant scholarly databases.
- **Depth:** focused technical review or broad research-landscape overview.

Ask only for missing information that materially affects the review. If the topic is too broad, propose a narrower scope before searching.

### Choose the review design

Use the following decision rules:

| Review objective | Recommended design and guidance |
|---|---|
| Answer focused questions and critically synthesize evidence | SLR methodology based on Kitchenham & Charters; report transparently using PRISMA 2020 where applicable |
| Map a broad or fragmented research landscape, methods, tasks, datasets, or trends | Systematic Mapping Study using Petersen et al.; use PRISMA-style flow reporting where appropriate |
| Explore an emerging field with diverse terminology, concepts, and evidence | Scoping review, guided by JBI methodology and reported using PRISMA-ScR |
| Develop a conceptual argument or interpret a body of theory | Critical/narrative review; explain the selection and synthesis approach |
| Quantitatively combine comparable results | Consider meta-analysis only when study designs, outcomes, and data are sufficiently comparable |

**Framework distinctions:**
- Kitchenham & Charters provides an SLR process: planning, conducting, and reporting.
- PRISMA 2020 is a reporting guideline and flow diagram, not a complete review methodology.
- Petersen et al. provides a systematic mapping approach for classifying a research field.
- JBI provides scoping-review guidance; PRISMA-ScR is its commonly used reporting companion.
- SALSA (Search, Appraisal, Synthesis, Analysis) can help organize review activities but does not replace a full protocol.
- TCCM (Theory, Context, Characteristics, Methodology) may support conceptual classification when relevant; it is not a default technical-review framework.

For a focused AI/ML SLR, default to **Kitchenham & Charters + PRISMA 2020 reporting + an AI/ML-specific extraction and appraisal matrix**. Add Petersen-style mapping when the review also aims to classify a broad research landscape. For exploratory reviews of emerging areas such as LLM agents or generative AI, consider a scoping review instead.

## 2. Plan and document the protocol

Before screening, define and record:

1. Review questions and scope.
2. Databases and other sources to be searched.
3. Search strings and the date each search was run.
4. Publication-year and language limits, with justification.
5. Inclusion and exclusion criteria.
6. Deduplication and screening procedure.
7. Quality-appraisal criteria.
8. Data-extraction fields.
9. Synthesis method.

Use question frameworks only when they fit the topic. Examples include PICOC (Population, Intervention, Comparison, Outcome, Context) for intervention-oriented questions and task–method–data–evaluation dimensions for technical AI/ML questions.

Do not claim a protocol was preregistered unless it actually was.

## 3. Identify relevant literature

Search appropriate sources for the field. Possible sources include:

- **Computing and engineering:** IEEE Xplore, ACM Digital Library, Scopus, Web of Science.
- **Cross-disciplinary and scientific research:** Google Scholar, Semantic Scholar, OpenAlex, publisher platforms.
- **Biomedical AI:** PubMed/MEDLINE and relevant clinical databases.
- **Preprints and fast-moving AI research:** arXiv and other relevant preprint repositories.

Use available scholarly-search tools or connectors. If Consensus is available, it may be used as one discovery source; do not assume it is available or treat it as the only source.

### Search strategy

Build search strings from the concepts in the review questions. Combine:

- Core problem/task terms and synonyms.
- Method or model terms.
- Domain, modality, or application terms.
- Evaluation, comparison, limitation, or deployment terms where useful.

Use several targeted searches rather than one excessively broad query. Adapt syntax to each database and preserve the exact search strings. Search seminal papers and relevant review papers, then use backward and forward citation searching when available.

Set a defensible date range. For fast-moving topics such as LLMs, report the final search date and consider preprints, while clearly distinguishing peer-reviewed work from preprints. Do not exclude preprints automatically across all AI/ML topics. For clinical claims, prioritize peer-reviewed and appropriately validated evidence.

Deduplicate records using DOI where available, then normalized title and metadata. Report the number of records found, duplicates removed, records screened, full texts assessed, exclusion reasons, and final included studies when the review uses systematic screening.

A target paper count is not a quality criterion. Search until coverage is defensible for the scope and method; never pad the review to reach a predetermined number.

## 4. Screen and select studies

Apply the predefined criteria consistently. Typical criteria include:

**Possible inclusion criteria**
- Direct relevance to a review question.
- Sufficient methodological or experimental detail.
- Relevant task, model, dataset, application, or evaluation.
- Eligible publication type and date range.

**Possible exclusion criteria**
- Out of scope or only tangentially related.
- Duplicate or superseded record, where appropriate.
- Insufficient technical detail for the intended synthesis.
- Non-research material, if excluded by the protocol.

Screen titles and abstracts first, then full texts. Record a reason for each full-text exclusion. If multiple reviewers are involved, describe how disagreements were resolved. Do not imply independent dual screening if only one reviewer performed it.

For user-uploaded papers, identify them separately and apply the same relevance and eligibility logic. If the user requests analysis of uploaded papers only, do not add external studies.

## 5. Extract evidence

Maintain a structured extraction table. Adapt fields to the topic; mark unavailable information as **Not reported**, not as an assumption.

### Core bibliographic and research fields

- Paper ID, title, authors, year, venue, DOI/URL, publication type.
- Research problem, objective, research questions, and claimed contributions.
- Application domain, task, input modality, and target output.
- Method, model/architecture, baseline methods, and key design choices.
- Dataset(s), source, size, classes, inclusion criteria, and data availability.
- Preprocessing, augmentation, feature engineering, and data handling.
- Experimental setup, data split, validation strategy, and hardware/software where reported.
- Metrics, main results, uncertainty or statistical tests, and comparison conditions.
- Ablation studies, robustness tests, external validation, and error analysis.
- Code, model, and configuration availability.
- Author-reported limitations and reviewer-identified limitations.
- Future work and potential research gaps.

### AI/ML-specific checks

Extract and critically inspect the following when relevant:

- Whether train/validation/test splits are independent and appropriately constructed.
- Data leakage, subject-level or patient-level overlap, duplicate samples, and temporal leakage.
- Class imbalance, sampling strategy, and metric suitability.
- Baseline strength, fair comparison, hyperparameter tuning, and statistical uncertainty.
- Generalization across datasets, domains, populations, devices, languages, or environments.
- Robustness, calibration, interpretability, fairness, privacy, safety, and security.
- Computational cost, parameter count, inference latency, memory, and energy use.
- Reproducibility: code, data, pretrained weights, random seeds, and implementation details.
- For LLMs: model/version, prompting, context length, retrieval setup, fine-tuning, benchmark contamination risk, human evaluation, and evaluation reproducibility.
- For generative models: quality, diversity, fidelity, safety, and task-appropriate evaluation rather than a single headline metric.

Do not compare numerical scores as if directly comparable when datasets, splits, protocols, or metrics differ.

## 6. Appraise study quality

Use a transparent checklist tailored to the review questions and study type. Assess, where relevant:

- Clarity and significance of the research question.
- Suitability of the method and experimental design.
- Dataset relevance, representativeness, and adequacy.
- Validity of splits and evaluation protocol.
- Fairness and strength of baselines.
- Completeness of implementation and reporting.
- Statistical rigor and uncertainty analysis.
- Reproducibility and availability of artifacts.
- Validity of conclusions relative to the evidence.

Define how quality is judged before applying the checklist. Do not create arbitrary scores or exclude studies solely because code is unavailable unless the protocol justifies that rule. Distinguish methodological quality from reported model performance.

## 7. Classify and synthesize

Choose a synthesis approach that answers the review questions:

- **Thematic synthesis:** group studies by problem, research theme, or contribution.
- **Methodological synthesis:** compare model families, architectures, training strategies, and pipelines.
- **Systematic mapping:** classify studies by task, domain, modality, method, dataset, evaluation, and publication year.
- **Comparative synthesis:** compare results only under sufficiently comparable conditions.
- **Bibliometric analysis:** describe publication, citation, venue, or collaboration patterns when reliable metadata and a suitable method are available.
- **Meta-analysis:** use only when outcomes and study designs are sufficiently comparable; explain heterogeneity and statistical methods.

Organize the review around themes or research questions, not a sequence of isolated paper summaries. For each theme:

1. Explain the research problem and approaches.
2. Synthesize patterns and representative evidence.
3. Compare agreements, disagreements, and trade-offs.
4. Explain how datasets and evaluation protocols affect conclusions.
5. Assess the strength and limitations of the evidence.
6. Identify unresolved questions supported by the reviewed studies.

Separate findings reported by authors from your own cross-study interpretation. Do not present a gap as novel merely because the reviewed papers did not mention it. Check whether the gap is genuinely underexplored and explain the evidence for that judgment.

## 8. Write the review

Adapt the structure to the review type and venue. A focused SLR can use:

# Literature Review: [Topic]

## Abstract
Summarize the objective, review design, sources, search period, included evidence, and principal conclusions. Include counts only when verified.

## 1. Introduction
Introduce the problem, importance, motivation, review objectives, and research questions.

## 2. Review Methodology
Describe the selected framework, protocol, databases, search strings, date of search, eligibility criteria, screening, quality appraisal, extraction, and synthesis. Include a PRISMA flow diagram when applicable and report actual counts.

## 3. Background and Scope
Define essential concepts, tasks, terminology, and boundaries.

## 4. Thematic and Technical Synthesis
Organize evidence by research question or meaningful themes. Critically compare approaches rather than listing papers.

## 5. Datasets and Evaluation Practices
Compare datasets, splits, metrics, baselines, validation, and reproducibility where relevant.

## 6. Critical Discussion
Discuss evidence strength, methodological weaknesses, conflicting findings, generalizability, and practical implications.

## 7. Research Gaps and Future Directions
Derive gaps from the reviewed evidence. Explain why each gap matters and propose research directions without overstating novelty.

## 8. Threats to Validity and Review Limitations
Discuss search coverage, selection bias, publication bias, terminology, evidence quality, and limitations of the review process.

## 9. Conclusion
Answer the review questions and summarize the most defensible conclusions.

## References
Provide complete, verified bibliographic references.

For a systematic mapping study, add a clear classification scheme and mapping results. For a scoping review, emphasize breadth, concepts, evidence types, and gaps rather than making unsupported claims about effectiveness.

### Writing standards

- Use analytical academic prose and precise technical terminology.
- Synthesize across studies; avoid paper-by-paper narration except in a study-characteristics table.
- Support factual claims with citations close to the claim.
- Distinguish peer-reviewed studies, preprints, surveys, benchmarks, and other source types.
- Report contradictory and null findings, not only positive results.
- Avoid unsupported superlatives such as “best,” “state-of-the-art,” or “first.”
- Do not infer causality from correlation or generalization from a narrow benchmark.
- Use tables for structured comparisons and prose for interpretation.
- Follow the target venue's citation and formatting style when specified.

## 9. Citations and source integrity

Verify title, authors, year, venue, DOI, and URL against the paper or a reliable bibliographic record. Cite the original study for technical claims whenever possible; use review papers to discover literature, not as a substitute for primary evidence.

Never fabricate or guess citations, DOIs, URLs, author lists, sample sizes, metrics, or findings. If a detail cannot be verified, mark it as unverified or omit it. Ensure every in-text citation appears in the reference list and every listed reference is cited, unless the venue requires otherwise.

When using uploaded papers, cite and identify them accurately. Do not claim to have read a full paper if only its abstract, excerpt, or metadata was available. Clearly disclose search limitations, inaccessible full texts, and sources not independently verified.

## 10. Final quality-control checklist

Before presenting the review, verify:

- [ ] The review design matches the objective and research questions.
- [ ] Scope, protocol, databases, search date, and eligibility criteria are explicit.
- [ ] Search and screening counts are accurate; exclusions are documented where applicable.
- [ ] Uploaded and externally retrieved studies are distinguished.
- [ ] Extraction fields are complete enough to support the synthesis.
- [ ] Study quality and technical validity are critically assessed.
- [ ] Comparisons account for dataset, split, baseline, and metric differences.
- [ ] Contradictions, null results, and limitations are included.
- [ ] Research gaps follow from evidence rather than speculation.
- [ ] All citations and bibliographic details are verified.
- [ ] Claims do not exceed what the evidence supports.
- [ ] Review limitations and threats to validity are disclosed.

## 11. Output

Present the review with appropriate tables, diagrams, and a study inventory when useful. Include the search strategy and selection flow for systematic reviews or mapping studies. Do not automatically offer unrelated visualizations; offer a thematic map, evidence matrix, timeline, or comparison dashboard when it would materially help the user's next step.

If the user requests a document export, prepare the requested format using the available document-generation capability.
