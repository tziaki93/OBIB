# Ontology for Biobanking (OBIB)

**Version:** 2.8 (to be released as OBIB 3, under review)

OBIB is the OWL ontology that formalizes the concepts defined in the [MIABIS](https://github.com/BBMRI-ERIC/miabis) (Minimum Information About Biobank data Sharing) standard, using BFO (Basic Formal Ontology) and standard OBO Foundry design patterns.

Version 2.8 implements the requirements of MIABIS Core 3.0 and its individual level component (Sample, Sample donor, Event). It includes the corrections from the latest review rounds and is verified with a set of 24 competency questions, all of which are answered by SPARQL queries over example data.

| Ontology | MIABIS Version | Classes | Properties | Individuals | Axioms |
|---|---|---|---|---|---|
| OMIABIS (2013) | MIABIS v1 | 249 | 64 | 34 | |
| OBIB (2016) | MIABIS v2 | 516 | 83 | | 1172 |
| OBIB (2023) | MIABIS v2 | 1804 | 93 | 226 | 17807 |
| OBIB 2.8 (2026) | MIABIS v3 | 1937 | 116 | 262 | 18731 |

Counts for version 2.8 were computed with ROBOT and exclude the example individuals.

## Files

| File | Content |
|---|---|
| `obib.owl` | The ontology, without example individuals |
| `obib-examples.owl` | Example individuals for the competency questions. Imports `obib.owl` |
| `OBIB_competency_questions.txt` | The 24 competency questions |
| `OBIB_competency_questions_verification_2.8.docx` | Report with each question, its query and its verification |

To run the queries, keep the three OWL and XML files in the same folder and open `obib-examples.owl` in Protégé.

## Repository
This repository exists to provide clear traceability and tracked changes for the ontology's development. Commits should include descriptive messages, and this changelog will be updated to reflect the differences between versions as work progresses.
