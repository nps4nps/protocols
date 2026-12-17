16S rRNA-based taxonomic assignment
=======

| Version | Date       | Changes | Changed by | 
|---------|------------| --------|------------|
| 1       | 17-12-2026 | Initial version | [Mitja M. Zdouc](https://orcid.org/0000-0001-6534-6609) |


**Authors:**

- [Mitja M. Zdouc](https://orcid.org/0000-0001-6534-6609)

**License:**

- [MIT License](licenses/MIT)

**References:**

N/A


# Protocol

## Overview

This tutorial/protocol describes the step to assemble a 16S rRNA-DNA sequence from two Sanger-sequences (typically sequenced with primers F27 and R1492),
using the program [AliView](https://ormbunkar.se/aliview/). 

## Prerequisites

- A computer with [AliView](https://ormbunkar.se/aliview/) installed.

## Steps

# Quality control, trimming, and aligning 

- Download the sequencing results from the sequencing provider and locate the `.fasta` and quality control files (chromatographic visualization).
- Open AliView and load the forward sequence via `File -> Open Sequence`
- Trim low-quality bases, using the quality control files as reference [1]
- Open the reverse sequence via `Edit -> Add sequence from file`
- Repeat the trimming for the reverse sequence
- Select the reverse sequence and convert into the reverse complement via `Edit -> Reverse complement selected sequences`
- Align the sequences via `Align -> align selected sequences`. This should lead to a nice overlap of ~600 BP. Ideally, the overlapping parts are identical (no gaps or variances)
- Merge the two sequences via `Edit -> Merge 2 sequences`
- Delete gap-only columns via `Edit -> Delete gap-only columns`
- Export to .fasta via `File -> Export as fasta`
- Edit the .fasta file with an editor such as Notepad to also add the strain identifier into the title row

# Taxonomic assignment

- Go to [NCBI Nucleotide BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi) and upload the newly generated file
- BLAST the sequence; the process should only take a few seconds
- Note down the closest relative genus. 16S rRNA is not discriminative enough for species-level assignment
- Edit the .fasta file to add the Genus name (e.g. `Bacillus sp.`)


## Outcomes

Putative taxonomic assignment of strains based on 16S rRNA sequencing and BLAST-based sequence similarity analysis


## Notes

- [1] In the ZdoucLab, we typically trim the sequences by removing all bases up to and including the last medium-quality base at the 5′ end, and all bases from and including the first medium-quality base at the 3′ end.



