# Data processing 2: trimming and aligning reads

###
## Trimming adapter sequences

We will use the [Trim Galore](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/) package to remove adapter sequences: <br />

`$ trim_galore <filename.fastq>` <br />

This will put the output files in the same directory (raw_data) that we are in. However, we made a 'trimmed_data 'directory for this purpose, so let's look at the **--help** option  

<img src="https://drive.google.com/uc?id=1ihu0C7CLvnbDJwtHqRiiKQoJCZreCmqt" width="1000"> <br />

There are a lot of options here. Trim Galore is really good at figuring out the details of FASTQ files, so we do not need to specify anything here. But there is an option to move the output files to our trimmed_data directory. I'm also going to use the asterisk wildcard to tell Trim Galore to process all the files with the extension .fastq <br />

`$ cd ..` <br />
`$ trim_galore ./raw_data/*.fastq -o ./trimmed_data` <br />

We will know when a process is finished because our username will pop up ready for the next command. <br />

<img src="https://drive.google.com/uc?id=1Gvaq7hi1i5zDvI8Sb5BDCIR4xT6w1dDc" width="750"> <br />

Let's see what our output looks like. <br />
`$ cd trimmed_data` <br />
`$ ls` <br />

<img src="https://drive.google.com/uc?id=1SjVmWCmtR1CXArpr-EBwpQOgT64ifeeb" width="750"> <br />

We have:
* Our 'reports' directory we created at the beginning
* A trimming report .txt file for each sample
* A trimmed .fq file for each sample
** This extension is also a FASTQ file
<br />

###

## Building a genome with Bowtie2
Before we align our new trimmed FASTQ files, we need to download the genome sequence file for _Haloarcula hispanica_. I use NCBI for all my sequence and annotation (gene information) files so everything is consistent. <br />

[Haloarcula hispanica genome page](https://www.ncbi.nlm.nih.gov/genome/1912?genome_assembly_id=171819) <br />

<img src="https://drive.google.com/uc?id=1YqOdJI7KMMuOFeGZ850Ocxbt6snFizOb" width="750"> <br />

The sequence for the genome is in the FASTA file (.fna) - right click and save.
Also save the annotation file (.gff). We will use this later to identify genes. <br />

## Activity
Move the files to the 'genome' directory under 'data processing' using the 'mv' command. It will also have to be gunzipped. <br />

Feel to rename the FASTA file as well - NCBI's nomenclature is useful for them but clunky for us! I use the species name and the strain name: **Haloarcula_hispanica_ATCC33960.fna** <br />

###
## Creating a genome index

First, we need to build a genome index library for Bowtie2 to use. It will take a minute or two. <br />

`$ cd` <br />
`$ cd NGS_workshop/data_processing/genome` <br />
'$ bowtie2-build <genome.fna> <genome_name>` <br />

The genome name is what we are going to use to direct the alignment command later. I tend to use the strain name in case I use multiple strains from the same species in my research. It would look like: <br />

`$ bowtie2-build Haloarcula_hispanica_ATCC33960.fna ATCC33960` <br />

But if you want something easier to intuit, you can use something more like this: <br />

`$ bowtie2-build H_hispanica.fna Hhisp` <br />

You have a lot of freedom here. BUT you need to be consistent, so I recommend against getting too fancy! <br />

<img src="https://drive.google.com/uc?id=1opzw6ZSGfH71lpqVgpS3LTK0qxWUnRrs" width="750"> <br />

If we use the **ls** command, we can see that the **bowtie2-build** command created a bunch of .bt2 files. These are the files we will call with the prefix (ATCC33960 in my case) in the next command - the actual alignment! <br />

First, let's check the **--help** flag for the command syntax: <br />

<img src="https://drive.google.com/uc?id=16kh5L4z0jMAHNfWh3tZdgdcjlyx35K7o" width="750"> <br />

The basic format we will use is: <br />
`$ bowtie2 -x <genome_name> -U <file1_trimmed.fq> -S <file1.sam>` <br />
* **-x** calls the index
* **-U** is the trimmed FASTA file (one per sample) <br />
If you are using paired-end reads, you would use the '-1' and '-2' instead of '-U' <br />
* -S is the sam file we will generate - the alignment file itself <br />

Alright, let's align! <br />

`$ cd ..` <br />
`$ bowtie2 -x ./genome/ATCC33960 -U ./trimmed_data/parent_IP_trimmed.fq -S ./aligned_data/parent_IP.sam` <br />

Since we only have 6 files, we can align each individually and sequentially with their own commands. However, writing short scripts with loops can streamline this process by directing the computer to align all 6 from a single command. This will be the subject of the optional workshop on Friday morning. <br />

The ChIP files should align in a few minutes. However, if you are working with gene expression data, such as RNA-seq, this may be a time-consuming process depending on your resources. <br />

Let's take a look at the results: <br />

<img src="https://drive.google.com/uc?id=136e8RZ2xwMWrhZjW83L0344NSHYg2nSK" width="750"> <br />

Bowtie2 recognized that these were unpaired (single reads) - that's always a good thing! 
* 31,133 (1.23%) aligned 0 times <br />
These could be adapter dimers or other undesirable reads. But they are only 1% so we won't worry. If this number is bigger, this could help you troubleshoot contamination or library problems.
* 2,458,069 (96.72%) aligned exactly 1 time <br />
This is great! Most reads matched the genome in exactly one place, which is what we want. 
* 52,146 (2.05%) aligned >1 times <br />
There could be multiple reasons for this. There could be rearrangements in our sample from the reference genome on NCBI. Or, as is common in genomes, there could be duplications of certain genes and there isn't enough information to determine which copy the read originated from. Again, since it is a small percentage, we won't worry about it. <br /> 

## Activity
Align the rest of your files!

## The sam file

[Sam files](https://en.wikipedia.org/wiki/SAM_(file_format)) are the aligned sample reads. Because they have so much information, they can be very large - this is especially true of RNA-seq files! Don't bother opening the .sam files - they will take a long time to open; instead just look at the screenshot below: <br />

<img src="https://drive.google.com/uc?id=1inD_xMEhrxAQWGNra7WhwZEtBRJ_eRLC"> <br />
(Right click to open in a new tab and zoom in) <br />

Each read gets its own line with all kinds of information, including which **chromosome and position** the read aligned (ex. NC_015943.1 is the chromosome, 247737 is the nucleotide position). We also see the **quality scores** from our original FASTQ file (ex. #AAFFJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJJFJJJJJ). There is also information about the **alignment** itself (ex. CIGAR score 51M - we will not cover this in the workshop). <br />

The next step is to convert the sam file into a bam file - a compressed binary file that contains the same information as the sam file. We are going to use the [samtools suite](http://www.htslib.org/) to convert and index (organize) our alignment files. <br />

`$ samtools view –bS <file1.sam> > <file1.bam>` <br />

<img src="https://drive.google.com/uc?id=1NMKEYXDHk2x8eGFEpC2y3kOXCdaDDLZy" width="750"> <br />

If you see this, you are looking at binary. So we aren't going to open these files, just **sort** them and **index** them using more samtools commands. <br />

Sorting puts the alignments in order of position per chromosome. <br />

`$ samtools sort <file1.bam> -o <file1_sorted.bam>` <br />

Again, since there are only six, we can sort them one at a time. But for the future (or those with computer science experience), we will want to write scripts for processing multiple files at once. <br />

Indexing is another process to help organize the data. We will need the index file to look at the bam files in the next section. <br />

`$ samtools index <file1_sorted.bam> <file1_sorted.bam.bai>` <br />

## Activity
Finish any converting, sorting and indexing

###

## On to Visualizing the Data!














