
### Genome Analysis Toolkit version 4

It is a variant discovery tool for High throughput sequencing data

Read quick start guide for installation and learn about best practices https://software.broadinstitute.org/gatk/documentation/quickstart. GATK used sorted alignment BAM files as input. Below, the explainations to generate the inputs and to run GATK.

**Samtools sort and SNP calling(pipeline)**

all the sam files from Bowtie2 are assumed to be in the same folder

```shell
cd Path/To/SAM/Folder 
for isolate in $(ls *.sam)
       do
       echo $isolate 
       echo "Converting $isolate to ${isolate%.*}.bam" 
       samtools view -bS $isolate | samtools sort -> ${isolate%.*}.bam  # ${isolate%.*} it will take the file name and remove everything after the last punctuation in the name
       samtools index ${isolate%.*}.bam
       rm $isolate
       done
```

**Haplotype caller**

 Tool in GATK perform variant calling and genotyping for short variants (SNPs, SNVs and Indels)
Refer https://software.broadinstitute.org/gatk/documentation/tooldocs/current/org_broadinstitute_hellbender_tools_walkers_haplotypecaller_HaplotypeCaller.php for more information.

```shell
cd Path/To/The/Bam/Folder 
for isolate in $(ls *.bam)
        do
       echo $isolate 
       RefGenome=Path/To/TheRefGenome.fa
       GATKFOLDER=Path/To/GATK.4
       BAMFile=Path/To/Input/Bamfile
       gVCFfile=Path/To/Output/gVCF
       $GATKFOLDER/gatk --java-options '-XX:+UseSerialGC' HaplotypeCaller -R $RefGenome -ploidy 1 \ # the java option '-XX:+UseSerialGC' enables the use of the serial garbage collector. Helps to better managing the memory used, more info here https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html
-I $BAMFile --emit-ref-confidence GVCF --native-pair-hmm-threads $n \ # $n=number of threads
-O $gVCFFile
 done
```

**CombineGVCFs**

The first step is to make a list of all the g.vcf files generated with the HaplotypeCaller

```shell 
BASE=Path/To/GVCF/Folder
find $BASE -name "*.g.vcf" > $BASE/VCFBasename.g.vcf.list 
```

Then, it is possible to join all the files with the tool CombineGVCFs

```shell 
BASE=Path/To/GVCF/Folder
RefGenome=Path/To/TheRefGenome.fa

gatk --java-options '-XX:+UseSerialGC' CombineGVCFs -R $RefGenome \
-V $BASE/VCFBasename.g.vcf.list  \
-L $chr \ # OPTIONAL, if you want to combine the gvcf files per specific region, chr:start-end
-O VCFBasename_$chr.combined.g.vcf
```

**GenotypeGVCFs**

Run a joint SNP calling for the combine gvcf files with the GenotypeGVCFs tool

```shell
MAXALT=2 # the maximum number of alleles detected in addition to the reference allele 
GATKFOLDER=Path/To/GATK.4
RefGenome=Path/To/TheRefGenome.fa

gatk --java-options '-XX:+UseSerialGC' GenotypeGVCFs \
-R $RefGenome \
--verbosity ERROR \
-V VCFBasename_$chr.combined.g.vcf -O VCFBasename.genotyped.vcf \ # add -L chr:start-end to specify an interval, can be repeated to specify several intervals
--max-alternate-alleles $MAXALT
```

**SelectVariants**

SelectVariants tool to get only the SNPs

```shell
GATKFOLDER=Path/To/GATK.4
RefGenome=Path/To/TheRefGenome.fa
gatk --java-options '-XX:+UseSerialGC' SelectVariants -R $RefGenome \
-select-type SNP \
-V $VCFBasename.genotyped.vcf \
-O $VCFBasename.genotyped.SNPonly.vcf
```

**VariantFiltration**

```shell
### IMPORTANT set the minimum genotyping rate

RefGenome=Path/To/TheRefGenome.fa
AN=50 # minimum number of isolates that are genotyped at a locus
QUAL=1000.0
QD=5.0
MQ=20.0
ReadPosRankSum_lower=-2.0
ReadPosRankSum_upper=2.0
MQRankSum_lower=-2.0
MQRankSum_upper=2.0
BaseQRankSum_lower=-2.0
BaseQRankSum_upper=2.0

gatk --java-options '-XX:+UseSerialGC' VariantFiltration -R $RefGenome \
	-V $VCFBasename.genotyped.SNPonly.vcf \
	--filter 'AN < $AN' --filter-name 'nSamples' \
	--filter 'QD < $QD' --filter-name 'QDFilter' \
	--filter 'QUAL < $QUAL' --filter-name 'QualFilter' \
	--filter 'MQ < $MQ' --filter-name 'MQ' \
	--filter 'ReadPosRankSum < $ReadPosRankSum_lower' --filter-name 'ReadPosRankSum' \
	--filter 'ReadPosRankSum > $ReadPosRankSum_upper' --filter-name 'ReadPosRankSum' \
	--filter 'MQRankSum < $MQRankSum_lower' --filter-name 'MQRankSum' \
	--filter 'MQRankSum > $MQRankSum_upper' --filter-name 'MQRankSum' \
	--filter 'BaseQRankSum < $BaseQRankSum_lower' --filter-name 'BaseQRankSum' \
	--filter 'BaseQRankSum > $BaseQRankSum_upper' --filter-name 'BaseQRankSum' \
	-O $VCFBasename.genotyped.SNPonly.AN=$AN.vcf
```

# How to query vcf-files
================================

* Download bcftools
* Tool documentation: https://samtools.github.io/bcftools/bcftools.html

```shell
  bcftools query -H -f '%CHROM\t%POS\t%REF\t%ALT{0}\t%QUAL\t%FILTER %AC{0} %AF{0} %AN{0} %DP{0} %FS{0} %MLEAC{0} %MLEAF{0} %MQ{0} %QD{0} %SOR{0} %MQRankSum %ReadPosRankSum %BaseQRankSum\n' input.vcf > output.txt

```
 **Comments**

* `{0}` only lists first alternate allele (or first value if several are given)