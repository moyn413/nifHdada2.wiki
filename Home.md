## dada2 nifH database

**nifH for dada2**

This repository contains a nifH database in XML format and fasta files that are formatted for use with DADA2 pipeline. The nifH gene encodes the dinitrogenase reductase subunit of the nitrogenase enzyme, and is commonly used to study nitrogen fixation.

The database was made starting with the ARB nifH database from the Zehr Lab (Heller 2014), which was then reformatted, modified, and updated. To match the requirements of the DADA2 pipeline, taxonomy was standardized to include only the following ranks: Domain; Phylum; Class; Order; Family; Genus. The XML file used to generate the dada2 formatted fasta file is included in this repository and contains the updated taxonomy. 


#### References

Heller, P., Tripp, H. J., Turk-Kubo, K., & Zehr, J. P. (2014). ARBitrator: A software pipeline for on-demand retrieval of auto-curated nifH sequences from GenBank. Bioinformatics, btu417.

ARB nifH database: https://wwwzehr.pmc.ucsc.edu/nifH_Database_Public/