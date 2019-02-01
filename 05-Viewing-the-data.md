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

<img src="https://drive.google.com/uc?id=18B-wkdI5Hc6JBUAnSO4klyIui92VEpZP" width="1000"> <br />

We already have the FASTA file from our alignment: Haloarcula_hispanica_ATCC33960.fna <br />
We also have the Gene annotation file we downloaded with the FASTA file: GCF_000223905.1_ASM22390v1_genomic.gff.gz <br />
(I never bothered to rename it - but normally I would make it match the FASTA file naming convention) <br />

Fill in the info using whatever name you would like: <br />

<img src="https://drive.google.com/uc?id=1sBBjf0FApk_zN1G-8uiODe0B5KWy-F7U" width="1000"> <br />

Now we have our genome! It's kind of a mess looking at all the chromosomes at once... <br />

<img src="https://drive.google.com/uc?id=1ApovhC84bjeziqX8XfD2K6Cn7qFD17pQ" width="1000"> <br />

...but if we zoom in, we there is all kinds of information when we mouse-over a gene <br />

<img src="https://drive.google.com/uc?id=137FtWVbdbBRWq8nBGzpDZYxz20FlzNKa" width="1000"> <br />

## Activity
Navigate around the _Haloarcula hispanica_ genome, including plasmids. Can you find rRNAs? How would you search for specific genes?

###

## Loading a bam file

To view our aligned data against the reference genome, we need to load the sorted bam file. <br />

<img src="https://drive.google.com/uc?id=1fdCy7wSPISAgc0-aepIeY-A4flGG1tz4" width="1000"> <br />

This may take a while. After all, we did align about 2 million reads per file! We will convert these files to a more workable form later, but first let's take a look at all the reads from a single file. I've loaded the trmB1_IP_sorted.bam file. You likely need to zoom in by either dragging a box over the chromsome or using the '+' button in the top right corner. At the top, we can see a bar graph of all the reads at a particular position. Below, is every read we aligned. Enriched regions, the DNA that likely binds to TrmB, appear as a peak due to the large number of reads. You will have to scroll a bit to see them all. <br />

<img src="https://drive.google.com/uc?id=1m3nCs0CE2Nt_YafOw8YiK6raqzBlJ1w-" width="1000"> <br />
<img src="https://drive.google.com/uc?id=17UeOb_4crEggkOMk5zT0O4-zT29zcCgb" width="1000"> <br />
<img src="https://drive.google.com/open?id=1QjA-t7CCA9mfR4_rBQ_jI15hxDtbpMp9" width="1000"> <br />

That's some nice enrichment! Taking some controls into account, we can feel pretty confident this is a TrmB binding site. But we need to zoom in a bit further to get some more information about the region of DNA. <br />

<img src="https://drive.google.com/uc?id=1B6ZEkIgL1vnipEGlkISWciYIiQj4TNIv" width="1000"> <br />

The peak falls right between two genes (the thicker bars). Since we expect transcription factors to bind promoter regions, we can predict that TrmB is binding to regulate the gene(s) on the left side of the peak. Remember, archaea can transcribe polycistronic operons, so we should look at a couple of genes that encoded on the same strand. Mouseover the left gene to get information about it. <br />

<img src="https://drive.google.com/uc?id=1h4PHukdUv8JyvAUtoDB5TgGxYb6hIB08" width="1000"> <br />

This information comes from the .gff annotation file. The top section circled in pink is the gene information, including the locus (HAH_RS07520), which chromosome encodes it (NC_015948, the main chromosome), and the nucleotide positions corresponding to the gene (1474983-1475759). Below, circled in blue, is additional information about the protein encoded by the gene. The most helpful information is generally the "product" information, where the predicted annotation for what kind of protein is. <br />

This gene is labeled "hypothetical protein". A lot of archaeal genomes are labeled this way. It tells us that there is an in-frame start and stop codon with some codons in the middle, but nothing about the function. Not super helpful in this case, but that's why we need more archaea-ologists studying these undescribed proteins and genes! <br />

Let's check the next gene in the potential operon, just for fun.

<img src="https://drive.google.com/uc?id=1-bpYh3p13GushXHJLyx45_45KtJiKZlQ" width="1000"> <br />

Jackpot! HAH_RS07515 is predicted to encode a glycosyltransferase protein, something we can definitely imagine working with sugar metabolism!

## Activity
Can you find any more peaks that are located near genes that sound like they could be involved in glucose metabolism? 

### 

## Comparing replicates and generating wiggle files

In order to feel confident in our data, we need to compare the peaks we see to some other files.
* The WCE (whole cell extract) file for this particular sample. This is the background DNA for normalizing the enriched IP samples. Sometimes there are regions that are overrepresented, either due to different number of copies during the experiment or biased amplification during the library preparation. We want to make sure that the peak doesn't also exist in the background; if it does, it may be a meaningless artifact.
* The other biological replicate(s). If the peak is present in multiple biological replicates (in this case, independent cultures), we are more confident that it is physiologically relevant.
* The parent strain control. Sometimes there are enriched regions that are artifacts of immunoprecipitation, even in the parent strain that has no epitope-tagged protein. It's always good to compare a negative control! <br />

We don't want to load all the bam files simultaneously, though- it will probably crash IGV (if it hasn't already). We don't necessarily need to see all the reads since we have the summary bar chart for each file. Using R code from the MOSAiCS peak-calling package ([link to Bioconductor](https://bioconductor.org/packages/release/bioc/html/mosaics.html)), we can generate "wiggle" files (extension is .wig). These are files of continuous data along a track (in this case, the reference genome). Here's a bit of the code opened in RStudio: <br />

<img src="https://drive.google.com/uc?id=1u3sj7wqnzLB2kLLFdMmeniT7UkM1JPTS" width="750"> <br />

Use these commands to install MOSAiCS and dependent packages and load the library in R. <br />

<img src="https://drive.google.com/uc?id=1YDiWwuFNgagJyeR46ZAK3L_dWH3Suhf5" width="750"> <br />

This part of the code loads the bam file. We don't need to worry about changing the defaults, with the exception of the span (more on that later). Once we run the code, we can look at our directory from Terminal using the _list_ function. <br />

`ls -l` <br />

<img src="https://drive.google.com/open?id=1OvjlKy1X9xQvWpH9yk-BXXBM-MTLK9Zl" width="1000"> <br />

Notice the new wiggle files. I made them for all of the files here. MOSAiCS names the files with fragment length (200 bp) and span (50 bp) information. Importantly, look at the file size of the .wig files compared to the .bam files. So much smaller! Now we can load multiple tracks in IGV for comparing controls discussed above. <br />

First, though, let's compare our new wiggle file to the original bam file. <br />

<img src="https://drive.google.com/uc?id=1UOGzH5A2UW8UGCj5lJLT-bYxcgvb28di" width="1000"> <br />

The top track (blue) above the genome is the wiggle file and tracks below the genome are from the bam file (gray). The bar graph looks pretty representative! Now, zoom in to a 5 kb region that includes a peak. <br />

<img src="https://drive.google.com/uc?id=19cLgi3QqnHWn0ax6hhVj0QPE3VxHULan" width="1000"> <br />

Now we see a bit of why the wiggle file is smaller in size. The file includes 50 base wide points (the span) instead of every base as in the bam file. The result is a "pixelated" view of the data. Though we are losing some information here, we can still see the basic topology of the bam file, so it is useful for comparing tracks. We can always go back to the bam file if we have specific questions. <br />

You can play with the span in the MOSAiCS code to generate wiggle files of different spans. Here, I'm comparing the 50 base span wiggle file to a 200 base wiggle file, with the original bam file in pink on top. <br />

<img src="https://drive.google.com/uc?id=1JeDCQvgVZHe3VvU5_7_VbEPrviw3haor" width="1000"> <br />

It becomes very clear that larger span = smaller resolution. Different experiments have different needs, but for this experiment, let's stick with the 50 base span files. <br />

OK, now load all the data, IPs and WCEs and controls! <br />

<img src="https://drive.google.com/uc?id=1AVspUzI1AIGVYqU9JI_reLeyRAuKzANZ" width="1000"> <br />

I've changed the colors of the tracks here (right-click or control-click on the track name and choose "Change Track Color...") so WCE backgrounds are in black (parent) or gray (TrmB replicates) and IPs are in green (parent) or blue (TrmBs). I'm also looking at just the main chromosome (choose NC_015948.1 from the dropdown menu near the top). We can see right off the bat that there is a peak at ~1400 kb in the TrmB strains that is not in the WCE controls or the parent controls. However, there is a lot of weird scaling going on. This is because the range (y-axis) is different for each track. We can impose a "Group Autoscale" parameter that will keep the range the same across all tracks. Highlight all the tracks and right-click/control-click to open a window. Choose "Group Autoscale". <br />

<img src="https://drive.google.com/uc?id=1sO4nPkcwLCzvUSoICxkmtudHyqxsojEt" width="1000"> <br />

That looks much better - our background is barely visible (as it should be) and the peaks are clearly defined. <br />

If you zoom in, move around the chromosome. As you come across peaks, notice that the scale changes to incorporate the highest value in the window, but it is doing so across all the tracks. As we zoom in on a peak, the background is hardly visible and we see no signal in the parent control relative to the TrmB tracks. <br />

<img src="https://drive.google.com/uc?id=1-xA2NGsA8_lK0GKD8Td3xWiaOQmIxgdh" width="1000"> <br />

###

## Congratulations, you have completed the NGS workshop tutorials!

### Some last notes

There are additional steps in analyzing ChIP-seq data that are outside the scope of this workshop. They include GC normalization, statistical peak calling, and peak annotation. Stay tuned for future workshops!








