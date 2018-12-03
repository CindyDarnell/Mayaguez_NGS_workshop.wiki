# Data Processing: raw .fastq data

###

Download __Data__ folder from Google Drive link below: <br />
[Click this link to download Data (700 MB)](https://drive.google.com/open?id=1DcNK1VihRppM1qUOMa1Qix4jYYIunIc_) <br />

This folder includes the raw data straight from the Illumina sequencer. <br />
Ex.  4774_B4_S65_L004_R1_001.fastq.gz
* 4774 is the order number.
* B4 is the sample name.
* S65 is the sample number based on how the samples were loaded.
* L004 is the lane number.
* R1 is the read number. We are looking at single-read data, so all our samples will be R1. Paired-end runs will have R1 and R2 files.
* The last part is always 001.
<br />

Your data file probably downloaded to your _Downloads_ directory. If that's the case, we can move it to our _raw_data_ directory using the "mv" command. You can also use **cp** if you don't want to change the original file. This is something we practice so we don't lose all our data if we make a mistake during processing. However, our data is backed up on Google Drive, so you don't have to worry about storing the information in two places, especially since the files can be big. <br />

Alright, let's check our _raw_data_ directory <br />

<img src="https://drive.google.com/uc?id=1gDZu0PVft803YFqyT08WJBRoA9F3Nq2j" width="750"> <br />

Looks good! Let's unzip and go! <br />

`$ unzip *.zip` <br />

Remember the asterisk wildcard? This command will unzip every .zip file in the directory we are in. Since we only have 1 file and I'm too lazy to type extra letters, this will work out fine. However, use the wildcard with caution if you have a bunch of files in a directory. <br />

<img src="https://drive.google.com/uc?id=1__2A_NSi5NzjHg19MWyOohfVvrr2iBht" width="750"> <br />

Unzipping the file made a new directory, _Data_. If we had known this ahead of time, we could have used it in our original directory tree. But no problem, we know how to move files around now!

## Activity 

1. Move all .fastq.gz files from the new _Data_ directory back to our original _raw_data_ directory.
1. Rename your files based on the table below so we know what we are working with.

Can you do both changes in one command? <br />

**Sample and filenames**

| Strain | Sample | Replicate | File                               |
| ------ | ------ | --------- | ---------------------------------- |
| parent | WCE    | 1         | 4774_G5_S78_L004_R1_001.fastq.gz   |
| parent | IP     | 1         | 4774_H3_S63_L004_R1_001.fastq.gz   |
| ΔtrmB  | WCE    | 1         | 4774_D3_S59_L004_R1_001.fastq.gz   |
| ΔtrmB  | IP     | 1         | 4774_C5_S74_L004_R1_001.fastq.gz   |
| ΔtrmB  | WCE    | 2         | 4774_D12_S130_L004_R1_001.fastq.gz |
| ΔtrmB  | IP     | 2         | 4774_B4_S65_L004_R1_001.fastq.gz   |

### A note on file naming
Notice that all the file names and directories so far do not have spaces in them. Spaces are a pain. Spaces mean something. Spaces separate things we don't want to separate. So replace all spaces in your file and directory names with an underscore. You will thank yourself later!
<br />

### Back to the data
I've renamed my files with the following structure: strain+replicate _ sample.fastq.gz <br />
You can use whatever convention you like, but make sure you are consistent throughout. 

<img src="https://drive.google.com/uc?id=17e_DRcUrWKM6iwWOcNQI0WQ5szVLl7SZ" width="750"> <br />

Let's get rid of the _Data_ directory now using the "rm" command. Remember, you will need to use a **flag** to remove a directory. <br />




<img src="https://drive.google.com/uc?id=186Ors4mfKUaXsFrdWQQI-2gwqRElG5-i" width="750"> <br />

Now we are ready to go. We uncompressed the downloaded file, but notice all our individual files are still compressed, this time using the gzip form. Let's unzip them using the wildcard again. <br />

`$ gunzip *.fastq.gz` <br />

You can also use `$ gunzip *.gz` and you will get the same result. Remember that there are multiple ways to get a solution. I prefer to be conservative when it comes to file extensions. <br />

<img src="https://drive.google.com/uc?id=1f4SwKlg-W5jSz9bBrOWDQ0mqZS47BLps" width="750"> <br />

### The FASTQ file
The FASTQ file is all the sequencing data from that sample (indicated by the index adapter(s)). These files are a manageable size, but if you are looking at RNA-seq data, for example, the files will be huge and your machine will take a while to open them. The FASTQ file, and almost all other files we will be working with, can be opened in a simple text editor. On Mac OSX, the "TextEdit" programs will work (with a caveat if you do any file *editing* - more on this Friday) <br />

<img src="https://drive.google.com/uc?id=1nGn5Rpb1VO6RI1kveBczprOzxvFm3olG" width="750"> <br />

What are we looking at here? There are some parts that look like DNA, but also a bunch of other letters and symbols. <br />

<img src="https://drive.google.com/uc?id=1nGAeS4DLfZjgjnGLro_6q3BR6DN6oOyN" width="750"> <br />

You can find more information about quality scores [here](http://drive5.com/usearch/manual/quality_score.html). <br />

### Quality of reads
Now, we could look at the quality of each individual sequence ... for all 2,590,685 reads in this file alone... <br />

OR we could make the [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) package do it for us. <br />
When using a new package, you can find the command format by calling on the **--help** flag. <br />

<img src="https://drive.google.com/uc?id=1eVZQXSJ8nnjiBQxBZYXEZR8mD6D8niOw" width="750"> <br />

`$ fastqc <filename1.fastq>` <br />

We can also direct the output files to our reports directory using the -o flag. We can also take advantage of the asterisk wildcard to run all six samples sequentially with a single command. <br />

`$ fastqc *.fastq -o ./reports` <br />

FastQC is nice in that it updates the status and tells you when each sample is complete. Not all packages will do this. You can tell the process is finished if your username pops up ready for a new command. <br />

<img src="https://drive.google.com/uc?id=1zHGFgSKbVGUCGleaLdKvTHVSTnQ2eKt-" width="750"> <br />

Cool, let's check out our reports <br />

`$ cd reports` <br />
`$ ls` <br />
`$ open <filename1_fastqc.html` <br />

This last command will open the html output file in your default browser. There are a lot of green checks, which is good! First up is the basic statistics: <br />

<img src="https://drive.google.com/uc?id=1Xh9xj39_mU3bDCa5NLzk3SV-hMYdUGQD" width="400"> <br />

These are all stats we expect. FastQC correctly identified Sanger sequencing on the Illumina platform. None of our sequences were considered poor enough quality to discard. Our sequencing run was 50 base pair single-read, so the sequence length makes sense and our GC content of 62% matches the genome GC content of 62.4615% (This last information is from [here](https://www.ncbi.nlm.nih.gov/genome/1912?genome_assembly_id=171819), where we will visit in the next section. <br />

<img src="https://drive.google.com/uc?id=1cU5nrtTDPh9pYR8oveQkwxd-Rm-2QxUw" width="750"> <br />

The **quality scores for each base** across the read are also really nice. The average for each position is in the top/green section (above 28), so we can proceed with the analysis. If your data dips into the middle yellow region (score 20-28), you want to be cautious about your conclusions. The bottom/red (score 0-20) suggests something has gone wrong and you may need to troubleshoot and repeat depending on the problem. Always talk to your sequencing facility- they can be very helpful and I guarantee they have seen it all. <br />

Our **GC content** result gave us a warning, so let's look at the plot: <br />

<img src="https://drive.google.com/uc?id=10P5gcQP57NGA3QcPGfd6M39yx9nrya2v" width="750"> <br />

There is a sharp peak near 53% which is usually indicative of adapter dimers. The wrong adapter to DNA ratio during library preparation can result in adapters basepairing with themselves without any sample DNA. These contaminants are useless and are a common problem to check when things go wrong. However, our peak is very minor compared to the rest of the curve. <br />
We can also check if there is any funny bias across the entirety of the read with the **Base sequence content** plot: <br />

<img src="https://drive.google.com/uc?id=1fF7XyAtT6WP1deSJrU2vPaHm5Atf3dME" width="750"> <br />

We see the GC bias that is due to the genome content, but base identity over the read is pretty even. It doesn't look like there is any major problem to worry about. <br />

**Overrepresented sequences** are another common problem to check. If you are running gene expression data, you will probably see lots of rRNA in your sample. <br />

Since we were looking at DNA, from the ChIP experiment, we don't have any rRNA here. In fact, we have a nice confirmation of the experiment:  FastQC identifies the particular adapter with index specific to this sample. <br />

<img src="https://drive.google.com/uc?id=1cbanuQf8iEZNIctNS-TpKSdEoFTiXjBU" width="750"> <br />

If I look back at the notes for this experiment, I see we used TruSeq adapter with index 6 for this sample. Perfect! <br />

###

## We are ready to move onto the next data processing section - trimming adapters and aligning to the genome














