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

## Quality check

**Key Learning Outcomes**

After completing this practical the trainee should be able to:

* Assess the overall quality of NGS sequence reads

* Visualize the quality, and other associated matrices of reads to decide on filters and cutoffs for cleaning up data ready for downstream analysis

* Clean up and pre-process the sequences data for further analysis

**Resources**

FastQC

http://www.bioinformatics.babraham.ac.uk/projects/fastqc/

Cutadapt 

http://hannonlab.cshl.edu/fastx_toolkit/

**Introduction**

Going on a blind date with your read set? For a better understanding of the consequences please check the data quality!

In this tutorial, we are focusing only on Illumina sequencing which uses ‘sequence by synthesis’ technology in a highly parallel fashion. Although Illumina high throughput sequencing provides highly accurate sequence data, several sequence artifacts, including base calling errors and small insertions/deletions, poor quality reads and primer/adapter contamination are quite common in the high throughput sequencing data, including substitution errors. The error rates can vary from 0.5-2.0% with errors mainly rising in frequency at the 3’ ends of reads.
One way to investigate sequence data quality is to visualize the quality scores and other metrics in a compact manner to get an idea about the quality of a read data set. Read data sets can be improved by post processing in different ways like trimming off low quality bases, cleaning up any sequencing adapters and removing PCR duplicates. We can also look at other statistics such as, sequence length distribution, base composition, sequence complexity, presence of ambiguous bases etc. to assess the overall quality of the data set.
Highly redundant coverage (>15X) of the genome can be used to correct sequencing errors in the reads before assembly and errors. Various k-mer based error correction methods exist but are beyond the scope of this tutorial.

**Prepare the Environment**

To investigate sequence data quality, we will demonstrate tools called FastQC and Cutadapt. FastQC will process and present the reports in a visual manner. Based on the results, the sequence data can be processed using the Cutadapt. We will use one data set in this practical, which can be found in the QC directory on your desktop.

1. Open the terminal and go to your directory where the data are stored:

   `cd Desktop/NGS_Data_Analysis`

2. At any time, help can be displayed for FastQC with the following command:

   `fastqc -h`

**Quality Check and Visualization**

1. Execute the following commands to check the quality of the raw reads

   `fastqc -f fastq SRR098401.fastq`

(FastQC generates the results in the form of zipped and unzipped directory for each input file)

2. To view the FastQC report file of your reads you need to use any web browser suck as firefox etc.
  
   `firefox SRR098401_fastq.html `

The report file will have a Basic Statistics table and various graphs and tables for different quality statistics.  E.g.: A Phred quality score (or Q-score) expresses an error probability. In particular, it serves as a convenient and compact way to communicate very small error probabilities. The probability that base A is wrong (P (∼ A)) is expressed by a quality score, Q(A), 
according to the relationship: 

`Q(A) = −10log10(P (∼ A))`

**Read Trimming**

Read trimming can be done in a variety of different ways. Choose a method which best suits your data. Here we are giving examples of quality-based trimming.

**Quality Based Trimming**

Base call quality scores can also be used to dynamically determine the trim points for each read. A quality score threshold and minimum read length following trimming can be used to remove low quality data.

Run the following command to quality trim your data

1.`cd Desktop/NGS_Data_Analysis`

2.`cutadapt -h`

3.`cutadapt -q 33 -o SRR098401_trimmed.fastq SRR098401.fastq`

(-q 33 indicates the input quality score are phred +33 encoded and -o Output file name)

Run FastQC on the quality trimmed file and visulaise the quality score

1.`fastqc -f SRR098401_trimmed.fastq`

2.`firefox SRR098401_trimmed.html`

The output should be like:

## Read Alignment and preprocessing

**Key Learning Outcomes**

After completing this practical the trainee should be able to:

•Perform the simple NGS data alignment task against one interested reference data

•Interpret and manipulate the mapping output using SAMtools

**Resources You’ll be Using**

**BWA**

http://bio-bwa.sourceforge.net/

**Samtools**

http://samtools.sourceforge.net/

**Introduction**

The goal of this hands-on session is to perform an unspliced alignment for a small subset of raw reads. We will align raw sequencing data to the mouse genome using Bowtie and then we will manipulate the SAM output in order to visualize the alignment on the IGV browser.

**Prepare the Environment**

Open the Terminal.

1.First, go to the right folder, where the data are stored

`cd Desktop/NGS_Data_Analysis`

> The trimmed raw reads can be used for alignments and further steps

**Alignment**

You already know that there are a number of competing tools for short read alignment, each with its own set of strengths, weaknesses, and caveats. Here we will try BWA, a widely used ultrafast, memory efficient short read aligner.

1.BWA has a number of parameters in order to perform the alignment. To view them all type

`BWA --help`

(BWA uses indexed genome for the alignment in order to keep its memory footprint small. For this we need the whole human genome in FASTA format. This can be retrieved from ncbi ftp site)

2. The indexed fasta file is generated using the command

`bwa index Homo_sapiens_assembly19.fasta`

Now the genome is indexed, we can move on to the actual alignment. The first argument for BWA is the base name of the index for the genome to be searched; in our case this is Homo_sapiens_assembly. We also want to make sure that the output is in SAM format using .sam at the end of the output file name parameter. The last argument is the name of the FASTQ file (SRR098401_trimmed).

`bwa mem Homo_sapiens_assembly19.fasta SRR098401_r1.fq SRR098401_r2.fq > bwa_alignment.sam`

(The above command results the alignment in SAM format and stores them in the file bwa_alignment.sam)

**Manipulate SAM output**

SAM files are rather big and when dealing with a high volume of NGS data, storage space can become an issue. For that, we can convert SAM to BAM files (their binary equivalent that are not human readable) that occupy much less space.

Convert SAM to BAM using samtools view and store the output in the file bwa_alignment.bam. You have to instruct samtools view that the input is in SAM format (-S), the output should be in BAM format (-b) and the output to be stored in the file specified by the -o option:

`samtools view -bSo bwa_alignment.bam bwa_alignment.sam`