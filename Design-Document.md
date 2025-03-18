Welcome to the MAGinator-COMP383 wiki!

# Overview

# Context
With our project, we aim to answer a question posed by The Putonti Lab of whether or not we can discriminate between related bacterial strains in a microbial community. The MAGinator pipeline claims that it can do so. It is a newer tool that is still being tested and developed. To assess the quality of MAGinator we will compare the output of the pipeline and the number/types of strains it identifies, to the sample data provided by Dr. Putonti. Based on what we know about the sample data (whether or not it contains multiple strains), we can determine just how successful MAGinator was.

# Goals and Non-Goals
* Run the test data from https://github.com/Russel88/MAGinator to ensure successful download and implementation of the tool. This will be assessed using the test data provided in the GitHub above.
* Run the sample data from Dr. Putonti. Some samples will have more than one strain, and some will not.
* Assess MAGinator output and determine its success with identifying different strains in the samples. This will indicate how useful MAGinator is in comparison to similar tools. 
* Provide documentation of our process in GitHub

# Proposed Solution

The following dependencies and databases are required: snakemake, mamba, maginator, and the GTDB-tk database.

1) Download the fastq files
2) Evaluate the read quality so that if we do not get the results we expect from MAGinator the poor inputs are not the reason why
3) Use minimap2 along with samtools to create a BAM file from the fastq files
4) Run vamb and remove any bins with a low amount of base pairs as they are poor quality and can lead to issues while classifying with MAGinator
5) Run MAGinator
6) Compare the results of MAGinator to the expected results using statistical tests and create visualizations of them in R

Notes: Steps 3 and 4 can be done by using the reads_to_bins.Snakefile provided in MAGinators recommended_workflow directory

![Workflow](https://github.com/sneha-chowd/MAGinator-COMP383/blob/main/workflow.png)

# Milestones
![image](https://github.com/user-attachments/assets/4d9f90c2-1ba8-4f85-bccd-f450a53de644)

