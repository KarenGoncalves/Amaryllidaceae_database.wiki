# Path to databases

## Public databases

In each server, the available databases may be in different folders. Rorqual has the most up-to-date public databases (NT, NR and Uniprot, TSA, RefSeq, ITS, among others).

The most up-to-date versions of NT and NR databases from 2026-05-17; meanwhile, Uniprot, TSA, RefSeq and others are updated less frequentlty, and their latest version in the server are from 2022-03-23.

- NCBI nucleotide database: `/cvmfs/bio.data.computecanada.ca/content/databases/Core/blast_dbs/2026_05_17/nt`
- NCBI non-redundant protein database: `/cvmfs/bio.data.computecanada.ca/content/databases/Core/blast_dbs/2026_05_17/nr`
- Uniprot - `/cvmfs/bio.data.computecanada.ca/content/databases/Core/blast_dbs/2022_03_23/swissprot`
- Transcript Shotgun Assembly (TSA) - `/cvmfs/bio.data.computecanada.ca/content/databases/Core/blast_dbs/2022_03_23/tsa_nt`

## Custom - Only available on Fir

###  Amaryllidoideae  
- Transcriptomes: `/project/def-desgagne/blast_dbs/Amaryllidoideae/Transcriptome`
- Coding sequences: `/project/def-desgagne/blast_dbs/Amaryllidoideae/CDS`
- Proteomes: `/project/def-desgagne/blast_dbs/Amaryllidoideae/Proteome`


<!---
### Algae


- _Chlamydomonas reinhardtii_v5.6
    - proteins: `/project/def-desgagne/blastDBs/Chlamy_v5.6/Chlamy_pep`
    - Coding sequences: `/project/def-desgagne/blastDBs/Chlamy_v5.6/Chlamy_cds`
- _Phaeodactylum tricornutum_v3
    - proteins: `/project/def-desgagne/blastDBs/Pt3_db/pep`
    - Coding sequences: `/project/def-desgagne/blastDBs/Pt3_db/cds`
--->


# Blast a nucleotide sequence against nucleotide database

Blast may be fast or slow, depending on the number and the size of the sequences you are blasting. It may require a lot of memory. Because of this, you should add your script to a queue (check the wiki on [Running jobs](https://docs.alliancecan.ca/wiki/Running_jobs)).

If you only have up to 30 short sequences (max 1kb), blast should not take too long nor require much memory.

In the command, we will use variables that you should replace with your file names or database you want to use. These variables are any text in `${}`.

- `${mySequence}` - path to your fasta file (could be /home/USERNAME/myPROTEINS.fa, for example)
- `${database}` is the path to the database (check the path [here](#Path-to-databases))
- max_target_seqs indicates the number of matches to keep for each query sequence. Here I put 10, but feel free to change it or to remove this option, allowing all matches to be saved
- evalue indicates the maximum evalue a hit can have to appear in your results. Remember, the higher this value, the higher the number of bad hits you allow
- `oufmt` is the output format (check other options for output format **_[here](https://www.ncbi.nlm.nih.gov/books/NBK279684/table/appendices.T.options_common_to_all_blast/)_**):
    - Format 7 is just a table (with tabs separating the columns) containing the information of each alignment, it also has comments (the lines start with "#") giving the whole name of the query, the number of matches found, and the name of the columns.

```{.shell}
module load blast+; 
srun --time=15:00 --mem=4G blastn -query ${mySequence} -db ${database} -max_target_seqs 10 -outfmt '7' > ${myResult}
```

First, you need to load the blast software (blast+, first line). Then, you use `srun` to put your command to the queue of jobs (here, you ask for 15min and 4Gb of memory).  
The actual command is `blastn....`. 
You can add \ before pressing enter so you and others can better read your script.  
The script below is exactly the same as the one above

```
module load blast+; 
srun --time=15:00 --mem=4G\
 blastn -query ${mySequence}\
 -db ${database}\
 -max_target_seqs 10\
 -outfmt '7'\
 > ${myResult}
```

# Blast a nucleotide or protein sequence against protein database

To blast against the database, you need to use the following script:

```
# If you have a nucleotide sequence, use blastn
blastn -query ${mySequence}\
 -db ${database}\
 -max_target_seqs 10\
 -evalue 0.0001\
 -outfmt '7'\
 > ${myResult}

# The computer reads the script above as:
# blastn -query ${mySequence} -db ${database} -max_target_seqs 10 -evalue 0.0001 -outfmt '7' > ${myResult}

# If you have a protein sequence, use blastp
blastp -query ${mySequence}\
 -db ${database}\
 -task blastp\
 -max_target_seqs 10\
 -evalue 0.0001\
 -outfmt '7'\
 > ${myResult}

# The computer reads the script above as:
# blastp -query ${mySequence} -db ${database} -task blastp -max_target_seqs 10 -evalue 0.0001 -outfmt '7' > ${myResult}
```

Where:
- `${mySequence}` is the path to your fasta file
- `${database}` is the path to the database (check the path [here](#path-to-databases))
- max_target_seqs indicates the number of alignments to keep for each query sequence. Here I put 8, but feel free to change it.
- evalue indicates the maximum evalue a hit can have to appear in your results. Remember, the higher this value, the higher the number of bad hits you allow
- `oufmt` is the output format (check other options for output format **_[here](https://www.ncbi.nlm.nih.gov/books/NBK279684/table/appendices.T.options_common_to_all_blast/)_**):
    - Format 7 is just a table (with tabs separating the columns) containing the information of each alignment
  
## The script

After you log in into the server and copy the fasta sequence into your `$HOME` folder. Copy the script below and paste into the server. Note:
- Here my file is called `myFasta.fasta`, so you need to replace the first line below with the actual name of your file.
- Here I am using the filtered database, if you want to use the unfiltered one, replace the path of the database with the one indicated above.

### Part 1 - all scripts should have it
```
#!/bin/sh
#########################################################################################
### Replace the text that comes after the "=" in each line by the correct one for you ###
#########################################################################################
mySequence=${HOME}/myFasta.fasta
module load StdEnv/2023 gcc/12.3.0 blast+

cd ${SCRATCH}
```

### Part 2 - only if you sequences are protein sequences

```
database_aa=/project/def-desgagne/blast_dbs/Amaryllidoideae/Proteome
blastp -query ${mySequence}\
 -db ${database_aa}\
 -max_target_seqs 10\
 -outfmt '7'\
 > ${HOME}/blastp_result

```

### Part 3 - only if your sequences are nucleotide sequences

```
#########################################################
##### If you have a nucleotide sequence, use blastn #####
#########################################################
database_nt=/project/def-desgagne/blast_dbs/Amaryllidoideae/Transcriptome
blastn -query ${mySequence}\
 -db ${database_nt}\
 -max_target_seqs 10\
 -outfmt '7'\
 > ${HOME}/blastn_result
```

Paste parts 1 + 2 or 1 + 3 in a file and save it as ${SCRATCH}/blast_script.sh.
> Type `nano ${SCRATCH}/blast_script.sh` in the command line. An empty file should open. Paste the text into it than press CTLR+S to save and CTLR+X to close it.

Now you can submit the job to the queue using: 
- `srun --time=15:00 --mem=4G  ${SCRATCH}/blast_script.sh` - if you want to wait for the result (if you disconnect for any reason, internet fails or you close your laptop to go home, your job will be cancelled.
- `sbatch --time=15:00 --mem=4G ${SCRATCH}/blast_script.sh` - if you want to be able to disconnect while you wait. 
> You can ask the server to send you an email notification (when your job finishes/starts/fails) by adding `--mail-type=` before the name of the script. (Check SLURM wiki on how to do it)[https://slurm.schedmd.com/sbatch.html].