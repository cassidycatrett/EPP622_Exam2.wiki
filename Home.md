Welcome to the EPP622_Exam2 wiki!

This will cover
-FastQc analysis
-Skewer
-Read mapping
-Read grouping
-Variant filtration
so that we can identify high quality SNPs and indels against a reference genome.

Before we get started, we will need to create a new directory for these analyses and navigate to it. 
```
mkdir /pickett_shared/teaching/EPP622_Fall2022/analysis_test2/ccatrett
cd /pickett_shared/teaching/EPP622_Fall2022/analysis_test2/ccatrett
```
Side note: anywhere `ccatrett` is stated, this can be substituted with your username.

[[Step 1: FastQC]]
- Here we will get fastq files and run a FastQC analysis.

[[Step 2: Skewer]]
- Here we will use skewer to filter and trim our samples. 

[[Step 3: Read Mapping]]
- Here we will map our reads back to the reference genome.

[[Step 4: Adding Read Groups]]
- Here we will add read groups using Picard Tools.
- We will also use GATK to make VCFs and GVCFs.

[[Step 5: Variant Filtration]]
- Here we will use GATK to combine GVCFs and filter our variants.