# **Data Retrieval**

**Key Learning Outcomes**

After completing this practical the trainee should be able to:
* Retrieval of Raw data from SRA

**Resources**

**SRA**

https://www.ncbi.nlm.nih.gov/sra 

**SRA_Toolkit**

https://www.ncbi.nlm.nih.gov/sra/docs/toolkitsoft/

## Database - Introduction
The Sequence Read Archive (SRA) stores raw sequence data from "next-generation" sequencing technologies including Illumina, 454, IonTorrent, Complete Genomics, PacBio and OxfordNanopores. In addition to raw sequence data, SRA now stores alignment information in the form of read placements on a reference sequence. The SRA is NIH's primary archive of high-throughput sequencing data and is part of the International Nucleotide Sequence Database Collaboration (INSDC) that includes at the NCBI Sequence Read Archive (SRA), the European Bioinformatics Institute (EBI), and the DNA Database of Japan (DDBJ). Data submitted to any of the three organizations are shared among them.

**Retrieval of raw data from SRA**

To retrieve a sequence from SRA, we will demonstrate tools called SRA-toolkit for downloading the raw reads.
Open your terminal

1. Set your working directory as Desktop

     `cd Desktop/NGS_Data_Analysis`

2. At any time, help can be displayed for fastq-dump with the following command:

     `fastq-dump -h`

3. Execute the following commands for downloading the data from SRA

     `fastq-dump SRR098401 --split-files`

(SRR098401 is SRA number and the command “--split-files” separates the read into two files R1 and R2)
