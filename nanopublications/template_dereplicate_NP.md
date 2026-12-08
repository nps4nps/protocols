Tutorial: Dereplicating a natural product
=======

| Version | Date       | Changes | Changed by | 
|---------|------------| --------|------------|
| 1       | 06-12-2026 | Initial version | [Mitja M. Zdouc](https://orcid.org/0000-0001-6534-6609) |

**Authors:**

- [Mitja M. Zdouc](https://orcid.org/0000-0001-6534-6609)

**License:**

- [MIT License](licenses/MIT)

# Tutorial

## Overview

This tutorial describes the nanopublication template:

[**Dereplicating a natural product**](https://w3id.org/np/RAIarH93VmLikE1JU6Esg5z2E80ClLsq5-7d4xt3KEYSQ/templateKind)

It describes (dereplicates) a natural product found in a specific source.

Logically, this template can follow up on three distinct templates:

- [**Declaring the collection of a sample**](https://w3id.org/np/RAgCh57tYtg-fTQeVwGwRGETodFYIjaY9KuXGRcSM1NPw/templateKind), when a known natural product was described for a sampled (macro)organism without extract preparation
- [**Describing a microorganism**](https://w3id.org/np/RAyqTyJN6BBXFVOArX3TyxHKjMXXLQ5UKTfFUEfUbfd-M/templateKind), when a known natural product was described for an isolated microorganism without extract preparation
- [**Describing an extract**](https://w3id.org/np/RAgnAJHYmF1Bdpoz_MaOs94cRf_-vgFrcRZUQfETs5Jtk/templateKind), when the natural product was found in an extract (e.g. from an organism)

### Consecutive nanopublications

- TBA

### Filled-in examples

- [Dummy example](https://w3id.org/np/RAeyu_5tinyH3aCZrPvVJHdEeapQVhJrTTShS2PvHzooA)

## Explanation of fields

> [!IMPORTANT] 
> Fields are always referred to by their predicate/property (including the subject, if necessary for disambiguation). Fields that do not require input are not described in detail.




### Field `is annotated as`

**Data type: dropdown populated from ontology**

Declares the dereplicated compound using [Wikidata](https://www.wikidata.org) or the [CheBI ontology](https://www.ebi.ac.uk/ols4/ontologies/chebi).

This allows to specify a compound within its hierarchical relationship. 
For annotations of lower confidence (CAWG level 3) it also allows to define compound classes, such as an [acyclic desferrioxamine](https://www.ebi.ac.uk/chebi/CHEBI:50454) if characteristic fragmentation is observed but the exact structure has not been determined.

### Section `This molecule` `has annotation evidence` `an annotation evidence` (repeatable)

This section specifies the evidence that was used to dereplicate the entry. Multiple evidences can be specified this way.

Some commonly used evidence types are specified in the description text.

#### Field `The annotation evidence` `is an instance of`

**Data type: dropdown populated from ontology**

Specifies the evidence, using the [ECO](https://www.ebi.ac.uk/ols4/ontologies/eco) and [MSIO](https://www.ebi.ac.uk/ols4/ontologies/msio) ontologies.

Strong dereplication evidence could be comparison of a compound with the LCMS [retention time](http://purl.obolibrary.org/obo/MSIO_0000190) of an authentic standard.

#### Field `The annotation evidence` `refers to evidence in collection` (optional)

**Data type: a URL/link** 

Allows to link to the evidence used. This could be a tandem mass spectrum deposited on [GNPS](https://gnps.ucsd.edu/ProteoSAFe/gnpslibraryspectrum.jsp?SpectrumID=CCMSLIB00005716851).


### Section `This molecule` `has annotation confidence level` `an annotation confidence`

This section summarizes the evidence provided in the `This molecule` `has annotation evidence` `an annotation evidence` section.

It uses the Metabolomics Standards Initiative (MSI) Chemical Analysis Working Group (CAWG) [annotation confidence levels](https://doi.org/10.3390/metabo8020031)

#### Field `The annotation confidence` `is annotated as` 

**Data type: restricted choice dropdown** 

Specifies annotation [confidence levels 0-3](https://doi.org/10.3390/metabo8020031).

- [Level 0: Unambigously determined 3D structure](https://w3id.org/spaces/biodiversity/r/ontology/annotationLevel0CAWG)
- [Level 1: Confident 2D structure](https://w3id.org/spaces/biodiversity/r/ontology/annotationLevel1CAWG)
- [Level 2: Probable structure](https://w3id.org/spaces/biodiversity/r/ontology/annotationLevel2CAWG)
- [Level 3: Possible structure or class](https://w3id.org/spaces/biodiversity/r/ontology/annotationLevel3CAWG)

### Section `This molecule` `derives from` `a source`

Allows to specify the nanopublication used to describe the source the natural product was dereplicated from.

#### Field `The source` `belongs to taxon` (optional)

**Data type: dropdown populated from ontology**

Describes the taxon the sample material belongs to (most applicable for tissue material, such as plant material). Uses [Wikidata](https://www.wikidata.org) and  [ChecklistBank](https://www.checklistbank.org/) to look up taxa.

#### Field `The source` `is an instance of` (optional)

**Data type: dropdown populated from ontology**

Describes the type of the source from which the natural product was dereplicated.

For instance, this allows to specify a [microbial community](http://purl.obolibrary.org/obo/NCIT_C68564) if the producing microbe is not determined.

#### Field `The source` `refers to nanopublication`

**Data type: existing sample nanopublication from dropdown** 

Allows to refer to [**Declaring the collection of a sample**](https://w3id.org/np/RAgCh57tYtg-fTQeVwGwRGETodFYIjaY9KuXGRcSM1NPw/templateKind), when a known natural product was described for a sampled (macro)organism, OR [**Describing a microorganism**](https://w3id.org/np/RAyqTyJN6BBXFVOArX3TyxHKjMXXLQ5UKTfFUEfUbfd-M/templateKind), when a known natural product was described for an isolated microorganism.


### Field `This assertion` `has the free-text comment` (optional)

A place to add additional comments that do not fit any other fields, such as descriptions of the processing history, specific colors, or safety notes.

Should only be used sparingly and for important information.


## Outcomes

A nanopublication dereplicating a natural product.

Visualization TBA.

## Notes


