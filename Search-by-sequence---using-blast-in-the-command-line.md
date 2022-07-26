# Using blast in the command line

To use blast in cedar, you first need to load the software to your "session" (every time you log in, it is as if you were using a new computer; though you do not need to download and install the softwares you want, you need to load them before you can use them).

For this, insert the following text in your script:

```
module load StdEnv/2020 gcc/9.3.0 blast+/2.12.0
```

You also need to tell your scripts where the databases are. In each line, the text before the `=` is the variable (think of it as a nickname), the value that comes after is the location and name of the database in the server. So put this in your scripts:
```
nt_db=/cvmfs/soft.mugqic/CentOS6/genomes/blast_db/LATEST/nt # the nucleotide database
nr_db=/cvmfs/soft.mugqic/CentOS6/genomes/blast_db/LATEST/nr # the nr database
uniprot_db=/cvmfs/soft.mugqic/CentOS6/genomes/blast_db/uniprot_sprot.trinotate_v2.0.pep # Swissprot database
amaryllidaceae=${HOME}/projects/def-desgagne/amaryllidaceaeData/blast_dbs/amaryllidaceae # database containing only the available transcriptomes of Amaryllidaceae species
#################################################
# Tell the script which database you will use   #
# EG: if using Amaryllidaceae database:         #
#################################################
database=${amaryllidaceae} # the ${} indicates to the computer that the text inside is a variable (nickname).
```

You also need to tell the computer the location and name of your fasta file containing the sequences you want to blast and the location and name of the output (where to save the result).

```
mySequence=myFile.fasta
myResult=blastResult.txt
```

Now we are ready to blast!

```
blastn -query ${mySequence}\
 -db ${database}\
 -max_hsps 10\
 -outfmt '6'\
 > ${myResult}
```

In the script above, we are using blastn, but you can change it to blastx or blastp by changing it in the first and third line above.

Here is what we are doing in each line of the script above:
1. We give the nickname to our fasta file.
2. We give the nickname to the database we are blasting against (blastx and blastp need peptide databases, so use either `${nr_db}` or `${uniprot_db}`, while blastn uses nucleotide databases, so you need either `${nt_db}` or `${amaryllidaceae}`).
3. We specify the maximum number of hits to return for each sequence in our fasta file (here I decided to see a maximum of 10 hits).
4. We specifies the type of output (here the columns will be separated by tabs, so it will be easy to read the file with excel).
5. The last line tells the computer to print the result to the `${myResult}` file.

## The script

Here is an example of how to do blastn with the Amaryllidaceae database. You should copy the script below (use the button at the top right corner of the script block) and past it in a text editor (notepad or the like, do not use MS Word). Note:
- Here my file is called `myFasta.fasta` and I saved it in my `${HOME}` folder, so you need to replace the first line below with the actual name and location of your file.

```
nt_db=/cvmfs/soft.mugqic/CentOS6/genomes/blast_db/LATEST/nt # the nucleotide database
nr_db=/cvmfs/soft.mugqic/CentOS6/genomes/blast_db/LATEST/nr # the nr database
uniprot_db=/cvmfs/soft.mugqic/CentOS6/genomes/blast_db/uniprot_sprot.trinotate_v2.0.pep # Swissprot database
amaryllidaceae=${HOME}/projects/def-desgagne/amaryllidaceaeData/blast_dbs/amaryllidaceae # database containing only the available transcriptomes of Amaryllidaceae species
#################################################
# Tell the script which database you will use   #
# EG: if using Amaryllidaceae database:         #
#################################################
database=${amaryllidaceae} # the ${} indicates to the computer that the text inside is a variable (nickname).

mySequence=${HOME}/myFasta.fasta
myResult=${HOME}/blastResult.txt

module load StdEnv/2020 gcc/9.3.0 blast+/2.12.0
account=def-desgagne

cd ${SCRATCH}

srun --account=${account}\
blastn -query ${mySequence}\
 -db ${database}\
 -max_hsps 10\
 -outfmt '6'\
 > ${myResult}
 ```


