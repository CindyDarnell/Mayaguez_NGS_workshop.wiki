# Viewing the ChIP-seq data using the Integrative Genome Viewer

Programs we will need: <br />
[IGV link](http://software.broadinstitute.org/software/igv/) <br />
[R link](https://www.r-project.org/) <br />
[RStudio link](https://www.rstudio.com/) <br />

Note that these do NOT need to go in your virtual environment - these are useful applications that can be installed globally. <br />

###

## Loading a genome

Open IGV from your applications. (It can also be accessed from the command line in Terminal, but let's use the point-and-click GUI for now). It comes preloaded with a bit of the human genome, which is nice for some but useless for us. The first thing we need to do is change to the genome for _Haloarcula hispanica_. So we need to create a .genome file. <br />

From the drop-down 'Genomes' menu, choose 'Create .genome File'. You should get a window like this: <br />

<img src="https://drive.google.com/uc?id=18B-wkdI5Hc6JBUAnSO4klyIui92VEpZP" width="750"> <br />

We already have the FASTA file from our alignment: Haloarcula_hispanica_ATCC33960.fna <br />
We also have the Gene annotation file we downloaded with the FASTA file: GCF_000223905.1_ASM22390v1_genomic.gff.gz <br />
(I never bothered to rename it - but normally I would make it match the FASTA file naming convention) <br />

Fill in the info using whatever name you would like: <br />

<img src="https://drive.google.com/uc?id=1sBBjf0FApk_zN1G-8uiODe0B5KWy-F7U" width="750"> <br />

Now we have our genome! It's kind of a mess looking at all the chromosomes at once... <br />

<img src="https://drive.google.com/uc?id=1ApovhC84bjeziqX8XfD2K6Cn7qFD17pQ" width="750"> <br />

...but if we zoom in, we there is all kinds of information when we mouse-over a gene <br />

<img src="https://drive.google.com/uc?id=137FtWVbdbBRWq8nBGzpDZYxz20FlzNKa" width="750"> <br />

## Activity
Navigate around the _Haloarcula hispanica_ genome, including plasmids. Can you find rRNAs? How would you search for specific genes?

###

### Page under construction




