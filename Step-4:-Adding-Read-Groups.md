# Using GATK for SNP/Indel Calling
## GATK
We are going to follow [GATK Best Practices](https://gatk.broadinstitute.org/hc/en-us/articles/360035535932-Germline-short-variant-discovery-SNPs-Indels-) to add read groups to our samples.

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
Since we have a vcf, we want to call SNPs and indels using a GVCF mode. This allows us to have a record of each gene and whether a variant was called at that position or not. Our files from this will be larger and more clunky but we will be able to get some good information from it. Using this for loop, we will be able to run `gatk` on all of our samples and align them as well.
```
for gvcf in *-sorted.RG.bam
do
    BASE=$( basename $gvcf | sed 's/-sorted.RG.bam*//g' )
    echo $BASE

    /pickett_shared/software/gatk-4.2.6.1/gatk HaplotypeCaller \
    -R UNIL_Sinv_3.0.fasta \
    -I $BASE-sorted.RG.bam \
    -O $BASE.g.vcf \
    -ERC GVCF \
    -bamout $BASE-sorted.RG.realigned.bam
done
```

As stated earlier, the resulting files from this are big and clunky, so we are only going to check one file. `spack load nano` will need to be done if it hasn't already been done at this point so that we can visualize our sample using `nano`.
```
tail SRR6922141.g.vcf
nano SRR6922141.vcf
```

## IGV

[IGV software](https://software.broadinstitute.org/software/igv/download)

Now that we have our .vcf files, IGV can be used for us to visualize where our variants are when compared to our reference genome. To do this, we will need to `scp` several things to our local device. 
- reference genome
- indexed reference genome (.fai)
- reads that have read groups and have been sorted (-sorted.RG.bam)
- reads that have read groups, been sorted, and been aligned (-sorted.RG.realigned.bam)
- reads that have read groups, been sorted, been aligned, and been indexed (-sorted.RG.realigned.bam.bai)

Once these are on our local device, we can open IGV and input our information. IGV allows us to visualize genomic information and interact with it. This is beneficial because we can see if the SNPs from our .vcf files are supported by what we can see in IGV. Once we do this, we can find examples of read realignment by GATK.

**Loading a genome to IGV**
We can load a genome into IGV by going to _Genomes > Load Genome from File_ and select our genome. Once this is done, IGV will remember this genome. 

**Loading BAM files and genome annotation**
To look at our sample, we can go to _File > Load from File_ and select one or more BAM files to load. Once these are uploaded, we can zoom in to see where SNPs are located. 




