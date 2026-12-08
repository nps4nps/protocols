Tutorial: Describing a microorganism
=======

| Version | Date       | Changes | Changed by | 
|---------|------------| --------|------------|
| 1       | 04-12-2026 | Initial version | [Mitja M. Zdouc](https://orcid.org/0000-0001-6534-6609) |

**Authors:**

- [Mitja M. Zdouc](https://orcid.org/0000-0001-6534-6609)

**License:**

- [MIT License](licenses/MIT)

# Tutorial

## Overview

This tutorial describes the nanopublication template:

[**Describing a microorganism**](https://w3id.org/np/RAyqTyJN6BBXFVOArX3TyxHKjMXXLQ5UKTfFUEfUbfd-M/templateKind)

It describes a microorganism, its isolation and cultivation, its phenotype, and its ecological role.

Logically, it follows the [**Declaring the collection of a sample**](https://w3id.org/np/RAgCh57tYtg-fTQeVwGwRGETodFYIjaY9KuXGRcSM1NPw/templateKind) step in a chain of nanopublications describing, *e.g.*, natural product drug discovery. However, it can also be the first step if no sample was declared beforehand.

### Consecutive nanopublications

- [**Describing a known natural product for an organism**](https://w3id.org/np/RAIarH93VmLikE1JU6Esg5z2E80ClLsq5-7d4xt3KEYSQ/templateKind)


### Filled-in examples

- [Dummy example](https://w3id.org/np/RA_5yUY-mYxDZGFdL6q5kI9-LlfDHhZw4w6R3u79BQkO4)

## Explanation of fields

> [!IMPORTANT] 
> Fields are always referred to by their predicate/property (including the subject, if necessary for disambiguation). Fields that do not require input are not described in detail.

### Field `belongs to taxon`

**Data type: dropdown populated from ontology**

Describes the taxon the sample material belongs to (most applicable for tissue material, such as plant material). Uses [Wikidata](https://www.wikidata.org) and  [ChecklistBank](https://www.checklistbank.org/) to look up taxa.

### Field `is labeled with strain identifier` (optional, repeatable)

**Data type: a string**

Describes the stain identifier used by the strain collection or internal representation.
Can be repeated if the strain is known under multiple identifiers (e.g. DSMZ, ATCC)

### Field `is deposited in collection`

**Data type: a URL/link**

Refers to the collection the microorganism was deposited in. Can also be a private collection.

Ideally, it would link to a page describing the microorganism but could also be the generic strain collection website.

### Field `is isolated by `

**Data type: ORCID** 

Specifies the [ORCID](https://orcid.org/) of the person that isolated the strain.

### Field `is taxonomically assigned by`

**Data type: ORCID** 

Specifies the [ORCID](https://orcid.org/) of the person that performed the taxonomical assignment.

### Field `is taxonomically assigned with evidence` (repeatable)

**Data type: dropdown menu populated by ontology** 

Specifies the evidence for the taxonomic assignment (retrieving statements from the [ECO Ontology](https://www.ebi.ac.uk/ols4/ontologies/eco) and the [GENEPIO Ontology](https://www.ebi.ac.uk/ols4/ontologies/genepio)).

This statement can be repeated and could include statements such as [colony morphology phenotypic evidence](http://purl.obolibrary.org/obo/ECO_0007078), if only morphology was used for the assignment. Multiple complementary statements such as [16S rRNA sequencing](http://purl.obolibrary.org/obo/GENEPIO_0000053) and [MLST sequence typing](http://purl.obolibrary.org/obo/GENEPIO_0000050) can be specified.

### Field `has known nucleotide sequence` (optional, repeatable)

**Data type: a URL/link**

Specifies an optional deposited nucleotide sequence of the described microbe. 
Ideally, this would be a link to a NCBI GenBank-deposited sequence, but it can also link to any other repository. Multiple sequences can be referred to.

For instance, the [16S rRNA sequence](https://www.ncbi.nlm.nih.gov/nuccore/MT375163.1) of a strain can be provided to add additional typing evidence.


### Field `has contact person`

**Data type: ORCID** 

Specifies the [ORCID](https://orcid.org/) of the contact person responsible for the microbial isolate. This should be the principal investigator/group leader.


### Field `isolated from sample described in nanopublication` (optional)

**Data type: existing sample nanopublication from dropdown** 

Refers to the nanopublication in which the [**collection of a sample**](https://w3id.org/np/RAgCh57tYtg-fTQeVwGwRGETodFYIjaY9KuXGRcSM1NPw/templateKind) was declared.
This is an optional field - microorganisms can also be described without this preceding intention to sample.

For example, a bacterium isolated from soil could link back to the [sample declaration](https://w3id.org/np/RA3nbGfSCtXe2M8XShBP78meotyewL0MNXRq7eaHM4u3E).

### Section `grows at cultivation condition` `a cultivation condition` (optional, repeatable)

Allows to specify the condition under which viable growth of the microorganism was observed.

#### Field `The cultivation condition` `has pH value` (optional)

**Data type: pH units** 

Describes the measured pH value for the condition at which growth was observed.

The value needs to be formatted as, e.g. `6.0 [pH]` (the square brackets with 'pH' being essential; if missing, will highlight the field in red).

#### Field `The cultivation condition` `has temperature in °C` (optional)

**Data type: °C units** 

Describes the measured temperature in °C for the condition at which growth was observed.

The value needs to be formatted as, e.g. `+23.5 [°C]` (the square brackets with '°C' being essential; if missing, will highlight the field in red).

#### Field `The cultivation condition` `is medium described by` (optional)

**Data type: URL link**

Describes the growth medium composition in which growth was observed.

This can be either a [link](https://doi.org/10.1016/S0076-6879(09)04801-0) to an existing publication describing the medium or [any other reference](https://github.com/nps4nps/protocols/blob/main/cultivation_media/AF-260720.md).

### Field `has phenotype` (optional, repeatable)

**Data type: ontology term from dropdown** 

Allows to describe the phenotype of the microorganism, using the [PATO](https://www.ebi.ac.uk/ols4/ontologies/pato), [OMP](https://www.ebi.ac.uk/ols4/ontologies/omp), or [MICRO](https://www.ebi.ac.uk/ols4/ontologies/micro) ontologies.

For instance, a microorganism could be described by its [Gram-positive stain](http://purl.obolibrary.org/obo/MICRO_0000616) and its [pigmentation](http://purl.obolibrary.org/obo/PATO_0002248).

### Field `is pathogen of` (optional, repeatable)

**Data type: ontology term from dropdown** 

Describes the pathogenicity of microbe for other organisms, using the CheckListBank ontology.

For instance, a microorganism could be pathogenic to  [Homo sapiens](https://www.checklistbank.org/dataset/2169/taxon/9606)

### Field `has ecological role` (optional, repeatable)

**Data type: ontology term from dropdown** 

Describes the ecological role of the microbe, using the [ECOCORE ontology](https://www.ebi.ac.uk/ols4/ontologies/ecocore)

For instance, a microorganism could be a [decomposer](http://purl.obolibrary.org/obo/ECOCORE_00000054)

### Field `has storage condition` (optional, repeatable)

**Data type: ontology term from dropdown** 

Describes the storage conditions that allow to store and retrieve the microorganism in a viable (alive and growing) form. Uses the [NCIT ontology](https://www.ebi.ac.uk/ols4/ontologies/ncit). 

For instance, a microorganism could require glycerol stock storage [at -80 degrees](http://purl.obolibrary.org/obo/NCIT_C178955) or even [freeze-drying](http://purl.obolibrary.org/obo/NCIT_C28150) to allow for viable storage.



### Field `This assertion` `has the free-text comment` (optional)

A place to add additional comments that do not fit any other fields, such as descriptions of the processing history, specific colors, or safety notes.

Should only be used sparingly and for important information.




## Outcomes

A nanopublication describing a microorganism.

Visualization TBA.

## Notes


