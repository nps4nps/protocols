Tutorial: Declaring intention to sample
=======

| Version | Date       | Changes | Changed by | 
|---------|------------| --------|------------|
| 1       | 02-12-2026 | Initial version | [Mitja M. Zdouc](https://orcid.org/0000-0001-6534-6609) |

**Authors:**

- [Mitja M. Zdouc](https://orcid.org/0000-0001-6534-6609)

**License:**

- [MIT License](licenses/MIT)

# Tutorial

## Overview

This tutorial describes the nanopublication template:

[**Declaring intention to sample**](https://w3id.org/np/RAX1sVMU6z8BS41dsoXFktK6K5Vw0QgZ4vmAEWANhFiqs/templateKind)

It expresses the intention to collect samples in a specific location in a certain time period. 
It serves as an "announcement" of the activity to peers and represents the first logical step in a chain of nanopublications
describing, *e.g.*, natural product drug discovery.

### Consecutive nanopublications

- [**Declaring the collection of a sample**](https://w3id.org/np/RAgCh57tYtg-fTQeVwGwRGETodFYIjaY9KuXGRcSM1NPw/templateKind)

### Filled-in examples

- [Intention to sample soil in active permafrost layer](https://w3id.org/np/RAMWUfxgZJgOuw0ArQy0Oz4pMvZdiCdK0RzlLkH7vmhiU)

## Explanation of fields

> [!IMPORTANT] 
> Fields are always referred to by their predicate/property (including the subject, if necessary for disambiguation). Fields that do not require input are not described in detail.


> [!NOTE] 
> Written for [**this template version**](https://w3id.org/np/RAX1sVMU6z8BS41dsoXFktK6K5Vw0QgZ4vmAEWANhFiqs/templateKind).

### Field `has sampling purpose`

**Data type: dropdown populated from ontology** 

Describes the purpose of the sampling activity, referring to the [MESH ontology](https://www.ebi.ac.uk/ols4/ontologies/mesh), e.g. [Biodiversity](http://id.nlm.nih.gov/mesh/D044822)

### Field `has sampling permit` (optional)

**Data type: permit ID or link to permit**

Refers to an optional sampling permit.

### Field `has the start date`

**Data type: date from dropdown**

Describes the start of the sampling campaign

### Field `has the end date`

**Data type: date from dropdown**

Describes the end of the sampling campaign

### Field `has the GeoNames location ID`

**Data type: link to ontology**

Describes the sampling location using the [GeoNames Ontology](https://www.geonames.org/).
Here, a link needs to be provided that is referring to the entry ID (e.g. `9072759` in [https://sws.geonames.org/9072759/](https://sws.geonames.org/9072759/))

### Field `The sampling location` `is an instance of`

**Data type: dropdown populated from ontology** 

Describes the ecosystem, biome or environment of the sample location, using the [ENVO ontology](https://www.ebi.ac.uk/ols4/ontologies/envo).
It represents the location the sample was drawn from, e.g. a soil sample from an [alpine tundra biome](http://purl.obolibrary.org/obo/ENVO_01001505).

### Field `The sample material` `is an instance of` (repeatable)

**Data type: dropdown populated from ontology** 

Describes environmental material (using the [ENVO ontology](https://www.ebi.ac.uk/ols4/ontologies/envo)) OR 
tissue material (using the [BTO ontology](https://www.ebi.ac.uk/ols4/ontologies/bto)) that the sample consists of.

For environmental material, this could be e.g. [red soil](http://purl.obolibrary.org/obo/ENVO_00005790).

For tissue material, this could be e.g. [plant](http://purl.obolibrary.org/obo/BTO_0001481).

The exact sample (which taxon of plant or type of soil) can be described in the follow-up nanopublication [**Declaring the collection of a sample**](https://w3id.org/np/RAgCh57tYtg-fTQeVwGwRGETodFYIjaY9KuXGRcSM1NPw/templateKind).

This is a repeatable statement - multiple sample materials can be described this way (e.g. plant material AND soil material).


## Outcomes

A nanopublication describing the intention to sample.

Currently (02.12.26) not used in any visualization on the [NPs4NPs website](https://validation.nanopub.univie.ac.at/) - changes will be described here.

## Notes


