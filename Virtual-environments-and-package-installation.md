# Creating a virtual environment and installing packages with Anaconda
`$ mkdir Mayaguez_NGS_workshop` <br />
`$ python3 -m venv Mayaguez_NGS_workshop` <br />
`$ source Mayaguez_NGS_workshop/bin/activate` <br />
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