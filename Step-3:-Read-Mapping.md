# Read Mapping
Here we will map reads back to a reference genome using [bwa](https://bio-bwa.sourceforge.net/). 

## Prepping for Burrows-Wheeler Alignment (BWA)

We need to navigate back to our personal exam 2 directory `cd /pickett_shared/teaching/EPP622_Fall2022/analysis_test2/ccatrett` so that we can create and navigate to a new directory to where we will map our reads.
```
mkdir bwa
cd bwa
```

We now need to soft link our files for our reference genome and to do this, we will make and navigate to a new directory. 
```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
ln -s ../../../../raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta* .
```

Now we need to navigate back to one directory.
```
cd ..
```

We now need to soft link our trimmed files.
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/analysis_test2/ccatrett/skewer/*trimmed.fastq .
```

## Loading, Running, and Interpreting BWA

We will use `spack` to load our software for read mapping. Because we are using BWA, we need samtools. To load this samtools package, I am including the version we need in the command.
```
spack load bwa
spack load samtools@1.9%gcc@8.4.1
```
We load BWA to actually run the analysis and our output from this is in a SAM file. Because of this, we need samtools so that we can convert these SAM files to BAM files so that we can actually see our stats. 


To run BWA on one sample, we can use this code.
```
bwa mem -t 3 \
solenopsis_genome_index/UNIL_Sinv_3.0.fasta \
<your_assigned_read_set>-trimmed.fastq \
| samtools view -bSh \
| samtools sort \
-@ 3 -m 4G \
-o <your_assigned_read_set>_sorted.bam 
```

Again, this is clunky and time consuming. We can write a for loop to run this on all of our samples at once.
```
for file in *trimmed.fastq
do
    BASE=$( basename $file | sed 's/-trimmed.fastq//g')
    echo $BASE

    bwa mem -t 3 \
    solenopsis_genome_index/UNIL_Sinv_3.0.fasta \
   $BASE-trimmed.fastq \
    | samtools view -bSh \
    | samtools sort \
    -@ 3 -m 4G \
    -o $BASE-sorted.bam
done
```

We can check that this ran successfully with `ls`. Once we know that this successfully created our files, we run samtools to get our stats. To do this with one sample, we would run this code.
```
samtools flagstat <samplename>_-sorted.bam > <samplename>-sorted.stats
```

However, we have more than one sample so we can, once again, write a for loop to run this on all samples at once.
```
for  in *-sorted.bam
do
    BASE=$( basename $stats | sed 's/-sorted.bam//g')
    echo $BASE

    samtools flagstat $BASE-sorted.bam > $BASE-sorted.stats
done
```

Once we have our stats files, we want to view them to get our needed information. We can use `cat` to do this. When we do this, we will see a percentage for how many are mapped. However, this percentage is not accurate since `BWA only counts reads that map to the reference as input reads. We can fix this by using `bc` and some simple math. We can `cat` our files one by one like this:
```
cat <samplename>_sorted.stats
```
...or we can use `grep` to create one larger file and `cat` it to get information on all the samples.
```
grep "" *.stats > stats_files.txt
cat stats_files.txt
```

Once we do this, we can make note of our mapped and supplementary reads.
>SRR6922141-sorted.stats:1051910 - mapped, 3160 - supplementary
>
>SRR6922185-sorted.stats:1225386 - mapped, 1829 - supplementary
>
>SRR6922187-sorted.stats:986550 - mapped, 2867 - supplementary 
>
>SRR6922236-sorted.stats:922747 - mapped, 1446 - supplementary

Now that we know our mapped and supplementary reads, we can load `bc` since we know BWA is inaccurate and look at our trimmed samples. Like with samtools, I am going to include the version information when I load this.
```
spack load bc%gcc@8.4.1
```

If we wanted to run this on one sample, we can use this...
```
echo $(cat <samplename>-trimmed.fastq | wc -l)/4 | bc
```
... but we have multiple samples to run it on so we'll use this for loop instead.
```for trims in *.fastq
do
    BASE=$( basename $trims | sed 's/-trimmed.fastq//g')
    echo $BASE
    echo $(cat $BASE-trimmed.fastq | wc -l)/4 | bc
done
```

From that, our output should look like this
```
SRR6922141
1068311
SRR6922185
1254903
SRR6922187
993372
SRR6922236
928913
```

These numbers we get will be used as our denominator when trying to determine what percentage of reads mapped. Our numerator would be the total mapped number we got after looking at our stats file with the `cat` command. For example, this is what that would look like
>SRR6922141: 1,051,910 / 1,068,311 * 100 = 98.47%
>
>SRR6922185: 1,225,386 / 1,254,903 * 100 = 97.65%
>
>SRR6922187: 986,550 / 993,372 * 100 = 99.31%
>
>SRR6922236: 922,747 / 928,913 * 100 = 99.34%

The main thing to take away from getting these percentages is that we can see that we've, for the most part, done everything correctly. Since a majority of our reads can be mapped back to the reference genome, our filtering parameteres worked and we do not have to revisit that step. Knowing this, we can go on and use these files in the future. 
