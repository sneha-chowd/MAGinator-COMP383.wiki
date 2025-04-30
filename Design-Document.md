Welcome to the MAGinator-COMP383 wiki! This page documents our initial plans and goals for testing MAGinator. We aimed to answer the question, "Does MAGinator work as well as they claim?" After multiple issues, we came to the conclusion that it does not work. As a result, we decided to pivot to testing StrainPhlAn to determine if discrimination between related bacterial strains is possible.

# Overview
Metagenome-assembled genomes (MAGs) enable the reconstruction of microbial genomes from metagenomic sequencing data, allowing researchers to study microbial diversity, metabolic functions, and host-microbe interactions without relying on traditional cultivation techniques. MAGs are assembled by grouping sequencing reads into contigs and then binning them into genome-level units using computational tools. However, existing approaches for microbial reconstruction often struggle with resolving closely related bacterial strains within a microbial community due to limitations in marker gene databases and taxonomic resolution.
MAGinator is a novel computational pipeline designed to overcome these challenges by providing subspecies-level resolution in microbial profiling. Unlike conventional methods, MAGinator integrates gene- and contig-based approaches to enhance taxonomic classification, abundance estimation, and functional profiling of metagenomic datasets. By identifying key genetic signatures and refining them for phylogenetic analysis, MAGinator aims to distinguish between closely related strains more effectively than previous tools.
In this project, we aim to evaluate the accuracy of MAGinator by testing whether it can discriminate between related bacterial strains within a microbial community. If MAGinator successfully detects multiple strains where they exist in the data, it would validate its claims of high-resolution strain differentiation. However, discrepancies between the expected and observed results will highlight areas where MAGinator may require further refinement.
Through this evaluation, we aim to contribute to the ongoing development of MAGinator by identifying its strengths and limitations in resolving bacterial strain diversity within complex microbial communities.

Sources:
Zachariasen, T., Russel, J., Petersen, C. et al. MAGinator enables accurate profiling of de novo MAGs with strain-level phylogenies. Nat Commun 15, 5734 (2024). https://doi.org/10.1038/s41467-024-49958-8
Setubal JC. Metagenome-assembled genomes: concepts, analogies, and challenges. Biophys Rev. 2021 Nov 4;13(6):905-909. doi: 10.1007/s12551-021-00865-y. PMID: 35059016; PMCID: PMC8724365.


# Context
With our project, we aim to answer a question posed by The Putonti Lab of whether or not we can discriminate between related bacterial strains in a microbial community. The MAGinator pipeline claims to do so. It is a newer tool that is still being tested and developed. To assess the quality of MAGinator we will compare the output of the pipeline and the number/types of strains it identifies, to the sample data provided by Dr. Putonti. Based on what we know about the sample data (whether or not it contains multiple strains), we can determine just how successful MAGinator was. 
# Goals and Non-Goals
### Goals
* Run the test data from https://github.com/Russel88/MAGinator to ensure successful download and implementation of the tool. This will be assessed using the test data provided in the GitHub above.
* Run the sample data from Dr. Putonti. Some samples will have more than one strain, and some will not.
* Assess MAGinator output and determine its success with identifying different strains in the samples. This will indicate how useful MAGinator is in comparison to similar tools. 
* Provide documentation of our process in GitHub
### Non-Goals
* We will not be downloading/running another metagenomic tool (such as Kraken or DADA2) to compare output with MAGinator.

# Proposed Solution

We will run the test data provided on the MAGinator github to make sure it works and we get the same output as them, then run the data provided by Dr.Putonti.

The following dependencies and databases are required: snakemake, mamba, maginator, and the GTDB-tk database.

1) Download the fastq files
2) Evaluate the read quality so that if we do not get the results we expect from MAGinator, the poor inputs are not the reason why
3) Use minimap2 along with samtools to create a BAM file from the fastq files
4) Run vamb and remove any bins with a low amount of base pairs as they are poor quality and can lead to issues while classifying with MAGinator
5) Run MAGinator using vamb output file
6) Compare the results of MAGinator to the expected results using statistical tests and create visualizations of them in R

Note: Steps 3 and 4 can be done by using the reads_to_bins.Snakefile provided in MAGinators recommended_workflow directory

![Workflow](https://github.com/sneha-chowd/MAGinator-COMP383/blob/main/workflow.png)

# Milestones
![image](https://github.com/user-attachments/assets/b1f67610-8319-4b4d-94fd-b4a48fb815a5)

# Implementation Unsuccessful
Switched to StrainPhLan (https://github.com/biobakery/MetaPhlAn/wiki/StrainPhlAn-4.1)

