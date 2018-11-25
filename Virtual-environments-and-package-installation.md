# Creating a virtual environment and installing packages with Anaconda
Before starting, make sure your machine has
* [Python2 and Python3](https://www.python.org/)
* [Anaconda](https://www.anaconda.com/download/)
* [R](https://www.r-project.org/)
* [RStudio](https://www.rstudio.com/) (optional but highly recommended!)
* [Integrative Genomics Viewer](http://software.broadinstitute.org/software/igv/)

***



`$ cd` <br />
`$ python3 -m venv NGS_workshop` <br />
`$ source NGS_workshop/bin/activate` <br />
`$ conda config --add channels defaults` <br />
`$ conda config --add channels bioconda` <br />
`$ conda config --add channels conda-forge` <br /> <br />

`$ conda install fastqc` <br />
`$ conda install trim-galore` <br />
`$ conda install bowtie2` <br />
`$ conda install samtools' <br />
`$ conda install macs2' <br />
`$ conda install deeptools` <br />
`$ conda install UCSC-fatotwobit` <br />

These may take some time, so you may want to install these ahead of time.

