To search a transcript ID by its annotation you will use in the command line something similar to `Ctrl + F` when you search texts elsewhere. 

The command for this is explained in the [glossary](https://github.com/KarenGoncalves/Amaryllidaceae_database/wiki/Glossary-of-commands): [`grep`](https://github.com/KarenGoncalves/Amaryllidaceae_database/wiki/Glossary-of-commands#grep).

## Summary of commands to use

### Take a quick peak at the annotation files:
```
head $HOME/projects/def-desgagne/amaryllidaceaeData/annotation_amaryllidaceae.tsv
head $HOME/projects/def-desgagne/amaryllidaceaeData/filteredAnnotationAmaryllidaceae.tsv
```

### Search for transcripts with specific annotation

Replace **_word_** below with the word you want:

```grep 'word' $HOME/projects/def-desgagne/amaryllidaceaeData/filteredAnnotationAmaryllidaceae.tsv```

### Filter result to get specific species

| Species | Acronym | In database |Subfamily|
|:--------|:--------|:------------|:--------|
|_Agapanthus africanus_ | Agafr| Yes|Agapanthoideae|
|_Agapanthus praecox_ subsp. _orientalis_ | Agpror| Yes|Agapanthoideae|
|_Allium cyathophorum_ | Alcya|Not yet|Allioideae|
|_Allium cyathophorum_ var. _farreri_ | Alcyfa|Not yet|Allioideae|
|_Allium hirtifolium_ | Alhir|Not yet|Allioideae|
|_Allium mairei_ | Almai|Not yet|Allioideae|
|_Allium mongolicum_ | Almon|Not yet|Allioideae|
|_Allium przewalskianum_ | Alprz|Not yet|Allioideae|
|_Allium schoenoprasum_ | Alsch|Not yet|Allioideae|
|_Allium spicatum_| Alspi|Not yet|Allioideae|
|_Allium tetraploideum_ | Altet|Not yet|Allioideae|
|_Allium victorialis_ | Alvic|Not yet|Allioideae|
|_Allium victorialis var. listera_ | Alvili|Not yet|Allioideae|
|_Allium ampeloprasum_ | Alamp| Yes|Allioideae|
|_Allium angulosum_ | Alang| Yes|Allioideae|
|_Allium ascalonicum_ | Alasc| Yes|Allioideae|
|_Allium cepa_ var. _aggregatum_ | Alceag| Yes|Allioideae|
|_Allium cepa_ | Alcep| Yes|Allioideae|
|_Allium chinense_ | Alchi| Yes|Allioideae|
|_Allium commutatum_ | Alcom| Yes|Allioideae|
|_Allium ericetorum_ | Aleri| Yes|Allioideae|
|_Allium fistulosum_ | Alfis| Yes|Allioideae|
|_Allium macrostemon_ | Almac| Yes|Allioideae|
|_Allium nutans_ | Alnut| Yes|Allioideae|
|_Allium sativum_ | Alsat| Yes|Allioideae|
|_Allium tuberosum_ | Altub| Yes|Allioideae|
|_Allium ursinum_ | Alurs| Yes|Allioideae|
|_Amaryllis belladonna_ | Ambel| Yes| Amaryllidoideae|
|_Clivia miniata_ | Clmin|Not yet| Amaryllidoideae|
|_Crinum jagus_ | Crjag|Not yet | Amaryllidoideae|
|_Galanthus elwesii_ | Gaelw| Yes| Amaryllidoideae|
|_Galanthus sp._ | Gasp| Yes| Amaryllidoideae|
|_Hippeastrum_ x _hybridum_ | Hihyb| Yes| Amaryllidoideae|
|_Leucojum aestivum_ | Leaes| Yes| Amaryllidoideae|
|_Lycoris aurea_ | Lyaur|Not yet | Amaryllidoideae|
|_Lycoris longituba_ | Lylon|Not yet | Amaryllidoideae|
|_Lycoris radiata_ | Lyrad| Yes| Amaryllidoideae|
|_Lycoris sprengeri_ | Lyspr| Yes| Amaryllidoideae|
|_Narcissus_ aff. _pseudonarcissus_ | Naafps| Yes| Amaryllidoideae|
|_Narcissus papyraceus_ | Napap|Not yet| Amaryllidoideae|
|_Narcissus pseudonarcissus_ cv. King Alfred | NapsKA| Yes| Amaryllidoideae|
|_Narcissus tazetta_ | Nataz| Yes| Amaryllidoideae|
|_Narcissus viridiflorus_ | Navir| Yes| Amaryllidoideae|
|_Phycella chilensis_ | Phchi| Yes| Amaryllidoideae|
|_Phycella_ aff. _cyrtanthoides_ | Phcyr| Yes| Amaryllidoideae|
|_Traubia modesta_ | Trmod| Yes| Amaryllidoideae|
|_Tulbaghia violacea_ | Tuvio| Yes|Allioideae|
|_Zephyranthes candida_ | Zecan| Yes| Amaryllidoideae|
|_Zephyranthes treatiae_ | Zetre| Yes| Amaryllidoideae|


Put the acronym between `^` and `_`:

```grep 'word' $HOME/projects/def-desgagne/amaryllidaceaeData/filteredAnnotationAmaryllidaceae.tsv | grep '^Leaes_'```

### Save search into file 

```grep 'word' $HOME/projects/def-desgagne/amaryllidaceaeData/filteredAnnotationAmaryllidaceae.tsv > $HOME/myResult.tsv```

### Downloading the files

Follow the steps at the bottom of the page

## Using `grep` to search the annotation files

The annotation files are stored in the project folder for the account `def-desgagne`:
- Complete annotation files (includes all annotation info on all predicted transcripts for each species in the database): 
    * `$HOME/projects/def-desgagne/amaryllidaceaeData/annotation_amaryllidaceae.tsv`
    * `$HOME/projects/def-desgagne/amaryllidaceaeData/annotation_amaryllidoideae.tsv`
- Filtered annotation file (only includes predicted transcripts which had a transmembrane domain OR had a hit against Pfam database OR against Uniprot Swissprot database): 
    * `$HOME/projects/def-desgagne/amaryllidaceaeData/filteredAnnotation_amaryllidaceae.tsv`
    * `$HOME/projects/def-desgagne/amaryllidaceaeData/filteredAnnotation_amaryllidoideae.tsv`

Files that end in .tsv are basically excell sheets. If you want to know what they look like, just copy the script below and paste on the server:

```
head $HOME/projects/def-desgagne/amaryllidaceaeData/annotation_amaryllidaceae.tsv
head $HOME/projects/def-desgagne/amaryllidaceaeData/filteredAnnotationAmaryllidaceae.tsv
```

These files contain one line for each transcript, including the gene and transcript IDs, the result of blast searches against different databases, GO term annotations (based on the blast result), etc. If there is no result for the annotation, the slot reserved for it will contain a `.`.

If you want to look for, say, methyltransferases in the filtered annotation file, you must copy the script below and paste on the server:

```
grep --ignore-case 'methyltransferase' $HOME/projects/def-desgagne/amaryllidaceaeData/filteredAnnotationAmaryllidaceae.tsv
```

This will print to the screen all the transcripts for which the word "methyltransferase" is present in any of the annotation sources.

The gene and transcript IDs all start with an acronym indicating from which species they come from (check the table above).
 
 So, if you are only interested in methyltransferases from, let's say _L. aestivum_, you need to filter the result you got earlier:
 
```
grep --ignore-case 'methyltransferase' $HOME/projects/def-desgagne/amaryllidaceaeData/filteredAnnotationAmaryllidaceae.tsv | grep '^Leaes_'
```
 
 Now that you were able to get what you wanted, save the result into a file in your home folder:
 
```
grep --ignore-case 'methyltransferase' $HOME/projects/def-desgagne/amaryllidaceaeData/filteredAnnotationAmaryllidaceae.tsv  | grep '^Leaes_' > $HOME/Leaes_methyltransferases.tsv
```
 
 ## Get the transcript or gene IDs and use them to get the sequences
 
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
grep -A 1 -f $HOME/Leaes_methyltransferases.tsv $HOME/projects/def-desgagne/amaryllidaceaeData/blast_dbs/amaryllidaceae.fasta > $HOME/Leaes_methyltransferases.fasta
```
- Transcript IDs: 
```
grep -A 1 -f $HOME/Leaes_methyltransferases_transcriptIDs.tsv $HOME/projects/def-desgagne/amaryllidaceaeData/blast_dbs/amaryllidaceae.fasta > $HOME/Leaes_methyltransferases.fasta
```

## Downloading the files from the server

You will need the exact location of your files in the server to be able to copy them. If you saved them to the same place as in the examples above, follow the steps below. If you saved to a different location, you can get the location by looking at the script you used.

1. On MobaxTerm, while connected to the server, paste this code in your command line: `echo $HOME`
2. Copy the result.
3. On the left-side pane, paste the result of the `echo` command on the address bar (you can see I pasted the result and the text is selected in the bar on the image)
![Going to the right folder](https://user-images.githubusercontent.com/22644195/179847971-9d8a3656-f38f-4a69-88e3-15f037ded610.png)
4. Press `Ctrl` and click on all the files you wish to download.
5. Still on the left pane, between the bar that reads "Quick connect" and the address bar, click on the symbol for download (down arrow in blue).
6. On the pop-up window, select the folder in your computer where you want to save your files.
7. Wait for the download to finish before logging out.