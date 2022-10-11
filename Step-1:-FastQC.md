# FastQC Analysis
## Preparing files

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

## Running FastQC
Once we have our files linked over, we need to load our software for `fastqc`. To do this, we will use `spack`. 


```
spack load fastqc
```

Once fastqc is loaded, we need to check the version number. 
```
fastqc -v
```
From this, we see that we are using FASTQC v0.11.9.


Once we know this, we will run a fastqc for all of our samples in this directory with the use of a wild card `*`. 

```
fastqc *.fastq
```

This will give us a zip and html file. We can `scp` them to our local device and analyze these new files. Open a new terminal that goes to your local device and navigate to your desired directory. I am putting these into `/Users/cassidycatrett/Desktop/EPP_622/Assignments`, but you can put them anywhere on your local device.
```
cd /Users/cassidycatrett/Desktop/EPP_622/Assignments 
scp 'ccatrett@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/ccatrett/fast_qc/*html' ./
```


## Checking the FastQC Files
Now that the html files are on your local device, we can open the files and see how many sequences and the sequence length. In looking at these, the sequences appear to be high quality and that should remain to be the same case as we continue working with these samples. Looking at this output aids us in created out filtering and trimming parameters later on.