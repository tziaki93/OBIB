# Ontology for Biobanking (OBIB)

**Version:** 2.8 (to be released as OBIB 3, under review)

OBIB is the OWL ontology that formalizes the concepts defined in the [MIABIS](https://github.com/BBMRI-ERIC/miabis) (Minimum Information About Biobank data Sharing) standard, using BFO (Basic Formal Ontology) and standard OBO Foundry design patterns.

Version 2.8 implements the requirements of MIABIS Core 3.0 and its individual level component (Sample, Sample donor, Event). It includes the corrections from the latest review rounds and is verified with a set of 24 competency questions, all of which are answered by SPARQL queries over example data.

| Ontology | MIABIS Version | Classes | Properties | Individuals | Axioms |
|---|---|---|---|---|---|
| OMIABIS (2013) | MIABIS v1 | 249 | 64 | 34 | |
| OBIB (2016) | MIABIS v2 | 516 | 83 | | 1172 |
| OBIB (2023) | MIABIS v2 | 1804 | 93 | 226 | 17807 |
| OBIB (2026) | MIABIS v2.1 | 1844 | 108 | 226 | 18117 |
| OBIB (2026) | MIABIS v2.2 | 1868 | 206 | 226 | 18346 |
| OBIB (2026) | MIABIS v2.3 | 1926 | 203 | 267 | 18893 |
| OBIB 2.8 (2026) | MIABIS v3 | 1937 | 116 | 262 | 18731 |

Counts for version 2.8 were computed with ROBOT and exclude the example individuals.

## Files

| File | Content |
|---|---|
| `obib.owl` | The ontology, without example individuals |
| `obib-examples.owl` | Example individuals for the competency questions. Imports `obib.owl` |
| `catalog-v001.xml` | Lets Protégé load `obib.owl` from this folder when `obib-examples.owl` is opened |
| `obib_competency_queries.txt` | The SPARQL query and expected result of each competency question |
| `OBIB_competency_questions.txt` | The 24 competency questions |
| `OBIB_competency_questions_verification_2.8.docx` | Report with each question, its query and its verification |

To run the queries, keep the three OWL and XML files in the same folder and open `obib-examples.owl` in Protégé.

## Changelog from v2.7

### General principles
* Imported terms (OBI, IAO, UBERON, OGMS, RO, NCIT and others) are kept exactly as in their source ontology. Axioms, labels, domains and ranges that had been added to them were removed, for example on milk, bone marrow, disease, inclusion criterion, analyte assay, data set, has component and contact information. Where OBIB needs a link, it is stated on an OBIB class.
* Released OBIB identifiers are never removed or reused. Donor's biological sex (OBIB_0000483) was restored as deprecated, with term replaced by biological sex (PATO_0000047). Specimen donor's date of birth (OBIB_0000482) was restored and reused instead of a new class.
* Class level restrictions are used only for attributes that MIABIS v3 marks as mandatory. Where several restrictions meant OR but were read as AND, they were merged into one restriction with a union.

### Collection and Research Resource
Collection and Research Resource are now information content entities that represent the catalogued resource, as described in the BBMRI-ERIC Directory. A collection is about a collection of specimens (OBI), a data set (IAO) or both, and its donors are the members of a collection of organisms (PCO). Age low, age high and number of samples (new) are about the collection of organisms or the collection of specimens, and the disease is stated on the donors. The properties sample type, dataset type and has number of subjects, and the classes age low unit and age high unit, were removed. New classes cover collection ID, collection name and research resource name. Sample collection identifier (OBIB_0000001) keeps its original label and meaning.

### Sample donor and sample source
A new class sample donor covers donors of any species, so that animal samples can be represented. Specimen donor keeps its original definition and is inferred to be a subclass of sample donor. The classes sample source, human, animal and environment were removed. The MIABIS values are mapped to Homo sapiens, Metazoa or Mammalia, and environmental material. Environmental samples derive from an environmental material.

### Network
Network is a subclass of organization (OBI), with the MIABIS v3 definition. Biobanks and networks are linked to a network through member of, and collections through the new property included in. Network ID is a subclass of identifier.

### Biobank
Quality management standard is a directive information entity, and the biobank conforms to it. Organisational capabilities are classes, like the infrastructural and bioprocessing capabilities, so that each biobank organization bears its own capability. The country of a biobank is given by has country code.

### Use and access conditions
The MIABIS values are now eight subclasses of use and access conditions (commercial use, collaboration, specific research use, genetic data use, outside EU access, xenograft, other animal work, other), so that each collection or specimen has its own condition.

### Design
Collection design and research resource design were removed. The six OBI study design classes were moved back under study design, which represents the design of a collection.

### Duplicates removed
The classes serum, Tissue (fixed), Tissue (fresh frozen), Tissue (FFPE), embryo and fetal tissue, the design individuals and the properties is included and included in (old version) were removed, since existing terms already cover them.

## Open points
* The Other values of the capability classes are still named individuals.
* Total number of subjects (OBIB_0000687) is under review.
* Image as a subclass of digital sample is under review.

## Repository
This repository exists to provide clear traceability and tracked changes for the ontology's development. Commits should include descriptive messages, and this changelog will be updated to reflect the differences between versions as work progresses.
