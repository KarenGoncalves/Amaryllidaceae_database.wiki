# Path to databases

## Public databases

- NCBI nucleotide database: `/cvmfs/soft.mugqic/CentOS6/genomes/blast_db/LATEST/nt`
- NCBI non-redundant protein database: `/cvmfs/soft.mugqic/CentOS6/genomes/blast_db/LATEST/nr`
- Uniprot - `/cvmfs/soft.mugqic/CentOS6/genomes/blast_db/uniprot_sprot.trinotate_v2.0.pep`
- Uniprot/Swissprot peptide database (Release 2022_05): 
    - def-desgagne: `/project/def-desgagne/amaryllidaceaeData/blast_dbs/uniprot/uniprot_2022_05`
    - def-laboidp: `/project/def-laboidp/amaryllidaceaeData/blastDBs/uniprot/uniprot_2022_05`
- Uniprot/Swissprot peptide database (Release 2023_01): 
    - def-desgagne: `/project/def-desgagne/amaryllidaceaeData/blast_dbs/uniprot/uniprot_2023_01`
    - def-laboidp: `/project/def-laboidp/amaryllidaceaeData/blastDBs/uniprot/uniprot_2023_01`

## Amaryllidaceae (protein and nucleotide databases have the same name) - only for def-desgagne

- Amaryllidaceae database: `${HOME}/projects/def-desgagne/amaryllidaceaeData/blast_dbs/Amaryllidaceae/Amaryllidaceae`
- Amaryllidoideae database: `${HOME}/projects/def-desgagne/amaryllidaceaeData/blast_dbs/Amaryllidaceae/Amaryllidoideae`

## Algae - only for def-laboidp

- _Chlamydomonas reinhardtii_ v5.6
    - proteins: `/project/def-laboidp/blastDBs/Chlamy_v5.6/Chlamy_pep`
    - Coding sequences: `/project/def-laboidp/blastDBs/Chlamy_v5.6/Chlamy_cds`
- _Phaeodactylum tricornutum_ v3
    - proteins: `/project/def-laboidp/blastDBs/Pt3_db/pep`
    - Coding sequences: `/project/def-laboidp/blastDBs/Pt3_db/cds`

# Blast a nucleotide sequence against nucleotide database

To blast against the database, you need to use the following script:

```
blastn -query ${mySequence} -db ${database} -task blastn -max_target_seqs 10 -outfmt '7' > ${myResult}

# You can add \ before pressing enter so you and others can better read your script
# The script below is exactly the same as the one above

blastn -query ${mySequence}\
 -db ${database}\
 -task blastn\
 -max_target_seqs 10\
 -outfmt '7'\
 > ${myResult}
```

Where:
- `${mySequence}` is the path to your fasta file
- `${database}` is the path to the database (check the path [here](#Path-to-databases))
- maxt_target_seqs indicates the number of matches to keep for each query sequence. Here I put 10, but feel free to change it or to remove this option, allowing all matches to be saved
- evalue indicates the maximum evalue a hit can have to appear in your results. Remember, the higher this value, the higher the number of bad hits you allow
- `oufmt` is the output format (check other options for output format **_[here](https://www.ncbi.nlm.nih.gov/books/NBK279684/table/appendices.T.options_common_to_all_blast/)_**):
    - Format 7 is just a table (with tabs separating the columns) containing the information of each alignment, it also has comments (the lines start with "#") giving the whole name of the query, the number of matches found, and the name of the columns.

## The script

After you log in into the server and copy the fasta sequence into your `$HOME` folder. Copy the script below and paste into the server. Note:
- Here my file is called `myFasta.fasta`, so you need to replace the first line below with the actual name of your file.
- Here I am using the Amaryllidoideae database, if you want to use another one, replace the path of the database with the desired one (the path is indicated above).

```
#########################################################################################
### Replace the text that comes after the "=" in each line by the correct one for you ###
#########################################################################################
mySequence=${HOME}/myFasta.fasta
account=def-desgagne
database=/project/def-desgagne/amaryllidaceaeData/blast_dbs/Amaryllidaceae/Amaryllidoideae

########################
##### Run the code #####
########################
module load StdEnv/2020 gcc/9.3.0 blast+/2.12.0

cd ${SCRATCH}
blastn -query ${mySequence}\
 -db ${database}\
 -task blastn\
 -evalue 0.0001\
 -max_target_seqs 10\
 -outfmt '7'\
 > ${HOME}/blastn_result
 ```

# Blast a nucleotide or protein sequence against protein database

To blast against the database, you need to use the following script:

```
# If you have a nucleotide sequence, use blastx
blastx -query ${mySequence}\
 -db ${database}\
 -task blastx\
 -max_target_seqs 10\
 -evalue 0.0001\
 -outfmt '7'\
 > ${myResult}

# The computer reads the script above as:
# blastx -query ${mySequence} -db ${database} -task blastx -max_target_seqs 10 -evalue 0.0001 -outfmt '7' > ${myResult}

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

```
#########################################################################################
### Replace the text that comes after the "=" in each line by the correct one for you ###
#########################################################################################
mySequence=${HOME}/myFasta.fasta
account=def-laboidp
database=/project/def-laboidp/blastDBs/uniprot/uniprot_2022_05

########################
##### Run the code #####
########################

module load StdEnv/2020 gcc/9.3.0 blast+/2.12.0

cd ${SCRATCH}

######################################################
##### If you have a protein sequence, use blastp #####
######################################################

blastp -query ${mySequence}\
 -db ${database}\
 -task blastp\
 -max_target_seqs 10\
 -outfmt '7'\
 > ${HOME}/blastp_result
 
 
#########################################################
##### If you have a nucleotide sequence, use blastx #####
#########################################################
blastx -query ${mySequence}\
 -db ${database}\
 -task blastx\
 -max_target_seqs 10\
 -outfmt '7'\
 > ${HOME}/blastx_result
```
