To search a transcript ID by its annotation you will use in the command line something similar to `Ctrl + F` when you search texts elsewhere. 

The command for this is explained in the [glossary](https://github.com/KarenGoncalves/Amaryllidaceae_database/wiki/Glossary-of-commands): [`grep`](https://github.com/KarenGoncalves/Amaryllidaceae_database/wiki/Glossary-of-commands#grep).

## How to
Annotation files were generated with Trinotate. They include results from several annotation softwares. There is one file per assembly
```
ls /project/def-desgagne/blast_dbs/Amaryllidaceae/Trinotate_Reports
```

### The reports

Each file has one line without results. It starts with # and contains the names of each of the 37 columns.

 - 1: #gene_id
 - 2: transcript_id
 - 3: sprot_Top_BLASTX_hit > empty (.)
 - 4: infernal - transcript match on Rfam database (RNA with secondary structure, or non-coding RNA)
 - 5: prot_id 
 - 6: prot_coords
 - 7: sprot_Top_BLASTP_hit - Match on Uniprot Swissprot release 2025_01. 
> This column is made of several columns, separated by "^".  
Columns 11, 12, and 14 contain information based on the Uniprot BLASTP result. 
 - 8: Pfam
 - 9: SignalP
 - 10: TmHMM
 - 11: eggnog
 - 12: Kegg
 - 13: gene_ontology_BLASTX > empty 
 - 14: gene_ontology_BLASTP
 - 15: gene_ontology_Pfam
> The next columns contain the data on EggNOG-emapper files
 - 16: EggNM.seed_ortholog
 - 17: EggNM.evalue
 - 18: EggNM.score
 - 19: EggNM.eggNOG_OGs
 - 20: EggNM.max_annot_lvl
 - 21: EggNM.COG_category
 - 22: EggNM.Description
 - 23: EggNM.Preferred_name
 - 24: EggNM.GOs
 - 25: EggNM.EC
 - 26: EggNM.KEGG_ko
 - 27: EggNM.KEGG_Pathway
 - 28: EggNM.KEGG_Module
 - 29: EggNM.KEGG_Reaction
 - 30: EggNM.KEGG_rclass
 - 31: EggNM.BRITE
 - 32: EggNM.KEGG_TC
 - 33: EggNM.CAZy
 - 34: EggNM.BiGG_Reaction
 - 35: EggNM.PFAMs
 - 36: transcript
 - 37: peptide

### How to read in R

These files can be analyzed in R with `read.delim(FILENAME, header=T, na.strings=".")` or `readr::read_delim(FILENAME, na=".")`.  
Pay attention: the first column's name will be "#gene_id", not "gene_id".  
Note that these are generally very big files. Prefer to use `read_delim` from readr package, since it is much faster. Another even faster alternative is `fread` from the data.table package. To use it, first install data.table (`install.packages("data.table"); library(data.table)`. Then, you can use fread to read trinotate report like this: `fread(file=FILENAME, sep="\t", na.strings=".")`.   
You can also open these files with excel (though they may be too big). Just select "tabs" for column separator.

Several columns have a lot of information separated by "^", namely columns: 4, 7, 8, 9, 10, 14 and 15.  
For example, column 7 (BlastP against Uniprot) can look like this:

`RDRP_PVMR^RDRP_PVMR^Q:1-1950,H:1-1967^41.994%ID^E:0^RecName: Full=RNA replication polyprotein {ECO:0000250|UniProtKB:Q65652};^Viruses; Riboviria; Orthornavirae; Kitrinoviricota; Alsuviricetes; Tymovirales; Betaflexiviridae; Quinvirinae; Carlavirus; Potato virus M`

1st and 2nd column contain the same information: Uniprot ID. Next columns start with and identification folowed by ":" and a value or text. 
- "Q:1-1950,H:1-1067" : Query alignment coordinates, Hit alignment coordinates
- "41.994%ID" : alignment identity percentage
- "E:0" : e-value of alignment
- "RecName: Full=RNA replication polyprotein {ECO:0000250|UniProtKB:Q65652};" : Name of the match in Uniprot. Inside {} the "Evidence and Conclusion Ontology" code (how the function of this protein (RDRP_PVMR) was determined). In this case, the function of this protein was determined by homology to another (UniProtKB:Q65652).
- "Viruses; Riboviria; Orthornavirae; Kitrinoviricota; Alsuviricetes; Tymovirales; Betaflexiviridae; Quinvirinae; Carlavirus; Potato virus M" : lineage of the organism from which this protein originates.


### Search for transcripts with specific annotation

Replace **_word_** below with the word you want:

```
## Replace "ANNOTATION" below with either "EggNOG_Emapper" "Trinotate_Reports"
# Search in all assemblies 
grep --ignore-case --no-filename 'WORD' /project/def-desgagne/blast_dbs/Amaryllidaceae/ANNOTATION/* > $HOME/Amaryllidoideae_WORD.tsv

# Search in one specific assembly (replace ASSEMBLY_NAME with the file name)
grep --ignore-case --no-filename 'WORD' /project/def-desgagne/blast_dbs/Amaryllidaceae/ANNOTATION/ASSEMBLY_NAME > $HOME/ASSEMBLY_NAME_WORD.tsv
```
The two commands above would would generate a file ($HOME/Amaryllidoideae_WORD.tsv or $HOME/ASSEMBLY_NAME_WORD.tsv) with all lines in which the text "WORD" was found.  
Multiple searches can be done at once as well. The command would be `grep --ignore-case --no-filename -E "(WORD1|WORD2|WORD3)"`. Note that you must add -E before the search terms, and the terms must be inside quotes and inside `()`, separated by `|`.  

## Obtaining fasta files

Obtaining the sequences of transcripts or proteins after an annotation-based search in fasta format is very easy, since the report contains the sequences.   
Back to the code example above:

```
# Search in all assemblies 
grep --ignore-case --no-filename 'WORD' /project/def-desgagne/blast_dbs/Amaryllidaceae/Trinotate_Reports/* > $HOME/Amaryllidoideae_WORD.tsv
```

We want to select the columns containing names and sequences. The columns we require are 2 (transcript ID) and 36 (transcript sequence) or 5 (protein ID) and 37 (protein sequence). We can use `cut -f` (-f for fields/columns) to select the columns and `tr '\t' '\n'` to replace the tab (\t) for a new line (\n)

```
cut -f 2,36 $HOME/Amaryllidoideae_WORD.tsv | tr '\t' '\n' > $HOME/Amaryllidoideae_WORD_transcripts.fa
cut -f 5,37 $HOME/Amaryllidoideae_WORD.tsv | tr '\t' '\n' > $HOME/Amaryllidoideae_WORD_proteins.fa
```

### Downloading the files from the server

You will need the exact location of your files in the server to be able to copy them. If you saved them to the same place as in the examples above, follow the steps below. If you saved to a different location, you can get the location by looking at the script you used.

1. On MobaxTerm, while connected to the server, paste this code in your command line: `echo $HOME`
2. Copy the result.
3. On the left-side pane, paste the result of the `echo` command on the address bar (you can see I pasted the result and the text is selected in the bar on the image)
![Going to the right folder](https://user-images.githubusercontent.com/22644195/179847971-9d8a3656-f38f-4a69-88e3-15f037ded610.png)
4. Press `Ctrl` and click on all the files you wish to download.
5. Still on the left pane, between the bar that reads "Quick connect" and the address bar, click on the symbol for download (down arrow in blue).
6. On the pop-up window, select the folder in your computer where you want to save your files.
7. Wait for the download to finish before logging out.

You can also download the files on the command line or using Globus. Check the Alliance Canada wiki on [how to transfer files](https://docs.alliancecan.ca/wiki/Transferring_data).