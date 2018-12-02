# Data Processing: raw .fastq data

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

Your data file probably downloaded to your __Downloads__ directory. If that's the case, we can move it to our __raw_data__ directory using the "mv" command. You can also use "cp" if you don't want to change the original file. This is something we practice so we don't lose all our data if we make a mistake during processing. However, our data is backed up on Google Drive, so you don't have to worry about storing the information in two places, especially since the files are so big. <br />

Alright, let's check our __raw_data__ directory <br />

<img src="https://drive.google.com/uc?id=1gDZu0PVft803YFqyT08WJBRoA9F3Nq2j" width="750"> <br />

Looks good! Let's unzip and go! <br />

`$ unzip *.zip` <br />

Remember the asterisk wildcard? This command will unzip every .zip file in the directory we are in. Since we only have 1 file and I'm too lazy to type extra letters, this will work out fine. However, use the wildcard with caution if you have a bunch of files in a directory. <br />

<img src="https://drive.google.com/uc?id=1__2A_NSi5NzjHg19MWyOohfVvrr2iBht" width="750"> <br />

Unzipping the file made a new directory, __Data__. If we had known this ahead of time, we could have used it in our original directory tree. But no problem, we know how to move files around now!

## Activity 

1. Move all .fastq.gz files from the new __Data__ directory back to our original __raw_data__ directory.
1. Rename your files based on the table below so we know what we are working with.

Can you do both changes in one command?
<br /> <br />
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

I've renamed my files with the following structure: strain+replicate _ sample.fastq.gz <br />
You can use whatever convention you like, but make sure you are consistent throughout. 

<img src="https://drive.google.com/uc?id=17e_DRcUrWKM6iwWOcNQI0WQ5szVLl7SZ" width="750"> <br />
Let's get rid of the __Data__ directory now using the "rm" command. Remember, you will need to use a flag to remove a directory. <br />
<img src="https://drive.google.com/uc?id=186Ors4mfKUaXsFrdWQQI-2gwqRElG5-i" width="750"> <br />

Now we are ready to go. We uncompressed the downloaded file, but notice all our individual files are still compressed, this time using the gzip form. Let's unzip them using the wildcard again. <br />

`$ gunzip *.fastq.gz` <br />
You can also use `$ gunzip *.gz` and you will get the same result. Remember that there are multiple ways to get a solution. I prefer to be conservative when it comes to file extensions.

<img src="https://drive.google.com/uc?id=1f4SwKlg-W5jSz9bBrOWDQ0mqZS47BLps" width="750"> <br />

### The .fastq file
The .fastq file is all the sequencing data from that sample (indicated by the index adapter(s)). These files are a manageable size, but if you are looking at RNA-seq data, for example, the files will be huge and your machine will take a while to open them. The .fastq file, and almost all other files we will be working with, can be opened in a simple text editor. On Mac OSX, the "TextEdit" programs will work (with a caveat if you do any file *editing* - more on this later) <br />

<img src="https://drive.google.com/uc?id=1nGn5Rpb1VO6RI1kveBczprOzxvFm3olG" width="750"> <br />

What are we looking at here? There are some parts that look like DNA, but also a bunch of other letters and symbols. <br />

<img src="https://drive.google.com/uc?id=1nGAeS4DLfZjgjnGLro_6q3BR6DN6oOyN" width="750"> <br />

You can find more information about quality scores [here](http://drive5.com/usearch/manual/quality_score.html).

<br /> <br />
Now, we could look at the quality of each individual sequence ... for all 2,590,685 reads in this file alone... <br />
OR we could make the [Trim Galore](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/) package do it for us: <br />

`trim_galore <filename.fastq>` <br />
This will put the quality reports in the same directory (raw_data) that we are in. However, we made a nice reports directory for this purpose, so let's look at the --help option  

<img src="https://drive.google.com/uc?id=1ihu0C7CLvnbDJwtHqRiiKQoJCZreCmqt" width="1000"> <br />

There are a lot of options here. Trim Galore is really good at figuring out what kind of .fastq file, so we do not need to specify. But there is an option to move the output files to our reports directory. I'm also going to use the asterisk wildcard to tell Trim Galore to process all the files with the extension .fastq <br />
`$ trim_galore *.fastq -o ./reports` <br />

<img src="https://drive.google.com/uc?id=1OKLyWysHNRZnhGgz5KDHMcfcTU89snHo" width="1000"> <br />

We will know when a process is finished because our username will pop up ready for the next command. <br />
<img src="https://drive.google.com/uc?id=1KtQ4xB9s3YYcxHFfYOI5-jG0lNVVFcXc" width="750"> <br />















