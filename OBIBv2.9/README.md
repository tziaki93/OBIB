# Ontology for Biobanking (OBIB)

**Version:** 2.9 (to be released as OBIB 3, under review)

OBIB is the OWL ontology that formalizes the concepts defined in the [MIABIS](https://github.com/BBMRI-ERIC/miabis) (Minimum Information About Biobank data Sharing) standard, using BFO (Basic Formal Ontology) and standard OBO Foundry design patterns.

Version 2.9 implements the requirements of MIABIS Core 3.0 and its individual level component (Sample, Sample donor, Event). It includes the corrections from the latest review round and is verified with a set of 24 competency questions, in their reviewed wording, all of which are answered by SPARQL queries over example data.

| Ontology | MIABIS Version | Classes | Properties | Individuals | Axioms |
|---|---|---|---|---|---|
| OMIABIS (2013) | MIABIS v1 | 249 | 64 | 34 | |
| OBIB (2016) | MIABIS v2 | 516 | 83 | | 1172 |
| OBIB (2023) | MIABIS v2 | 1804 | 93 | 226 | 17807 |
| OBIB (2026) | MIABIS v2.1 | 1844 | 108 | 226 | 18117 |
| OBIB (2026) | MIABIS v2.2 | 1868 | 206 | 226 | 18346 |
| OBIB (2026) | MIABIS v2.3 | 1926 | 203 | 267 | 18893 |
| OBIB 2.8 (2026) | MIABIS v3 | 1937 | 116 | 262 | 18731 |
| OBIB 2.9 (2026) | MIABIS v3 | 1941 | 113 | 259 | 18729 |

Counts for version 2.9 were computed with ROBOT and exclude the example individuals.

## Files

| File | Content |
|---|---|
| `obib_2.9.owl` | The ontology, without example individuals |
| `obib-examples.owl` | Example individuals for the competency questions. Imports the ontology |
| `catalog-v001.xml` | Lets Protégé load `obib_2.9.owl` from this folder when `obib-examples.owl` is opened |
| `CompetencyQuestions_Review_CE.md` | The 24 competency questions in their reviewed wording |
| `OBIB_competency_questions_verification_2.9_reviewed.docx` | Report with each question, its query and its verification |

To run the queries, keep the two OWL files and the catalog in the same folder and open `obib-examples.owl` in Protégé.

## Changelog from v2.8

### Classes
* Image is a subclass of figure only, and no longer of digital sample.
* OBIB_0000687 was restored to its original label (count of current total human study participant), definition and axiom.
* A new class number of donors is a count that is about the collection of organisms, in parallel with number of samples.
* Age at event is about the sample donor, so that it covers donors of any species.
* Collection has a collection name (inverse designates some collection name), in the same way as it has a collection ID.
* Research resource identifier designates a research resource.
* Metazoa (NCBITaxon_33208) was added between Opisthokonta and Bilateria, following the NCBITaxon hierarchy and the existing OntoFox style, where only the needed terms are kept.

### Biobank and network
* The restriction member of some network was removed from biobank organization, since a biobank does not have to belong to a network. Membership is stated on the individuals.

### Removed terms
The properties has creation time, created on and network type and the class age at event unit were removed, since they were not used. None of them was part of a released version.

### Value lists
* Common sample access policy is now one value, instead of the two individuals Common sample access and policy.
* The value Common image access policy was added to common collaboration topics.
* The Other values of the infrastructural, organisation and bioprocessing and analytical capabilities are now classes, like the other capability values.

### Competency questions
* The 24 competency questions follow the reviewed wording.
* The example data was extended with a number of donors for each collection of organisms and a cross sectional design for one collection.
* The queries of CQ11 (number of donors), CQ15 (collection design), CQ19 (non-human organisms only) and CQ22 (consent at collection or specimen level) were updated. All 24 questions are answered.

### Reasoning
The ontology was checked with HermiT. It is consistent, and no collection or research resource is inferred as a material entity and no donor or specimen as an information content entity.

The open points of version 2.8 (Other capability values, OBIB_0000687 and image) were resolved in this version.

## Repository
This repository exists to provide clear traceability and tracked changes for the ontology's development. Commits should include descriptive messages, and this changelog will be updated to reflect the differences between versions as work progresses.
