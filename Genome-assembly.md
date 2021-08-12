Some tools used for genome assembly and comparative analysis
============================================================

**BUSCO**
---------

Assessment of genome assembly, gene set, and transcriptome completeness, based on evolutionarily-informed expectations of gene content from near-universal single-copy orthologs. Basically check if your genome is complete, looking for the universal genes present on a taxon (fungi).

**Installation**

An easy option that works well is to download BUSCO Ubuntu virtual machine [here](https://busco.ezlab.org/). Alternatively, BUSCO can be installed natively (download the busco script and install all dependencies (blast, hmmer, etc.). On Linux, this works well and the instructions on the website are good. On the Mac, this does not work for cryptic reasons. The required Augustus executable gives errors in the interaction with BUSCO and fails to predict any genes!! More info about the Linux install at the bottom of the page.

**Running BUSCO**

python #Run the virtual machine #mkir new\_folder with your fasta file inside busco3 #lineage: fungi\_odb9 (database available at Busco) #-m geno for genome; prot for protein; tran for transcriptome python 

```
~/BUSCOVM/busco3/scripts/run\_BUSCO.py -i ~/path/to/your/fasta.file -o ~/path/to/your/output\_file -l ~/BUSCOVM/lineages/name\_of\_lineage -m geno 
```

**BUSCO output**

The main result is in the short\_summmary file. Short\_summary shows the percentage of completion of your sequence, number of single, duplicated and fragmented BUSCO genes and also if your sequence have missing BUSCOs. You should expect a > 90, 95% of similarity.

The other files will give a more detailed information about each BUSCO, blast and prediction scores.

* * *

**OrthoMCL**
------------

Under construction 🛠

We apologize for the inconvenience...

* * *

**antiSMASH**
-------------

Tool for identification, annotation and analysis of secondary metabolite biosynthesis gene clusters in bacterial, plant and fungal genomes.

**Installation**

Possible to download it but the web version works well [here](https://fungismash.secondarymetabolites.org/#!/start).

`Make sure you are at the fungi antiSMASH submission page and not the bacterial or plant one.`

**antiSMASH input**

The website accepts .gbk , .embl or .fasta files. Best options: .gbk and embl.

`If you are using fasta file always give the gff annotation file too.`

**Analysis options**

You may choose several options to help find and annotate the clusters. Main ones: KnownClusterBlast and smCoG analysis (on by default). AntiSMASH use a greedy approach predicting SM clusters. To help with that you can use ClusterFinder algorithm for BGC border prediction and Cassis options.

`Don´t forget to put your email so you can receive the results. It may take a day.`

**antiSMASH output**

You will receive a html page with an overview of all clusters found. Really good interface to see the clusters. You can also download the results (⬇️ at the top of the page). The results files depend on the analysis used. Main ones: Index.html (cluster overview on the browser), gbk. files separated by clusters and .xls file showing genes/scaffolds/orfs from each cluster.

* * *

**Install BUSCO yourself & run on a cluster**
---------------------------------------------

```
#### INSTALLING BUSCO on Linux

# Does NOT work on Mac (augustus gives errors that can't be fixed with any known workaround - even that you find by googling...)

################################################
## Installation on Euler

## install ncbi-blast before you start!

# hmmer
cd ~/software
wget http://eddylab.org/software/hmmer/hmmer-3.2.1.tar.gz
tar xvf hmmer-3.2.1.tar.gz
cd hmmer-3.2.1
./configure
make

# augustus
cd ~/software
wget https://github.com/pezmaster31/bamtools/archive/v2.4.0.tar.gz
tar -xzvf v2.4.0.tar.gz
cd bamtools-2.4.0

#now build bamtools
module load cmake
mkdir build
cd build
cmake ..
make

cd ~/software
wget http://bioinf.uni-greifswald.de/augustus/binaries/augustus-3.3.1.tar.gz
tar xvf augustus-3.3.1.tar.gz
cd augustus-3.3.1/src

make BAMTOOLS=/cluster/home/dcroll/software/bamtools-2.4.0
cp ../bin/* ~/bin
## Install BUSCO
cd ~/software

git clone https://gitlab.com/ezlab/busco.git
cd busco
# non-admin install
python setup.py install --user

# rename then edit the config.ini file to correct all paths!
mv config/config.ini.default config/config.ini

### train Augustus
export AUGUSTUS_CONFIG_PATH=/cluster/home/dcroll/software/augustus-3.3.1/config

# create new species
perl ~/software/augustus-3.3.1/scripts/new_species.pl --species=Rhynchosporium_commune

# create a training Genbank file from the reference genome annotation
~/software/augustus-3.3.1/scripts/gff2gbSmallDNA.pl Reference_genome/ENA.RcUK7.Braker_RNAseq.gff Reference_genome/ENA.RcUK7.fa 2000 RcUK7.full.gb 

# train new species with training set
bsub -W 24:00 perl ~/software/augustus-3.3.1/scripts/autoAugTrain.pl --trainingset=RcUK7.full.gb --species=Rhynchosporium_commune --useexisting



### running BUSCO iteratively per assembly

module load r
export AUGUSTUS_CONFIG_PATH=/cluster/home/dcroll/software/augustus-3.3.1/config

mkdir BUSCO_out
DATABASE=/cluster/home/dcroll/software/busco/datasets/ascomycota_odb9

# collect all scaffold files from the assemblies
SCAFFASTA=( $(find RawData/*_denovo/*/ -name "scaffolds.fasta") )

# for testing
#fasta=${SCAFFASTA[2]}


for fasta in ${SCAFFASTA[@]}
do
# trim off pieces of the path that are not the isolate name
strain=$( echo $fasta | sed 's/.*denovo\///' | sed 's/.SPAdes\/scaffolds.fasta//' )

bsub -W 24:00 python ~/software/busco/scripts/run_BUSCO.py --in $fasta --out BUSCO_${strain} --lineage_path $DATABASE --mode genome --species Rhynchosporium_commune

done




###################
#
# BUSCO config file for Euler cluster
#
###################

# BUSCO specific configuration
# It overrides default values in code and dataset cfg, and is overridden by arguments in command line
# Uncomment lines when appropriate
[busco]
# Input file
;in = ./sample_data/target.fa
# Run name, used in output files and folder
;out = SAMPLE
# Where to store the output directory
;out_path = ./sample_data
# Path to the BUSCO dataset
;lineage_path = ./sample_data/example
# Which mode to run (genome / protein / transcriptome)
;mode = genome
# How many threads to use for multithreaded steps
;cpu = 1
# Domain for augustus retraining, eukaryota or prokaryota
# Do not change this unless you know exactly why !!!
;domain = eukaryota
# Force rewrite if files already exist (True/False)
;force = False
# Restart mode (True/False)
;restart = False
# Blast e-value
;evalue = 1e-3
# Species to use with augustus, for old datasets only
;species = fly
# Augustus extra parameters
# Use single quotes, like this: '--param1=1 --param2=2'
;augustus_parameters = ''
# Tmp folder
;tmp_path = ./tmp/
# How many candidate regions (contigs, scaffolds) to consider for each BUSCO
;limit = 3
# Augustus long mode for retraining (True/False)
;long = False
# Quiet mode (True/False)
;quiet = False
# Debug logs (True/False), it needs Quiet to be False
;debug = True
# tar gzip output files (True/False)
;gzip = False
# Force single core for the tblastn step
;blast_single_core = True

[tblastn]
# path to tblastn
path = ~/bin/

[makeblastdb]
# path to makeblastdb
path = ~/bin/

[augustus]
# path to augustus
path = ~/bin/

[etraining]
# path to augustus etraining
path = ~/bin/

# path to augustus perl scripts, redeclare it for each new script
[gff2gbSmallDNA.pl]
path = /cluster/home/dcroll/software/augustus-3.3.1/scripts/
[new_species.pl]
path = /cluster/home/dcroll/software/augustus-3.3.1/scripts/
[optimize_augustus.pl]
path = /cluster/home/dcroll/software/augustus-3.3.1/scripts/

[hmmsearch]
# path to HMMsearch executable
path = /cluster/home/dcroll/software/hmmer-3.2.1/src

[Rscript]
# path to Rscript, if you wish to use the plot tool
path = /cluster/apps/r/3.1.2_openblas/x86_64/bin/
```