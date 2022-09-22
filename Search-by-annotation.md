To search a transcript ID by its annotation you will use in the command line something similar to `Ctrl + F` when you search texts elsewhere. 

The command for this is explained in the [glossary](https://github.com/KarenGoncalves/Amaryllidaceae_database/wiki/Glossary-of-commands): [`grep`](https://github.com/KarenGoncalves/Amaryllidaceae_database/wiki/Glossary-of-commands#grep).

## Summary of commands to use

### Take a quick peak at the annotation files:
```
head $HOME/projects/def-desgagne/amaryllidaceaeData/Amaryllidaceae_unfilteredAnnotation.tsv
head $HOME/projects/def-desgagne/amaryllidaceaeData/Amaryllidoideae_unfilteredAnnotation.tsv
```

### Search for transcripts with specific annotation

Replace **_word_** below with the word you want:

```grep 'word' $HOME/projects/def-desgagne/amaryllidaceaeData/Amaryllidaceae_unfilteredAnnotation.tsv```

### Filter result to get specific species

Check the species that are in the database by looking at the wiki Home page. There you will find the acronym used to identify each species. Put the acronym between `^` and `_`:

```grep 'word' $HOME/projects/def-desgagne/amaryllidaceaeData/Amaryllidaceae_unfilteredAnnotation.tsv | grep '^Leaes_'```

### Save search into file 

```grep 'word' $HOME/projects/def-desgagne/amaryllidaceaeData/Amaryllidaceae_unfilteredAnnotation.tsv > $HOME/myResult.tsv```

### Downloading the files

Follow the steps at the bottom of the page

## Detailed information on the search

### Using `grep` to search the annotation files

The annotation files are stored in the project folder for the account `def-desgagne`:
- Complete annotation files (includes all annotation info on all predicted transcripts, except those whose best blast hit is not from plants, for each species in the database): 
    * `$HOME/projects/def-desgagne/amaryllidaceaeData/Amaryllidaceae_unfilteredAnnotation.tsv`
    * `$HOME/projects/def-desgagne/amaryllidaceaeData/Amaryllidoideae_unfilteredAnnotation.tsv`
- *NOT READY YET* - Filtered annotation file (only includes predicted transcripts which had a transmembrane domain OR had a hit against Pfam database OR against Uniprot Swissprot database): 
    * `$HOME/projects/def-desgagne/amaryllidaceaeData/Amaryllidaceae_cleanAnnotation.tsv`
    * `$HOME/projects/def-desgagne/amaryllidaceaeData/Amaryllidoideae_cleanAnnotation.tsv`

Files that end in .tsv are basically excell sheets. If you want to know what they look like, just copy the script below and paste on the server:

```
head $HOME/projects/def-desgagne/amaryllidaceaeData/Amaryllidaceae_unfilteredAnnotation.tsv
head $HOME/projects/def-desgagne/amaryllidaceaeData/Amaryllidoideae_unfilteredAnnotation.tsv
```

These files contain one line for each transcript, including the gene and transcript IDs, the result of blast searches against different databases, GO term annotations (based on the blast result), etc. If there is no result for the annotation, the slot reserved for it will contain a `.`.

If you want to look for, say, methyltransferases in the filtered annotation file, you must copy the script below and paste on the server:

```
grep --ignore-case 'methyltransferase' $HOME/projects/def-desgagne/amaryllidaceaeData/Amaryllidaceae_unfilteredAnnotation.tsv
```

This will print to the screen all the transcripts for which the word "methyltransferase" is present in any of the annotation sources.

The gene and transcript IDs all start with an acronym indicating from which species they come from (check the table above).
 
 So, if you are only interested in methyltransferases from, let's say _L. aestivum_, you need to filter the result you got earlier:
 
```
grep --ignore-case 'methyltransferase' $HOME/projects/def-desgagne/amaryllidaceaeData/Amaryllidaceae_unfilteredAnnotation.tsv | grep '^Leaes_'
```
 
 Now that you were able to get what you wanted, save the result into a file in your home folder:
 
```
grep --ignore-case 'methyltransferase' $HOME/projects/def-desgagne/amaryllidaceaeData/Amaryllidaceae_unfilteredAnnotation.tsv  | grep '^Leaes_' > $HOME/Leaes_methyltransferases.tsv
```
 
 ### Get the transcript or gene IDs and use them to get the sequences
 
 Working with the result of the methyltransferase search ($HOME/Leaes_methyltransferases.tsv) use the code below to get the IDs:
 - Gene IDs: 
 ```
 awk '{print $1}' $HOME/Leaes_methyltransferases.tsv > $HOME/Leaes_methyltransferases_geneIDs.tsv
 ```
 - Transcript IDs: 
 ```
 awk '{print $2}' $HOME/Leaes_methyltransferases.tsv > $HOME/Leaes_methyltransferases_transcriptIDs.tsv
 ```

Awk is another software and we use it to search for the first ($1) or second ($2) column, which contains the gene and transcript IDs, respectively. 

With this new file we can get the sequences for the transcripts (if we use the gene IDs, we will get all the transcripts for that gene):

- Gene IDs: 
```
grep -A 1 -f $HOME/Leaes_methyltransferases_geneIDs.tsv $HOME/projects/def-desgagne/amaryllidaceaeData/blast_dbs/Amaryllidaceae_filtered.fasta > $HOME/Leaes_methyltransferases.fasta
```
- Transcript IDs: 
```
grep -A 1 -f $HOME/Leaes_methyltransferases_transcriptIDs.tsv $HOME/projects/def-desgagne/amaryllidaceaeData/blast_dbs/Amaryllidaceae_filtered.fasta > $HOME/Leaes_methyltransferases.fasta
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