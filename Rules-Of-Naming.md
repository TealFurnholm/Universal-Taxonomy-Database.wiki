# Standards and Modifications
Here are some of the major steps I took to get conformation of all taxonomic ranks. 
1. All non-cellular organisms are now under the kingdom "Mobile Nucleic Acids" or MONA. 
This was chosen because it best encompasses what transposons, insertion sequences, phages, satellites, viroids, and viruses really are. Only very recently has concerted effort been made to conform viral naming to any kind of standard. Personally I chose to use the actual physical structure (eg single strand RNA) and how they transmit themselves (eg transposition) rather than gene content similarity to divide viral phyla/classes.
    * MONA "phyla" consist of VIRUSES, TRANSPOSONS, PLASMIDS, and CONSTRUCTS. Constructs include artificially created sequences.
    * VIRUSES "classes" consist of (DS|SS)(DNA|RNA)_(POS|NEG|RT) viruses (eg "SSRNA_RT"), PHAGES, and SATELLITES.
2. All "reptiles" now have the class SAURIA. 
It is shameful that, for decades, reptiles have had no class, unlike all other animals (eg. mammals MAMMALIA, birds AVES, amphibians AMPHIBIA... etc). One group of reptiles - lizards - had the class Sauria, and all reptiles share the same lower levels and diverge after Sauria, so now .. boom .. Sauria. Reminder: none of the classifications of animals are based on genetics but on comparative "type material", so all of this is likely to change in the future anyway.
3. Direct name modifications
    * Remove the following vague/unnecessary labels in names: (CANDIDATUS|CANDIDATE.\S+|VOUCHERED|UNDESCRIBED|UNSCREENED|UNKNOWN|UNCULTIVATED|UNCULTURED|INCERTAE.SEDIS|UNIDENTIFIED|UNCLASSIFIED|CONTAMINATION SCREENED|UNASSIGNED|PUTATIVE|LIKE). We get that the name isn't certain, it probably never will be. All the rest are things that don't belong in a NAME, they are ancillary info to be put in the genome's annotation file. 
    * Fill Blanks: Roughly half of all named organisms (over a million entries) have blanks in one or more primary taxonomic ranks. Just blank. PRIMARY ranks of "class" or "order", often with other trivial ranks (eg. infra-class) having names. There were far too many to name them all myself, but, since computers are dumb and read all blanks as the same thing = not a tree but a tangle, I do take the next lowest named rank and prepend "UNCLASSIFIED_" and append whatever the rank is (eg. UNCLASSIFIED_RHIZOBIACEAE_GENUS).
    * Specific updates: OOMYCETES -> OOMYCOTA, PROPIONIBACTERIUM -> CUTIBACTERIUM, LILIOPSIDA -> MAGNOLIOPSIDA, LEPIDOSAURIA -> SAURIA
4. Standardize mid-level ranks
    * PHYLUM 
        - rule:  s/EAE\$/IA/
    * CLASS
        - rule: if duplicated in other level:   s/[AEIOU]+[^AEIOU]*\$/IIA/
        - rule:  s/EAE\$/IIA/
        - example( ACTINOBACTERIA [class] is now ACTINOBACTERIIA)
    * ORDER
        - rule: if duplicated in other level:   s/[AEIOU]+[^AEIOU]*\$/ALES/
        - -ACEAE*               -> -ALES
        - eg. PROTURA               -> PROTURALES
    * GENUS 
        - 84,250 genera many named with -ium
        - due to the heterogenous nature of this level, will sort by decreasing number of species in the genus and label duplicates according to greek prefix (alpha-, beta-, gamma-)
        - I strongly recommend (but will not alter myself) all -ales or -acea or -ia or -iia suffixes be shortened to -alium/acium/ium or even to just -ala/aca/a 
        - ORITHALES_SERRATICORNIS would be ORITHALIUM_SERRATICORNIS or ORITHALA_SERRATICORNIS (see it works really well)

### Things not fixed
#### Not a name
One of the primary sins is people not actually naming an organism, as in basic binomial nomenclature (eg. SECONDARY_ENDOSYMBIONT_OF_CTENARYTAINA_EUCALYPTI or OCHROBACTRUM_SP_KAS5-21). Definitely the cop-out of "sp." for sequenced bacteria is the worst, waste of taxpayer money sequencing it but too lazy to actually 1. check if it is related to an existing species or 2. give it a new species name. These have a lot of negative downstream effects including the loss of sensitivity in meta-omics identification of organisms. 

#### Microbiome MAGs
Although IMG has quite a good start on a naming system for microbiome derived organisms, it fails after a few ranks so that there are cross-rank synonyms. Hopefully in the future, someone (who isn't me) will actually sit down and structure each rank. In the mean time MICROBIOME;ENVIRONMENTAL or MICROBIOME;HOST-ASSOCIATED + whatever they have for a class rank are all that are included. I've temporarily excluded them from output because the contamination of MAGs is often so bad (and they consider 5% ok?!!!) it will cause false discovery/reduce sensitivity.




