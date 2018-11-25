# Welcome to the Mayaguez_NGS_workshop wiki

## ****Creating and navigating directories****

Open Terminal
(Launch > Other > Terminal)

Type pwd and hit enter

`$ pwd`

This prints the file path to our working directory

<img src="https://drive.google.com/uc?id=1yWIMz620u7_jw3GsmVLtlFuYG_NVZMML" width="750">

To create a directory

`$ mkdir new_directory`

To navigate into new directory (change directory)

`$ cd new_directory` <br />
`$ pwd`

<img src="https://drive.google.com/uc?id=1fGjLzXZr3CKUKX65U5IpLXaswixOT2NZ" width="750">

Notice the that my command line also says my working directory (Computer:working_directory User$)

To go up one directory

`$ cd ..`

Why does this work? We use "." to mean the working directory and ".." to mean the parent of our working directory. This will come in handy later!

To get to my home directory from anywhere

`$ cd`

You can also move to any directory by typing the entire file path. This will let you move up, down, around and sideways without having to worry about the directory structure.

`$ cd /Users/CDarnell/new_directory`

Cool. Now we move around directories, but how do we know what is in them? It'd be great if we had some way to list them

`$ ls`

<img src="https://drive.google.com/uc?id=1dJXqt2HW-Uq9uzVjAOrWwVOyFObDgRAn" width="750">

This is the same list we get from Finder

<img src="https://drive.google.com/uc?id=12PuKwwtIN2Ul85skD6tyYVfC-lCdLGm0" width="750">

There is a lot more you can do with the "ls" command. To access the manual (or the manual for any default shell command)

`$ man ls`

<img src="https://drive.google.com/uc?id=1X2piReRXZmv8uzZKiGzJLylOzagIDwTW" width="750">

Scroll up and down with arrow keys to see all the options. We can call these options with a flag. Flags tell the command to add this option to the default settings (or overwrite the default). Let's try one. To quit the manual view, press 'q' for quit.

My screen is getting pretty messy though. What if I want to clear it?

`$ clear`

My history is not gone though. I can access all my previous commands by using the arrow keys! This is very helpful when debugging or repeating tasks.

Back to "ls". Looking through the manual, the -l option seemed pretty interesting (note: capitalization is important! -L is a different option!)

<img src="https://drive.google.com/uc?id=1oOjWjNtRhSKeKRrVfzTA5cR5EhDpax35" width="750">  <br />
<img src="https://drive.google.com/uc?id=1W_yYEQQ2Qgw1mPK3_8Nkr5WurrU6KaQP" width="750">

`$ ls -l`

<img src="https://drive.google.com/uc?id=13UXqWkvcfNOOAkusK0I1dScI0JJQhTpe" width="750">

**drwxr-xr-x@**
d = directory
_Owner permissions_
r = readable
w = writable
x = executable (file) or searchable (directory)
_Group permissions_
r = readable
- = NOT writable
x = executable or searchable 
_Other permissions_
r = readable
- = NOT writable
x = executable or searchable 
@ = extended file attributes for extra description

We don't need all this information now, but if we want to write protect something in the future, now we know how to read the file mode. We can also see which of my directories are hogging up my memory!

## Activity

Using the "mkdir" command and navigation commands, create directories with the following structure:

<img src="https://drive.google.com/uc?id=1sLnefAxuqHEDlKNLB3Gk48WHWsEhoR5R" width="300">


**Copy and paste this code to check your work**

`$ pwd;find . -type d -print 2>/dev/null|awk '!/\.$/ {for (i=1;i<NF-1;i++){printf("│   ")}print "├── "$NF}'  FS='/'`

### Tips and other commands

Tab: the tab key will automatically fill in file or directory names in your working directory once you start typing. If there are more than one file that begin with the same letter, you need to keep typing until they differentiate and then use tab.

*: the asterisk is a wildcard indictor. More on this later. <br />

**Moving a file** <br />
`$ mv <path/to/filename> <newpath/to/filename>` <br />
Your file will be gone from the original directory <br />

We can also use this command to rename a file <br />
`$ mv <filename1> <filename2>` <br />

**Copying and pasting a file** <br />
`$ cp <path/to/filename1> <newpath/to/filename>` <br />
Your file will be in both the original and new directories <br />

**Removing a file** <br />
`$ rm <filename>`<br />
This only works for files, not directories. However, we can add a flag to remove directories as well. How do we figure this out? <br />

**Uncompressing files** <br />
`$ unzip <filename.zip>` <br />
`$ gunzip <filename.gz>` <br />

**Looking at gzipped file without uncompressing it** <br />
`$ gzcat <filename.gz>` <br />

***

## Data Processing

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
<br />

**Sample and filenames**

| Strain | IP or WCE | Replicate | File                               |
| ------ | --------- | --------- | ---------------------------------- |
| parent | WCE       | 1         | 4774_G5_S78_L004_R1_001.fastq.gz   |
| parent | IP        | 1         | 4774_H3_S63_L004_R1_001.fastq.gz   |
| ΔtrmB  | WCE       | 1         | 4774_D3_S59_L004_R1_001.fastq.gz   |
| ΔtrmB  | IP        | 1         | 4774_C5_S74_L004_R1_001.fastq.gz   |
| ΔtrmB  | WCE       | 2         | 4774_D12_S130_L004_R1_001.fastq.gz |
| ΔtrmB  | IP        | 2         | 4774_B4_S65_L004_R1_001.fastq.gz   |

### A note on file naming
Notice that all the file names and directories so far do not have spaces in them. Spaces are a pain. Spaces mean something. Spaces separate things we don't want to separate. So replace all spaces in your file and directory names with an underscore. You will thank yourself later!
<br />




