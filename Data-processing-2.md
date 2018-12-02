# Data processing 2: trimming and aligning reads

###

We will use the [Trim Galore](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/) package to remove adapter sequences: <br />

`trim_galore <filename.fastq>` <br />
This will put the quality reports in the same directory (raw_data) that we are in. However, we made a nice reports directory for this purpose, so let's look at the --help option  

<img src="https://drive.google.com/uc?id=1ihu0C7CLvnbDJwtHqRiiKQoJCZreCmqt" width="1000"> <br />

There are a lot of options here. Trim Galore is really good at figuring out what kind of .fastq file, so we do not need to specify. But there is an option to move the output files to our reports directory. I'm also going to use the asterisk wildcard to tell Trim Galore to process all the files with the extension .fastq <br />

`$ cd ..` <br />
`$ trim_galore ./raw_data/*.fastq -o ./trimmed_data` <br />

<img src="" width="1000"> <br />

We will know when a process is finished because our username will pop up ready for the next command. <br />
<img src="" width="750"> <br />


