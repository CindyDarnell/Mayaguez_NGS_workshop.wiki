# Creating a virtual environment and installing packages with Anaconda

update for Thursday Dec 6: here is a primer on virtual environments and code for creating on with Python2 <br />
[https://realpython.com/python-virtual-environments-a-primer/](https://realpython.com/python-virtual-environments-a-primer/) <br />

`$ cd` <br />
`$ pip install virtualenv` <br />
`$ virtualenv NGS_workshop` <br />

###

Before starting, make sure your machine has
* [Python2 and Python3](https://www.python.org/)
* [Anaconda](https://www.anaconda.com/download/)
* [R](https://www.r-project.org/)
* [RStudio](https://www.rstudio.com/) (optional but highly recommended!)
* [Integrative Genomics Viewer](http://software.broadinstitute.org/software/igv/)

Bioconda, the channel that has all the packages we need, is only supported on Linux and Mac OSX. For Windows, use Miniconda instead.
***

## For Linux and Mac OSX

`$ cd` <br />
`$ python3 -m venv NGS_workshop` <br />
`$ source NGS_workshop/bin/activate` <br />
`$ conda config --add channels defaults` <br />
`$ conda config --add channels bioconda` <br />
`$ conda config --add channels conda-forge` <br /> <br />

`$ conda install fastqc` <br />
`$ conda install trim-galore` <br />
`$ conda install bowtie2` <br />
`$ conda install samtools` <br />
`$ conda install deeptools` <br />
`$ conda install bedtools` <br />
`$ conda install UCSC-fatotwobit` <br />

## For Windows

[VirtualBox](https://www.virtualbox.org/)

[VirtualBox manual](https://www.virtualbox.org/manual/ch01.html)

Install VirtualBox, set up a VirtualMachine with Unix, then follow instructions above.

###

These may take some time, so you may want to install these ahead of time.



