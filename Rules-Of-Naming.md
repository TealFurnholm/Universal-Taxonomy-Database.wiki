Here's some more information about how and why I created the Universal Taxonomy Database. Mostly I use it to find the common ancestor of shotgun sequencing meta-omics genes and/or reads: makes wonderful total microbiome community phylogenetic trees without any tangles. I also used the original version of this code (doesn't include strain-level) with my "Universal Gene Reference Database" <https://github.com/TealFurnholm/Meta-NGS_Reference_Database> where I aligned all 529+ million sequenced genes against each other so I could find the lowest common ancestor of each gene, among other things. Please excuse the occasional rants, I've spent many months of the best years of my life discovering and fixing other people's mistakes/laziness, it makes you a bit crazy. Enjoy!

# Standards and Modifications
Here are some of the major steps I took to get conformation of all taxonomic ranks. 
1. All non-cellular organisms are now under the kingdom "Mobile Nucleic Acids" or MONA. 
This was chosen because it best encompasses what transposons, insertion sequences, phages, satellites, viroids, and viruses really are. Only very recently has concerted effort been made to conform viral naming to any kind of standard. Personally I chose to use the actual physical structure (eg single strand RNA) and how they transmit themselves (eg transposition) rather than gene content similarity to divide viral phyla/classes.
    * MONA "phyla" consist of VIRUSES, TRANSPOSONS, PLASMIDS, and CONSTRUCTS. Constructs include artificially created sequences.
    * VIRUSES "classes" consist of (DS|SS)(DNA|RNA)_(POS|NEG|RT) viruses (eg "SSRNA_RT"), PHAGES, and SATELLITES.
2. All "reptiles" now have the class SAURIA. 
It is shameful that, for decades, reptiles have had no class, unlike all other animals (eg. mammals MAMMALIA, birds AVES, amphibians AMPHIBIA... etc). One group of reptiles - lizards - had the class Sauria, and all reptiles share the same lower levels and diverge after Sauria, so now .. boom .. Sauria. Reminder: none of the classifications of animals are based on genetics but on comparative "type material", so all of this is likely to change in the future anyway.
3. Direct name modifications
    * Remove the following vague/unnecessary labels in names: (CANDIDATUS|CANDIDATE.\S+|VOUCHERED|UNDESCRIBED|UNSCREENED|UNKNOWN|UNCULTIVATED|UNCULTURED|INCERTAE.SEDIS|UNIDENTIFIED|UNCLASSIFIED|CONTAMINATION SCREENED|UNASSIGNED|PUTATIVE|LIKE)

