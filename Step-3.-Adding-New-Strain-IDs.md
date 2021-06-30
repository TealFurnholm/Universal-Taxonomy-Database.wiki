# **NOTE: this page is under construction ... well, really I've given up on it.
* So NCBI has some lazy BS reason to not give each strain its own unique number. 
* This grabs the gene loci and strain/species info - so that when you create/use a gene database, you can match up the gene loci to the actual strain. 
* Needless to say, maintaining a large gene database all by myself is not what I want to do with my remaining life. 
* I've switched to UniProt and RNAcentral to align Meta-omics data to proteins and various RNAs (respectively). 
* Anyhoo, I'm keeping this here because using the wget + timeout to scrape the genbank files is useful for other things.


# Get All The Assembly Summary Files
* download the latest list of genomes in genbank
>     wget https://ftp.ncbi.nlm.nih.gov/genomes/genbank/assembly_summary_genbank.txt

* get the file paths for the genomes
>     grep "ftp://ftp.ncbi.nlm.nih.gov" assembly_summary_genbank.txt | awk -F'\t' '{print $20}'  > files.txt
>     sed -i 's/ftp:/https:/g' files.txt


# Get the LocusToStrain.txt file
This file links the genes to the taxon ids. The loop downloads the gbff file, the grabs 
1. the sequence LOCUS - which NCBI techs tell me is pretty much the only stable ID for each sequence
2. the gene locus tag - to make sure I can link the taxonomy and gene database
3. the taxon id - which because NCBI felt it was "too hard" to give each organism a unique #, is often just to the species level
4. any strain or isolate info, if any - to use when creating a strain-level taxon id
>     while read p;
>         do echo "doing ".$p;
>         timeout 10s wget -r -q -e robots=off --reject "index.html" -nH -nd -A "*genomic.gbff.gz" --retr-symlink=on --cut-dirs=6 $p -P ./;
>         timeout 5s zgrep -m 1 -H "LOCUS    " *genomic.gbff.gz >> LocusToStrain.txt; 
>         timeout 5s zgrep -m 1 -H "locus_tag" *genomic.gbff.gz >> LocusToStrain.txt; 
>         timeout 5s zgrep -m 1 -H "taxon" *genomic.gbff.gz >> LocusToStrain.txt; 
>         timeout 5s zgrep -m 1 -H "strain=" *genomic.gbff.gz >> LocusToStrain.txt; 
>         timeout 5s zgrep -m 1 -H "isolate=" *genomic.gbff.gz >> LocusToStrain.txt; 
>         rm *genomic.gbff.gz;
>     done < files.txt;

* NOTE: This takes a long time, so you probably want to split up your files.txt and run the chunks in parallel
    * put each chunk into it's own folder, run the command above replacing "files.txt" with the chunk name, concatenate all the output
    * cat */LocusToStrain.txt >> LocusToStrain.txt

#now you have files.txt, get the locus and strains
> * perl addStrains2DB.pl  <https://github.com/TealFurnholm/Universal-Taxonomy-Database/blob/master/addStrains2DB.pl>
