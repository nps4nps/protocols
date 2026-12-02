Tutorial: Declaring the collection of a sample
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

[**Declaring the collection of a sample**](https://w3id.org/np/RAgCh57tYtg-fTQeVwGwRGETodFYIjaY9KuXGRcSM1NPw/templateKind)

It declares the collection of a sample, either environmental material or tissue material, at a certain location/biome, for a specific purpose.

Logically, it follows the [**Declaring intention to sample**](https://w3id.org/np/RAX1sVMU6z8BS41dsoXFktK6K5Vw0QgZ4vmAEWANhFiqs/templateKind) step in a chain of nanopublications describing, *e.g.*, natural product drug discovery. However, it can also be the first step if no intention was declared beforehand.

### Consecutive nanopublications

- [**Describing a microorganism**](https://w3id.org/np/RAyqTyJN6BBXFVOArX3TyxHKjMXXLQ5UKTfFUEfUbfd-M/templateKind)

### Filled-in examples

- [Sampling from forest biome](https://w3id.org/np/RAGDEB0Vb83NZpohzkqbtKHYn2XWLRWJjJOCbRfZlTnwE)

## Explanation of fields

> [!IMPORTANT] 
> Fields are always referred to by their predicate/property (including the subject, if necessary for disambiguation). Fields that do not require input are not described in detail.


> [!NOTE] 
> Written for [**this template version**](https://w3id.org/np/RAgCh57tYtg-fTQeVwGwRGETodFYIjaY9KuXGRcSM1NPw/templateKind).


### Field `has timepoint in XSD DateTime format`

**Data type: a XSD-formatted string** 

Specifies the date/time the sampling activity has taken place. This is a [XSD-formatted DateTime](https://www.w3schools.com/xml/schema_dtypes_date.asp), with the format `YYYY-MM-DDThh:mm:ss`.

For instance, sampling on 29 September 2026 at 12:00:00 would be represented as `2026-09-29T12:00:00`.

### Field `has sampling permit` (optional)

**Data type: permit ID or link to permit**

Refers to an optional sampling permit.

### Field `has sampling purpose`

**Data type: dropdown populated from ontology** 

Describes the purpose of the sampling activity, referring to the [MESH ontology](https://www.ebi.ac.uk/ols4/ontologies/mesh), e.g. [Biodiversity](http://id.nlm.nih.gov/mesh/D044822)

### Field `has contact person`

**Data type: ORCID** 

Specifies the [ORCID](https://orcid.org/) of the contact person responsible for the sample. This should be the principal investigator/group leader responsible for the sampling activity. It can be different from the person creating the nanopublication and the person who performed the sampling activity.


### Field `has sampling permit` (optional)

**Data type: permit ID or link to permit**

Refers to an optional sampling permit.


### Field `relates to` (optional)

**Data type: existing nanopublication from dropdown** 

Refers to the nanopublication in which the [**Intention to sample**](https://w3id.org/np/RAX1sVMU6z8BS41dsoXFktK6K5Vw0QgZ4vmAEWANhFiqs/templateKind) was declared.
This is an optional field - samples can also be described without this preceding intention to sample.

For example, a sample from Antarctica could link back to the [sampling intention](https://w3id.org/np/RAmjU8ghkqYZJEdKozIX0RKoBSBByT3QTYvNqQeB6UJR0/intention).

### Section `This sample` `has sample material` `a sample material` (repeatable)

This section describes the sample material in detail; it is repeatable, allowing to describe multiple sample materials from the same sampling location.

#### Field `The sample material` `is an instance of`

**Data type: dropdown populated from ontology** 

Describes environmental material (using the [ENVO ontology](https://www.ebi.ac.uk/ols4/ontologies/envo)) OR 
tissue material (using the [BTO ontology](https://www.ebi.ac.uk/ols4/ontologies/bto)) that the sample consists of.

For environmental material, this could be e.g. [red soil](http://purl.obolibrary.org/obo/ENVO_00005790).

For tissue material, this could be e.g. [plant](http://purl.obolibrary.org/obo/BTO_0001481).

#### Field `The sample material` `has pH measurement in pH units` (optional)

**Data type: pH units** 

Describes the measured pH value for the sample material (most applicable for environmental samples, such as soil). 

The value needs to be formatted as, e.g. `6.0 [pH]` (the square brackets with 'pH' being essential; if missing, will highlight the field in red).

#### Field `The sample material` `has conductivity in millisiemens` (optional)

**Data type: pH units** 

Describes the measured conductivity value in millisiemens for the sample material (most applicable for environmental samples, such as seawater samples). 

The value needs to be formatted as, e.g. `0.5 [mS]` (the square brackets with 'mS' being essential; if missing, will highlight the field in red).

#### Field `The sample material` `belongs to taxon` (optional)

**Data type: dropdown populated from ontology**

Describes the taxon the sample material belongs to (most applicable for tissue material, such as plant material). Uses [ChecklistBank](https://www.checklistbank.org/) to look up taxa.

For instance, this would allow to describe sampling the deep sea sponge genus [Geodia](https://www.checklistbank.org/dataset/316045/taxon/128779), even if the exact species has not been assigned yet.


#### Field `The sample material` `has observation in` (optional)

**Data type: URL link**

Refers to an observation described in another resource, such as e.g. [iNaturalist](https://www.inaturalist.org/) (most applicable for tissue material). This allows to link images and other data to the sample.

For instance, our **Geodia** example could be linked to its entry on iNaturalist, allowing to refer to its image.

#### Field `The sample material` `is labeled as` (optional)

**Data type: string**

Adds an internally used sample identifier to the nanopublication. This allows to unambiguously link the nanopublication to the sample it describes.

For instance, the [ZdoucLab](https://zdouclab.org/) uses UUIDs to label samples; these are then [referred to by the nanopublication describing the sample](https://w3id.org/np/RAGDEB0Vb83NZpohzkqbtKHYn2XWLRWJjJOCbRfZlTnwE)


### Section `This sample` `has sampling location` `a sample location`

This section describes the sample location in detail.

### Field `The sample location` `has location in decimal degrees w. optional altitude`

**Data type: decimal degrees**

Describes the exact location of the sampling activity in decimal degrees (aka as digital degrees, [WGS84](https://en.wikipedia.org/wiki/World_Geodetic_System#WGS84)). 
The altitude can also be added but is optional.

The value must be formatted properly, e.g. 47.490280 N, 12.353442 E, 780 meters altitude would be expressed as `+47.490280+12.353442+780` (see [example](https://w3id.org/np/RAGDEB0Vb83NZpohzkqbtKHYn2XWLRWJjJOCbRfZlTnwE))

### Field `The sample location` `belongs to ecosystem`

**Data type: dropdown populated from ontology**

Describes the ecosystem/biome/environment the sampling material was retrieved from (using the [ENVO ontology](https://www.ebi.ac.uk/ols4/ontologies/envo)). 

For [example](https://w3id.org/np/RAGDEB0Vb83NZpohzkqbtKHYn2XWLRWJjJOCbRfZlTnwE), it allows to describe that [forest soil](http://purl.obolibrary.org/obo/ENVO_00002261) (the sample material) was taken from a [forest biome](http://purl.obolibrary.org/obo/ENVO_01000174)

#### Field `The sample material` `has temperature in °C` (optional)

**Data type: °C units** 

Describes the measured temperature in °C for the time and location of sample collection.

The value needs to be formatted as, e.g. `+23.5 [°C]` (the square brackets with '°C' being essential; if missing, will highlight the field in red).


### Field `This assertion` `has the free-text comment` (optional)

A place to add additional comments that do not fit any other fields. 

Should only be used sparingly and for important information.


## Outcomes

A nanopublication describing the collection of the sample.

This nanopublication will be automatically shown by our [Sampling activities map](https://validation.nanopub.univie.ac.at/sampling/default)


## Notes


