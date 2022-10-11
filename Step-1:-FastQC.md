# Running a FastQC

After we navigate to our personal exam 2 directory, `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/ccatrett`, we need to make a directory where we will run our fastqc analyses and then navigate to that new directory.


```
mkdir fast_qc
cd fast_qc
```

We then need to create a soft link to our sample files so that they will be in our new directory. 


```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta_test2/*.fastq .
#Check that the files were linked by using an ls command
ls
```

Once we have our files linked over, we need to load our software for `fastqc`. To do this, we will use `spack`. 


```
spack load fastqc
```


Once fastqc is loaded, we need to check the version number. 
```
fastqc -v
```
From this, we see that we are using FASTQC v0.11.9.


