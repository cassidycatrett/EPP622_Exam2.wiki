# Running Skewer
Skewer is a quick and accurate trimmer for next-generation sequencing paired-end reads. Some features it has include detecting and removing adapter sequences and trimming based on quality scores.

[skewer github](https://github.com/relipmoc/skewer)

## Preparing our data
We need to navigate back to our personal exam 2 directory `cd /pickett_shared/teaching/EPP622_Fall2022/analysis_test2/ccatrett` so that we can create and navigate to a new directory to where we will run skewer.
```
mkdir skewer
cd skewer
```

Once we are in our `skewer` directory, we will need to create a soft link to our files. 
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta_test2/*.fastq .
```

## Run Skewer
Skewer is loaded locally on sphinx so we do not have to use `spack` to load this. Instead, we can go ahead and run skewer on our samples. If we only have one sample we want to run skewer on, we can use this code. 
```
/sphinx_local/software/skewer/skewer -t 2 -l 94 -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG -Q 30 <your subset> -o <outfile name>
```
In this, the following flags were used
> -t: number of threads
>
> -l: minimum sequence length we want to keep
>
> -Q: minimum mean quality score (Phred) of the sequence across the entire read
>
> -x: 3' end adapter sequence

When we run this, we can see that we are running Skewer v0.2.2.

Running this program on one sample at a time is a clunky and time consuming task. We can instead write a for loop so that we can run this on all of our samples at once.
```
for file in *.fastq
do
    BASE=$( basename $file | sed 's/_1.fastq//g')
    echo $BASE

    /sphinx_local/software/skewer/skewer -t 2 -l 95 -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG -Q 30 $file -o $BASE
done
```
We know that our for loop is running when we see progress bars changing as it goes through each sample. Our output files from this should end in -trimmed.log and -trimmed.fastq. With these -trimmed.fastq files, we can run a fastqc on them and then `scp` them to our local device to inspect them.

We may need to load fastqc again if we closed out of our terminal or if the session timed out. If it hasn't been very long since fastqc was originally loaded, this step can be skipped.
```
spack load fastqc
```

We can then run the fastqc on our trimmed samples.
```
fastqc *trimmed.fastq
```

This will, again, give us a zip and html file. We can `scp` them to our local device and analyze these new files. Open a new terminal that goes to your local device and navigate to your desired directory. I am putting these into `/Users/cassidycatrett/Desktop/EPP_622/Assignments`, but you can put them anywhere on your local device.
```
cd /Users/cassidycatrett/Desktop/EPP_622/Assignments
scp 'ccatrett@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/ccatrett/skewer/*html' ./
```

## Checking the FastQC Files
After opening the trimmed html files, we can see that all the reads are over Q30. We did not lose a majority of our reads so we can proceed with these samples. If there are issues later on, we can come back to this step and change our parameters but since everything looks normal we can keep going.