# Data processing 2: trimming and aligning reads

###
## Trimming adapter sequences

We will use the [Trim Galore](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/) package to remove adapter sequences: <br />

`$ trim_galore <filename.fastq>` <br />
This will put the output files in the same directory (raw_data) that we are in. However, we made a trimmed_data directory for this purpose, so let's look at the --help option  

<img src="https://drive.google.com/uc?id=1ihu0C7CLvnbDJwtHqRiiKQoJCZreCmqt" width="1000"> <br />

There are a lot of options here. Trim Galore is really good at figuring out the details of FASTQ files, so we do not need to specify anything here. But there is an option to move the output files to our trimmed_data directory. I'm also going to use the asterisk wildcard to tell Trim Galore to process all the files with the extension .fastq <br />

`$ cd ..` <br />
`$ trim_galore ./raw_data/*.fastq -o ./trimmed_data` <br />

<img src="" width="1000"> <br />

We will know when a process is finished because our username will pop up ready for the next command. <br />
<img src="https://drive.google.com/uc?id=1Gvaq7hi1i5zDvI8Sb5BDCIR4xT6w1dDc" width="750"> <br />

Let's see what our output looks like. <br />
`$ cd trimmed_data` <br />
`$ ls` <br />

<img src="https://drive.google.com/uc?id=1SjVmWCmtR1CXArpr-EBwpQOgT64ifeeb" width="750"> <br />

We have:
* Our reports directory we created at the beginning
* A trimming report .txt file for each sample
* A trimmed .fq file for each sample
** This extension is also a FASTQ file

<br />

`$ open parent_IP_trimmed.fq` <br />
`$ open parent_IP.fastq_trimming_report.txt` <br />
`$ open parent_WCE_trimmed.fq` <br />
`$ open parent_WCE.fastq_trimming_report.txt` <br />

###

## Building a genome with Bowtie2

[link to Haloarcula hispanica genome page](https://www.ncbi.nlm.nih.gov/genome/1912?genome_assembly_id=171819)

The sequence for the genome is in the FASTA file (.fna) - right click and save.
Also save the annotation file (.gff). We will use this later to identify genes.





