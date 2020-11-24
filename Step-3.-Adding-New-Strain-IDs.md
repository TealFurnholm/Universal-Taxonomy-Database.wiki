As mentioned, NCBI felt it was too hard to just give each genome its own unique taxon ID number, so we'll just have to do it ourselves.
First we have to loop through ALL genbank/refseq files to get the strains, the locus prefix, and the taxon IDs. Previously takes a lot of time since we have to download each file, then grep the needed info. I've developed a multithreaded perl script to do this process, though it prints a lot of warnings - ignore those, those are supposed to be that way. Make sure you set how many threads you want to use. I'm betting there is some max threading benefit based on your bandwidth too. Then another perl script I've written will create new strain ID#s and add their lineage to the TaxonomyDB.txt.
***
#download the latest list of genomes in genbank and refseq
> * wget https://ftp.ncbi.nlm.nih.gov/genomes/genbank/assembly_summary_genbank.txt
> * wget https://ftp.ncbi.nlm.nih.gov/genomes/refseq/assembly_summary_refseq.txt

#create the file paths for the genomes
> * grep "ftp://ftp.ncbi.nlm.nih.gov" assembly_summary_genbank.txt | awk -F'\t' '{print 0}'  > files.txt
> * grep "ftp://ftp.ncbi.nlm.nih.gov" assembly_summary_refseq.txt | awk -F'\t' '{print 0}'  > files.txt
> * sed -i 's/ftp:/https:/g' files.txt

#now you have files.txt, get the locus and strains
> * perl getLocus2Strain.pl <https://github.com/TealFurnholm/Universal-Taxonomy-Database/blob/master/getLocus2Strain.pl>
> * perl addStrains2DB.pl  <https://github.com/TealFurnholm/Universal-Taxonomy-Database/blob/master/addStrains2DB.pl>
