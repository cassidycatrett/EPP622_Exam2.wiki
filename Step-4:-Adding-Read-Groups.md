# Using GATK for SNP/Indel Calling
## GATK

## Prepping for GATK
We will need to be in our `bwa` directory for these first few steps. To check this, use `pwd` so see your file path and it should print out something like this `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/ccatrett/bwa`. Once we have ensured we are in the right directory, we need to load java v11.0.08 and samtools v1.9. 
```
spack load openjdk@11.0.8_10%gcc@8.4.1
spack load samtools@1.9
```

Once we have these loaded, we can then begin to assign read groups and indexing our samples.

## Picard Tools to Assign Read Groups and Index Samples
Picard tools uses java to add read groups. We are using v2.27.4 as indicated in the name of the package. For one sample, we would use this code...
```
java -jar /pickett_shared/software/picard-2.27.4/picard.jar AddOrReplaceReadGroups \
	I=<samplename>-sorted.bam \
	O=<samplename>-sorted.RG.bam \
	RGSM=<samplename> \
	RGLB=<samplename> \
	RGPL=illumina \
	RGPU=<samplename>
```
... and then index that one sample like this...
```
samtools index <samplename>-sorted.RG.bam
```
... but we can do this all in one step for all samples with a for loop like this.
```
for picto in *-sorted.bam
do
    BASE=$( basename $picto | sed 's/-sorted.bam//g')
    echo $BASE
    
    java -jar /pickett_shared/software/picard-2.27.4/picard.jar AddOrReplaceReadGroups \
	I=$BASE-sorted.bam \
	O=$BASE-sorted.RG.bam \
	RGSM=$BASE \
	RGLB=$BASE \
	RGPL=illumina \
	RGPU=$BASE
    samtools index $BASE-sorted.RG.bam
done
```

## Running GATK
Now that we have done this, we will want to navigate back one directory to our personal directory using `cd ..`. We can check that we are in the right place with `pwd` to get our path that should look like `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/ccatrett`. Now that we are here, we need to make and navigate to a new directory for read grouping.
```
mkdir gatk
cd gatk
```

We now need to soft link our files to the new `gatk` directory with the following code.
```
ln -s ../bwa/*-sorted.RG.bam .
ln -s ../bwa/*-sorted.RG.bam.bai .
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta
```
Now that we've done that, we need to prepare our reference for GATK.
```
/pickett_shared/software/gatk-4.2.6.1/gatk CreateSequenceDictionary -R UNIL_Sinv_3.0.fasta
samtools faidx UNIL_Sinv_3.0.fasta
```

Now, we can run `gatk` on our samples. Here's how we could do that for one sample.
```
/pickett_shared/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R UNIL_Sinv_3.0.fasta \
        -I <your_read_set>_sorted.RG.bam \
        -O <your_read_set>.vcf
```
But since we have multiple samples, here's a for loop so we can do it all at once.
```
for vcf in *-sorted.RG.bam
do
 BASE=$( basename $vcf | sed 's/-sorted.RG.bam//g')
echo $BASE

/pickett_shared/software/gatk-4.2.6.1/gatk HaplotypeCaller \
    -R UNIL_Sinv_3.0.fasta \
    -I $BASE-sorted.RG.bam \
    -O $BASE.vcf

done
```

For these files, we can load `bcftools` to get stats on our new files.
```
spack load bcftools
```

To run `bcftools` on one sample, we run...
```
bcftools stats <samplename>.vcf > <samplename>.vcf.stats.txt
```
... but to run it on all samples, we can run this. 
```
for bcfstats in *.vcf
do
    BASE=$( basename $bcfstats | sed 's/.vcf//g')
    echo $BASE

    bcftools stats $BASE.vcf > $BASE-vcf_stats.txt
done
```

Now that we have our individual stats files for each sample, we can use `grep` to combine the files and then pull out the desired information from that with the use of `nano`.
```
grep "" *-vcf_stats.txt > stats_files.txt
spack load nano
nano stats_files.txt
```

## GATK for a .g.vcf
Since we have a vcf, we want to call SNPs and indels using a GVCF mode. 





