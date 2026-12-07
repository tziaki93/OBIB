# Ontology for Biobanking (OBIB)

**Version:** 2.9 (to be released as OBIB 3, under review)

OBIB is the OWL ontology that formalizes the concepts defined in the [MIABIS](https://github.com/BBMRI-ERIC/miabis) (Minimum Information About Biobank data Sharing) standard, using BFO (Basic Formal Ontology) and standard OBO Foundry design patterns.

Version 2.9 implements the requirements of MIABIS Core 3.0 and its individual level component (Sample, Sample donor, Event). It includes the corrections from the latest review round and is verified with a set of 24 competency questions, in their reviewed wording, all of which are answered by SPARQL queries over example data.

| Ontology | MIABIS Version | Classes | Properties | Individuals | Axioms |
|---|---|---|---|---|---|
| OMIABIS (2013) | MIABIS v1 | 249 | 64 | 34 | |
| OBIB (2016) | MIABIS v2 | 516 | 83 | | 1172 |
| OBIB (2023) | MIABIS v2 | 1804 | 93 | 226 | 17807 |
| OBIB 2.9 (2026) | MIABIS v3 | 1941 | 113 | 259 | 18729 |

## Files

| File | Content |
|---|---|
| `obib_2.9.owl` | The ontology, without example individuals |
| `obib-examples.owl` | Example individuals for the competency questions. Imports the ontology |
| `catalog-v001.xml` | Lets Protégé load `obib_2.9.owl` from this folder when `obib-examples.owl` is opened |
| `CompetencyQuestions_Review_CE.md` | The 24 competency questions in their reviewed wording |
| `OBIB_competency_questions_verification_2.9_reviewed.docx` | Report with each question, its query and its verification |

To run the queries, keep the two OWL files and the catalog in the same folder and open `obib-examples.owl` in Protégé.

## Repository
This repository exists to provide clear traceability and tracked changes for the ontology's development. Commits should include descriptive messages, and this changelog will be updated to reflect the differences between versions as work progresses.
