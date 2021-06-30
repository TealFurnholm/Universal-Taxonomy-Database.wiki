These inputs will get you the NCBI taxon ID#s, the JGI genome OID#s, and the lineages. It will also get you the structural names and types for the various viruses - which will be used to divide and classify the Mobile Nucleic Acids (MoNA "Kingdom").
***
1. NCBI: Taxonomy data were downloaded from the NCBI FTP site: https://ftp.ncbi.nih.gov/pub/taxonomy/new_taxdump/
> * fullnamelineage.dmp
> * nodes.dmp
> * taxidlineage.dmp
> * merged.dmp
2. IMG OIDS were directly exported from the database: https://img.jgi.doe.gov/cgi-bin/mer/main.cgi?oldLogin=false
> * click on each of the categories of genomes (archaea/bacteria/plasmids/viruses/eukaryotes...) 
> * make sure the following columns are selected (checkboxes at bottom)
> * "taxon_oid" "NCBI Taxon ID" "Domain" "Phylum" "Class" "Order" "Family" "Genus" "Species" "Genome Name / Sample Name"
> * export as excel (do not add to genome cart - too many genomes/wont fit)
> * make sure/order the columns in excel as shown above, save as "All_IMG_Genomes.txt" and 
> * transfer same folder with other input files
3. Get the structural categories from the International Committee on Taxonomy of Viruses
> *  - https://talk.ictvonline.org/files/master-species-lists/m/msl/8266/download
> *  - open in excel, save the 3rd tab - master species list - as a tab delimited text file "ICTV.txt" 
> *  - put with the rest of the input files
#### Now you are ready to run: https://github.com/TealFurnholm/Universal-Taxonomy-Database/blob/master/Create_Taxonomy_Database.pl