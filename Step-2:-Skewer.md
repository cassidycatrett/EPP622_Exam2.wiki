# Running Skewer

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
Skewer is loaded locally on sphinx so we do not have to use `spack` to load this software, Instead, we can go ahead and run skewer on our samples. If we only have one sample we want to run skewer on, we can use this code. 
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

