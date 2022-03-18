# Processing metabarcoding data

17 March 2022

Raw data files are here: ```/genetics/edna/rawdata/20220317_StomachsScats``` 

and the workdir for these data is here: ```/genetics/edna/workdir/stomachsScats```

Make a txt file with the file names as a shortcut for metadata.

```[diana.baetscher@akc0ss-vu-134 20220317_StomachsScats]$ ls *.gz > ../../workdir/stomachsScats/files.txt```

## Cutadapt

Remove MiFish primer sequences.

Activate the conda environment:
```[diana.baetscher@akc0ss-vu-134 20220317_StomachsScats]$ conda activate cutadaptenv```

Make a directory for the primer-trimmed files:
```(cutadaptenv) [diana.baetscher@akc0ss-vu-134 stomachsScats]$ mkdir trimmed```

Perform cutadapt on the files
```
# set DATA= to the directory with the rawdata files
DATA=/genetics/edna/rawdata/20220317_StomachsScats

# below, the first set of () creates an array, containing n elements of the desired trimmed and unique names
NAMELIST=$(ls ${DATA} | sed 's/e*_L001.*//' | uniq)
echo "${NAMELIST}"

# this provides the "basename" for the files, each of which has a read 1 and read 2

# Iterate over all elements in the above array
for i in ${NAMELIST}; do
   cutadapt --discard-untrimmed -g GTCGGTAAAACTCGTGCCAGC -G CATAGTGGGGTATCTAATCCCAGTTTG -o trimmed/${i}_R1.fastq.gz -p trimmed/${i}_R2.fastq.gz "$DATA/${i}_L001_R1_001.fastq.gz" "$DATA/${i}_L001_R2_001.fastq.gz";
done

```

Unzip and move those files into dada2 in Rstudio

```
# unzip files using pigz (much faster than gunzip)
(cutadaptenv) [diana.baetscher@akc0ss-vu-134 stomachsScats]$ pigz -d trimmed/*.gz

# and remove the undetermined files before going forward
(cutadaptenv) [diana.baetscher@akc0ss-vu-134 stomachsScats]$ rm trimmed/Undetermined*
```

## Blast

```
# output from dada2
stomachsScats_ASV_seqtab_nochim.csv

# blastn search
[diana.baetscher@akc0ss-vu-134 csv_outputs]$ nohup blastn -db nt -query stomachsScats_ASV_seqtab_nochim.csv -perc_identity 96 -qcov_hsp_perc 100 -num_threads 10 -out stomachsScats_ASV_blast.out -outfmt "6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore sscinames staxids"
nohup: ignoring input and appending output to 'nohup.out'

# taxonkit
# activate the conda environ
[diana.baetscher@akc0ss-vu-134 csv_outputs]$ conda activate cutadaptenv

(cutadaptenv) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ cat stomachsScats_ASV_blast.out | taxonkit lineage -c -i 14 > stomachsScats_96perc_taxlineage.txt

# reformat taxonkit lineage
(cutadaptenv) [diana.baetscher@akc0ss-vu-134 csv_outputs]$ taxonkit reformat stomachsScats_96perc_taxlineage.txt -i 16 > stomachsScats_96perc_shorttaxlineage.txt

``